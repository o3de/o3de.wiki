[Visual Studio Code (VS Code)](https://code.visualstudio.com/) is an [open source](https://github.com/Microsoft/vscode/) IDE that runs on Windows, Linux and Mac.  By activating extensions you can set it up as a powerful editor and debugger for O3DE.

Before configuring please be sure to install O3DE and create a project by following the guide (https://o3de.org/docs/welcome-guide/create/creating-projects-using-cli/)

## Platform Specific Instructions
* [Linux](#linux) 
* [Mac](#mac) 
* [Windows](#windows)

# Linux

### 1. Install recommended extensions
* C/C++ Extension Pack (by Microsoft) includes:
    * C/C++ (by Microsoft)
    * C/C++ Themes (by Microsoft)
    * CMake Tools (by Microsoft)
* CMake (by twxs)
* CodeLLDB (by Vadim Chugunov)

### 2. Create a `.vscode/settings.json` configuration file for your project

TODO

### 3. Create a `<project root>/.vscode/launch.json` configuration file for your project

TODO

### 4. Open your project's folder in Visual Studio Code

In Visual Studio Code, use the `File > Open Folder` menu option and browse to the location of your project, and press `Select Folder`

The CMake extension may automatically detect your settings and prompt you to configure the project.

### 5. Build and run your project

TODO

# Mac

The Mac instructions have not yet been written but should be similar to [Linux](#linux)

# Windows

### 1. Install recommended extensions
* C/C++ Extension Pack (by Microsoft) includes:
    * C/C++ (by Microsoft)
    * C/C++ Themes (by Microsoft)
    * CMake Tools (by Microsoft)
* CMake (by twxs)

### 2. Create a `.vscode/settings.json` configuration file for your project

Create or update `<project root>/.vscode/settings.json` and customize the below settings.
```json
{
    "cmake.buildDirectory": "${workspaceFolder}/build/windows",
    "cmake.parallelJobs": 5,
    "cmake.configureSettings": {
        "LY_3RDPARTY_PATH": "C:\\o3de-packages"
    },
    "cmake.defaultVariants": {
        "buildType": {
            "default": "profile",
            "description": "The build type.",
            "choices": {
                "debug": {
                    "short": "Debug",
                    "long": "Disable optimizations - include debug information.",
                    "buildType": "Debug"
                },
                "release": {
                    "short": "Release",
                    "long": "Optimize for speed - exclude debug information.",
                    "buildType": "Release"
                },
                "profile": {
                    "short": "Profile",
                    "long": "Optimize for debug and run.",
                    "buildType": "Debug"
                }
            }
        }
    }
}
```
The cmake.parallelJobs is optional.

### 3. Create a `<project root>/.vscode/launch.json` configuration file for your project

Create or update `<project root>/.vscode/launch.json` and customize the below settings. Replace `MyProject` with the name of your project.
```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Launcher",
            "type": "cppvsdbg",
            "request": "launch",
            "program": "${workspaceFolder}/build/windows/bin/profile/MyProject.GameLauncher.exe",
            "args": [],
            "stopAtEntry": false,
            "cwd": "${fileDirname}",
            "environment": [],
            "console": "externalTerminal"
        },
        {
            "name": "Editor",
            "type": "cppvsdbg",
            "request": "launch",
            "program": "c:/O3DE/23.05.0/bin/Windows/profile/Default/Editor.exe",
            "args": [
                 "--project-path",
                 "${workspaceFolder}"
             ],
            "stopAtEntry": false,
            "cwd": "${fileDirname}",
            "environment": [],
            "console": "externalTerminal"
        },
    ]
}
```

### 4. Open your project's folder in Visual Studio Code

In Visual Studio Code, use the `File > Open Folder` menu option and browse to the location of your project, and press `Select Folder`

The CMake extension may automatically detect your settings and prompt you to configure the project.

### 5. Build and run your project

First, use the CMake extension to configure your project if it didn't already.

To build properly you need to select a proper target by clicking the target name in the status bar (next to Build button.) 
Make it `Editor`.

Finally, to launch, open the `Run and Debug` panel, select the `Editor` entry from the drop down and press the `Play` button.

