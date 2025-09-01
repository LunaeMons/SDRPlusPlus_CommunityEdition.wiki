# UI System

The UI system in SDR++CE is built on ImGui (Immediate Mode GUI) with custom extensions for SDR-specific functionality. Understanding the threading model and communication patterns is essential for UI development.

## UI Architecture Overview

### Immediate Mode GUI Concept

SDR++CE uses **ImGui**, an immediate-mode GUI library where:
- UI is **redrawn from scratch** every frame (typically 60 FPS)
- **No persistent UI state** - all state is stored in application logic
- UI code describes what should be drawn **right now**
- Very different from traditional retained-mode GUIs

```cpp
// Immediate mode pattern
void drawUI() {
    // This code runs 60 times per second
    if (ImGui::Button("Start")) {
        // Action happens immediately when button clicked
        startProcessing();
    }
    
    ImGui::SliderFloat("Volume", &volume, 0.0f, 1.0f);
    // Slider value is read/written directly to variable
}
```

### UI Threading Model
```
┌─────────────────────────────────────────────────────────────┐
│ UI Thread (60 FPS) │
├─────────────────┬───────────────────────┬─────────────────┤
│ User Input │ State Updates │ Rendering │
│ │ │ │
│ ┌─────────────┐ │ ┌───────────────────┐ │ ┌─────────────┐ │
│ │ Mouse/Key │ │ │ Config Changes │ │ │ ImGui Draw │ │
│ │ Events │→│ │ VFO Updates │→│ │ Calls │ │
│ │ │ │ │ Menu Actions │ │ │ │ │
│ └─────────────┘ │ └───────────────────┘ │ └─────────────┘ │
└─────────────────┴───────────────────────┴─────────────────┘
│ │ │
│ Direct Calls │ Atomic Variables │ OpenGL
│ │ Config Locks │ Commands
▼ ▼ ▼
┌─────────────────────────────────────────────────────────────┐
│ DSP Thread │
│ ┌─────────────┐ ┌───────────────────┐ ┌─────────────┐ │
│ │ Parameter │ │ Signal Processing │ │ FFT Data │ │
│ │ Updates │ │ (Real-time) │ │ → UI │ │
│ └─────────────┘ └───────────────────┘ └─────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

## UI-to-DSP Communication (Control)

### The "Manager as Mediator" Pattern

UI changes flow through manager classes that safely update DSP components:

```cpp
// UI Event → Manager → DSP Update
void onFrequencyChanged(double newFreq) {
    // 1. UI detects change (slider, waterfall drag, etc.)
    
    // 2. Call manager method (UI thread)
    sigpath::vfoManager.setVFOFrequency("VFO1", newFreq);
    
    // 3. Manager updates both UI and DSP sides
    // VFOManager::setVFOFrequency() does:
    //   - Update UI waterfall display (immediate)
    //   - Update DSP VFO parameters (thread-safe)
}
```

### Atomic Variable Pattern

For high-frequency parameter updates:

```cpp
class VFOController {
    std::atomic<double> frequency{100e6};
    std::atomic<float> bandwidth{12000};
    
public:
    // UI thread calls this
    void setFrequency(double freq) {
        frequency.store(freq, std::memory_order_relaxed);
        // No blocking - update is immediate
    }
    
    // DSP thread reads this
    void processBlock() {
        double currentFreq = frequency.load(std::memory_order_relaxed);
        float currentBW = bandwidth.load(std::memory_order_relaxed);
        
        // Use parameters in DSP processing
        updateNCO(currentFreq);
        updateFilter(currentBW);
    }
};
```

### Thread Safety Rules

| ✅ **Safe from UI Thread** | ❌ **Unsafe from UI Thread** |
|---------------------------|------------------------------|
| Atomic variable updates | Direct DSP buffer access |
| Config manager acquire/release | Blocking DSP thread operations |
| Manager method calls | Memory allocation in DSP path |
| ImGui rendering calls | File I/O without async |

## DSP-to-UI Communication (Visualization)

### FFT Data Pipeline

The waterfall display requires high-throughput data transfer from DSP to UI:

```cpp
// DSP Thread Side
void IQFrontEnd::processFFT() {
    // 1. Calculate FFT
    fftwf_execute(fftPlan);  // Compute spectrum
    
    // 2. Request buffer from UI
    float* uiBuffer = acquireFFTBuffer();  // Quick mutex lock
    
    // 3. Copy data (DSP thread never allocates)
    memcpy(uiBuffer, fftOutput, fftSize * sizeof(float));
    
    // 4. Release buffer to UI
    releaseFFTBuffer();  // Unlock, signal UI
}

