# Module Development Guide

This step-by-step guide walks you through creating your first SDR++CE module, from setup to testing.

## Prerequisites

Before starting module development:

1. **SDR++CE Development Environment** - Follow [[Development Setup]]
2. **Basic C++ Knowledge** - Understanding of classes, inheritance, and build systems
3. **SDR Concepts** - Familiarity with IQ data, sample rates, and digital signal processing

## Quick Start: Hello World Module

Let's create a simple "Hello World" module to understand the basics.

### Step 1: Project Structure

Create your module directory:

```bash
mkdir my_hello_module
cd my_hello_module
mkdir src
```

Your structure should look like:
```
my_hello_module/
├── CMakeLists.txt
├── src/
│   ├── main.cpp
│   └── main.h
└── README.md
```

### Step 2: CMakeLists.txt

```cmake
cmake_minimum_required(VERSION 3.13)
project(my_hello_module)

# Find SDR++ core
find_package(PkgConfig REQUIRED)
pkg_check_modules(SDRPP_CORE REQUIRED sdrpp_core)

# Source files
file(GLOB_RECURSE SRC "src/*.cpp")

# Build shared library
add_library(my_hello_module SHARED ${SRC})

# Link libraries
target_link_libraries(my_hello_module PRIVATE sdrpp_core)

# Include directories
target_include_directories(my_hello_module PRIVATE 
    "src/" 
    ${SDRPP_CORE_INCLUDE_DIRS}
)

# Compiler definitions
target_compile_definitions(my_hello_module PRIVATE SDRPP_MODULE)

# Install target
install(TARGETS my_hello_module DESTINATION lib/sdrpp/plugins)
```

### Step 3: Module Header (src/main.h)

```cpp
#pragma once
#include <module.h>
#include <gui/gui.h>
#include <signal_path/signal_path.h>
#include <core.h>

class HelloModule : public ModuleManager::Instance {
public:
    HelloModule(std::string name);
    ~HelloModule();
    
    void postInit() override;
    void enable() override;
    void disable() override;
    bool isEnabled() override;
    
private:
    // UI callback
    static void menuHandler(void* ctx);
    void drawMenu();
    
    // Configuration
    void loadConfig();
    void saveConfig();
    
    // Module state
    std::string _name;
    bool _enabled = false;
    
    // Module settings
    std::string _message = "Hello, World!";
    int _counter = 0;
    float _someValue = 42.0f;
};
```

### Step 4: Module Implementation (src/main.cpp)

