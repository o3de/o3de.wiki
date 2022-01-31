The fix for https://github.com/o3de/o3de/issues/7125 will be an impactful change.
https://github.com/o3de/o3de/pull/7221

# What is changing, and Why
Currently, O3DE shaders are flipping per-vertex bitangents based on the sign of the w component of the per-vertex tangent. This is a common technique for re-constructing bitangents using the cross product of the normal and the tangent. There are two directions the resulting bitangent can face that are both orthogonal to the normal and tangent, and we need a way to pick which one.

However, the default shaders for O3DE such as StandardPbr do not construct bitangents on the fly in the shader. They use a full tangent basis for each vertex with both tangents and bitangents. Since they are not being re-constructed, the bitangents should be presumed to be facing the correct direction already, and do not need to be flipped. This is a bug that can be worked around in content by inverting the normal map Y in the material, or by importing a custom tangent basis from the source scene file instead of generating it with the MikkT library. However, there are cases (in particular, models with mirrored uvs), where some vertices have a positive tangent.w and some have a negative tangent.w. These cannot be worked around by simply flipping the Y on the normal. Unfortunately, fixing this bug will impact existing content. This document describes how to determine what content will be impacted, and how to go about correcting things if they were working before, but are now incorrect after the bug fix.

# New Tools for Debugging
## Data Driven Default Tangent Generation Setting
The default method for generating tangents was, and still remains, to import whatever tangents are in the source scene file and use those. If a normal map was baked specifically for this model using those tangents/bitangents, we want to keep them. However, if your pipeline revolves around baking normal maps using a tool that uses the MikkT library instead of using tangents/bitangents from the model, such as Substance Painter, then you may want your default to be generating the tangents/bitangents during O3DE asset processing using the MittkT library. You can now make this change on a per-project basis using a .setreg file.
> {
>
>     "O3DE":
>     {
>         "SceneAPI":
>         {
>             "TangentGenerateComponent":
>             {
>                 "DefaultGenerationMethod": "MikkT",
>             }
>         }
>     }
> }

This value can be changed in any .setreg file for your project. But if you want to keep your settings in a file that matches the O3DE default settings, name it sceneassetimporter.setreg and put it in your project's Registry folder so that it can easily be compared to o3de/Registry/sceneassetimporter.setreg.

Any scene settings made for an individual scene via the UI will continue to take precedent over the default.
## DebugVertexStreams.material
There is a new material called DebugVertexStreams.material, which can be used to display various per-vertex data for a model. You can create as many materials as you like using the new DebugVertexStreams.materialtype, but when it comes to debugging an entire level of objects, it can be helpful to just use one, apply it to everything in the level, and modify it in the material editor to change what is visualized in the level.
### General Settings
**Display Vertex Stream**

