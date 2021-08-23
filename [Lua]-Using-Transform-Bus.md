### The Transform Component

When you create a new entity, a `Transform` component is automatically added to it, which also be cannot removed. A `Transform` component represents the entity's position in 3D space and also the parent entity it is attached to. In order for your components to communicate with the `Transform` component, you will need to use the `TransformBus`.

***

### Example Overview

In this example, we will be rotating an entity every frame using the `TickBus` event `OnTick` discussed in the previous chapter. Every frame, our component will communicate with the `Transform` component that exists on the same entity that the Lua script is attached to, by sending a `TransformBus` event called `RotateAroundLocalZ`. In order to better visualize what is happening, a `Mesh` component is also added to the entity.

![example overview](https://s9.gifyu.com/images/example1.gif)

1. Connect to `TickBus` notification events
2. Implement the `OnTick` event to receive notifications about when a new frame has occured
3. Every frame, we use the `TransformBus` to send an event called `RotateAroundLocalZ` addressed to the same entity this Lua script is on
4. To get the address of the entity this Lua script is on, we use `self.entityId` which is a special value provided to us

***

### Lua Script Implementation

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
  TransformBus.Event.RotateAroundLocalZ(self.entityId, deltaTime)
end

return ConstantRotate
```


