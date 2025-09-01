# Backend Architecture

SDR++CE supports multiple platform backends to provide native user experiences across Windows, Linux, macOS, and Android. This page covers the backend abstraction layer and platform-specific implementations.

## Backend Abstraction

### Backend Interface

The backend system provides a consistent interface for different platforms:

```cpp
namespace backend {
    enum BackendType {
        BACKEND_GLFW,    // Desktop platforms (Windows, Linux, macOS)
        BACKEND_ANDROID  // Android mobile platform
    };
    
    bool init(BackendType type);
    int renderLoop();
    void cleanup();
    
    // Window management
    void setWindowSize(int width, int height);
    void setWindowTitle(const char* title);
    void toggleFullscreen();
    
    // Input handling
    void setDrawCallback(std::function<void()> callback);
}
```

## GLFW Backend (Desktop)

### Initialization

The GLFW backend handles Windows, Linux, and macOS:

```cpp
bool backend::init(BackendType::BACKEND_GLFW) {
    // Initialize GLFW
    if (!glfwInit()) return false;
    
    // Platform-specific OpenGL context setup
    #ifdef __APPLE__
        glfwWindowHint(GLFW_CONTEXT_VERSION_MAJOR, 3);
        glfwWindowHint(GLFW_CONTEXT_VERSION_MINOR, 2);
        glfwWindowHint(GLFW_OPENGL_PROFILE, GLFW_OPENGL_CORE_PROFILE);
        glfwWindowHint(GLFW_OPENGL_FORWARD_COMPAT, GLFW_TRUE);
    #else
        glfwWindowHint(GLFW_CONTEXT_VERSION_MAJOR, 3);
        glfwWindowHint(GLFW_CONTEXT_VERSION_MINOR, 0);
    #endif
    
    // Create window and OpenGL context
    window = glfwCreateWindow(1280, 720, "SDR++CE", nullptr, nullptr);
    glfwMakeContextCurrent(window);
    
    // Initialize ImGui
    IMGUI_CHECKVERSION();
    ImGui::CreateContext();
    ImGui_ImplGlfw_InitForOpenGL(window, true);
    ImGui_ImplOpenGL3_Init("#version 150");
    
    return true;
}
```

### Platform-Specific Features

#### macOS
- **App Bundle Support**: Special handling for `IS_MACOS_BUNDLE` builds
- **Retina Display**: Automatic DPI scaling
- **macOS UI Guidelines**: Native menu bar integration

#### Windows  
- **High DPI**: Per-monitor DPI awareness
- **Console Window**: Debug console for development builds
- **Windows-specific Shortcuts**: Standard Windows key bindings

#### Linux
- **Multiple Window Managers**: Works with X11 and Wayland
- **System Integration**: Desktop file and icon support
- **Package Manager Paths**: Standard Linux directory structure

## Android Backend

### Architecture

The Android backend uses EGL and custom input handling:

```cpp
class AndroidBackend {
    EGLDisplay eglDisplay;
    EGLContext eglContext;
    EGLSurface eglSurface;
    ANativeWindow* nativeWindow;
    
public:
    bool initEGL();
    void handleInput(AInputEvent* event);
    void renderFrame();
};
```

### JNI Integration

Communication between Java/Kotlin and native C++ code:

```cpp
extern "C" {
    // Called from Java when surface is created
    JNIEXPORT void JNICALL
    Java_com_sdrpp_MainActivity_nativeSurfaceCreated(JNIEnv* env, jobject obj, jobject surface);
    
    // Handle touch input
    JNIEXPORT void JNICALL  
    Java_com_sdrpp_MainActivity_nativeTouchEvent(JNIEnv* env, jobject obj, 
                                                 float x, float y, int action);
    
    // Handle keyboard input
    JNIEXPORT void JNICALL
    Java_com_sdrpp_MainActivity_nativeKeyEvent(JNIEnv* env, jobject obj,
                                               int keycode, int action);
}
```

### Android-Specific Features

