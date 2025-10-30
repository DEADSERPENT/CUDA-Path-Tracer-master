# CUDA Path Tracer - Windows Build Guide

## Complete Guide for Windows with NVIDIA GPU and Visual Studio

This guide will walk you through building and running the CUDA Path Tracer on Windows using Visual Studio.

---

## GPU Compatibility

### Supported NVIDIA GPUs

This project works with **NVIDIA GPUs that support CUDA Compute Capability 3.0 or higher**.

#### Check Your GPU Compatibility

**Method 1: GPU-Z (Recommended)**
1. Download GPU-Z from: https://www.techpowerup.com/gpuz/
2. Run it and look for "CUDA Compute Capability" in the specifications

**Method 2: NVIDIA Control Panel**
1. Right-click on desktop → NVIDIA Control Panel
2. Click "System Information" (bottom left)
3. Look for your GPU model

**Method 3: Check Online**
- Visit: https://developer.nvidia.com/cuda-gpus
- Find your GPU in the list

### Common Compatible GPUs

| GPU Series | Compute Capability | Compatible |
|------------|-------------------|------------|
| RTX 40 Series (4090, 4080, 4070, etc.) | 8.9 | ✅ Yes |
| RTX 30 Series (3090, 3080, 3070, 3060, etc.) | 8.6 | ✅ Yes |
| RTX 20 Series (2080, 2070, 2060, etc.) | 7.5 | ✅ Yes |
| GTX 16 Series (1660, 1650) | 7.5 | ✅ Yes |
| GTX 10 Series (1080, 1070, 1060, 1050) | 6.1 | ✅ Yes |
| GTX 900 Series (980, 970, 960, 950) | 5.2 | ✅ Yes |
| GTX 700 Series (780, 770, 760, 750 Ti) | 3.0-3.5 | ✅ Yes |
| GTX 600 Series (680, 670, 660) | 3.0 | ✅ Yes |
| Quadro (Most modern models) | 3.0+ | ✅ Yes |
| Tesla (Most modern models) | 3.0+ | ✅ Yes |

**Laptop GPUs**: Most NVIDIA laptop GPUs (RTX, GTX series) are also supported!

---

## Prerequisites

### 1. NVIDIA GPU Driver

**Check if already installed:**
- Open "NVIDIA Control Panel" (right-click on desktop)
- OR open Command Prompt and type: `nvidia-smi`

**If not installed:**
1. Visit: https://www.nvidia.com/Download/index.aspx
2. Select your GPU model
3. Download and install the latest Game Ready or Studio Driver

### 2. Visual Studio (2017, 2019, or 2022)

**Recommended: Visual Studio 2022 Community (Free)**

1. Download from: https://visualstudio.microsoft.com/downloads/
2. During installation, select these workloads:
   - ✅ **Desktop development with C++**
   - ✅ **Windows SDK** (usually auto-selected)

**Important Components to Include:**
- MSVC v142 or v143 compiler (auto-selected)
- Windows 10/11 SDK
- C++ CMake tools for Windows

### 3. CUDA Toolkit

**Check CUDA compatibility with your Visual Studio version:**
- CUDA 12.x: VS 2022, VS 2019
- CUDA 11.x: VS 2022, VS 2019, VS 2017
- CUDA 10.x: VS 2019, VS 2017

**Installation:**
1. Visit: https://developer.nvidia.com/cuda-downloads
2. Select:
   - Operating System: Windows
   - Architecture: x86_64
   - Version: Your Windows version
   - Installer Type: exe (local) - Recommended
3. Download and run the installer (~3GB)
4. Follow the installation wizard (default options are fine)

**Verify Installation:**
```cmd
nvcc --version
```

### 4. CMake

1. Download from: https://cmake.org/download/
2. Get the latest Windows x64 Installer (.msi)
3. During installation: **Check "Add CMake to system PATH"**
4. Verify installation:
```cmd
cmake --version
```

---

## Installing Dependencies

### Method 1: Using vcpkg (Recommended - Easiest)

**Step 1: Install vcpkg**
```cmd
cd C:\
git clone https://github.com/Microsoft/vcpkg.git
cd vcpkg
.\bootstrap-vcpkg.bat
.\vcpkg integrate install
```

**Step 2: Install libraries**
```cmd
.\vcpkg install glfw3:x64-windows
.\vcpkg install glew:x64-windows
.\vcpkg install glm:x64-windows
```