// UI Thread Side  
void WaterFall::draw() {
    // 1. Check for new FFT data
    if (newFFTAvailable()) {
        // 2. Access the completed buffer
        float* fftData = getLatestFFT();  // Protected by mutex
        
        // 3. Upload to OpenGL texture
        glTexSubImage2D(GL_TEXTURE_2D, 0, 0, currentLine, 
                       fftWidth, 1, GL_RED, GL_FLOAT, fftData);
        
        // 4. Render waterfall
        ImGui::GetWindowDrawList()->AddImage(textureID, min, max);
    }
}
```

### Mutex-Protected Buffer System

**NOT lock-free** - uses standard mutexes for simplicity and reliability:

```cpp
class WaterFall {
    std::mutex bufMtx;              // Protects buffer access
    std::recursive_mutex latestFFTMtx;  // Protects display data
    
    float* rawFFTs;                 // Circular buffer of FFT data
    float* latestFFT;               // Current display buffer
    int currentFFTLine;             // Current position in circular buffer
    
public:
    float* getFFTBuffer() {
        bufMtx.lock();  // Standard mutex lock
        // Return pointer to current line
        return &rawFFTs[currentFFTLine * rawFFTSize];
    }
    
    void pushFFT() {
        std::lock_guard<std::recursive_mutex> lock(latestFFTMtx);
        // Process raw FFT to display resolution
        // Update waterfall texture
        // Signal new data available
    }
};
```

## SmGui - SDR++ UI Extensions

### SmGui Widget Library

SDR++CE extends ImGui with the `SmGui` namespace for consistent styling:

```cpp
// Standard ImGui
if (ImGui::Button("Start")) { /* ... */ }
ImGui::SliderFloat("Volume", &volume, 0.0f, 1.0f);

// SmGui - SDR++ styled
if (SmGui::Button("Start##module")) { /* ... */ }
SmGui::LeftLabel("Volume:");
SmGui::SliderFloatWithSteps("##volume", &volume, 0.0f, 1.0f, 0.1f, "%.1f dB");
```

### Common SmGui Widgets

#### Menu Sections
```cpp
if (SmGui::BeginMenu("My Module")) {
    SmGui::LeftLabel("Status:");
    SmGui::Text(enabled ? "Running" : "Stopped");
    
    if (SmGui::Button(enabled ? "Stop##mod" : "Start##mod")) {
        enabled = !enabled;
    }
    
    SmGui::EndMenu();
}
```

#### Styled Controls
```cpp
// Frequency input with validation
SmGui::LeftLabel("Frequency:");
if (SmGui::InputDouble("##freq", &frequency, 1000.0, 100000.0, "%.0f Hz")) {
    // Frequency changed
    validateAndApplyFrequency(frequency);
}

// Gain slider with precise steps
SmGui::LeftLabel("Gain:");
if (SmGui::SliderFloatWithSteps("##gain", &gain, 0.0f, 60.0f, 1.0f, "%.0f dB")) {
    applyGain(gain);
}

// Combo box with options
SmGui::LeftLabel("Mode:");
if (SmGui::Combo("##mode", &modeId, "AM\0FM\0USB\0LSB\0")) {
    changeMode(modeId);
}
```

## Module UI Development

### UI Registration Pattern

Every module that needs UI must register a menu callback:

```cpp
class MyModule : public ModuleManager::Instance {
public:
    MyModule(std::string name) : _name(name) {
        // Initialize module
    }
    
    void postInit() override {
        // Register UI after all modules loaded
        gui::menu.registerEntry(_name, drawMenuCallback, this);
    }
    
private:
    // Static callback function
    static void drawMenuCallback(void* ctx) {
        ((MyModule*)ctx)->drawMenu();
    }
    
