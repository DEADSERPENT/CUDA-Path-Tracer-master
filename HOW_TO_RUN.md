# CUDA Path Tracer - Build and Run Instructions

## Project Overview
This is a GPU-accelerated path tracer built with CUDA and OpenGL. It renders photorealistic scenes using Monte Carlo ray tracing on NVIDIA GPUs with real-time preview visualization.

## System Requirements

### Hardware
- NVIDIA GPU with CUDA compute capability 3.0 or higher
- Minimum 2GB GPU memory recommended

### Software
- CUDA Toolkit 10.0 or higher
- CMake 3.1 or higher
- C++ compiler with C++11 support
- OpenGL 3.3 or higher
- GLFW3
- GLEW
- GLM (OpenGL Mathematics library)

## Dependencies Installation

### Ubuntu/Debian
```bash
sudo apt-get update
sudo apt-get install -y \
    build-essential \
    cmake \
    libglfw3-dev \
    libglew-dev \
    libglm-dev \
    nvidia-cuda-toolkit
```

### Verify CUDA Installation
```bash
nvcc --version
nvidia-smi
```

## Building the Project

1. **Create build directory** (if it doesn't exist):
```bash
mkdir -p build
cd build
```

2. **Configure with CMake**:
```bash
cmake ..
```

3. **Build the executable**:
```bash
make
```

The executable will be created at: `build/bin/cis565_path_tracer`

## Running the Application

### Basic Usage
```bash
./build/bin/cis565_path_tracer scenes/cornell.txt
```

### Available Scene Files
- `scenes/cornell.txt` - Classic Cornell Box scene with spheres
- `scenes/sphere.txt` - Simple sphere scene

### How It Works
1. The application loads the specified scene file
2. Opens a window showing real-time path tracing progress
3. Automatically saves the rendered image after 100 iterations
4. The saved image will be in the project root directory with format: `[scenename].[timestamp].[iterations]samp.png`

### Example Output
After running successfully, you'll see output like:
```
Reading scene from scenes/cornell.txt ...
Loading Material 0...
Loading Camera ...
Loaded camera!
Loading Geom 0...
...
CIS565 Path Tracer | 100 Iterations
Auto-saved image after 100 iterations
```

## Project Structure
```
CUDA-Path-Tracer/
├── src/               # Source files
│   ├── main.cpp       # Main application entry
│   ├── main.h
│   ├── pathtrace.cu   # CUDA path tracing kernels
│   ├── pathtrace.h
│   ├── scene.cpp      # Scene loading and management
│   ├── scene.h
│   ├── intersections.h # Ray-geometry intersection tests
│   ├── interactions.h  # Surface interaction handling
│   ├── preview.cpp    # OpenGL preview window
│   ├── preview.h
│   └── ...
├── scenes/            # Scene description files
│   ├── cornell.txt
│   └── sphere.txt
├── external/          # Third-party libraries (GLM, GLFW, GLEW headers)
├── CMakeLists.txt     # Build configuration
└── build/             # Build directory (generated)
```

## Known Issues and Limitations

### WSL2 (Windows Subsystem for Linux) Limitations

**Issue**: The application may fail with CUDA/OpenGL interop errors in WSL2:
```
CUDA error (pathtrace.cu:131): pathtraceFree: CUDA-capable device(s) is/are busy or unavailable
```

**Cause**: WSLg uses Mesa software rendering (llvmpipe) for OpenGL, which doesn't support CUDA/OpenGL interoperability. CUDA requires OpenGL to run on the same NVIDIA GPU, but WSLg's OpenGL runs on a software renderer.

**Workarounds**:

1. **Use Native Linux** (Recommended)
   - Install Ubuntu or another Linux distribution natively
   - Run the application directly on the Linux system

2. **Use VcXsrv or X410 on Windows**
   - Install VcXsrv or X410 on Windows
   - Configure it to use hardware acceleration
   - Export DISPLAY variable in WSL2:
     ```bash
     export DISPLAY=:0
     ```
   - Note: This may still have limitations with CUDA/OpenGL interop

3. **Use Native Windows Build**
   - Build and run the project natively on Windows
   - Install Visual Studio with CUDA support
   - Use GLFW and GLEW Windows libraries

4. **Dual Boot**
   - Dual boot Windows with Linux for native CUDA/OpenGL support

## Troubleshooting

### Build Errors

**CMake cannot find CUDA**:
```bash
export PATH=/usr/local/cuda/bin:$PATH
export LD_LIBRARY_PATH=/usr/local/cuda/lib64:$LD_LIBRARY_PATH
```

**Missing GLFW3**:
```bash
sudo apt-get install libglfw3-dev
```

**Missing GLEW**:
```bash
sudo apt-get install libglew-dev
```

**Missing GLM**:
```bash
sudo apt-get install libglm-dev
```

### Runtime Errors

**"No CUDA-capable device is detected"**:
- Verify your GPU is CUDA-capable: `nvidia-smi`
- Check CUDA installation: `nvcc --version`
- Ensure NVIDIA drivers are properly installed

**Window creation fails**:
- Check if X server is running: `echo $DISPLAY`
- Test X server: `xdpyinfo`
- Verify OpenGL support: `glxinfo | grep "OpenGL version"`

**Black screen or no output**:
- The application automatically saves after 100 iterations
- Check the project root directory for PNG output files
- Look for files matching pattern: `*.png`

## Features

- **GPU-Accelerated Ray Tracing**: Uses CUDA for parallel ray tracing
- **Real-time Preview**: OpenGL-based interactive preview window
- **Path Tracing**: Physically-based rendering with global illumination
- **Auto-save**: Automatically saves high-quality renders
- **Camera Controls**: Interactive camera manipulation (when window is working)

## Performance Tips

1. **Resolution**: Lower resolutions render faster. Modify scene files to adjust resolution.
2. **Iterations**: More iterations = better quality but slower rendering
3. **GPU Usage**: Close other GPU-intensive applications for better performance
4. **Scene Complexity**: Fewer objects = faster rendering

## Scene File Format

Scene files (`.txt`) define:
- Materials (color, emittance, reflectivity)
- Camera (position, orientation, FOV, resolution)
- Geometry (spheres, cubes, meshes)
- Transformations (translation, rotation, scale)

See existing scene files in `scenes/` for examples.

## Additional Resources

- CUDA Programming Guide: https://docs.nvidia.com/cuda/
- Path Tracing Tutorial: https://www.pbr-book.org/
- GLFW Documentation: https://www.glfw.org/documentation.html

## License

Check the repository for license information.

## Contributing

This appears to be a CIS 565 (GPU Programming) course project from University of Pennsylvania.
