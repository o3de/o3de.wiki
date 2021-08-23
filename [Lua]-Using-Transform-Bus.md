### The Transform Component

When you create a new entity, a `Transform` component is automatically added to it, which also be cannot removed. A `Transform` component represents the entity's position in 3D space and also the parent entity it is attached to. In order for your components to communicate with the `Transform` component, you will need to use the `TransformBus`.

### Example Overview

In this example, we will be rotating an entity every frame using the `TickBus` event `OnTick` discussed in the previous chapter. Every frame, our component will communicate with the `Transform` component that exists on the same entity that the Lua script is attached to, by sending a `TransformBus` event called `RotateAroundLocalZ`. In order to better visualize what is happening, a `Mesh` component is also added to the entity.




