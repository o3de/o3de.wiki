Posted from horvay on Discord:


For anyone else that wanted to use vscode, I was able to get it to work with the CMake Tools extension. 

I had to do this after building the editor and asset processor:

Configure the project with the terminal, following the guide (https://o3de.org/docs/welcome-guide/create/creating-projects-using-cli/)
```
cd C:\o3de-projects\MyProject
cmake -B build/windows_vs2019 -G "Visual Studio 16" -DLY_3RDPARTY_PATH=C:\o3de-packages -DLY_UNITY_BUILD=ON

In your settings in vscode, you'll need to add some settings to your project's .vscode/settings.json file:
{
    "cmake.buildDirectory": "${workspaceFolder}/build/windows_vs2019",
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
The cmake.parallelJobs is optional

Then when you open the folder C:\o3de-projects\MyProject in vscode with that cmake extension, it should be able to configure, and will probably ask you to once you open it.

To build properly you need to select a proper target by clicking the bottom target name in the status bar (next to Build button.) Make it MyProject.GameLauncher.

Finally, to launch, I had to make these entries in the launch.json file:
```
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Launcher",
            "type": "cppvsdbg",
            "request": "launch",
            "program": "${workspaceFolder}/build/windows_vs2019/bin/profile/MyProject.GameLauncher.exe",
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
            "program": "${workspaceFolder}/../o3de/bin/Windows/profile/Editor.exe",
            "args": [],
            "stopAtEntry": false,
            "cwd": "${fileDirname}",
            "environment": [],
            "console": "externalTerminal"
        },
    ]
}
```

Be sure to change ${workspaceFolder}/../o3de/bin/Windows/profile/Editor.exe to wherever your editor is