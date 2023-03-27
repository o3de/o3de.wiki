Shader Management Console is an editor for `.shadervariantlist` file, on Windows, it locates in 

`{Project folder}\{Build folder}\bin\profile\ShaderManagementConsole.exe`. 

Users can check the content of a `.shadervariantlist` by double-clicking it in AssetBrowser, shader option value can be changed by clicking on each value in the table, and users can save the editing from File>Save or simply Ctrl-S.
When double-clicking on other file types, the default text editor is used to open them.

![image](https://user-images.githubusercontent.com/4178768/227842535-9abb28a9-51bc-4bfc-ac67-2057e48ab6db.png)

Other than editing `.shadervariantlist`, users can extend SMC functionality with python scripts, some examples are in `Gems\Atom\Tools\ShaderManagementConsole\Scripts`, explained below:

# Generate shader variant list from single `.shader`
The function is using the script `GenerateShaderVariantListForMaterials.py`, which already has path setup in `setreg`, so we can use it directly by right-clicking on any `.shader` file, Python Scripts > GenerateShaderVariantListForMaterials.py.
The script search for all material using this shader, then extract shader variant from them and build the table.