    // Instance method with actual UI code
    void drawMenu() {
        if (SmGui::BeginMenu(_name.c_str())) {
            drawModuleUI();
            SmGui::EndMenu();
        }
    }
};
```

### Configuration UI Pattern

**Critical**: Always use proper config locking and batch updates:

```cpp
void MyModule::drawMenu() {
    if (SmGui::BeginMenu("My Module")) {
        bool configChanged = false;
        
        // Status display
        SmGui::LeftLabel("Status:");
        SmGui::Text(running ? "Running" : "Stopped");
        
        // Controls
        if (SmGui::Button(running ? "Stop##mymod" : "Start##mymod")) {
            running = !running;
            configChanged = true;
            
            // Apply change immediately
            if (running) start();
            else stop();
        }
        
        // Settings
        SmGui::LeftLabel("Gain:");
        if (SmGui::SliderFloatWithSteps("##gain", &gain, 0.0f, 100.0f, 1.0f, "%.1f dB")) {
            configChanged = true;
            applyGain(gain);
        }
        
        SmGui::LeftLabel("Frequency:");
        if (SmGui::InputDouble("##freq", &frequency, 1000.0, 1e6, "%.0f Hz")) {
            configChanged = true;
            applyFrequency(frequency);
        }
        
        // Save configuration if anything changed
        if (configChanged) {
            saveConfig();
        }
        
        SmGui::EndMenu();
    }
}

void MyModule::saveConfig() {
    core::configManager.acquire();
    core::configManager.conf[_name]["running"] = running;
    core::configManager.conf[_name]["gain"] = gain;
    core::configManager.conf[_name]["frequency"] = frequency;
    core::configManager.release(true);  // true = mark dirty for auto-save
}
```

### Widget ID Management

ImGui identifies widgets by their labels. Avoid collisions:

```cpp
// Bad - IDs may collide with other modules
ImGui::Button("Start");
ImGui::SliderFloat("Gain", &gain, 0, 100);

// Good - Unique IDs with module prefix
ImGui::Button("Start##mymodule");
ImGui::SliderFloat("Gain##mymodule", &gain, 0, 100);

// Alternative - Use ID scope
ImGui::PushID("MyModule");
ImGui::Button("Start");  // Automatically unique within scope
ImGui::SliderFloat("Gain", &gain, 0, 100);
ImGui::PopID();
```

## Waterfall Widget - Custom Rendering

### Architecture Overview

The waterfall is SDR++CE's most complex UI component, using custom OpenGL rendering:

```cpp
class WaterFall {
    // OpenGL resources
    GLuint textureId;               // Waterfall texture
    GLuint fftTextureId;            // FFT line texture
    
    // Display buffers
    float* latestFFT;               // Current FFT display data
    uint32_t* waterfallFb;          // Waterfall pixel buffer
    
    // Raw data (from DSP)
    float* rawFFTs;                 // Full-bandwidth FFT data
    int rawFFTSize;                 // Size of raw FFT
    
    // Display parameters
    int dataWidth;                  // Display width in pixels
    double viewBandwidth;           // Displayed frequency span
    double viewOffset;              // Frequency offset from center
};
```

### Custom ImGui Rendering

Uses ImGui's low-level drawing API:

```cpp
void WaterFall::draw() {
    // Get ImGui drawing context
    ImGuiWindow* window = ImGui::GetCurrentWindow();
    ImDrawList* drawList = window->DrawList;
    
    // Calculate display area
    ImVec2 displayMin = ImGui::GetCursorScreenPos();
    ImVec2 displayMax = ImVec2(displayMin.x + displayWidth, 
                              displayMin.y + displayHeight);
    
    // Draw waterfall as textured quad
    drawList->AddImage((ImTextureID)(intptr_t)textureId,
                      displayMin, displayMax,
                      ImVec2(0, 0), ImVec2(1, 1));
    
    // Draw FFT trace as lines
    drawFFTTrace(drawList, displayMin, displayMax);
    
    // Draw VFOs
    for (auto& vfo : vfos) {
        drawVFO(drawList, vfo, displayMin, displayMax);
    }
    
    // Draw frequency scale
    drawFrequencyScale(drawList, displayMin, displayMax);
}
```

### VFO UI Model

Separate UI representation from DSP implementation:

```cpp
class WaterfallVFO {
    // Frequency domain
    double generalOffset;           // VFO frequency offset
    double bandwidth;               // Filter bandwidth
    int reference;                  // REF_CENTER, REF_LOWER, REF_UPPER
    
    // Screen coordinates (calculated each frame)
    ImVec2 rectMin, rectMax;        // VFO body rectangle
    ImVec2 lbwSelMin, lbwSelMax;    // Left bandwidth handle
    ImVec2 rbwSelMin, rbwSelMax;    // Right bandwidth handle
    
