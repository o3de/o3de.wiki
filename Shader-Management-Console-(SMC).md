Open 3D Engine (O3DE) includes a tool called Shader Management Console (SMC) that aims to help the user configure and manage a game project's set of shader variants, to find an optimal balance between runtime performance and developer iteration time. This tool and its design is a work in progress. In this document, we'll try to capture the background for SMC, some history, design ideas, and plans for moving forward. It's a mechanism for the community learn what's been done so far and work together to steer toward a solution for the challenging problem of shader variant management.

Overview
--------

One challenge that every large-scale game (and game engine) must address is how to manage shader variants or shader permutations. In order for a renderer to run at peak performance, compiled shaders usually need to be reduced to a minimal set of instructions and resources that are required for each use case. This can result in thousands of unique compiled shader programs, taking hours to compile, adding significant friction to developer workflows. For a thorough discussion of this problem, see [The Shader Permutation Problem - Part 1](https://therealmjp.github.io/posts/shader-permutations-part1/) and [Part 2](https://therealmjp.github.io/posts/shader-permutations-part2/).

One common approach to generating these many compiled shader programs is to use preprocessor flags to disable sections of code at compile time. In this case you either need to compile every possible permutation of these flags, or if there are too many flags you need to know ahead of time which permutations will actually be needed at runtime. If there is some mistake and a permutation is missing at runtime, the application will give incorrect results or maybe even crash. The Atom renderer's shader variant system addresses this with a feature called _shader options_. The shader author can use an option like any other variable to control the flow of code, like using regular _if_ or _switch_ statements. If a value for the shader option is provided at compile time, then the options are replaced by constants and the resulting dead code is eliminated during compilation. Otherwise, the value is provided at runtime through a constant buffer. The game project will still have a collection of multiple shader variants, each with a different combinations of shader option values (or some shader options unspecified at compile time). Each shader will always have a _root_ variant that receives all shader option values at runtime. Therefore the list of shader variants does not have to be exhaustive. If the runtime requests a variant with a combination of shader options that does not exist, a fallback will be used. Because the same values are available from a different source, the final visual result should be the same (but with reduced performance).

Note that simple preprocessor flags are still supported and can be used through a feature called shader supervariants, but that topic is outside the scope of Shader Management Console (at least in its currently imagined form).

The shader variant system provides a lot of flexibility because of the fallback mechanism. A game could fully enumerate every possible shader permutation, or it could solely rely on root variants, or anything in between. In any case, the system needs some way to define the set of shader variants to be compiled for any given shader file. This is done through a .shadervariantlist file, which lists every shader variant that should be compiled, and which shader option values are predefined for each variant. The Shader Management Console is used to author these shader variant list files.

We took this approach for a few reasons:

1.  We assume that in many cases, there will need to be a human in the loop to analyze and massage the set of shader variants that are produced. It's just too complicated of a problem to assume that some automated system will be able to generate an appropriate list of variants. So there must be a data file to capture the user's intent.
2.  The set of shader variants is project-specific, while the shader itself may be located in a common Gem. For example, one project might need 100 variants of StandardPbr's forward pass shader, while another project needs 500 variants.
3.  The shader build pipeline is part of O3DE's Asset Processor (AP), and this carries some design constraints. The AP cannot write files to the source folders, only other tools (like SMC) are allowed to do that. The AP is not designed to scan a bunch of files and correlate inter-dependencies between them (like materials depend on shaders and variants but shaders depend on materials to know which variants are needed), rather there needs to be one main file. (And if we were to make a placeholder main file that just depends on all .material files, then every time you touch a material it would trigger the full shader variant scan).
4.  Using a direct list of variants and options is the simplest approach we could take for a first pass at shader management.

We envision several ways that users may want generate a list of shader variants for a shader. None of these approaches can satisfy every use case, and projects are likely to need more than one of these approaches used together. SMC will be the hub through which all of these processes are run. Although material shaders are the most prominent type of shaders that need to be managed, we need a way to manage variants for other kinds of shaders as well, such as full-screen shaders or compute shaders.

It's important to recognize that the shader management strategy may vary greatly depending on the design of the render pipeline, especially whether the pipeline takes a _deferred_ approach or _forward+_ approach. Permutation management in a forward+ pipeline is more of a challenge because the material code and lighting code coexist in the same shader, so each material's permutation space is much larger. In a deferred pipeline, where material shaders and lighting shaders are separate, all the permutation spaces are smaller and it may be possible to just fully enumerate all possible shader variants. One of the core tenets of the Atom renderer is to be customizable, data driven, and flexible enough to support any kind of render pipeline you design (also a work in progress, see [https://github.com/o3de/sig-graphics-audio/blob/main/rfcs/rfc-prs-20210913-1.md](https://github.com/o3de/sig-graphics-audio/blob/main/rfcs/rfc-prs-20210913-1.md)), so it's important to consider a wide range of possible shader management use cases.

1.  For any given shader, manually define a list of each shader variant and its shader option values. (This is especially useful for small numbers of shader options, or for testing and debugging the variant system).
2.  For any given shader, enumerate the full set of all possible shader option permutations. (Again, this is useful for small numbers of shader options).
3.  Scan a project to find every material and inspect its property values to determine the combination of shader options it requires. Generate a list of all shader variants used by all materials. (Note that this does not account for system-level shader options that could be set at runtime, like adjusting performance levels).
4.  Write a script to customize the material-scan above, to skip folders, filter out some options, fully enumerate some options, etc. (This could address those system-level shader options also mentioned above).
5.  Collect metrics at runtime about what shader variants are requested and how often, and then SMC can use that data to tune the shader variant list, either adding missing variants or pruning less-used variants.
6.  For any given shader, use a dependency graph to define the relationship between shader options, so the tools can skip impossible or unnecessary permutations.

Shader Variant List File Details
--------------------------------

Here is an example .shadervariantlist file. After referencing the relevant .shader file, it simply lists the prescribed shader variants. Each variant has a list of shader option values that are defined at compile time, and baked into the compiled shader bytecode. Any shader options that are not assigned a value here, will be set dynamically at runtime through a constant buffer.

The StableId is a unique number assigned to each shader variant. This value is necessary for the AP to maintain consistent references to each shader variant. They do not need to be sequential, there may be gaps, and removing a shader variant should not shift the IDs of the other variants.

It should be noted that the .shadervariantlist file can only be stored in two specific locations, in order to be found at runtime. Normally an asset dependency would lead the runtime to the right file location, but in this case the .shader file doesn't have a direct reference to the .shadervariantlist file because it could appear in the user's project folder. So in order for the runtime to be able to find the shader variant list, it has to appear in a specific path. It can either be in the same folder as the .shader file, or it can be in a specific path under the user's project folder: if the shader is {SomeGem}/Assets/Ocean/Shaders/ComputeWaves.shader then the shader variant list must be in {MyProject}/ShaderVariants/Ocean/Shaders/ComputeWaves.shadervariantlist.

```
{
    "Shader": "Materials/Types/StandardPBR_ForwardPass.shader",
    "Variants": [
        {
            "StableId": 3,
            "Options": {
                "o_directional_shadow_filtering_method": "ShadowFilterMethod::None",
                "o_parallax_feature_enabled": "false"
            }
        },
        {
            "StableId": 5,
            "Options": {
                "o_directional_shadow_filtering_method": "ShadowFilterMethod::Pcf",
                "o_parallax_feature_enabled": "false"
            }
        }
    ]
}
```
  

Original Prototype
------------------

The first version of SMC gave the bare minimum of functionality to quickly generate a best-effort .shadervariantlist file. The core functionality was centered around a python script that would scan all the materials in a project and automatically generated a .shadervariantlist based on the results. This covered use cases 3 and 4 above. It would also display the variants and options in a read-only table. This allowed users to quickly get a list that was pretty close to the runtime needs of the project, and since it was a script, the user could duplicate and customize that script if they needed something special.


<img src="https://user-images.githubusercontent.com/55155825/180095971-1fca3c2a-733f-4961-8463-afdec9588688.png" width="50%">
<br><br>
<img src="https://user-images.githubusercontent.com/55155825/180095987-c21c6443-08ba-4836-89a5-86e131589169.png" width="50%"> 
<br><br>
<img src="https://user-images.githubusercontent.com/55155825/180096004-670331e5-57ca-4d07-837e-4f548f14300d.png" width="50%">


Note there is also a preliminary shader metrics collection system for gathering usage statistics at runtime. This project was put on hold due to time constraints, and it was disabled to avoid performance impact since it was not sufficiently optimized at the time. See [https://github.com/o3de/o3de/blob/development/Gems/Atom/RPI/Code/Include/Atom/RPI.Public/Shader/Metrics/ShaderMetricsSystem.h](https://github.com/o3de/o3de/blob/development/Gems/Atom/RPI/Code/Include/Atom/RPI.Public/Shader/Metrics/ShaderMetricsSystem.h)

What's implemented now
----------------------

Quite a bit of work has gone into the underlying UI systems to share a common robust framework between Shader Management Console, Material Editor, and the new Material Canvas. This ensures a consistent UI experience, integration with core O3DE systems, and a clear path forward for general tooling improvements.

The table of variants and options can be edited now, with undo/redo, but needs some improvement to be a smooth experience.

Somewhere along the way, the original python script workflow was somewhat lost, the material scan was moved into C++, and it's run automatically whenever you open a .shader file. Consequently it's unclear what's going on when you open a .shader file, and there is no way to customize the scan. We'll need to improve this.

![image](https://user-images.githubusercontent.com/55155825/180096040-78e86b0b-6421-42d0-a8a4-633eb9be37ec.png)

Near-term goals
---------------

We need to get the Shader Management Console to a reasonable MVP (Minimum Viable Product) state. It's somewhat open for discussion what exactly MVP would look like, and we can certainly iterate on this plan as we gather experience, but for now let's consider MVP to mean the following...

1.  Users can auto-populate the shader variant list for a material shader by scanning all materials in the project.
    1.  Move this process back to a python script, it's currently implemented in C++. (Note that the asset scan should use the asset system's product dependencies to find all downstream materials; this will allow it to pick up indirect references like .fbx files that produce .material files. This should already be the case, this is the way it was done in the original prototype, but it might have changed during the move to C++).
    2.  Make sure this process is performant. At one time, the process of scanning and loading the materials also ended up loading the textures which wasted a lot of time. (ATOM-15074)
    3.  Do not automatically do this process when a .shader file is opened. Instead, prompt the user with a list of available Shader Actions:
        1.  If a corresponding .shadervariantlist already exists, they could opt to open that file.
        2.  The user may opt to run one of the available python scripts.
    4.  The same Shader Actions could also show up in the asset browser's context menu.
2.  Users can duplicate and customize their own script for doing the above material scan.
    1.  We'll need some mechanism for registering new scripts so they show up in the Shader Actions list. (For inspiration, look at Material Editor's approach to finding model presets and lighting presets).
3.  Users can auto-populate a shader variant list by fully enumerating a shader's options.
    1.  Make another python script that, given a shader, will generate a shader variant for every possible combination of options. (This should be pretty simple since we will already have the script from above for doing a material scan, which has the same inputs and outputs.)
    2.  The script should warn the user if the permutation count would be really high.
4.  Users can manually add, remove, and edit variants. Basic editing is supported but some improvements are needed in this area.
    1.  Fix the row numbers to display StableID value instead of index values.
    2.  Transpose the table, so that Option names are on the left and StableIDs along the top. This will make better use of the space.
    3.  Undo/redo is slow (tested with StandardPbr\_ForwardPass.shader).
    4.  Add and remove rows.
    5.  We need to handle duplicate rows in some way, highlight them, have an option to remove the duplicate.
5.  Users can save the .shadervariantlist to either the original .shader location or to their game project folder (in the predetermined location described in Shader Variant List File Details above).
    1.  Change Save As to only give the user the two valid options.
    2.  Remove Save As Child, it doesn't make sense for variant lists.
    3.  We need to improve the build pipeline to minimize rebuilds. Currently if you change the shader option value for one shader variant, the AP will recompile every shader variant in the list.
6.  Users can inspect which shader variant is being used in the runtime. This isn't actually part of the Shader Management Console but is worth mentioning here. This is needed for debugging the shader variant system and the user's shader variant list configuration.
    1.  The tool can be used in O3DE Editor, Material Editor, and Material Canvas.
    2.  Show the list of all shaders in the material, and indicate which ones are active.
    3.  For each active shader, show the shader option values that were requested, and which shader options are baked in the active variant.
    4.  (Note we already have something like this in AtomSampleViewer, but it is implemented in ImGui and we'll need it to use O3DE's QT system)  
        ![image](https://user-images.githubusercontent.com/55155825/180096076-7cbc1dd2-7757-42b6-a84e-a7c8fae25f82.png)

Long-term goals and ideas
-------------------------

One aspect of the shader variant fallback mechanism is that the shader variants are logically organized into a tree. At runtime, if a requested shader variant doesn't exist, this tree is used to fall back to a close match that has as many high-priority shader options pre-baked as possible, rather than immediately going to the root variant. We could organize the shader variant list display into a tree that corresponds to this fallback tree. Since the tree is organized according to the relative priority of each shader option, this could give a helpful way of visualizing the data. We could then give users a way to prune entire subtrees of low-priority shader options. Imagine they right-click on a node, select Always-Prune, and now that subtree will never show up again in the list, even if some automated process tries to add it again.

Make the SMC and variant list file record the user's manual edits, so they can permanently exclude/include certain variants and preserve this setting even if they re-run an auto-populate script. (ATOM-5417)

There is a lot we could explore in the area of collecting shader metrics at runtime. As mentioned above, there is already some beginnings of a metrics system that collects data about which variants are being requested. A lot more thought needs to be put into how we should collect this data, where to store it (so the whole game team can contribute to a single metrics database), how to correlate it with the shader source files, how to clear out old stale data, and how to apply it using Shader Management Console. (ATOM-5421)

Jeremy has presented an idea for a dependency graph to define the relationship between shader options, so the tools can skip impossible or unnecessary permutations. This would be especially helpful for cases where the user is trying to fully-enumerate a permutation space, and would like to reduce that space to only valid combinations of shader options.

It would be great if we could come up with a more direct solution to the fact that some material shader options are changed at runtime, making the material-scan process ineffective for those options. With the above features, a game team could customize the material-scan to enumerate the relevant system-level options. Or using the shader option dependency graph you might be able to fully enumerate the permutation space. I wonder if there are other solutions to be found here.

The .shadervariantlist file doesn't necessarily need to specify just a literal flat list of shader variants. This file could turn into a generalized configuration file for shader variant generation that does some more complex things through the AP. One example would be defining a shader option dependency graph as described above. Another example: for any given option, instead of specifying the actual value there could be an "$all" value that causes the AP generate variants for every permutation of whichever options that use the _all_ setting.

It would be nice if Shader Management Console would expose statistics about each shader variant's compilation like how long it took to compile, how many dynamic branches are found (something the AP already reports), and static analysis of VGPR pressure (something we've talked about adding in general).

We need to think about what to do with large shader variant lists when a shader adds, removes, or renames a shader option. If a new shader option is added, SMC could prompt to either fill them in with the default value or unspecified value. If a shader option is removed, SMC should notify the user and remove any duplicates. Things like that. Or we could model it after the material type version update system with some update steps in the .shader file. (ATOM-5419)

Alternatives
------------

One major caveat here is that we're working on Material Canvas. On the one hand, this only amplifies the need for shader variant management as users will have new tools to easily add lots more material shaders. On the other hand, it's possible that Material Canvas designs will impact shader and material systems dramatically, so that the above SMC designs end up needing significant revision. For example, suppose that Material Canvas ends up removing the ability for material properties to set shader options, and the only shader options that exist are at the lighting/system level.