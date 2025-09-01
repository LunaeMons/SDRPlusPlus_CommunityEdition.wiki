# DSP Internals

This page provides an in-depth look at the DSP implementation details, optimization techniques, and debugging strategies used in SDR++CE. Essential reading for core DSP development and performance optimization.

## DSP Block Categories

### Buffer Management Blocks

#### `SampleFrameBuffer` - Ring Buffer Input
**Purpose**: Handle variable-rate input from hardware with consistent output

```cpp
class SampleFrameBuffer : public dsp::block<dsp::complex_t, dsp::complex_t> {
    dsp::complex_t* buffer;
    int bufferSize;
    int writePtr;
    int readPtr;
    int samplesInBuffer;
    
    int run() override {
        // Read from hardware (variable count)
        int inputCount = _in->read();
        
        // Buffer management with wraparound
        for (int i = 0; i < inputCount; i++) {
            buffer[writePtr] = _in->readBuf[i];
            writePtr = (writePtr + 1) % bufferSize;
            samplesInBuffer++;
        }
        
        // Output consistent block size
        if (samplesInBuffer >= BLOCK_SIZE) {
            for (int i = 0; i < BLOCK_SIZE; i++) {
                out.writeBuf[i] = buffer[readPtr];
                readPtr = (readPtr + 1) % bufferSize;
            }
            samplesInBuffer -= BLOCK_SIZE;
            out.swap(BLOCK_SIZE);
            return BLOCK_SIZE;
        }
        
        return 0; // Not enough samples yet
    }
};
```

**Thread Model**:
- Input: Hardware thread (variable timing)
- Output: DSP thread (consistent timing)
- Ring buffer absorbs timing variations

#### `Reshaper` - Sample Accumulator
**Purpose**: Accumulate samples for FFT processing

```cpp
class Reshaper : public dsp::block<dsp::complex_t, dsp::complex_t> {
    int targetSize;
    int currentCount;
    dsp::complex_t* accumulator;
    
    int run() override {
        int count = _in->read();
        
        for (int i = 0; i < count; i++) {
            accumulator[currentCount++] = _in->readBuf[i];
            
            if (currentCount >= targetSize) {
                // Output complete frame
                memcpy(out.writeBuf, accumulator, targetSize * sizeof(dsp::complex_t));
                out.swap(targetSize);
                currentCount = 0;
                return targetSize;
            }
        }
        
        return 0; // Frame not ready
    }
};
```

**Skip Samples**: Can skip samples to reduce FFT rate:
```cpp
// Skip every N samples to reduce computation
if (skipCounter++ < skipCount) {
    continue; // Skip this sample
}
skipCounter = 0;
```

### Signal Processing Blocks

#### `PowerDecimator` - Multi-Stage Decimation
**Purpose**: Efficiently reduce sample rate with anti-aliasing

```cpp
class PowerDecimator : public dsp::block<dsp::complex_t, dsp::complex_t> {
    std::vector<dsp::filter::DecimatingFIR> stages;
    std::vector<dsp::stream<dsp::complex_t>> intermediateStreams;
    
public:
    PowerDecimator(int totalDecimation) {
        // Factor decimation ratio (e.g., 64 = 4 × 4 × 4)
        std::vector<int> factors = factorize(totalDecimation);
        
        for (int factor : factors) {
            // Each stage: low-pass filter + decimate
            auto filter = dsp::filter::lowPass(0.4 / factor, 0.1 / factor);
            stages.emplace_back(filter, factor);
        }
        
        // Connect stages in cascade
        for (int i = 1; i < stages.size(); i++) {
            stages[i].setInput(&intermediateStreams[i-1]);
        }
    }
    
private:
    std::vector<int> factorize(int n) {
        std::vector<int> factors;
        for (int f = 2; f <= 8 && n > 1; f++) {
            while (n % f == 0) {
                factors.push_back(f);
                n /= f;
            }
        }
        if (n > 1) factors.push_back(n);
        return factors;
    }
};
```