```cpp
#include "main.h"

// Module information - REQUIRED
SDRPP_MOD_INFO{
    /* Name:        */ "my_hello_module",
    /* Description: */ "A simple hello world module for learning",
    /* Author:      */ "Your Name",
    /* Version:     */ "1.0.0",
    /* Max instances */ 1
};

// Constructor
HelloModule::HelloModule(std::string name) : _name(name) {
    flog::info("HelloModule '{}' created", _name);
    loadConfig();
}

// Destructor
HelloModule::~HelloModule() {
    flog::info("HelloModule '{}' destroyed", _name);
}

// Called after all modules are loaded
void HelloModule::postInit() {
    // Register our UI in the menu
    gui::menu.registerEntry(_name, menuHandler, this);
    flog::info("HelloModule '{}' post-init complete", _name);
}

// Enable the module
void HelloModule::enable() {
    _enabled = true;
    saveConfig();
    flog::info("HelloModule '{}' enabled", _name);
}

// Disable the module  
void HelloModule::disable() {
    _enabled = false;
    saveConfig();
    flog::info("HelloModule '{}' disabled", _name);
}

// Check if module is enabled
bool HelloModule::isEnabled() {
    return _enabled;
}

// Static menu callback
void HelloModule::menuHandler(void* ctx) {
    HelloModule* module = (HelloModule*)ctx;
    module->drawMenu();
}

// Draw the module's UI
void HelloModule::drawMenu() {
    if (SmGui::BeginMenu(_name.c_str())) {
        // Status indicator
        SmGui::LeftLabel("Status:");
        ImGui::Text(_enabled ? "Enabled" : "Disabled");
        
        // Enable/disable button
        if (SmGui::Button(_enabled ? "Disable##hello" : "Enable##hello")) {
            if (_enabled) {
                disable();
            } else {
                enable();
            }
        }
        
        // Display message
        SmGui::LeftLabel("Message:");
        ImGui::Text("%s", _message.c_str());
        
        // Counter with increment button
        SmGui::LeftLabel("Counter:");
        ImGui::Text("%d", _counter);
        ImGui::SameLine();
        if (SmGui::Button("Increment##hello")) {
            _counter++;
            saveConfig();
        }
        
        // Configurable value
        SmGui::LeftLabel("Some Value:");
        if (SmGui::SliderFloat("##hello_value", &_someValue, 0.0f, 100.0f, "%.1f")) {
            saveConfig();
        }
        
        // Reset button
        if (SmGui::Button("Reset##hello")) {
            _counter = 0;
            _someValue = 42.0f;
            saveConfig();
        }
        
        SmGui::EndMenu();
    }
}

// Load configuration
void HelloModule::loadConfig() {
    core::configManager.acquire();
    
    if (core::configManager.conf.contains(_name)) {
        auto& cfg = core::configManager.conf[_name];
        
        if (cfg.contains("enabled")) {
            _enabled = cfg["enabled"];
        }
        if (cfg.contains("counter")) {
            _counter = cfg["counter"];
        }
        if (cfg.contains("someValue")) {
            _someValue = cfg["someValue"];
        }
        if (cfg.contains("message")) {
            _message = cfg["message"];
        }
    }
    
    core::configManager.release();
}

// Save configuration
void HelloModule::saveConfig() {
    core::configManager.acquire();
    core::configManager.conf[_name]["enabled"] = _enabled;
    core::configManager.conf[_name]["counter"] = _counter;
    core::configManager.conf[_name]["someValue"] = _someValue;
    core::configManager.conf[_name]["message"] = _message;
    core::configManager.release(true);
}

// REQUIRED EXPORTS - Module interface
MOD_EXPORT void _INIT_() {
    // One-time module initialization
    flog::info("Hello module library initialized");
}

MOD_EXPORT ModuleManager::Instance* _CREATE_INSTANCE_(std::string name) {
    return new HelloModule(name);
}

MOD_EXPORT void _DELETE_INSTANCE_(ModuleManager::Instance* instance) {
    delete (HelloModule*)instance;
}

MOD_EXPORT void _END_() {
    // Module cleanup
    flog::info("Hello module library cleanup");
}
```

### Step 5: Build and Test

1. **Build the module:**
   ```bash
   mkdir build && cd build
   cmake ..
   make
   ```

2. **Install to SDR++CE modules directory:**
   ```bash
   cp libmy_hello_module.so /path/to/sdrpp/modules/
   # Or use: make install
   ```

3. **Test the module:**
   - Start SDR++CE
   - Open the side menu
   - Look for "my_hello_module" section
   - Try the buttons and sliders

## Advanced Module Types

### Source Module Example

For hardware input sources:

```cpp
class MySourceModule : public ModuleManager::Instance {
    SourceManager::SourceHandler handler;
    dsp::stream<dsp::complex_t> stream;
    std::thread acquisitionThread;
    
public:
    MySourceModule(std::string name) : _name(name) {
        // Set up handler
        handler.ctx = this;
        handler.menuHandler = menuHandler;
        handler.startHandler = startHandler;
        handler.stopHandler = stopHandler;
        handler.tuneHandler = tuneHandler;
        handler.stream = &stream;
        
        // Register with source manager
        sigpath::sourceManager.registerSource(_name, &handler);
    }
    
private:
    static void startHandler(void* ctx) {
        ((MySourceModule*)ctx)->start();
    }
    
    static void stopHandler(void* ctx) {
        ((MySourceModule*)ctx)->stop();
    }
    
    static void tuneHandler(double freq, void* ctx) {
        ((MySourceModule*)ctx)->tune(freq);
    }
    
    void start() {
        running = true;
        acquisitionThread = std::thread(&MySourceModule::acquisitionLoop, this);
    }
    
    void acquisitionLoop() {
        while (running) {
            // Generate or acquire IQ samples
            // Write to stream
        }
    }
};
```

