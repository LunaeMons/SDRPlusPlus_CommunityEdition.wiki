# Signal Path & DSP

The signal processing pipeline is the heart of SDR++CE, handling real-time IQ data from sources through to audio output. Understanding this system is crucial for performance optimization and DSP development.

## DSP Pipeline Overview
```
Source → IQFrontEnd → VFOs → Decoders → Audio Mixer → Sinks
│ │ │ │ │ │
Hardware Buffer Tuners Protocols Combine Output
& FFT & Filter & Demod Streams Devices
```
### Data Flow Architecture
```
┌─────────────────────────────────────────────────────────────┐
│ IQFrontEnd │
├─────────────┬───────────────────┬─────────────────────────┤
│ Input │ Preprocessing │ Distribution │
│ │ │ │
│ ┌─────────┐ │ ┌───────────────┐ │ ┌─────────────────────┐ │
│ │Sample │ │ │ Decimation │ │ │ Splitter │ │
│ │Frame │→│ │ DC Blocking │→│ │ (Zero-copy dist) │ │
│ │Buffer │ │ │ IQ Correction │ │ │ │ │
│ └─────────┘ │ └───────────────┘ │ └─────────┬───────────┘ │
│ │ │ │ │
│ │ ┌───────────────┐ │ ▼ │
│ │ │ FFT Sink │ │ ┌─────────────────────┐ │
│ │ │ (Waterfall) │◄┤ │ VFO 1 │ │
│ │ └───────────────┘ │ │ (RxVFO Block) │ │
│ │ │ └─────────────────────┘ │
│ │ │ │ │
│ │ │ ▼ │
│ │ │ ┌─────────────────────┐ │
│ │ │ │ VFO N │ │
│ │ │ │ (RxVFO Block) │ │
│ │ │ └─────────────────────┘ │
└─────────────┴───────────────────┴─────────────────────────┘
│
▼
┌─────────────────────┐
│ Audio Mixer │
│ (Stereo Combiner) │
└─────────────────────┘
│
▼
┌─────────────────────┐
│ Audio Sinks │
│ (Speakers, Files) │
└─────────────────────┘
```
## Core DSP Components

### `dsp::stream<T>` - Thread-Safe Data Conduit

**Architecture**: Mutex-protected double-buffering (NOT lock-free)

```cpp
template <class T>
class stream {
    std::mutex writeMtx;
    std::condition_variable writeCv;
    T* readBuf;
    T* writeBuf;
    int count;
    bool dataReady;
};
```

**Usage Pattern**:
```cpp
// Producer (DSP block output)
int count = output.swap(outputBuffer);  // Swap buffers
output.flush();                         // Signal consumers

// Consumer (DSP block input)
int count = input.read();               // Wait for data
if (count > 0) {
    // Process input.readBuf[0..count-1]
}
```

**Critical Notes**:
- Uses mutexes, not lock-free mechanisms
- Double-buffering minimizes lock contention
- Blocking behavior - consumers wait for data

### `dsp::block` - Threaded Processing Element

**Purpose**: Base class for DSP components that run in their own thread

```cpp
class MyDSPBlock : public dsp::block<dsp::complex_t, dsp::complex_t> {
public:
    MyDSPBlock(dsp::stream<dsp::complex_t>* in) : block(in) {}
    
private:
    int run() override {
        int count = _in->read();
        if (count < 0) return -1;
        
        // Process _in->readBuf[0..count-1]
        for (int i = 0; i < count; i++) {
            out.writeBuf[i] = processSample(_in->readBuf[i]);
        }
        
        out.swap(count);
        return count;
    }
    
    dsp::complex_t processample(dsp::complex_t sample) {
        // Custom processing logic
        return sample * gain;
    }
};
```

**Threading Model**:
- Each `dsp::block` runs in its own thread
- `run()` method called continuously in loop
- Must call `out.swap()` to publish results

### `dsp::hier_block` - Hierarchical Container

**Purpose**: Organizes child blocks without its own thread

```cpp
class MyDemodulator : public dsp::hier_block<dsp::complex_t, dsp::stereo_t> {
public:
    MyDemodulator(dsp::stream<dsp::complex_t>* input, double bandwidth) {
        // Create child blocks
        mix.init(input, VCO_TYPE_SINE);
        filter.init(&mix.out, bandwidth);
        demod.init(&filter.out);
        
        // Set up the processing chain
        mix.start();
        filter.start();
        demod.start();
        
        // Connect output
        out = &demod.out;
    }
    
private:
    dsp::math::Multiply mix;
    dsp::filter::DecimatingFIR filter;
    dsp::demod::FM demod;
};
```

**Key Points**:
- Does NOT inherit from `dsp::block`
- Manages child block lifecycle
- Provides single interface to complex processing

## IQFrontEnd - Central Processing Hub

The `IQFrontEnd` class coordinates the main signal processing pipeline:

### Components