**VOLK Optimization**: Uses SIMD for filter operations:
```cpp
// Instead of scalar loop
for (int i = 0; i < count; i++) {
    output[i] = input[i] * coeff[i];
}

// Use VOLK
volk_32fc_32f_multiply_32fc(output, input, coeffs, count);
```

#### `DCBlocker` - High-Pass IIR Filter
**Purpose**: Remove DC offset with minimal computational cost

```cpp
class DCBlocker : public dsp::block<dsp::complex_t, dsp::complex_t> {
    dsp::complex_t lastInput{0, 0};
    dsp::complex_t lastOutput{0, 0};
    float alpha = 0.95f; // Cutoff frequency control
    
    int run() override {
        int count = _in->read();
        
        for (int i = 0; i < count; i++) {
            // IIR high-pass: y[n] = α(y[n-1] + x[n] - x[n-1])
            dsp::complex_t input = _in->readBuf[i];
            dsp::complex_t output = alpha * (lastOutput + input - lastInput);
            
            out.writeBuf[i] = output;
            lastInput = input;
            lastOutput = output;
        }
        
        out.swap(count);
        return count;
    }
};
```

**Coefficient Selection**:
- α = 0.95: DC cutoff ≈ 50 Hz @ 48 kHz sample rate
- α = 0.99: DC cutoff ≈ 5 Hz @ 48 kHz sample rate
- Higher α = lower cutoff frequency

### Routing and Distribution

#### `Splitter` - Zero-Copy Distribution
**Purpose**: Distribute one input to multiple outputs without copying

```cpp
class Splitter : public dsp::block<dsp::complex_t, dsp::complex_t> {
    std::vector<dsp::stream<dsp::complex_t>*> outputs;
    
public:
    void addOutput(dsp::stream<dsp::complex_t>* output) {
        outputs.push_back(output);
    }
    
private:
    int run() override {
        int count = _in->read();
        if (count <= 0) return count;
        
        // Share the same buffer pointer (zero-copy)
        for (auto output : outputs) {
            output->writeBuf = _in->readBuf;  // Share pointer
            output->swap(count);              // Signal ready
        }
        
        return count;
    }
};
```

**Performance Notes**:
- No `memcpy()` operations
- All outputs share the same memory
- Outputs must not modify the buffer
- Synchronous processing required

### Filtering Blocks

#### `DecimatingFIR` - Efficient FIR + Decimation
**Purpose**: Combine filtering and decimation for efficiency

```cpp
class DecimatingFIR : public dsp::block<dsp::complex_t, dsp::complex_t> {
    std::vector<float> coeffs;
    std::vector<dsp::complex_t> delayLine;
    int decimationFactor;
    int phase;
    
public:
    void setTaps(const std::vector<float>& newCoeffs) {
        coeffs = newCoeffs;
        delayLine.resize(coeffs.size());
        std::fill(delayLine.begin(), delayLine.end(), dsp::complex_t{0, 0});
    }
    
private:
    int run() override {
        int count = _in->read();
        int outputCount = 0;
        
        for (int i = 0; i < count; i++) {
            // Shift delay line
            for (int j = coeffs.size() - 1; j > 0; j--) {
                delayLine[j] = delayLine[j-1];
            }
            delayLine[0] = _in->readBuf[i];
            
            // Only compute output at decimation phase
            if (++phase >= decimationFactor) {
                phase = 0;
                
                // FIR computation with VOLK
                dsp::complex_t sum{0, 0};
                #ifdef USE_VOLK
                    volk_32fc_32f_dot_prod_32fc(&sum, delayLine.data(), 
                                              coeffs.data(), coeffs.size());
                #else
                    for (int j = 0; j < coeffs.size(); j++) {
                        sum += delayLine[j] * coeffs[j];
                    }
                #endif
                
                out.writeBuf[outputCount++] = sum;
            }
        }
        
        if (outputCount > 0) {
            out.swap(outputCount);
        }
        return outputCount;
    }
};
```