### Decoder Module Example

For signal processing:

```cpp
class MyDecoderModule : public ModuleManager::Instance {
public:
    MyDecoderModule(std::string name) : _name(name) {
        // Register decoder factory
        sigpath::vfoManager.registerDemodulator("My Protocol", this);
    }
    
    // Factory method
    dsp::hier_block<dsp::complex_t, dsp::stereo_t>* createDemodulator(
        VFOManager::VFO* vfo, std::string name, ConfigManager* config,
        dsp::stream<dsp::complex_t>* input, double bandwidth) {
        
        return new MyDemodulator(input, bandwidth);
    }
};

class MyDemodulator : public dsp::hier_block<dsp::complex_t, dsp::stereo_t> {
    // Implement demodulation DSP chain
};
```

## Best Practices

### Configuration Management

1. **Always define defaults** in `core/src/core.cpp`:
   ```cpp
   defConfig["myModule"]["enabled"] = false;
   defConfig["myModule"]["someValue"] = 42.0f;
   ```

2. **Use acquire/release pattern**:
   ```cpp
   core::configManager.acquire();
   // ... read/write config ...
   core::configManager.release(true); // true = mark dirty
   ```

3. **Check for key existence**:
   ```cpp
   if (config.contains("myKey")) {
       value = config["myKey"];
   }
   ```

### Thread Safety

1. **Never block DSP threads** from module code
2. **Use atomic variables** for frequent parameter updates
3. **Proper cleanup** in destructors
4. **Exception safety** in all public methods

### UI Guidelines

1. **Use SmGui widgets** for consistency
2. **Unique widget IDs** with module prefix
3. **Proper layout** with `LeftLabel` and logical grouping
4. **Immediate feedback** - apply changes immediately where possible

### Error Handling

```cpp
try {
    // Risky operations
    riskOperation();
} catch (const std::exception& e) {
    flog::error("[{}] Operation failed: {}", _name, e.what());
    // Graceful degradation
    _enabled = false;
}
```

## Testing Your Module

### Unit Testing

Create test files for your module logic:

```cpp
// test/test_my_module.cpp
#include <gtest/gtest.h>
#include "../src/main.h"

TEST(HelloModuleTest, CreationAndDestruction) {
    auto module = std::make_unique<HelloModule>("test");
    ASSERT_NE(module, nullptr);
    EXPECT_FALSE(module->isEnabled());
}

TEST(HelloModuleTest, EnableDisable) {
    HelloModule module("test");
    
    module.enable();
    EXPECT_TRUE(module.isEnabled());
    
    module.disable();
    EXPECT_FALSE(module.isEnabled());
}
```

### Integration Testing

1. **Load/unload test** - Verify module loads without crashing
2. **UI test** - Check that menu appears and controls work
3. **Configuration test** - Verify settings persist across restarts
4. **Performance test** - Ensure no memory leaks or excessive CPU usage

## Debugging Tips

1. **Use logging liberally**:
   ```cpp
   flog::debug("[{}] Processing {} samples", _name, count);
   ```

2. **Check module loading**:
   ```bash
   # Enable debug logging
   export SDRPP_LOG_LEVEL=0
   ./sdrpp_ce
   ```

3. **Validate configuration**:
   - Check `config.json` for your module's section
   - Verify default values are applied

4. **Memory debugging**:
   ```bash
   # Use address sanitizer
   cmake -DCMAKE_CXX_FLAGS="-fsanitize=address" ..
   ```

## Common Pitfalls

1. **Forgetting exports** - All modules need `_INFO_`, `_INIT_`, etc.
2. **Missing postInit()** - UI registration must happen in postInit
3. **Configuration schema** - Add defaults to core.cpp
4. **Thread safety** - Don't access UI from other threads
5. **Resource cleanup** - Properly stop threads and free resources

---

**Next Steps:**
- [[Module System Overview]] - Understanding the architecture
- [[Module API Reference]] - Complete API documentation  
- [[Module Patterns]] - Common implementation patterns
