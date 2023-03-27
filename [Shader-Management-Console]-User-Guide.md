Shader Management Console is an editor for `.shadervariantlist` file, on Windows, it locates in 

`{Project folder}\{Build folder}\bin\profile\ShaderManagementConsole.exe`. 

You can check the content of a `.shadervariantlist` by double-clicking it in AssetBrowser, shader option value can be changed by clicking on each value in the table, and you can save the editing from File>Save or simply Ctrl-S.

When double-clicking on other file types, the default text editor is used to open them.

![image](https://user-images.githubusercontent.com/4178768/227850580-61281538-cca8-4b90-a630-3f549ed7e417.png)

Other than editing `.shadervariantlist`, you can extend SMC functionality with python scripts, some examples are in `Gems\Atom\Tools\ShaderManagementConsole\Scripts`, explained below:

# Generate shader variant list from single `.shader`
The function is using the script `GenerateShaderVariantListForMaterials.py`, which already has path setup in `setreg`, so we can use it directly by right-clicking on any `.shader` file, Python Scripts > GenerateShaderVariantListForMaterials.py.

The script search for all material using this shader, then extract shader variant from them and generate the table.

When saving the table a window will pop up asking about saving location, default is `Save to project`, where it is saved to `{Project folder}\ShaderVariants`, if `Save to engine` is selected, it will be saved to the same path as the selected `.sahder` file.

![image](https://user-images.githubusercontent.com/4178768/227851738-8ae2bb34-cd9a-43b3-b0fd-9446e9f90835.png)

Note that you can modify the output of the script by providing a custom `.systemoptions` file, this feature is created for changing and enumerating system option value, which is not accessible from material 







