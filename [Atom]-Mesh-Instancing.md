# Mesh Instancing Support in O3DE
This document details the mesh instancing support in O3DE for 3 different audiences.
- **Content Creators**: covers information you might need if you are creating levels in O3DE.
- **Shader Authors**: covers everything you need to know to author custom shaders that support instancing.
- **Engine Maintainers/Contributors**: covers technical details about the mesh instancing support that will be useful for engine developers in maintaining and improving the instancing support.

## Content Creators
### What can be instanced
Any object that uses the same mesh + material combination can be instanced together in a single draw call, as long as the mesh component does not enable the 'Use Forward Pass IBL' setting. If individual meshes have material overrides that differ from the overrides on another entity, they will not be instanced together, but the other meshes that do use the same materials will still be instanced. 

For example, imagine you have a house model with two material assignment slots, one for the walls and one for the roof. Then imagine you place two entities with the house in the world, both using the same material assigned to the roof, but with different materials assigned to the walls. Even though not all material assignments match, the roofs will still be instanced together in a single draw, while the walls will have separate, unique draw calls.

Using a material proprety override on the material component (or via scripting and the material component bus) will generate a unique material under the hood, causing any mesh with that material to not be instanced. So if you had two houses from the above example, only this time they have the same wall material, but one of them uses the material instance editor in the material component to override the base color, the walls will again end up not being instanced together, even though they are both referring to the same material on disk.

Note: some engines support overriding specific properties such as base color in a way that allows per-instance variation while still using a single draw call. This is not supported in o3de, and to support this you would need to fork and modify the MeshFeatureProcessor to meet your needs.

### Enabling Instancing
There is no manual work needed to identify an object as something that can be instanced - it is all handled under the hood. However, instancing as a whole is disabled by default. It can be enabled via a cvar: r_meshInstancingEnabled = true. Once instancing is enabled, everything goes down the instancing path, even unique objects with unique materials. They will just end up as instanced draw calls with 1 instance. This incurs some overhead, so for scenes that don't use multiple instances it's best to leave r_meshInstancingEnabled off. Eventually this constraint can be relaxed if improvements are made to better handle unique objects alongside instanced objects, but initially you must opt into instancing if you want to use it.

### Prefabs
It is not necessary to use the prefab system in order for something to use instanced draw calls. Any two entities with the same mesh + material combination. However, making multiple instantiations of the same prefab is a convenient way to make sure that any change made to the original prefab is applied to all instances of that prefab so that you don't end up with multiple entities that have slightly different settings making it so they are not instanced together. However, making a property override via the material component (to, for example, change the base color) or via scripting will cause the meshes to not be instanced together, even if that change is made in a prefab such that it applies to all copies of that prefab. A better workflow in this case would be to create a new material in the material editor and apply the change there. If you're looking to leverage the inheritance/override properties of prefabs while authoring materials to override just a few properties, instead you could leverage the material inheritance system. Child materials that have the same parent will not be instanced together, but two copies of the same child material will be.

## Shader Authors
**Supporting Instancing in Shaders**
BasePBR_VertexData.azsli, BasePBR_VertexEval.azsli, and BasePBR_PixelGeometryEval.azsli are a good example of how to support instancing that should be referred to, but the steps are also broken out below.

### Include InstancedTransforms.azsli
To signal that a shader supports mesh instancing, all you must do is add
#include <Atom/Features/InstancedTransforms.azsli>
If you include this file, you should use the GetObjectToWorld* functions in InstancedTransforms.azsli to access the object-to-world transforms instead of ObjectSrg::GetWorldMatrix*. Otherwise, the MeshFeatureProcessor is going to combine all objects that can be instanced into a single draw call with a single ObjectSrg, and they will all share the same transforms if you continue going through the ObjectSrg.

### Define VsSystemValues and VsOutput
The EvaluateVertexGeometry macro now takes a second argument, SV, which is a struct for SystemValues. If you use an existing macro like EvaluateVertexGeometry_BasePBR, then it already supports instancing and you can move on. For a custom EvaluateVertexGeometry function, you can define a custom VsSystemValues struct the same way you can define a custom VsInput struct:
`#ifndef VsSystemValues`
`#define VsSystemValues  VsSystemValues_BasePBR`
`#endif`

`struct VsSystemValues_BasePBR`
`{`
    `uint m_instanceId;`
`};`

If you are using the helper ForwardPassVertexAndPixel.azsli file to author your vertex shader, it will already expect m_instanceId to be a member of that struct. If you author your own vertex shader, you'll need to use SV_InstanceID to get the instanceId, set that value on your SystemValues struct, and then pass that to your EvaluateVertexGeometry function.
`VsOutput VertexShader(VsInput IN, uint instanceId : SV_InstanceID)`
`{`
    `VsSystemValues SV;`
    `SV.m_instanceId = instanceId;`
    `VsOutput OUT = EvaluateVertexGeometry(IN, SV);`
    `return OUT;`
`}`

If your pixel shader uses object-to-world transforms, then it must also get the instanced transforms via GetObjectToWorld*. Pixel Shaders cannot use SV_InstanceID if their corresponding vertex shader already uses it, so you need to pass the instanceId to the pixel shader yourself via the VsOutput struct. So
`uint m_instanceId : SV_InstanceID;`
should be added to your VsOutput struct. And somewhere in your vertex shader (typically inside EvaluateVertexGeometry) you should set 
`OUT.m_instanceId = SV.m_instanceId;`

### Custom ObjectSrg
The GetObjectToWorld* functions in InstancedTransforms.azsli use ObjectSrg::GetWorld* as a fallback for when instancing is supported, but not enabled. If you have a custom ObjectSrg, it must implement all three of those functions or you will get an error in the AssetProcessor when processing the shader. SkinObjectSrg.azsli is an example of this.

**IgnoringInstancing in Shaders**
If you for some reason don't want to support instancing, don't include InstancedTransforms.azsli and you can continue using the ObjectSrg as normal. However, there are some caveats if you want to share any code with the o3de PBR shaders, so in general it's most straightforward to just support instancing.

### Using built-in Depth and Shadowmap shaders
It is common to create a custom material that still uses the default shadowmap and depth shaders that Atom's PBR shaders use (see Gems/AtomContent/TestData/Assets/TestData/Materials/Types/AutoBrick.materialtype as an example). These shaders support instancing and include the InstancedTransforms.azsli file, which includes a root constant that stores the offset to the instance data for an instanced draw call. O3DE has a requirement that all DrawItems in a DrawPacket (e.g., forward pass, depth, shadow, motion vector) share a common root constant layout. So you cannot author your own forward pass shader that does not support instancing and use it in combination with the default Shadowmap and Depth shaders that do. You'll need to either author your own depth shader that doesn't support instancing, or more reasonably update your forward pass shader to support instancing.

### EvaluateVertexGeometry Macro
If you are using the helper ForwardPassVertexAndPixel.azsil file, which defines a vertex shader for you and passes the vertex data to an EvaluateVertexGeometry macro, and you are overriding EvaluateVertexGeometry with your own implementation, you can ignore the second argument that is now passed into EvaluateVertexGeometry:
#define EvaluateVertexGeometry(IN, SV) MyEvaluateVertexGeometryFunction(IN)

## Engine Maintainers/Contributors