**Step 3: Note the vcpkg path**
The path will be: `C:\vcpkg\scripts\buildsystems\vcpkg.cmake`

---

### Method 2: Manual Installation

This project already includes the necessary headers in the `external/` directory, but you'll need to add library files.

#### Option A: Use Provided External Headers (Easiest)
The project includes headers for GLFW, GLEW, and GLM in `external/include/`. You only need to provide the `.lib` files.

1. **Download Pre-built Libraries:**

   **GLFW:**
   - Visit: https://www.glfw.org/download.html
   - Download: 64-bit Windows binaries
   - Extract and copy from `lib-vc2019` or `lib-vc2022`:
     - `glfw3.lib` → `CUDA-Path-Tracer/external/lib/`

   **GLEW:**
   - Visit: https://glew.sourceforge.net/
   - Download: Windows binaries
   - Extract and copy from `lib/Release/x64/`:
     - `glew32.lib` → `CUDA-Path-Tracer/external/lib/`
     - `glew32s.lib` → `CUDA-Path-Tracer/external/lib/`
   - Copy from `bin/Release/x64/`:
     - `glew32.dll` → `CUDA-Path-Tracer/build/bin/` (after building)

2. **Create directory structure:**
```cmd
cd C:\path\to\CUDA-Path-Tracer
mkdir external\lib
```

#### Option B: Set Environment Variables
If you install libraries elsewhere, set these environment variables:
```cmd
setx GLFW_ROOT "C:\path\to\glfw"
setx GLEW_ROOT "C:\path\to\glew"
setx GLM_ROOT "C:\path\to\glm"
```

---

## Building the Project

### Method 1: Using CMake GUI (Easiest for Beginners)

1. **Open CMake GUI**
   - Start → CMake (cmake-gui)

2. **Set Paths:**
   - "Where is the source code": Browse to `CUDA-Path-Tracer` folder
   - "Where to build the binaries": Browse to `CUDA-Path-Tracer/build`

3. **Configure:**
   - Click **"Configure"**
   - Select your Visual Studio version (e.g., "Visual Studio 17 2022")
   - Select platform: **x64**
   - Click **"Finish"**

4. **If using vcpkg:**
   - Add entry: `CMAKE_TOOLCHAIN_FILE`
   - Value: `C:/vcpkg/scripts/buildsystems/vcpkg.cmake`
   - Click **"Configure"** again

5. **Generate:**
   - Click **"Generate"**
   - Click **"Open Project"** to open in Visual Studio

6. **Build in Visual Studio:**
   - Select **Release** configuration (top toolbar)
   - Right-click `cis565_path_tracer` project → **Build**
   - OR Press `Ctrl+Shift+B` to build entire solution

---

### Method 2: Using Command Line

**Using vcpkg:**
```cmd
cd CUDA-Path-Tracer
mkdir build
cd build
cmake .. -DCMAKE_TOOLCHAIN_FILE=C:/vcpkg/scripts/buildsystems/vcpkg.cmake -G "Visual Studio 17 2022" -A x64
cmake --build . --config Release
```

**Without vcpkg (if using external/ directory):**
```cmd
cd CUDA-Path-Tracer
mkdir build
cd build
cmake .. -G "Visual Studio 17 2022" -A x64
cmake --build . --config Release
```

**For Visual Studio 2019:**
Replace `"Visual Studio 17 2022"` with `"Visual Studio 16 2019"`

---

## Running the Application

### Step 1: Locate the Executable

After building, the executable will be at:
```
CUDA-Path-Tracer\build\bin\Release\cis565_path_tracer.exe
```

Or if Debug build:
```
CUDA-Path-Tracer\build\bin\Debug\cis565_path_tracer.exe
```

### Step 2: Copy Required DLLs (if needed)

If you used manual installation, copy these DLLs to the same folder as the `.exe`:
- `glew32.dll` (from GLEW installation)
- Any other missing DLLs reported by Windows

### Step 3: Run the Application

**Method 1: Using Command Prompt**
```cmd
cd CUDA-Path-Tracer
.\build\bin\Release\cis565_path_tracer.exe scenes\cornell.txt
```

**Method 2: Using PowerShell**
```powershell
cd CUDA-Path-Tracer
.\build\bin\Release\cis565_path_tracer.exe scenes\cornell.txt
```

**Method 3: Create a Batch File**

