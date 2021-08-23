As per tradition, here is a simple Lua component that prints "Hello, world!" to the console when it activates.

```lua
local HelloWorld = {}

function HelloWorld:OnActivate()
  Debug.Log("Hello, world!")
end

function HelloWorld:OnDeactivate()
end

return HelloWorld
```