    // Visual properties
    ImU32 color;                    // VFO color
    bool lineVisible;               // Show center line
    
    // Events
    Event<double> onUserChangedBandwidth;
    
public:
    void updateDrawingVars(double viewBandwidth, float dataWidth, 
                          double viewOffset, ImVec2 widgetPos, int fftHeight);
    void draw(ImGuiWindow* window, bool selected);
    void setOffset(double offset);
    void setBandwidth(double bw);
};
```

### Input Processing State Machine

Complex mouse interaction handling:

```cpp
void WaterFall::processInputs() {
    ImGuiIO& io = ImGui::GetIO();
    ImVec2 mousePos = io.MousePos;
    bool mouseDown = io.MouseDown[0];
    
    if (mouseDown && !lastMouseDown) {
        // Mouse pressed - determine what was clicked
        if (isInFFTArea(mousePos)) {
            if (isOnVFO(mousePos)) {
                startVFODrag(mousePos);
            } else if (isOnFrequencyScale(mousePos)) {
                startFrequencyDrag(mousePos);
            } else {
                startPan(mousePos);
            }
        }
        dragStartPos = mousePos;
    }
    
    if (mouseDown && lastMouseDown) {
        // Mouse dragged - update based on current mode
        ImVec2 delta = mousePos - dragStartPos;
        
        switch (dragMode) {
            case DRAG_VFO:
                updateVFOPosition(delta);
                break;
            case DRAG_BANDWIDTH:
                updateVFOBandwidth(delta);
                break;
            case DRAG_PAN:
                updateViewOffset(delta);
                break;
        }
    }
    
    if (!mouseDown && lastMouseDown) {
        // Mouse released - end drag operation
        endDrag();
    }
    
    lastMouseDown = mouseDown;
}
```

## Performance Considerations

### UI Thread Performance

```cpp
// ✅ Good practices
void efficientUICode() {
    // 1. Conditional rendering
    if (SmGui::BeginMenu("Heavy Section")) {
        // This only runs if menu is expanded
        doExpensiveCalculations();
        SmGui::EndMenu();
    }
    
    // 2. Cache computed values
    static float cachedValue = -1;
    static bool needsRecalc = true;
    
    if (needsRecalc) {
        cachedValue = expensiveCalculation();
        needsRecalc = false;
    }
    SmGui::Text("Result: %.2f", cachedValue);
    
    // 3. Batch config updates
    bool anyChanged = false;
    
    if (SmGui::SliderFloat("A##mod", &valueA, 0, 100)) anyChanged = true;
    if (SmGui::SliderFloat("B##mod", &valueB, 0, 100)) anyChanged = true;
    if (SmGui::SliderFloat("C##mod", &valueC, 0, 100)) anyChanged = true;
    
    if (anyChanged) {
        saveAllSettings();  // Single config transaction
    }
}
```

### Memory Usage Optimization

```cpp
class EfficientModule {
    // Pre-allocate strings to avoid allocations during drawing
    std::string statusText;
    std::string frequencyText;
    
    // Cache formatting results
    mutable bool textNeedsUpdate = true;
    mutable char formattedFreq[64];
    
public:
    void drawMenu() {
        // Update cached strings only when needed
        if (textNeedsUpdate) {
            updateCachedText();
            textNeedsUpdate = false;
        }
        
        SmGui::Text("Frequency: %s", formattedFreq);
    }
    
    void setFrequency(double freq) {
        frequency = freq;
        textNeedsUpdate = true;  // Mark for refresh
    }
    
private:
    void updateCachedText() {
        if (frequency < 1e6) {
            snprintf(formattedFreq, sizeof(formattedFreq), "%.1f kHz", frequency / 1e3);
        } else {
            snprintf(formattedFreq, sizeof(formattedFreq), "%.3f MHz", frequency / 1e6);
        }
    }
};
```

## Common UI Patterns

### Modal Dialogs

```cpp
class MyModule {
    bool showSettingsDialog = false;
    
    void drawMenu() {
        if (SmGui::BeginMenu("My Module")) {
            if (SmGui::Button("Settings...")) {
                showSettingsDialog = true;
            }
            SmGui::EndMenu();
        }
        
        // Draw modal dialog
        if (showSettingsDialog) {
            drawSettingsDialog();
        }
    }
    