**Dynamic Reconfiguration**:
```cpp
void updateBandwidth(double newBandwidth) {
    // Generate new coefficients
    auto newCoeffs = dsp::filter::lowPass(newBandwidth/2, 
                                        newBandwidth/10, 
                                        sampleRate);
    
    // Thread-safe coefficient update
    std::lock_guard<std::mutex> lock(coeffMutex);
    setTaps(newCoeffs);
}
```

## RxVFO Internals

### Complete VFO Architecture

```cpp
class RxVFO : public dsp::hier_block<dsp::complex_t, dsp::complex_t> {
    // Frequency translation
    dsp::math::Phasor lo;
    dsp::math::Multiply mixer;
    
    // Channel filtering
    dsp::tap<dsp::complex_t> channelFilter;
    dsp::filter::DecimatingFIR filter;
    
    // Output buffering
    dsp::buffer::Reshaper output;
    
    // Parameters (thread-safe)
    std::atomic<double> frequency{0};
    std::atomic<float> bandwidth{12000};
    std::atomic<int> decimation{1};
};
```

### Phasor (NCO) Implementation
**Purpose**: Generate complex exponential for frequency translation

```cpp
class Phasor : public dsp::block<int, dsp::complex_t> {
    std::atomic<double> phaseInc{0};
    double currentPhase = 0;
    
public:
    void setFrequency(double freq, double sampleRate) {
        double inc = (2.0 * M_PI * freq) / sampleRate;
        phaseInc.store(inc, std::memory_order_relaxed);
    }
    
private:
    int run() override {
        double inc = phaseInc.load(std::memory_order_relaxed);
        
        for (int i = 0; i < BLOCK_SIZE; i++) {
            // Generate complex exponential
            out.writeBuf[i] = {cos(currentPhase), sin(currentPhase)};
            
            // Update phase
            currentPhase += inc;
            if (currentPhase > 2 * M_PI) {
                currentPhase -= 2 * M_PI;  // Prevent accumulation
            }
        }
        
        out.swap(BLOCK_SIZE);
        return BLOCK_SIZE;
    }
};
```

**Phase Continuity**: Critical for avoiding clicks and pops:
```cpp
void setFrequency(double newFreq, double sampleRate) {
    // Calculate new phase increment
    double newInc = (2.0 * M_PI * newFreq) / sampleRate;
    
    // Update atomically - no phase reset
    phaseInc.store(newInc, std::memory_order_relaxed);
    
    // Phase continues smoothly from current value
}
```

### Complex Multiply (Mixer)
**Purpose**: Frequency translation via complex multiplication

```cpp
class Multiply : public dsp::block<dsp::complex_t, dsp::complex_t> {
    dsp::stream<dsp::complex_t>* loInput;
    
public:
    void setLOInput(dsp::stream<dsp::complex_t>* lo) { loInput = lo; }
    
private:
    int run() override {
        int count = _in->read();
        int loCount = loInput->read();
        
        int samples = std::min(count, loCount);
        
        #ifdef USE_VOLK
            // SIMD complex multiplication
            volk_32fc_x2_multiply_32fc(out.writeBuf, 
                                     _in->readBuf, 
                                     loInput->readBuf, 
                                     samples);
        #else
            // Scalar complex multiplication
            for (int i = 0; i < samples; i++) {
                dsp::complex_t a = _in->readBuf[i];
                dsp::complex_t b = loInput->readBuf[i];
                
                out.writeBuf[i] = {
                    a.re * b.re - a.im * b.im,  // Real part
                    a.re * b.im + a.im * b.re   // Imaginary part
                };
            }
        #endif
        
        out.swap(samples);
        return samples;
    }
};
```

### Filter Coefficient Generation
**Purpose**: Create optimal filter responses

