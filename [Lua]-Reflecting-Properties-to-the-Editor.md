This tutorial is a continuation of _Using Transform Bus_ [here](https://github.com/o3de/o3de/wiki/%5BLua%5D-Using-Transform-Bus). 

### Current Problems

As a reminder, here is the full Lua implementation of the `ConstantRotate` script we have so far:

```lua
local ConstantRotate = {}

function ConstantRotate:OnActivate()
  self.tickHandler = TickBus.Connect(self)
end

function ConstantRotate:OnDeactivate()
  self.tickHandler:Disconnect()
  self.tickHandler = nil
end

function ConstantRotate:OnTick(deltaTime, timePoint)
  TransformBus.Event.RotateAroundLocalZ(self.entityId,  deltaTime)
end

return ConstantRotate
```

There are two main usability issues here:
1. Whenever we want to change the rotation speed, we will have to open the Lua script and change the values
2. Every entity that is using this Lua component will all have the same values

Both of these can be fixed by using the `Properties` table in Lua

***

### Properties Table Simple Example

The `Properties` table allows us to use per-component-instance values in our Lua scripts. Here is a simple example which allows us print a string of our choosing without changing the Lua script, but just by staying in the O3DE Editor.

```lua
local SimpleReflect = 
{
  Properties =
  {
    MyString = {default = "Default message!", description = "The message to print on activation."}
  }
}

function SimpleReflect:OnActivate()
  Debug.Log(self.Properties.MyString)
end

function SimpleReflect:OnDeactivate()
end

return SimpleReflect
```

#### Default settings

![default component](https://i.ibb.co/DLcG73t/defaultreflect.png)

![default message](https://i.ibb.co/5r1rYzR/defaultlog.png)

#### Edited settings

We can now simply change the value in the Editor, and the Lua script will update accordingly.

![edited component](https://i.ibb.co/hRyPG2s/edited-Reflect.png)

![edited message](https://i.ibb.co/DGvSVnf/edited-Log.png)

***

### Updating `RotateConstant` Lua Script