```cpp
class IQFrontEnd {
    // Input buffering
    SampleFrameBuffer inBuf;
    
    // Preprocessing
    dsp::routing::Decimator decim;
    dsp::math::Conjugate conjugate;
    dsp::correction::DCBlocker dcBlock;
    
    // Distribution
    dsp::routing::Splitter split;
    
    // FFT for waterfall
    dsp::buffer::Reshaper reshape;
    dsp::sink::Handler fftSink;
    
    // VFO management
    std::map<std::string, VFOManager::VFO*> vfos;
};
```

### Processing Chain

1. **Input Buffering** (`SampleFrameBuffer`)
   - Ring buffer for incoming IQ samples
   - Handles variable input rates
   - Provides consistent block sizes to DSP

2. **Preprocessing** 
   - **Decimation**: Reduce sample rate if needed
   - **IQ Correction**: Fix DC offset and imbalance
   - **Conjugate**: Optional IQ inversion

3. **Distribution** (`Splitter`)
   - **Zero-copy**: Shares same buffer with multiple outputs
   - Feeds both FFT processing and VFOs
   - No memory copying overhead

4. **FFT Processing**
   - **Reshaper**: Accumulates samples for FFT size
   - **FFT Calculation**: FFTW plans for spectrum analysis
   - **Waterfall Update**: Send results to UI thread

## VFO (Virtual Receiver) Architecture

### RxVFO Block Structure

```cpp
class RxVFO : public dsp::hier_block<dsp::complex_t, dsp::complex_t> {
    // Frequency translation
    dsp::math::Phasor lo;          // Local oscillator (NCO)
    dsp::math::Multiply mixer;      // Complex mixer
    
    // Filtering & decimation  
    dsp::tap<dsp::complex_t> tap;   // Filter coefficients
    dsp::filter::DecimatingFIR filter;
    
    // Output management
    dsp::buffer::Reshaper output;
};
```

### VFO Processing Flow

1. **Frequency Translation**
   ```cpp
   // NCO generates complex exponential
   lo.setFrequency(-offset, sampleRate);  // Negative for down-conversion
   
   // Complex mixing moves signal to baseband
   mixer.process(input, lo.out, mixed);
   ```

2. **Channel Filtering**
   ```cpp
   // Generate filter coefficients for bandwidth
   tap.setTaps(dsp::filter::lowPass(cutoff, transitionWidth, sampleRate));
   
   // Filter and decimate in one step
   filter.process(mixed, filtered, decimationRatio);
   ```

3. **Output Buffering**
   ```cpp
   // Reshape to consistent block sizes
   output.process(filtered, vfoOutput);
   ```

## Audio Processing & Mixing

### SignalPath Audio Architecture

```cpp
class SignalPath {
    // Audio stream combiner
    dsp::audio::StereoMixer mixer;
    
    // VFO audio inputs
    std::map<std::string, dsp::stream<dsp::stereo_t>*> audioStreams;
    
    // Output to sinks
    dsp::stream<dsp::stereo_t> audioOut;
};
```

### Mixing Algorithm

```cpp
// Simplified mixer logic
void StereoMixer::process() {
    // Initialize output
    memset(output, 0, sizeof(dsp::stereo_t) * count);
    
    // Sum all active streams
    for (auto& [name, stream] : inputs) {
        if (stream->available() > 0) {
            int samples = stream->read();
            for (int i = 0; i < samples; i++) {
                output[i].l += stream->readBuf[i].l * volume[name];
                output[i].r += stream->readBuf[i].r * volume[name];
            }
        }
    }
    
    // Soft clipping to prevent overflow
    for (int i = 0; i < count; i++) {
        output[i].l = tanh(output[i].l);
        output[i].r = tanh(output[i].r);
    }
}
```

## Real-Time Constraints

### Critical Rules for DSP Development

1. **No Memory Allocation**
   ```cpp
   // BAD - allocates memory
   void process() {
       auto buffer = new float[count];  // ❌ NEVER
       // ...
   }
   
   // GOOD - pre-allocated buffer
   class MyBlock {
       float* buffer;  // Allocated in constructor
   public:
       MyBlock() : buffer(new float[MAX_SIZE]) {}
       void process() {
           // Use pre-allocated buffer ✅
       }
   };
   ```

2. **No Blocking Operations**
   ```cpp
   // BAD - can block
   void process() {
       mutex.lock();        // ❌ May block
       file.read(buffer);   // ❌ Disk I/O
       sleep(1);           // ❌ Obvious blocking
   }
   
   // GOOD - non-blocking
   void process() {
       float param = atomicParam.load(std::memory_order_relaxed);  // ✅
       // Process without blocking
   }
   ```

3. **Thread Priority**
   ```cpp
   // Set real-time priority for DSP threads
   #ifdef __linux__
   struct sched_param param;
   param.sched_priority = 50;
   pthread_setschedparam(pthread_self(), SCHED_FIFO, &param);
   #endif
   ```

## SIMD Optimization with VOLK

### Vector Operations