- **Touch Input**: Multi-touch gesture support for waterfall interaction
- **Virtual Keyboard**: On-screen keyboard for frequency entry
- **File Access**: Android storage framework integration
- **Permissions**: Runtime permission requests for hardware access

## Cross-Platform Considerations

### Resource Management

Different platforms have different resource locations:

```cpp
std::filesystem::path getResourcePath() {
    #ifdef __ANDROID__
        return getAndroidAssetPath();
    #elif defined(__APPLE__) && defined(IS_MACOS_BUNDLE)
        return getBundleResourcePath();
    #elif defined(_WIN32)
        return getExecutableDirectory();
    #else
        // Linux - check multiple locations
        if (std::filesystem::exists("/usr/share/sdrpp")) {
            return "/usr/share/sdrpp";
        }
        return getExecutableDirectory();
    #endif
}
```

### Input Handling

Platform-specific input methods are abstracted:

```cpp
void handleGlobalShortcuts(int key, int mods) {
    switch (key) {
        case KEY_SPACE:
            if (mods == 0) MainWindow::togglePlaying();
            break;
        case KEY_F11:  
            if (mods == 0) backend::toggleFullscreen();
            break;
        #ifdef __APPLE__
        case KEY_Q:
            if (mods & MOD_CMD) exit(0);  // Cmd+Q on macOS
            break;
        #else
        case KEY_F4:
            if (mods & MOD_ALT) exit(0);  // Alt+F4 on Windows/Linux
            break;
        #endif
    }
}
```

### Build System Integration

Each platform has specific build requirements:

#### macOS
```cmake
if(APPLE)
    set(CMAKE_OSX_DEPLOYMENT_TARGET "10.15")
    find_library(COCOA_LIBRARY Cocoa)
    target_link_libraries(sdrpp_core ${COCOA_LIBRARY})
    
    if(USE_BUNDLE_DEFAULTS)
        target_compile_definitions(sdrpp_core PRIVATE IS_MACOS_BUNDLE)
    endif()
endif()
```

#### Windows
```cmake
if(WIN32)
    target_link_libraries(sdrpp_core opengl32 gdi32)
    if(MSVC)
        set_property(TARGET sdrpp_core PROPERTY MSVC_RUNTIME_LIBRARY "MultiThreaded")
    endif()
endif()
```

#### Android
```cmake
if(ANDROID)
    find_library(EGL_LIBRARY EGL)
    find_library(GLES_LIBRARY GLESv2)
    target_link_libraries(sdrpp_core ${EGL_LIBRARY} ${GLES_LIBRARY} android log)
endif()
```

## Performance Considerations

### Rendering Performance
- **VSync**: Enabled by default, configurable per platform
- **Frame Rate**: Target 60 FPS, graceful degradation on slower hardware
- **GPU Usage**: Hardware-accelerated rendering where available

### Memory Management
- **Platform Allocators**: Use system-specific memory allocators
- **Garbage Collection**: Avoid allocations in render loop
- **Resource Cleanup**: Platform-specific cleanup on exit

## Debugging Backend Issues

### Common Problems

1. **OpenGL Context Issues**
   - Verify correct OpenGL version for platform
   - Check extension support
   - Validate context creation

2. **Input Not Working**
   - Verify event callbacks are registered
   - Check coordinate system transformations
   - Test with simple input logging

3. **Rendering Problems**
   - Check viewport setup
   - Verify texture format support
   - Test with basic triangle rendering

### Debug Tools

```cpp
void debugBackend() {
    #ifdef DEBUG_BUILD
    flog::info("Backend: {}", getCurrentBackendName());
    flog::info("OpenGL: {}", glGetString(GL_VERSION));
    flog::info("Renderer: {}", glGetString(GL_RENDERER));
    flog::info("Window Size: {}x{}", getWindowWidth(), getWindowHeight());
    flog::info("DPI Scale: {}", getDPIScale());
    #endif
}
```

---

**Related Pages:**
- [[Core Architecture]] - Overall system design
- [[UI System]] - User interface implementation
- [[Development Setup]] - Platform-specific build instructions