```cpp
namespace dsp::filter {
    std::vector<float> lowPass(double cutoff, double transition, double sampleRate, int length = -1) {
        if (length < 0) {
            // Estimate required length based on transition bandwidth
            length = (int)(4.0 / (transition / sampleRate)) + 1;
            if (length % 2 == 0) length++; // Odd length preferred
        }
        
        std::vector<float> coeffs(length);
        double fc = cutoff / sampleRate;
        int center = length / 2;
        
        // Sinc function (ideal low-pass)
        for (int i = 0; i < length; i++) {
            double x = (i - center) * M_PI * fc;
            if (x == 0) {
                coeffs[i] = fc;
            } else {
                coeffs[i] = sin(x) / x * fc;
            }
        }
        
        // Apply window function (Hamming)
        for (int i = 0; i < length; i++) {
            double window = 0.54 - 0.46 * cos(2 * M_PI * i / (length - 1));
            coeffs[i] *= window;
        }
        
        // Normalize for unity gain at DC
        double sum = 0;
        for (float c : coeffs) sum += c;
        for (float& c : coeffs) c /= sum;
        
        return coeffs;
    }
    
    std::vector<float> bandPass(double lowCutoff, double highCutoff, 
                               double sampleRate, int length = -1) {
        // Create high-pass and low-pass, then convolve
        auto lp = lowPass(highCutoff, (highCutoff - lowCutoff) * 0.1, sampleRate, length);
        auto hp = highPass(lowCutoff, (highCutoff - lowCutoff) * 0.1, sampleRate, length);
        
        // Spectral inversion method for band-pass
        std::vector<float> bp(length);
        for (int i = 0; i < length; i++) {
            bp[i] = lp[i] - hp[i];
        }
        
        return bp;
    }
}
```

### Threading and Synchronization

#### VFO Component Threading
```cpp
class RxVFO {
    // Each component runs in its own thread
    std::thread loThread;      // Phasor generation
    std::thread mixerThread;   // Complex multiplication
    std::thread filterThread;  // FIR filtering
    
    void start() {
        lo.start();     // Start NCO thread
        mixer.start();  // Start mixer thread  
        filter.start(); // Start filter thread
        
        // Threads communicate via dsp::stream
    }
    
    void stop() {
        filter.stop();
        mixer.stop();
        lo.stop();
        
        // Clean shutdown in reverse order
    }
};
```

#### Parameter Update Synchronization
```cpp
void RxVFO::setOffset(double offset) {
    // Thread-safe parameter update
    lo.setFrequency(-offset, sampleRate);  // Atomic update
    
    // Filter update (more complex)
    if (bandwidthChanged.load()) {
        double bw = bandwidth.load();
        auto newCoeffs = dsp::filter::lowPass(bw/2, bw/10, sampleRate);
        
        // Swap coefficients atomically
        filter.updateCoefficients(newCoeffs);
        bandwidthChanged.store(false);
    }
}
```

## Final Audio Path & Mixing

### Audio Stream Management

```cpp
class StereoMixer {
    struct AudioStream {
        dsp::stream<dsp::stereo_t>* stream;
        std::atomic<float> volumeL{1.0f};
        std::atomic<float> volumeR{1.0f};
        std::atomic<bool> muted{false};
        bool active = false;
    };
    
    std::map<std::string, AudioStream> inputs;
    dsp::stream<dsp::stereo_t> output;
    
public:
    void addInput(const std::string& name, dsp::stream<dsp::stereo_t>* stream) {
        inputs[name].stream = stream;
        inputs[name].active = true;
    }
    
    void setVolume(const std::string& name, float left, float right) {
        if (inputs.contains(name)) {
            inputs[name].volumeL.store(left, std::memory_order_relaxed);
            inputs[name].volumeR.store(right, std::memory_order_relaxed);
        }
    }
};
```

### Mixer Processing Logic

```cpp
int StereoMixer::run() {
    // Initialize output buffer
    int maxSamples = 0;
    memset(output.writeBuf, 0, sizeof(dsp::stereo_t) * MAX_SAMPLES);
    
    // Mix all active inputs
    for (auto& [name, stream] : inputs) {
        if (!stream.active || stream.muted.load()) continue;
        
        int count = stream.stream->read();
        if (count <= 0) continue;
        
        float volL = stream.volumeL.load(std::memory_order_relaxed);
        float volR = stream.volumeR.load(std::memory_order_relaxed);
        
        // Add to mix with volume control
        for (int i = 0; i < count; i++) {
            output.writeBuf[i].l += stream.stream->readBuf[i].l * volL;
            output.writeBuf[i].r += stream.stream->readBuf[i].r * volR;
        }
        
        maxSamples = std::max(maxSamples, count);
    }
    
    // Soft clipping to prevent overflow
    for (int i = 0; i < maxSamples; i++) {
        output.writeBuf[i].l = tanh(output.writeBuf[i].l);
        output.writeBuf[i].r = tanh(output.writeBuf[i].r);
    }
    
    if (maxSamples > 0) {
        output.swap(maxSamples);
    }
    return maxSamples;
}
```

