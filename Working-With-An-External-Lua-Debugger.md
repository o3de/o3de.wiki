O3DE developers can choose which IDE to use when editing/debugging Lua scripts.  

The default behavior of the **Editor**, when the user clicks the `Open in Lua Editor`(
![image](https://user-images.githubusercontent.com/66021303/232074723-d2d57322-2294-45cc-878b-45bc4e440b31.png)
) button of a **Lua Script** component is to open the Lua script with **LuaIDE**.  
  
To override this default behavior, the user can define the registry key `O3DE/Lua/Debugger/Uri` with a URL representing an application capable of editing and debugging Lua scripts. 

 