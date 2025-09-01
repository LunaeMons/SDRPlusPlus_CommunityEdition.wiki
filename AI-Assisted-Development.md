# AI-Assisted Development with Cursor

SDR++CE embraces modern AI-assisted development workflows, particularly with Cursor IDE. The repository includes pre-configured AI assistance rules and guidelines to help both new and experienced developers be more productive.

## Why AI-Assisted Development?

SDR++CE is a complex, multi-threaded, real-time application with strict performance requirements. AI assistance helps developers:

- **Understand Complex Architecture**: Navigate the threading model, DSP pipelines, and module system
- **Follow Best Practices**: Maintain real-time constraints and thread safety
- **Code Generation**: Create boilerplate for modules, DSP blocks, and UI components
- **Debug Issues**: Analyze performance problems and threading bugs
- **Documentation**: Generate and maintain comprehensive documentation

## Cursor IDE Setup

### Installation

1. **Download Cursor**: Visit [cursor.sh](https://cursor.sh) and download for your platform
2. **Open SDR++CE Project**: File → Open Folder → Select SDR++CE repository
3. **AI Model Selection**: Cursor works with Claude, GPT-4, and other models

### Pre-Configured Rules

SDR++CE includes sophisticated AI assistance configuration:

#### `.cursorrules` File

The repository contains a comprehensive `.cursorrules` file that provides the AI with:

```
# SDR++ Community Edition — Cursor guidance
# Persona + principles for AI edits, reviews, and scaffolging.

///////////////////////////////////////////////////////////////////////////
// GLOBAL PERSONA
///////////////////////////////////////////////////////////////////////////
You are a **very senior C++ engineer** specialized in:
- low-latency **real-time systems**, **digital signal processing (DSP)**,
- **software-defined radio** (analog + digital),
- cross-platform native apps (Windows/Linux/macOS),
- performance portability (SSE/AVX/NEON), and careful **CMake** builds.
```

**Key AI Guidance Areas:**

1. **Non-Negotiables**: Real-time safety, cross-platform compatibility
2. **Project Context**: Architecture, libraries, module structure
3. **Style & Safety**: C++17 standards, error handling, threading
4. **Path-Scoped Rules**: Different rules for core vs modules vs UI
5. **Performance Architecture**: Memory management, SIMD optimization
6. **Platform Considerations**: Windows, Linux, macOS, Android specifics

### AI-Powered Development Workflows

#### 1. Architecture Understanding

**Prompt Example:**
```
Explain how VFO frequency changes flow from the UI to the DSP thread, 
including all thread safety mechanisms.
```

The AI will provide detailed explanations using the context from `.cursorrules` about:
- UI thread → Manager → DSP communication patterns
- Atomic variable usage for real-time safety
- Specific code examples from the codebase

#### 2. Module Development

**Prompt Example:**
```
Create a new decoder module for DMR digital radio protocol that follows 
SDR++CE patterns and performance requirements.
```

The AI will generate:
- Proper module structure with required exports
- Thread-safe parameter handling
- Configuration management
- UI integration following SmGui patterns

#### 3. Performance Optimization

**Prompt Example:**
```
Optimize this DSP filter loop for SIMD performance while maintaining 
real-time constraints.
```

The AI understands:
- VOLK library usage patterns
- Memory alignment requirements
- Cache optimization techniques
- Real-time threading constraints

#### 4. Code Review

**Prompt Example:**
```
Review this module code for thread safety issues and SDR++CE compliance.
```

The AI will check for:
- DSP thread blocking operations
- Proper configuration management
- Memory allocation in hot paths
- Cross-platform compatibility

## AI Development Patterns

### Module Creation Workflow

1. **AI-Generated Scaffold**:
   ```
   Create a source module for RTL-SDR with proper threading and configuration
   ```

2. **AI-Assisted Implementation**:
   ```
   Implement the acquisition loop with proper error handling and USB management
   ```

3. **AI Code Review**:
   ```
   Check this code for real-time safety and SDR++CE compliance
   ```

### DSP Algorithm Development

1. **Algorithm Design**:
   ```
   Design a Parks-McClellan FIR filter implementation optimized for SDR++CE
   ```

2. **SIMD Optimization**:
   ```
   Convert this scalar filter code to use VOLK SIMD operations
   ```

3. **Performance Validation**:
   ```
   Analyze this DSP block for potential bottlenecks and memory issues
   ```

### UI Development

1. **SmGui Interface**:
   ```
   Create a configuration UI for this module using SDR++CE SmGui patterns
   ```

2. **Threading Integration**:
   ```
   Ensure this UI code properly communicates with DSP threads
   ```

3. **Cross-Platform Testing**:
   ```
   Verify this UI works correctly on all supported platforms
   ```

## Advanced AI Features

### Contextual Code Understanding

The AI has deep context about:

- **Architecture Patterns**: Manager-mediator, factory patterns, handler-based designs
- **Threading Model**: UI, DSP, Module, Config threads and their constraints
- **Performance Requirements**: Real-time guarantees, memory management, SIMD usage
- **Platform Specifics**: macOS bundles, Windows console, Android backends

### Intelligent Code Generation

#### Example: AI-Generated Module

**Prompt**: "Create a scanner module that uses the waterfall FFT data to detect strong signals"

**AI Output** (following `.cursorrules`):
```cpp
#include <module.h>
#include <gui/gui.h>
#include <core.h>
#include <signal_path/signal_path.h>

SDRPP_MOD_INFO{
    /* Name:        */ "scanner",
    /* Description: */ "Automatic signal scanner using FFT data",
    /* Author:      */ "AI Assistant",
    /* Version:     */ "1.0.0",
    /* Max instances */ 1
};

class ScannerModule : public ModuleManager::Instance {
    // Real-time safe implementation with proper threading...
    std::atomic<float> threshold{-80.0f};
    std::atomic<bool> scanning{false};
    
    // Configuration management following SDR++CE patterns...
    void loadConfig() {
        core::configManager.acquire();
        if (core::configManager.conf[_name].contains("threshold")) {
            threshold.store(core::configManager.conf[_name]["threshold"]);
        }
        core::configManager.release();
    }
    
    // UI using SmGui patterns...
    void drawMenu() {
        if (SmGui::BeginMenu("Scanner")) {
            SmGui::LeftLabel("Threshold:");
            float thresh = threshold.load();
            if (SmGui::SliderFloat("##scanner_thresh", &thresh, -120.0f, 0.0f, "%.1f dBFS")) {
                threshold.store(thresh);
                saveConfig();
            }
            SmGui::EndMenu();
        }
    }
};
```

### Documentation Generation

The AI can generate comprehensive documentation:

**Prompt**: "Document this DSP block's threading model and performance characteristics"

**AI Output**:
```cpp
/**
 * @class ComplexMixer
 * @brief Thread-safe complex signal mixer for VFO frequency translation
 * 
 * THREADING MODEL:
 * - Input: DSP thread (real-time critical)
 * - Parameters: UI thread via atomic variables
 * - Output: DSP thread (zero-copy when possible)
 * 
 * PERFORMANCE CHARACTERISTICS:
 * - CPU Usage: ~2% per VFO on mid-range hardware
 * - Latency: <1ms typical, <5ms maximum
 * - Memory: Pre-allocated buffers, no runtime allocation
 * - SIMD: Uses VOLK for complex multiplication
 * 
 * REAL-TIME SAFETY:
 * ✓ No blocking operations in process()
 * ✓ No memory allocation in hot path
 * ✓ Atomic parameter updates only
 * ✓ Exception-safe design
 */
```

## Best Practices for AI Assistance

### Effective Prompting

1. **Be Specific About Context**:
   ```
   ❌ "Fix this code"
   ✅ "Fix this DSP block to be real-time safe for SDR++CE"
   ```

2. **Mention Performance Requirements**:
   ```
   ✅ "Create a demodulator that processes 2 MSPS without audio dropouts"
   ```

3. **Specify Platform Constraints**:
   ```
   ✅ "Ensure this works on macOS app bundles and Windows vcpkg builds"
   ```

### Verification Workflow

1. **AI Generation**: Let AI create initial code
2. **Human Review**: Check for real-time violations
3. **Testing**: Verify with actual hardware
4. **AI Optimization**: Use AI to optimize bottlenecks

### Common AI Pitfalls to Avoid

1. **Over-Reliance**: AI may not catch subtle real-time issues
2. **Platform Assumptions**: Always verify cross-platform behavior
3. **Performance Guessing**: Measure actual performance with profiling
4. **Threading Bugs**: AI may miss complex race conditions

## SDR++CE AI Memory System

The repository includes AI memory patterns for common development scenarios:

### Memory Templates

1. **Module Development**: Complete module creation workflow
2. **DSP Optimization**: SIMD conversion and performance tuning
3. **Threading Debugging**: Real-time constraint verification
4. **Cross-Platform Issues**: Platform-specific build and runtime problems

### AI Learning from Codebase

The AI continuously learns from:
- Existing module implementations
- Performance patterns in the DSP code
- UI interaction patterns
- Error handling strategies

## Integration with Development Workflow

### Git Workflow

AI assists with:
- **Commit Messages**: Generate descriptive commit messages following project style
- **Code Reviews**: Automated first-pass review for common issues  
- **Documentation**: Update docs when code changes

### Build System

AI helps with:
- **CMake Configuration**: Platform-specific build issues
- **Dependency Management**: vcpkg, Homebrew, apt package resolution
- **Cross-Compilation**: Android, different architectures

### Testing

AI assists with:
- **Test Case Generation**: Create unit tests for DSP algorithms
- **Performance Testing**: Generate benchmarking code
- **Integration Testing**: End-to-end module testing scenarios

## Future AI Enhancements

### Planned Features

1. **Real-Time Profiling**: AI analysis of performance traces
2. **Automatic Optimization**: SIMD conversion suggestions
3. **Bug Pattern Detection**: Learning from common SDR++CE issues
4. **Architecture Guidance**: AI-driven design reviews

### Community Contributions

The AI assistance configuration is open for community improvement:
- Submit `.cursorrules` enhancements
- Share effective prompting patterns
- Contribute AI-generated examples

## Getting Started

1. **Install Cursor**: Download from cursor.sh
2. **Open SDR++CE**: The .cursorrules will load automatically
3. **Try Basic Prompts**: Start with architecture questions
4. **Create a Module**: Use AI to scaffold your first module
5. **Iterate and Learn**: Refine prompts based on results

## Example Development Session

```
Developer: "I want to create a module that records IQ data to files"

AI: Based on SDR++CE patterns, I'll create a recorder module that:
1. Uses sink pattern for audio stream access
2. Implements thread-safe file writing
3. Follows configuration management patterns
4. Includes proper UI integration

[Generates complete working module with proper threading, 
 configuration, UI, and file management]

Developer: "Optimize this for high sample rates"

AI: I'll optimize for real-time performance:
1. Pre-allocate ring buffers
2. Use background thread for file I/O
3. Implement compression options
4. Add buffer overflow protection

[Provides optimized implementation with performance analysis]
```

---

**Related Pages:**
- [[Development Setup]] - Setting up your development environment
- [[Module Development Guide]] - Creating modules with AI assistance
- [[Contributing Guidelines]] - AI-assisted contribution workflow