    void drawSettingsDialog() {
        if (ImGui::BeginPopupModal("Settings##mymodule", &showSettingsDialog)) {
            ImGui::Text("Module Settings");
            ImGui::Separator();
            
            SmGui::LeftLabel("Advanced Setting:");
            SmGui::InputInt("##adv", &advancedValue);
            
            if (ImGui::Button("OK")) {
                applySettings();
                showSettingsDialog = false;
            }
            ImGui::SameLine();
            if (ImGui::Button("Cancel")) {
                showSettingsDialog = false;
            }
            
            ImGui::EndPopup();
        }
        
        if (showSettingsDialog) {
            ImGui::OpenPopup("Settings##mymodule");
        }
    }
};
```

### Progress Indicators

```cpp
void drawProgressUI() {
    SmGui::LeftLabel("Processing:");
    
    // Progress bar
    float progress = (float)processedSamples / totalSamples;
    ImGui::ProgressBar(progress, ImVec2(-1, 0), "");
    
    // Status text with progress
    SmGui::Text("%.1f%% complete (%d/%d samples)", 
               progress * 100.0f, processedSamples, totalSamples);
    
    // Spinning indicator for indeterminate progress
    if (isProcessing) {
        static float spinPhase = 0;
        spinPhase += ImGui::GetIO().DeltaTime * 6.0f;
        if (spinPhase > 2 * M_PI) spinPhase -= 2 * M_PI;
        
        char spinner[] = {'|', '/', '-', '\\'};
        int spinnerChar = (int)(spinPhase / (M_PI / 2)) % 4;
        ImGui::SameLine();
        ImGui::Text(" %c", spinner[spinnerChar]);
    }
}
```

### Tooltips and Help

```cpp
void drawWithTooltips() {
    SmGui::LeftLabel("Gain:");
    SmGui::SliderFloat("##gain", &gain, 0, 100, "%.1f dB");
    
    if (ImGui::IsItemHovered()) {
        ImGui::SetTooltip("Adjusts the input gain\n"
                         "Range: 0-100 dB\n"
                         "Default: 20 dB");
    }
    
    // Help icon
    ImGui::SameLine();
    ImGui::TextDisabled("(?)");
    if (ImGui::IsItemHovered()) {
        ImGui::SetTooltip("This setting controls the amplification\n"
                         "applied to the input signal before\n"
                         "processing. Higher values increase\n"
                         "sensitivity but may cause distortion.");
    }
}
```

## Debugging UI Issues

### ImGui Debug Tools

```cpp
void enableDebugging() {
    // Show ImGui demo window (comprehensive widget examples)
    static bool showDemo = false;
    if (ImGui::BeginMainMenuBar()) {
        if (ImGui::BeginMenu("Debug")) {
            ImGui::MenuItem("Show Demo Window", nullptr, &showDemo);
            ImGui::EndMenu();
        }
        ImGui::EndMainMenuBar();
    }
    
    if (showDemo) {
        ImGui::ShowDemoWindow(&showDemo);
    }
    
    // Performance metrics
    ImGuiIO& io = ImGui::GetIO();
    flog::debug("UI Performance: {:.1f} FPS, {:.3f} ms/frame", 
               io.Framerate, 1000.0f / io.Framerate);
}
```

### Common Issues and Solutions

#### 1. **Widget ID Collisions**
```cpp
// Problem: Multiple modules use same widget names
ImGui::Button("Start");  // ❌ Collides with other modules

// Solution: Use unique IDs
ImGui::Button("Start##mymodule");  // ✅ Unique per module
```

#### 2. **Configuration Not Persisting**
```cpp
// Problem: Forgetting to save config
if (SmGui::SliderFloat("Value", &value, 0, 100)) {
    // Value changed but not saved! ❌
}

// Solution: Always save changes
if (SmGui::SliderFloat("Value", &value, 0, 100)) {
    core::configManager.acquire();
    core::configManager.conf["module"]["value"] = value;
    core::configManager.release(true);  // ✅ Saved
}
```

#### 3. **UI Thread Blocking**
```cpp
// Problem: Blocking operations in UI thread
if (SmGui::Button("Process File")) {
    processLargeFile();  // ❌ Freezes UI
}

// Solution: Use async operations
if (SmGui::Button("Process File")) {
    std::thread([this]() {
        processLargeFile();
        processingComplete = true;  // Set flag for UI
    }).detach();  // ✅ Non-blocking
}
```

---

**Next**: [[UI Internals]] for detailed waterfall implementation and custom rendering techniques