Create `run_cornell.bat` in the project root:
```batch
@echo off
cd /d "%~dp0"
.\build\bin\Release\cis565_path_tracer.exe scenes\cornell.txt
pause
```

Double-click to run!

**Method 4: Create a Shortcut**
1. Right-click `cis565_path_tracer.exe` → Create shortcut
2. Right-click shortcut → Properties
3. In "Target" field, add at the end: ` scenes\cornell.txt`
4. In "Start in" field, set to project root directory
5. Click OK

---

## Available Scenes

Try different scenes:
```cmd
.\build\bin\Release\cis565_path_tracer.exe scenes\cornell.txt
.\build\bin\Release\cis565_path_tracer.exe scenes\sphere.txt
```

---

## Expected Behavior

When running successfully, you'll see:

1. **Console Output:**
```
Reading scene from scenes\cornell.txt ...
Loading Material 0...
Loading Material 1...
Loading Camera ...
Loaded camera!
Loading Geom 0...
Creating new cube...
...
```

2. **Window Opens:**
   - Title: "CIS 565 Path Tracer"
   - Real-time rendering of the scene
   - Iteration count updates in window title

3. **Auto-Save:**
   - After 100 iterations, automatically saves PNG image
   - Saved to project root directory
   - Filename format: `[scene].[timestamp].[iterations]samp.png`
   - Example: `cornell_box.2025-10-30_14-30-00z.100samp.png`

4. **Window Closes:**
   - Application exits automatically after saving

---

## Performance Tips

### 1. Build Configuration
- **Release build** is 10-50x faster than Debug
- Always use Release for actual rendering

### 2. Scene Resolution
Edit scene files to change resolution:
```
CAMERA
RES 800 800          # Change these numbers
...
```

Lower resolution = faster rendering

### 3. GPU Utilization
- Close other GPU-intensive applications
- Monitor GPU usage: Task Manager → Performance → GPU

### 4. Iteration Count
Modify in `src/preview.cpp` (line ~189):
```cpp
if (iteration >= 100) {  // Change 100 to desired count
```
- More iterations = better quality, longer render time
- 100 iterations: Good balance
- 500+ iterations: High quality
- 1000+ iterations: Production quality

---

## Troubleshooting

### Build Errors

**Error: "CUDA not found"**
- Install CUDA Toolkit
- Restart Visual Studio after installing
- Make sure CUDA is in PATH: `nvcc --version`

**Error: "Cannot find glfw3.lib"**
- Using vcpkg: `.\vcpkg install glfw3:x64-windows`
- Manual: Place `glfw3.lib` in `external/lib/`
- Or set `GLFW_ROOT` environment variable

**Error: "Cannot find glew32.lib"**
- Using vcpkg: `.\vcpkg install glew:x64-windows`
- Manual: Place `glew32.lib` in `external/lib/`
- Or set `GLEW_ROOT` environment variable

**Error: "Cannot open include file 'glm/glm.hpp'"**
- Using vcpkg: `.\vcpkg install glm:x64-windows`
- GLM is header-only, copy headers to `external/include/glm/`
- Or set `GLM_ROOT` environment variable

**Error: "CUDA architecture not supported"**
- Edit `cmake/CUDAComputesList.cmake`
- Add your GPU's compute capability

**Error: "MSBuild version is too old"**
- Update Visual Studio to latest version
- Or install matching CUDA toolkit for your VS version

### Runtime Errors

**Error: "Missing CUDA DLL"**
- CUDA Toolkit not properly installed
- Reinstall CUDA Toolkit
- Ensure `C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v12.x\bin` is in PATH

**Error: "Missing VCRUNTIME140.dll"**
- Install Visual C++ Redistributables: https://aka.ms/vs/17/release/vc_redist.x64.exe

**Error: "The code execution cannot proceed because glew32.dll was not found"**
- Copy `glew32.dll` to same folder as `.exe`
- OR add GLEW bin directory to PATH

**Error: "No CUDA-capable device is detected"**
- Update NVIDIA drivers
- Check if GPU is recognized: Run `nvidia-smi` in cmd
- Check if CUDA can see GPU:
  ```cmd
  cd "C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v12.x\extras\demo_suite"
  .\deviceQuery.exe
  ```

**Black window or immediate crash:**
- Make sure you're running from correct directory (project root)
- Check scene file path is correct
- Run from command prompt to see error messages