This setting lets you choose which vertex data you want to visualize. The visualization will display the interpolated results across the entire triangle.
Normals, Tangents, and Bitangents:
* These are normalized, then scaled to a 0-1 range. They are displayed in world-space. The corresponding colors, based on the direction along the primary axes, are as follows:
* +x Light Coral
* [[https://github.com/o3de/o3de/blob/25878f9487f8f562a8fa7e2ebb7a437cd44a3002/Gems/Atom/RPI/Assets/Textures/Defaults/Missing.png|alt=Light Coral]]
* -x Teal
* <image>
* +y Bright Green
* <image>
* -y Dark Magenta
* <image>
* +z Medium Slate Blue
* <image>
* -z Olive
* <image>

UVs:
* UVs are displayed with u for red, and v for green. It assumes a tiled visualization, where any value greater than 1 wraps back around to 0

TangentW
* This displays red if the tangent.w value is positive, and green if the tangent.w value is negative.

**ReconstructionMethod**

This setting lets you choose between a couple of different options for reconstructing per-vertex data in the shader instead of using the vertex data directly from the model

* UseVertexData- read the values directly from the model
* UseSurfaceGradient- use the surface gradient technique to re-construct the tangent and bitangent in the pixel shader, ignoring the tangents/bitangents from the model entirely. This setting only applies to tangents and bitangents
* ReconstructBitangent- use the cross product of the normal and tangent to reconstruct the bitangent, and use the w component of the tangent to flip the bitangent. This setting only applies to bitangents.

## assign_material_to_all_entities.py
There is also a new script that, when executed within the editor, will assign a material that is hard-coded in the script (DebugVertexStreams.material by default) to every mesh and actor component in a level. If the entity does not already have a material component, it will add one. This is a destructive change, and should not be performed on levels that are not in source control. There is no easy way to undo this change, without reverting the level. We know that it would be better to have debug visualization that can just be toggled on or off, but that is a feature that will take a little more time to develop, and this is a quick an easy way to apply any arbitrary material to all the entities in a level.

To run the script:

1. Open the level you wish to debug in the O3DE editor
1. Open the Tools->Other→Python Scripts window
1. Navigate to o3de/Gems/AtomLyIntegration/CommonFeatures/Editor/Scripts/Materials/assign_material_to_all_entities
1. Execute the script

<image>

Out of the box, this will assign DebugVertexStreams.material to all entities with mesh and actor components in the currently open level. The script itself can be modified to hard-code a different material to assign, and it can be re-run without needing to rebuild or restart the editor.

# Step 1: Identifying Impacted Models
There are two ways to go about identifying which models are impacted by this change.
## Using the Asset Processor
Note: if you plan to change the default tangent generation method for your project using the new settings registry setting, you'll need to visually debug anything using the default setting instead of a tangent generation rule anyways, so knowing what was impacted by the bitangent flip won't really help and you should probably skip to the DebugVertexStreams approach.

Add a new .setreg file to your project's Registry folder, or modify and existing one. If you want to mirror the name that is used for the default O3DE engine level settings to make it easier to diff and see how your project compares to O3DE's out of the box settings, you can name it sceneassetimporter.setreg.
> {
>
>     "O3DE":
>     {
>         "SceneAPI":
>         {
>             "TangentGenerateComponent":
>             {
>                 "DebugBitangentFlip": true
>             }
>         }
>     }
> }

After changing this setting, you will need to modify the serializeContext version number in TangentGenerateComponent.cpp and rebuild the engine to force all scene files to re-process. Alternatively, you can delete your cache, but that will re-process all files including textures. Deleting your .azmodel files and doing a full scan in the Asset Processor should also force the scene files to re-process.

With the DebugBitangentFlip setting enabled, any fbx that results in a positive tangent.w value will have an error "Tangent w is positive for at least one vertex in the mesh..." and fail to process. This means that prior to the fix for GHI-7125, the bitangent on this fbx was being flipped for at least some of the vertices, and it will no longer be flipped after the change, so it will be impacted. Ideally, this should lead to more correct lighting, but if the content was created in a way to compensate for the flipping (for example, using the flip-y setting for the normal map on the material in StandardPBR), then whatever was done to compensate will now have the opposite of the desired effect.

At this point, you'll know that all your scenes that failed to process will need to be validated against this bitangent change, and you can move on to step 2 with a list of assets to verify.

## Using DebugVertexStreams.material
Use the assign_material_to_all_entities.py script to assign DebugVertexStreams.material to all entities in the level. Open the DebugVertexStreams.material in the material editor. By default, it will be displaying the vertex normals. Modify the Display Vertex Stream setting to display TangentW.

<image>

Anything in green will not be impacted by the fix for GHI-7125. If it is green, it has a negative value for tangent.w. Negative values are a no-op prior to the GHI-7125 fix, and they will continue to be a no-op afterwards.

Anything in red will have its bitangent flipped from the current behavior. This could be correcting an existing lighting issue, in particular if the model has mirrored uvs. That's the reason for this change to begin with. But if a material was made to work around the issue, for example by using the flip-y setting on the normal map, that workaround will no longer be necessary, but the material will need to be updated.


In later steps, you may be comparing the bitangents from before/after the change. It is recommended you add and save a camera to your level and set a consistent resolution/aspect ratio in your editor viewport so that you can ensure these screenshots happen from the same angle for easier comparison.


An example from a 'Loft' scene we have internally at Amazon:

Angle1

<image>

Angle2

<image>

Green means go - these objects will not be impacted. Red objects will have their bitangents flipped from what was used before. And some objects will even have some green and some red within the same model. Now that you know what is going to be impacted, you can proceed to validating the change.

# Step 2: Validating Impacted Models
## Checking a Scene that was previously validated
If the content you are working with has already been evaluated and deemed to be correct, then all you are looking for is to verify that the bitangents remain the same before and after GHI-7125. In this case, you may be able to change the import settings for your models to make them work correctly.

Let's use the loft example again.
1. Revert ConstructTBN in TangentSpace.azsli to the original behavior.
  a. It should look like this (the old way of handling bitangents)

> //! Utility function for vertex shaders to transform vertex tangent, bitangent, and normal vectors into world space based on MikkT conventions.
>
> void ConstructTBN(float3 vertexNormal, float4 vertexTangent, float3 vertexBitangent, float4x4 localToWorld, float3x3 localToWorldInverseTranspose, out float3 normalWS, out float3 tangentWS, out float3 bitangentWS)
>
> {
>
>   normalWS = normalize(mul(localToWorldInverseTranspose, vertexNormal));
>
>   tangentWS = normalize(mul(localToWorld, float4(vertexTangent.xyz, 0)).xyz);
>
>   float bitangentSign = -vertexTangent.w;
>
>   bitangentWS = normalize(mul(localToWorld, float4(vertexBitangent, 0)).xyz) * bitangentSign;
>
> }


2. Let the shaders process. Since many shaders depend on this file, it might take a few minutes.
3. Apply the DebugVertexShader.material to every object in the scene
4. Modify the "Display Vertex Stream" setting in DebugVertexShader.material in the material editor to display the Bitangents, and save the material.
5. Switch back to the editor, and take a screenshot of your Bitangents.
6. To be thorough, you should also take a screenshot of your Tangents as well using the "Display Vertex Stream" setting in DebugVertexShader.material, in case changing your import settings preserves your bitangents but flips your tangents.
7. Revert your local change to ConstructTBN so that it follows the new behavior, and let the shaders process.
  a. It should look like this
> //! Utility function for vertex shaders to transform vertex tangent, bitangent, and normal vectors into world space.
>
> void ConstructTBN(float3 vertexNormal, float4 vertexTangent, float3 vertexBitangent, float4x4 localToWorld, float3x3 localToWorldInverseTranspose, out float3 normalWS, out float3 tangentWS, out float3 bitangentWS)
>
> {
>
>     normalWS = normalize(mul(localToWorldInverseTranspose, vertexNormal));
>
>     tangentWS = normalize(mul(localToWorld, float4(vertexTangent.xyz, 0)).xyz);
>
>     bitangentWS = normalize(mul(localToWorld, float4(vertexBitangent, 0)).xyz);
>
> }
8. Make any changes you want to your asset import settings, such as modifying the Tangent rule on individual fbx files, or changing the default tangent generation method from "FromSourceScene" to "MikkT"
9. Repeat steps 4-6 to get after images.

Now, you have a 'before' and 'after' image of your tangents/bitangents.

Here, using the 'Loft' as an example, we are showing bitangents only for brevity

Angle1, Before/After - no changes to the import pipeline.

<image><image>

Angle2 Before/After

<image><image>

Without changing the import pipeline settings, we can see that there are a lot of bitangents that are different after the change. This is expected given the red/green image above, and is just another way of visualizing what was impacted by the change.

There are many objects that now mis-match the original behavior, not just one or two to be spot fixed. And we are assuming that in most/all cases the original behavior was 'correct' because these assets have been validated. So let's try modifying the default import settings to use MikkT instead of FromSourceScene (see "Data Driven Default Tangent Generation Setting" above), and then take the after images again.


Angle1 Before/After - using MikkT as the new default

<image><image>

Angle2 Before/After

<image><image>

We can see that most of the assets have been corrected back to their original bitangent orientation after switching to using MikkT as default. There are a few exceptions, such as the bottom of the office chair (Angle1), the side of the couch (Angle2), and the walls, doorframes, and countertop (Both angles, which all happen to be part of the same .fbx file).

Assuming that we have confirmed the tangents also remain unchanged after switching to MikkT as our default, we can move on to validating the individual assets.

## Validating Individual Assets
If we take the walls in this 'Loft' scene as an example, we can add it to a mesh component in an otherwise empty level with no lights, and add a single point (sphere) light component to verify the lighting looks 'correct'. This is an image from before the bitangent flipping shader fix or the change to using MikkT as the default tangent generation method from this project.

<image>

As we can see, with a normal map this noisy, it can be difficult to identify if the dark pixels are shadows facing away from the light (as we desire) or facing toward the light, even when zooming in.

<image>

Using DebugVertexStreams.material and looking at the bitangents, we can see that originally, they were pointing in opposite directions (olive for negative z, medium slate blue for positive z)

<image>

Looking at the UVs, we can see the U (red) is mirrored, going from 1-0 (bright to dark) left to right  on one wall, but right to left on the other. V (green) is going from 1-0 in the negative z direction, down the wall, on both walls (and also, there may be a scaling issue with the uvs if we expect the tiling on both walls to match).


This is exactly why this change to the shader is being made - to fix mirrored uvs.

<image>

If we create another material that uses a normal map that is easier to visualize, we can see that the original results are incorrect (and they will be, no matter how we try to change our fbx import or material settings). One wall will always have shadows on the wrong side.

<image>

In this case, the new changes to ConstructTBN are correcting the lighting. We can view the asset with the new change, and see that the lighting is now correct. Even though our before/after tangents are different, we now know that was the desired result, and can move on to validating our next asset.

# Conclusions
Of course, there are many ways to debug and validate content. These are only suggestions. If you have alternate approaches that you find work better for you and your team, please share them with the community so that others can learn from your experience. Additionally, we should be working as a community to create automated tests that validate these different import and lighting scenarios, so that these types of impactful changes don't occur when teams are late in production and have already been working around the import pipeline.
