1. Install NVIDIA NSight
2. Launch NSight, click on Connection, launch the Editor.exe with arguments filled in to launch the engine editor.
4. After the editor launched, use Capture for Live Analysis to capture a frame and debug.

Optional: you may set your NSight aftermath sdk path as the CMake variable LY_AFTERMATH_PATH to view a minimal stacktrace after a GPU crash. But Nsight should work without it.