**Error: "CUDA error: pathtraceFree: unknown error"**
- GPU might be overheating
- Close other GPU applications
- Try reducing resolution in scene file

### Performance Issues

**Very slow rendering:**
- Check Task Manager → Performance → GPU
- Make sure it's using your NVIDIA GPU, not integrated graphics
- Build in **Release** mode, not Debug
- Close Chrome/browsers (use GPU resources)
- Lower scene resolution

**GPU not being used:**
1. Open NVIDIA Control Panel
2. Manage 3D Settings → Program Settings
3. Add `cis565_path_tracer.exe`
4. Select "High-performance NVIDIA processor"

---

## Advanced Configuration

### Custom Compute Capability

If CMake doesn't detect your GPU's compute capability correctly:

1. Find your GPU's compute capability: https://developer.nvidia.com/cuda-gpus
2. Edit `cmake/CUDAComputesList.cmake`
3. Add your compute capability to the list

Example for compute capability 8.9 (RTX 4090):
```cmake
set(CUDA_GENERATE_CODE "-gencode arch=compute_89,code=sm_89")
```

### Multi-GPU Systems

If you have multiple GPUs, the project uses GPU 0 by default. To change:

Edit `src/preview.cpp` line 107:
```cpp
cudaGLSetGLDevice(0);  // Change 0 to 1, 2, etc.
```

Check available GPUs:
```cmd
nvidia-smi -L
```

---

## Project Structure (Windows Paths)

```
CUDA-Path-Tracer\
├── src\                      # Source code
│   ├── main.cpp              # Entry point
│   ├── pathtrace.cu          # CUDA kernels
│   ├── scene.cpp             # Scene loader
│   └── ...
├── scenes\                   # Scene files
│   ├── cornell.txt
│   └── sphere.txt
├── external\                 # Dependencies
│   ├── include\              # Header files (included)
│   └── lib\                  # Library files (you may need to add)
├── cmake\                    # CMake configuration
├── build\                    # Build output (generated)
│   └── bin\
│       └── Release\
│           └── cis565_path_tracer.exe
├── CMakeLists.txt            # Build configuration
├── WINDOWS.md                # This file
└── HOW_TO_RUN.md            # Linux/general guide
```

---

## Creating Custom Scenes

Scene files are text-based and define:
- Materials (colors, reflectance, emission)
- Camera (position, FOV, resolution)
- Geometry (spheres, cubes)
- Transformations

Example material:
```
MATERIAL 0
RGB         1 1 1          # Color (white)
SPECEX      0              # Specular exponent
SPECRGB     0 0 0          # Specular color
REFL        0              # Reflectivity (0=diffuse, 1=mirror)
REFR        0              # Refraction
REFRIOR     0              # Index of refraction
EMITTANCE   5              # Light emission (0=none, >0=light)
```

Example geometry:
```
OBJECT 0
cube                       # Type: cube or sphere
material 0                 # Use material 0
TRANS       0 5 0          # Translation
ROTAT       0 0 0          # Rotation (degrees)
SCALE       10 0.1 10      # Scale
```

See `scenes\cornell.txt` for complete example.

---

## Camera Controls (During Rendering)

When the window is open:
- **Left Mouse + Drag**: Rotate camera
- **Right Mouse + Drag**: Zoom
- **Middle Mouse + Drag**: Pan
- **ESC**: Close window and exit
- **Space**: Save current image

(Note: The camera resets iteration count on movement)

---

## Optimizing for Your GPU

### High-End GPUs (RTX 3080+)
- Increase resolution: `RES 1920 1080` or `RES 2560 1440`
- Increase iterations: 500-1000+
- Add more geometry to scenes

### Mid-Range GPUs (GTX 1660, RTX 2060, etc.)
- Standard resolution: `RES 800 800` or `RES 1024 1024`
- Iterations: 100-500

### Entry-Level GPUs (GTX 1050, etc.)
- Lower resolution: `RES 640 480` or `RES 800 600`
- Iterations: 100-200
- Simplify scenes (fewer objects)

---

## Laptop-Specific Notes

### NVIDIA Optimus Laptops

Most gaming laptops have both Intel integrated graphics and NVIDIA GPU.

**Ensure the application uses NVIDIA GPU:**

**Method 1: NVIDIA Control Panel**
1. Right-click desktop → NVIDIA Control Panel
2. Manage 3D Settings → Program Settings
3. Click "Add" → Browse to `cis565_path_tracer.exe`
4. Select "High-performance NVIDIA processor"
5. Apply