## Performance Optimization Techniques

### SIMD Acceleration

#### Manual SIMD (AVX2 Example)
```cpp
void processAVX2(float* input, float* output, float* coeffs, int count) {
    int simdCount = count & ~7;  // Process 8 samples at a time
    
    for (int i = 0; i < simdCount; i += 8) {
        __m256 vin = _mm256_load_ps(&input[i]);
        __m256 vcoeff = _mm256_load_ps(&coeffs[i]);
        __m256 vout = _mm256_mul_ps(vin, vcoeff);
        _mm256_store_ps(&output[i], vout);
    }
    
    // Handle remaining samples
    for (int i = simdCount; i < count; i++) {
        output[i] = input[i] * coeffs[i];
    }
}
```

#### VOLK Integration
```cpp
class OptimizedFIR {
    std::vector<float> coeffs;
    std::vector<float> delayLine;
    
public:
    void process(const float* input, float* output, int count) {
        for (int i = 0; i < count; i++) {
            // Shift delay line
            memmove(&delayLine[1], &delayLine[0], 
                    (coeffs.size()-1) * sizeof(float));
            delayLine[0] = input[i];
            
            // VOLK dot product
            volk_32f_x2_dot_prod_32f(&output[i], 
                                   delayLine.data(), 
                                   coeffs.data(), 
                                   coeffs.size());
        }
    }
};
```

### Memory Management

#### Cache-Optimized Data Structures
```cpp
// Bad: Poor cache locality
struct VFOData {
    double frequency;
    float bandwidth;
    int decimation;
    std::vector<float> coeffs;  // Pointer indirection
    // ... other data scattered
};

// Good: Cache-friendly layout
struct alignas(64) VFOData {  // Align to cache line
    // Hot data first (frequently accessed)
    double frequency;
    float bandwidth;
    std::atomic<bool> paramsChanged;
    
    // Coefficients inline (no indirection)
    float coeffs[MAX_FILTER_LENGTH];
    int coeffCount;
    
    // Cold data last
    std::string name;
    // ... less frequently used data
};
```

#### Memory Pool Allocation
```cpp
class DSPMemoryPool {
    struct Block {
        void* ptr;
        size_t size;
        bool inUse;
    };
    
    std::vector<Block> blocks;
    std::mutex poolMutex;
    
public:
    void* allocate(size_t size) {
        std::lock_guard<std::mutex> lock(poolMutex);
        
        // Find suitable free block
        for (auto& block : blocks) {
            if (!block.inUse && block.size >= size) {
                block.inUse = true;
                return block.ptr;
            }
        }
        
        // Allocate new block if needed
        void* ptr = aligned_alloc(64, size);  // 64-byte aligned
        blocks.push_back({ptr, size, true});
        return ptr;
    }
    
    void deallocate(void* ptr) {
        std::lock_guard<std::mutex> lock(poolMutex);
        for (auto& block : blocks) {
            if (block.ptr == ptr) {
                block.inUse = false;
                break;
            }
        }
    }
};
```

### Threading Strategy

#### Thread Affinity
```cpp
void setDSPThreadAffinity() {
    #ifdef __linux__
    cpu_set_t cpuset;
    CPU_ZERO(&cpuset);
    CPU_SET(2, &cpuset);  // Bind to CPU core 2
    
    pthread_t thread = pthread_self();
    pthread_setaffinity_np(thread, sizeof(cpuset), &cpuset);
    
    // Set real-time priority
    struct sched_param param;
    param.sched_priority = 80;
    pthread_setschedparam(thread, SCHED_FIFO, &param);
    #endif
}
```

