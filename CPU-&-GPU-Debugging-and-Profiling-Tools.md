_NOTE: The contents of this page pertain to the `development` branch, not the `main` branch or any particular release.
## GPU crash debugging
You have a few options when trying to debug GPU TDRs or Device removed errors.
* **DX12**
    *  DRED - https://www.o3de.org/docs/atom-guide/dev-guide/troubleshoot/
    *  Aftermath 
        * Download Aftermath SDK
        * You can either enable Aftermath code via a cmake variable LY_AFTERMATH_PATH or you can add an environment variable called ATOM_AFTERMATH_PATH and point it to the path where the SDK is downloaded and unzipped.
        * Reconfigure and recompile and you should now have Aftermath support
        * If a gpu crash/tdr actually happened and as long as your whole computer did not restart or blue screened the open3d app will do a aftermath dump in the same folder as the executable and this dump file can be opened via NVidia Nsight Graphics app.
        * Aftermath does not work well with Pix and Renderdoc hence if you want to disable it you can do either of the two methods listed below 
             1. Remove the environment variable ATOM_PIX_PATH or disable the cmake variable
             2. Rename or Delete the folder where the SDK was downloaded
          
* **Vulkan**
    * Aftermath - Same steps as DX12
* **Metal**
    * Debug config automatically has enhanced command buffer error enabled so it should print out error log provided by the drivers. 

* **CPU GPU lockstep mode** (applicable to all back ends) - Another option is running the app in a special mode where cpu runs in lockstep with gpu. This means that when gpu crashes the cpu will break right after. In this mode we force each passes into a separate command list, cache last executing pass name and throw up a dialog box with this name once a gpu crash has occurred. In order to enable this mode follow these steps.  
    * Uncomment AZ_FORCE_CPU_GPU_INSYNC within Gems/Atom/RHI/Code/Include/Atom/RHI.Reflect/Base.h
    * Recompile and run
    * When the gpu crashes the cpu will also crash/hang and allow you to inspect the main thread which should have called execute/commit on the work related to the pass that crashed the gpu. 
    
## Shader PDBs (D3D12 only)

For shaders you wish to debug, you may add the following compiler options to the `.shader` file.

```json
{
    "AddBuildArguments" :
    {
        "debug": true
    }
}
```

`debug` will emit PDB files in the same directory the shader bytecode is emitted. 

Alternatively, you can enable PDB generation for all shaders globally by adding the following snippet in a `.setreg` file (place this in your user `.o3de/Registry` folder)

```jsonc
// Atom.setreg
{
    "O3DE": { 
        "Atom": {
            "RHI": {
                "GraphicsDevMode": true
            }
        }
    }
}
```

After saving the shader file, the `AssetProcessor` will detect the changes, recompile the shader, and emit pdbs as needed. Note that in your graphics debugging tool, you'll need to add your project's shader paths to the PDB search paths. For the material type shaders for example, this would be found in `your_project_root/Cache/pc/materials/types`.

## RenderDoc (GPU debugging)

**Note:** Currently available in Windows and Linux

1. Install RenderDoc
2. Set the CMake flag `LY_RENDERDOC_ENABLED` (pass `LY_RENDERDOC_ENABLED=ON` to your cmake configure command). If RenderDoc was not installed in the default path or is not found, use the CMake variable `LY_RENDERDOC_PATH` to pass the path where it was installed (also passed during cmake configure command).
3. Run the executable with `--enableRenderDoc`
4. Attach RenderDoc to the running instance (note: do *not* launch the app within RenderDoc as we load the RenderDoc DLL ourselves manually just prior to device creation).

Note that on DX12, Pix must also be enabled for GPU event markers (see instructions below).

## Pix (CPU & GPU profiling)

**Note:** Only available in Windows

1. Install Pix ([installer link](https://devblogs.microsoft.com/pix/download/)). Version 2107.01 and later is supported at this time.
2. Download the [WinPixEventRuntime](https://www.nuget.org/api/v2/package/WinPixEventRuntime/1.0.210818001) nuget package (note that this link directs you to version 1.0.210818001 which is the currently supported version).
3. Unzip the nuget package (optionally by changing the file extension to `.zip`) either to `$LY_3RDPARTY_PATH/winpixeventruntime` or to a custom path
4. Set the CMake flag `LY_PIX_ENABLED` (pass `LY_PIX_ENABLED=ON` to your cmake configure command). 
5. If you unzipped the WinPixEventRuntime to an arbitrary path, set the cmake variable `LY_PIX_PATH` accordingly (note, this should point to where you extracted the WinPixEventRuntime package, *not* where the Pix executable is installed)
6. After regenerating and recompiling, you'll be able to do captures for CPU timings, or GPU analysis.

### CPU Profiling

Ensure that GPU capture is unchecked when launching or attaching to the executable you wish to profile. After Pix is attached to the runtime, collect a timing capture (not the "legacy capture") by hitting the big play button. You'll generally want to collect samples (at 4k to 8k rate) (along with kernel and IO data as needed). Callstacks on context switches can also be helpful when diagnosing multithreaded workload issues and performance bottlenecks.

### GPU profiling

You have two options to do GPU captures:

* Launch your app from Pix with the 'Launch For GPU Capture' checkbox checked
* Run the executable with `--enablePixGPU`. Open pix and attach to your app with 'For GPU Capture' button enabled

NOTE: When attempting to profile applications launched as child-processes, use the "Attach to Process" functionality in Pix instead of trying to launch the process directly.

## GPU hardware counters

If you want to see GPU hardware counters in Pix, remember to enable performance counter access in the "Developer" options group of the Nvidia control panel (for developers using Nvidia cards).

To force the selection of a particular GPU adapter, use the `--forceAdapter="Your Adapter Name"` command line option. Note that the list of available devices is printed on startup.

## Other GPU Profilers

Other GPU profilers (e.g. Nvidia Nsight) also benefit from having Pix events to instrument the timeline. To enable GPU pix events without loading the Pix runtime DLL at application start, use the `--enablePixGpuMarkers` CLI flag.

## Profiler Gem (in-game CPU profiling)

**Supported on all platforms**

1. Enable the "Profiler" Gem via the Project Manager tool (bin/o3de) or the O3DE CLI (scripts/o3de)<br/>
CLI Example:
```
cd <engine_root>
./scripts/o3de enable-gem -pp <project_path> -gn Profiler
```
2.  Build as you would normally
3. Enable the ImGui menu
    - **Host Platforms:** While running either the GameLauncher or Editor, press the "Home" key to bring up the ImGui menu
    - **Mobile Platforms:** Edit the respective platform's system config (e.g. Android = system_android_android.cfg) to include `imgui_EnableImGui=1` before deploying to device
4. Select "Profiler" from the menu bar, then the "CPU" entry in the dropdown
5. This will bring up a window giving both a statistical and visual breakdown of the CPU usage