**Method 2: Windows Graphics Settings**
1. Settings → System → Display → Graphics settings
2. Click "Browse" → Select `cis565_path_tracer.exe`
3. Click "Options" → Select "High performance"
4. Save

**Method 3: Right-click (Windows 10/11)**
- Right-click `cis565_path_tracer.exe`
- "Run with graphics processor" → High-performance NVIDIA processor

### Laptop Power Settings
- Plug in laptop (better performance on AC power)
- Set power mode to "Best Performance"
- Ensure laptop is well-ventilated

---

## Benchmarking Your GPU

Want to see how your GPU performs?

1. Use the Cornell box scene (standard benchmark)
2. Set resolution to `RES 1024 1024`
3. Note time to complete 100 iterations
4. Compare with:
   - RTX 4090: ~5-10 seconds
   - RTX 3080: ~15-20 seconds
   - RTX 2070: ~30-40 seconds
   - GTX 1660: ~60-90 seconds
   - GTX 1050: ~120-180 seconds

(Times are approximate and vary with CPU, scene complexity, etc.)

---

## Additional Resources

### Learning Resources
- **CUDA Programming**: https://docs.nvidia.com/cuda/cuda-c-programming-guide/
- **Path Tracing**: "Physically Based Rendering" book (pbr-book.org)
- **Ray Tracing in One Weekend**: https://raytracing.github.io/

### Tools
- **NVIDIA Nsight**: CUDA debugging and profiling (included with CUDA Toolkit)
- **RenderDoc**: Graphics debugging
- **GPU-Z**: Monitor GPU stats

### Community
- NVIDIA Developer Forums: https://forums.developer.nvidia.com/
- Stack Overflow: Tag questions with [cuda] [path-tracing]

---

## Frequently Asked Questions

**Q: Can I use this with AMD GPU?**
A: No, this project requires NVIDIA CUDA. AMD GPUs use ROCm/HIP, which would require significant code changes.

**Q: Can I run this on a laptop with NVIDIA GPU?**
A: Yes! Most modern NVIDIA laptop GPUs are supported. See laptop-specific notes above.

**Q: How much VRAM do I need?**
A: 2GB minimum, 4GB+ recommended for higher resolutions.

**Q: Can I render animations?**
A: The current version renders single frames. You'd need to modify the code to render sequences.

**Q: Why is my first run slow?**
A: CUDA kernels are compiled at first run (JIT compilation). Subsequent runs are faster.

**Q: Can I use this for production rendering?**
A: This is an educational project. For production, consider using Blender Cycles, Octane, or V-Ray.

**Q: Is RTX (ray tracing cores) supported?**
A: This uses CUDA compute, not RTX API. RTX cores won't provide additional acceleration.

---

## License & Academic Integrity

This appears to be a University of Pennsylvania CIS 565 course project.

**If you're a student:**
- Follow your institution's academic integrity policies
- Don't copy solutions from others
- Use this guide for learning, not cheating

**If you're learning independently:**
- Feel free to experiment and modify
- Credit original authors if you share or publish

---

## Getting Help

**If something doesn't work:**

1. Check this guide thoroughly
2. Read error messages carefully
3. Search for the error online
4. Check NVIDIA Developer Forums
5. Verify all prerequisites are installed correctly
6. Try on a simple scene first (sphere.txt)

**When asking for help, provide:**
- Your GPU model
- CUDA version (`nvcc --version`)
- Visual Studio version
- Full error message
- Steps you've already tried

---

## Success Checklist

Before running, verify:
- ✅ NVIDIA GPU with CUDA support
- ✅ Latest NVIDIA drivers installed
- ✅ Visual Studio 2017/2019/2022 installed
- ✅ CUDA Toolkit installed
- ✅ CMake installed
- ✅ GLFW, GLEW, GLM installed (via vcpkg or manual)
- ✅ Project builds without errors (Release mode)
- ✅ Running from project root directory
- ✅ Scene file path is correct

If all checked, you should be ready to render!

---

## Next Steps

Once you have it running:

1. **Experiment with scenes** - Modify cornell.txt
2. **Add features** - Implement additional rendering techniques
3. **Optimize** - Profile with NVIDIA Nsight
4. **Learn** - Study the CUDA kernels in pathtrace.cu
5. **Create** - Design your own scenes

Happy rendering! 🎨🖥️