#### Lock-Free Ring Buffers
```cpp
template<typename T, size_t SIZE>
class LockFreeRingBuffer {
    static_assert((SIZE & (SIZE - 1)) == 0, "Size must be power of 2");
    
    alignas(64) std::atomic<size_t> head{0};
    alignas(64) std::atomic<size_t> tail{0};
    alignas(64) T buffer[SIZE];
    
public:
    bool push(const T& item) {
        size_t currentTail = tail.load(std::memory_order_relaxed);
        size_t nextTail = (currentTail + 1) & (SIZE - 1);
        
        if (nextTail == head.load(std::memory_order_acquire)) {
            return false; // Buffer full
        }
        
        buffer[currentTail] = item;
        tail.store(nextTail, std::memory_order_release);
        return true;
    }
    
    bool pop(T& item) {
        size_t currentHead = head.load(std::memory_order_relaxed);
        
        if (currentHead == tail.load(std::memory_order_acquire)) {
            return false; // Buffer empty
        }
        
        item = buffer[currentHead];
        head.store((currentHead + 1) & (SIZE - 1), std::memory_order_release);
        return true;
    }
};
```

### Common Performance Pitfalls

#### Memory Allocation in Hot Paths
```cpp
// BAD: Allocates every call
void processBad(int count) {
    auto buffer = std::make_unique<float[]>(count);  // ❌ Allocation
    // ... process
}

// GOOD: Pre-allocated buffer
class Processor {
    std::vector<float> buffer;  // Pre-allocated
    
public:
    Processor() : buffer(MAX_SIZE) {}  // Allocate once
    
    void process(int count) {
        assert(count <= buffer.size());
        // ... use buffer directly ✅
    }
};
```

#### Excessive Function Call Overhead
```cpp
// BAD: Virtual function calls in tight loop
for (int i = 0; i < count; i++) {
    output[i] = processor->process(input[i]);  // ❌ Virtual call overhead
}

// GOOD: Batch processing
processor->processBatch(input, output, count);  // ✅ Single call
```

## Debugging DSP Issues

### Common Problems and Solutions

#### 1. **Audio Dropouts**
**Symptoms**: Clicks, pops, or silence in audio output
**Diagnosis**:
```cpp
class DropoutDetector {
    std::chrono::high_resolution_clock::time_point lastCallback;
    double expectedInterval = 1000.0 / 48.0;  // 48 kHz / 1024 samples
    
public:
    void checkTiming() {
        auto now = std::chrono::high_resolution_clock::now();
        if (lastCallback.time_since_epoch().count() > 0) {
            auto elapsed = std::chrono::duration_cast<std::chrono::microseconds>(
                now - lastCallback).count() / 1000.0;
            
            if (elapsed > expectedInterval * 1.5) {
                flog::warn("Audio dropout detected: {}ms gap", elapsed);
            }
        }
        lastCallback = now;
    }
};
```

#### 2. **High CPU Usage**
**Profiling**:
```cpp
class CPUProfiler {
    std::chrono::high_resolution_clock::time_point start;
    std::string blockName;
    
public:
    CPUProfiler(const std::string& name) : blockName(name) {
        start = std::chrono::high_resolution_clock::now();
    }
    
    ~CPUProfiler() {
        auto end = std::chrono::high_resolution_clock::now();
        auto duration = std::chrono::duration_cast<std::chrono::microseconds>(
            end - start).count();
        
        flog::debug("[{}] took {}μs", blockName, duration);
    }
};

// Usage
void processBlock() {
    CPUProfiler prof("VFO Processing");
    // ... processing code
    // Destructor logs timing automatically
}
```

