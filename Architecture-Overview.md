# SDR++CE Architecture Overview

This page provides a high-level overview of the SDR++CE architecture, designed to give new contributors a mental model of how the system works.

## System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                        SDR++CE Application                      │
├─────────────────┬───────────────────────┬─────────────────────┤
│   UI Thread     │     DSP Thread        │   Module Threads    │
│                 │                       │                     │
│ ┌─────────────┐ │ ┌───────────────────┐ │ ┌─────────────────┐ │
│ │   ImGui     │ │ │   IQFrontEnd      │ │ │  Source Module  │ │
│ │  Rendering  │ │ │                   │ │ │   (Hardware)    │ │
│ │             │ │ │ ┌───────────────┐ │ │ │                 │ │
│ │ ┌─────────┐ │ │ │ │ SampleFrame   │ │ │ └─────────────────┘ │
│ │ │Waterfall│ │ │ │ │   Buffer      │ │ │                     │
│ │ │ Widget  │ │ │ │ └───────────────┘ │ │ ┌─────────────────┐ │
│ │ └─────────┘ │ │ │                   │ │ │  Decoder Module │ │
│ │             │ │ │ ┌───────────────┐ │ │ │   (Protocol)    │ │
│ │ ┌─────────┐ │ │ │ │     VFOs      │ │ │ │                 │ │
│ │ │  Menu   │ │ │ │ │ (RxVFO x N)   │ │ │ └─────────────────┘ │
│ │ │ System  │ │ │ │ └───────────────┘ │ │                     │
│ │ └─────────┘ │ │ │                   │ │ ┌─────────────────┐ │
│ └─────────────┘ │ │ ┌───────────────┐ │ │ │   Sink Module   │ │
│                 │ │ │   FFT Sink    │ │ │ │    (Audio)      │ │
│                 │ │ └───────────────┘ │ │ │                 │ │
│                 │ └───────────────────┘ │ └─────────────────┘ │
└─────────────────┴───────────────────────┴─────────────────────┘
          │                     │                       │
          │ Atomic Variables    │ dsp::stream<T>       │ ModuleCom
          │ Config Updates      │ Thread-Safe Queues   │ Interfaces
          └─────────────────────┼───────────────────────┘
                                │
                    ┌───────────────────────┐
                    │   Configuration       │
                    │     Manager           │
                    │  (Thread-Safe Store)  │
                    └───────────────────────┘
```

## Core Components

### 1. Threading Model

SDR++CE uses a **strict separation** between threads to maintain real-time performance:

#### **UI Thread** (Main Thread)
- Renders the interface at 60 FPS using ImGui
- Handles user input and configuration changes
- **Never blocks** - drops frames if needed
- Communicates with DSP via atomic variables

#### **DSP Thread** (Real-Time Critical)
- Processes IQ samples from hardware
- Runs FFT calculations and VFO mixing
- **Must never block** - audio dropouts are unacceptable
- Uses pre-allocated buffers and lock-free patterns

#### **Module Threads** (Plugin-Specific)
- Handle hardware I/O (USB, network)
- Protocol decoding and processing
- Audio output and file operations
- Can block, but isolated from real-time path

### 2. Data Flow Architecture

```
Hardware → Source Module → IQFrontEnd → VFOs → Decoders → Sinks
    │           │              │         │        │        │
    USB      SampleFrame    Splitter   Mixer   Protocol  Audio
   Radio      Buffer         (FFT)    Filter   Decode   Output