```cpp
// Complex multiplication (SIMD accelerated)
volk_32fc_x2_multiply_32fc(output, input1, input2, num_samples);

// Magnitude calculation
volk_32fc_magnitude_32f(magnitudes, complex_samples, num_samples);

// Real to complex conversion
volk_32f_x2_interleave_32fc(complex_out, real_in, imag_in, num_samples);
```

### Custom SIMD Code

```cpp
#ifdef __AVX2__
    // Use AVX2 for bulk operations
    __m256 vec1 = _mm256_load_ps(&input[i]);
    __m256 vec2 = _mm256_load_ps(&coeffs[i]);
    __m256 result = _mm256_mul_ps(vec1, vec2);
    _mm256_store_ps(&output[i], result);
#else
    // Fallback scalar code
    for (int j = 0; j < 8; j++) {
        output[i+j] = input[i+j] * coeffs[i+j];
    }
#endif
```

## Performance Monitoring

### Latency Measurement

```cpp
class LatencyMonitor {
    std::chrono::high_resolution_clock::time_point start;
    
public:
    void startMeasurement() {
        start = std::chrono::high_resolution_clock::now();
    }
    
    double getLatencyMs() {
        auto end = std::chrono::high_resolution_clock::now();
        auto duration = std::chrono::duration_cast<std::chrono::microseconds>(end - start);
        return duration.count() / 1000.0;
    }
};
```

### CPU Usage Tracking

```cpp
// Monitor DSP thread CPU usage
class CPUMonitor {
    double getCPUUsage() {
        static auto lastTime = std::chrono::high_resolution_clock::now();
        static clock_t lastClock = clock();
        
        auto currentTime = std::chrono::high_resolution_clock::now();
        clock_t currentClock = clock();
        
        double cpuTime = (double)(currentClock - lastClock) / CLOCKS_PER_SEC;
        double wallTime = std::chrono::duration<double>(currentTime - lastTime).count();
        
        lastTime = currentTime;
        lastClock = currentClock;
        
        return (cpuTime / wallTime) * 100.0;
    }
};
```

## Common DSP Patterns

### Parameter Updates

```cpp
class ParameterizedBlock : public dsp::block<dsp::complex_t, dsp::complex_t> {
    std::atomic<float> gain{1.0f};
    std::atomic<double> frequency{0.0};
    
public:
    void setGain(float g) {
        gain.store(g, std::memory_order_relaxed);
    }
    
    void setFrequency(double f) {
        frequency.store(f, std::memory_order_relaxed);
    }
    
private:
    int run() override {
        // Atomically read parameters (no blocking)
        float currentGain = gain.load(std::memory_order_relaxed);
        double currentFreq = frequency.load(std::memory_order_relaxed);
        
        // Use in processing
        int count = _in->read();
        for (int i = 0; i < count; i++) {
            out.writeBuf[i] = _in->readBuf[i] * currentGain;
        }
        out.swap(count);
        return count;
    }
};
```

### Filter Design

```cpp
// Low-pass filter coefficient generation
std::vector<float> lowPassCoeffs(double cutoff, double transition, double sampleRate, int length) {
    std::vector<float> coeffs(length);
    double fc = cutoff / sampleRate;
    double ft = transition / sampleRate;
    
    // Parks-McClellan or windowed design
    for (int i = 0; i < length; i++) {
        double x = (i - length/2) * M_PI * fc;
        if (x == 0) {
            coeffs[i] = fc;
        } else {
            coeffs[i] = sin(x) / x * fc;
        }
        // Apply window function
        coeffs[i] *= 0.54 - 0.46 * cos(2 * M_PI * i / (length - 1));  // Hamming
    }
    
    return coeffs;
}
```

## Debugging DSP Issues

### Signal Injection

```cpp
// Inject test signals for debugging
class TestSignalGenerator : public dsp::block<dsp::complex_t, dsp::complex_t> {
    double phase = 0;
    double frequency = 1000; // Hz
    double sampleRate = 48000;
    
    int run() override {
        for (int i = 0; i < BLOCK_SIZE; i++) {
            double phaseInc = 2 * M_PI * frequency / sampleRate;
            phase += phaseInc;
            if (phase > 2 * M_PI) phase -= 2 * M_PI;
            
            out.writeBuf[i] = {cos(phase), sin(phase)};
        }
        out.swap(BLOCK_SIZE);
        return BLOCK_SIZE;
    }
};
```

### Tap Points

```cpp
// Add debug taps to monitor signals
class DebugTap : public dsp::block<dsp::complex_t, dsp::complex_t> {
    FILE* debugFile;
    
public:
    DebugTap() : debugFile(fopen("debug_samples.bin", "wb")) {}
    
    int run() override {
        int count = _in->read();
        
        // Log samples to file
        if (debugFile && count > 0) {
            fwrite(_in->readBuf, sizeof(dsp::complex_t), count, debugFile);
            fflush(debugFile);
        }
        
        // Pass through unchanged
        memcpy(out.writeBuf, _in->readBuf, count * sizeof(dsp::complex_t));
        out.swap(count);
        return count;
    }
};
```

---

**Next**: [[DSP Internals]] for deep implementation details and optimization techniques