#### 3. **Memory Leaks**
**Detection**:
```cpp
class MemoryTracker {
    static std::atomic<size_t> allocatedBytes;
    static std::atomic<size_t> allocationCount;
    
public:
    static void* allocate(size_t size) {
        void* ptr = malloc(size);
        allocatedBytes.fetch_add(size);
        allocationCount.fetch_add(1);
        return ptr;
    }
    
    static void deallocate(void* ptr, size_t size) {
        free(ptr);
        allocatedBytes.fetch_sub(size);
        allocationCount.fetch_sub(1);
    }
    
    static void report() {
        flog::info("Memory: {} bytes in {} allocations", 
                  allocatedBytes.load(), allocationCount.load());
    }
};
```

### Debug Techniques

#### Signal Injection for Testing
```cpp
class DebugSignalSource : public dsp::block<int, dsp::complex_t> {
    double phase = 0;
    double frequency;
    double amplitude;
    double sampleRate;
    
public:
    DebugSignalSource(double freq, double amp, double sr) 
        : frequency(freq), amplitude(amp), sampleRate(sr) {}
    
    int run() override {
        for (int i = 0; i < BLOCK_SIZE; i++) {
            double phaseInc = 2 * M_PI * frequency / sampleRate;
            phase += phaseInc;
            if (phase > 2 * M_PI) phase -= 2 * M_PI;
            
            out.writeBuf[i] = {
                amplitude * cos(phase),
                amplitude * sin(phase)
            };
        }
        out.swap(BLOCK_SIZE);
        return BLOCK_SIZE;
    }
};
```

#### Tap Points for Signal Analysis
```cpp
class SignalTap : public dsp::block<dsp::complex_t, dsp::complex_t> {
    FILE* logFile;
    int sampleCount = 0;
    int maxSamples;
    
public:
    SignalTap(const std::string& filename, int maxSamples = 48000) 
        : maxSamples(maxSamples) {
        logFile = fopen(filename.c_str(), "wb");
    }
    
    int run() override {
        int count = _in->read();
        
        // Log samples to file
        if (logFile && sampleCount < maxSamples) {
            int toWrite = std::min(count, maxSamples - sampleCount);
            fwrite(_in->readBuf, sizeof(dsp::complex_t), toWrite, logFile);
            sampleCount += toWrite;
            
            if (sampleCount >= maxSamples) {
                fclose(logFile);
                logFile = nullptr;
                flog::info("Signal tap completed: {} samples", sampleCount);
            }
        }
        
        // Pass through unchanged
        memcpy(out.writeBuf, _in->readBuf, count * sizeof(dsp::complex_t));
        out.swap(count);
        return count;
    }
};
```

#### Performance Counters
```cpp
class PerformanceCounter {
    std::atomic<uint64_t> totalSamples{0};
    std::atomic<uint64_t> totalTime{0};
    std::chrono::high_resolution_clock::time_point startTime;
    
public:
    void startMeasurement() {
        startTime = std::chrono::high_resolution_clock::now();
    }
    
    void endMeasurement(int sampleCount) {
        auto endTime = std::chrono::high_resolution_clock::now();
        auto duration = std::chrono::duration_cast<std::chrono::nanoseconds>(
            endTime - startTime).count();
        
        totalSamples.fetch_add(sampleCount);
        totalTime.fetch_add(duration);
    }
    
    double getAverageTimePerSample() {
        uint64_t samples = totalSamples.load();
        uint64_t time = totalTime.load();
        return samples > 0 ? (double)time / samples : 0.0;
    }
};
```

#### Thread Profiling
```cpp
void profileDSPThread() {
    #ifdef __linux__
    // Get thread statistics
    char stat_path[256];
    snprintf(stat_path, sizeof(stat_path), "/proc/%d/task/%ld/stat", 
             getpid(), syscall(SYS_gettid));
    
    FILE* stat_file = fopen(stat_path, "r");
    if (stat_file) {
        unsigned long utime, stime;
        fscanf(stat_file, "%*d %*s %*c %*d %*d %*d %*d %*d %*u %*u %*u %*u %*u %lu %lu", 
               &utime, &stime);
        fclose(stat_file);
        
        flog::debug("DSP Thread CPU: user={}ms, system={}ms", 
                   utime * 10, stime * 10);  // Convert from jiffies
    }
    #endif
}
```

---

**Next**: [[UI System]] for user interface development patterns and performance