```

#### Key Data Structures
- **`dsp::stream<T>`**: Thread-safe data conduit between DSP blocks
- **`dsp::block`**: Base class for threaded DSP processing
- **`dsp::hier_block`**: Container for organizing child blocks

### 3. Module System

SDR++CE uses a **plugin architecture** where functionality is provided by dynamically loaded modules:

#### Module Types
- **Source**: Provide IQ data (RTL-SDR, HackRF, files)
- **Decoder**: Process signals (AM, FM, digital protocols)  
- **Sink**: Output audio (speakers, files, network)
- **Misc**: Utilities (scanner, frequency manager, recorder)

#### Module Interface
```cpp
// Every module exports these C functions:
extern "C" {
    SDRPP_EXPORT ModuleInfo_t* _INFO_();
    SDRPP_EXPORT void _INIT_();
    SDRPP_EXPORT ModuleManager::Instance* _CREATE_INSTANCE_(std::string name);
    SDRPP_EXPORT void _DELETE_INSTANCE_(ModuleManager::Instance* instance);
    SDRPP_EXPORT void _END_();
}
```

### 4. Configuration System

#### Centralized Configuration
- **ConfigManager**: Thread-safe JSON-based configuration
- **Schema Validation**: Unknown keys are automatically removed
- **Auto-Save**: Background thread persists changes
- **Platform Paths**: Different locations for bundles vs development

#### Configuration Patterns
```cpp
// Reading configuration
core::configManager.acquire();
float value = core::configManager.conf["module"]["setting"];
core::configManager.release();

// Writing configuration
core::configManager.acquire();
core::configManager.conf["module"]["setting"] = newValue;
core::configManager.release(true); // true = mark as dirty for auto-save
```

## Key Design Principles

### 1. Real-Time First
- DSP threads have the highest priority
- No blocking operations in signal path
- Pre-allocated memory pools
- Lock-free communication where possible

### 2. Modular Architecture
- Core provides infrastructure
- Modules provide functionality
- Clean separation of concerns
- Plugin-based extensibility

### 3. Cross-Platform Support
- Abstracted platform backends
- Consistent build system (CMake)
- Platform-specific optimizations
- Unified configuration and UI

### 4. Performance Optimization
- SIMD acceleration (VOLK, manual)
- Zero-copy data paths where possible
- Efficient memory management
- Hardware-accelerated rendering

## Development Areas

### Core Development
Focus on infrastructure, threading, and platform support:
- Configuration system improvements
- Threading model enhancements
- Platform backend development
- Performance optimization

### Module Development  
Create new functionality through plugins:
- Hardware support (new SDRs)
- Protocol decoders
- Signal analysis tools
- Audio processing

### UI Development
Enhance the user experience:
- New widgets and controls
- Visualization improvements
- Accessibility features
- Mobile UI adaptations

### DSP Development
Improve signal processing capabilities:
- New filter designs
- Advanced demodulation
- Signal analysis algorithms
- Performance optimizations

## Getting Started

1. **Read the [[Core Architecture]]** to understand the foundation
2. **Choose your focus area** based on your interests and expertise
3. **Follow the [[Module System Overview]]** for plugins
4. **Study existing modules** as examples and patterns
5. **Test thoroughly** with real hardware and signals

## Common Patterns

### Thread-Safe Parameter Updates
```cpp
// UI Thread
void setFrequency(double freq) {
    vfo->setOffset(freq - centerFreq);  // Calls atomic update
}

// DSP Thread  
void processBlock() {
    double currentFreq = _frequency.load(std::memory_order_relaxed);
    // Use frequency in NCO calculations
}
```

### Module Registration
```cpp
// In module's postInit()
gui::menu.registerEntry("My Module", drawCallback, this);
core::modComManager.registerInterface(name, interfaceHandler, this);
```

### Configuration Persistence
```cpp
// Always use acquire/release pattern
core::configManager.acquire();
if (core::configManager.conf["myModule"].contains("setting")) {
    value = core::configManager.conf["myModule"]["setting"];
}
core::configManager.release();
```

## Performance Considerations

### Critical Rules
1. **Never allocate memory in DSP threads**
2. **Never block in signal processing paths**
3. **Use atomic variables for UI-to-DSP communication**
4. **Pre-allocate all buffers during initialization**
5. **Minimize lock contention**

### Optimization Techniques
- SIMD instructions for bulk operations
- Memory alignment for cache efficiency
- Ring buffers for producer-consumer patterns
- Event-driven updates instead of polling

---

**Next Steps**: Choose a specific area from the navigation above to dive deeper into SDR++CE development.
