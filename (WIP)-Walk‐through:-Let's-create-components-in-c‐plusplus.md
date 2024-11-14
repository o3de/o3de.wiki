In this document, I create a set of c++ components step by step, and integrate it with O3DE, as a tutorial for others to follow and learn.

This document is not just to give the TLDR bare minimum steps to follow without understanding anything, but instead to guide the person following along with it, with an understanding of how it actually works so that they can make choices for their game and plugins that make sense.

# End Goal
* A C++ component which is 'full featured' enough to give someone the basics of common interaction with the engine and tools
* Somewhat useful component if possible, not a hello world
* Exposed to scripting, ebus, etc.
* Tools and Game component, so that it does something in the editor when not in "Run in editor" CTRL+G mode.

## Background Info: Gems, Components, Modules

Components are the primary way to add new functionality to O3DE.  It doesn't matter if what you're making is a new always-on system (Such as an audio backend or service that is globally available) or a single piece of functionality you want to put on a single entity somewhere in a single level, that functionality ends up being in a component, or at least the life cycle of the system is managed by a component.

The O3DE documentation does go over this here: https://www.docs.o3de.org/docs/user-guide/programming/gems/overview/ but I will try to simplify and summarize:

* O3DE's calls its plugins "Gems".  
* A Gem is defined literally as any folder containing a valid `gem.json` and `CMakeLists.txt` at its root.
  * The `gem.json` file gives it simple properties like its `gem_name`, simple description, author, license, etc.
  * The `CMakeLists.txt` file tells the build system how to use it.  Most of the time, this file recurses into additional `CMakeLists.txt` in subfolders.  It does not have to contain build system instructions to build binaries.  
     * For example, a Gem that only contains art assets and no C++ code might have a very simple `CMakeLists.txt` that just notifies the Asset system that the assets in the gem should be made available to the asset system, and no build system instructions related to compiling C++.
     * On the other hand, a really complicated Gem's `CMakeLists.txt` might specify several static libraries, dynamic libraries (.so or .dll), and even standalone executables, and also how and when the O3DE ecosystem of applications should load them, and which ones should be loaded where.  The architecture of the internals of the Gem and what it contains is up to the author of the Gem.

* To make a project in O3DE you must create a game project using the Project Manager application, or its CLI.
* To O3DE, a game project is any folder containing a valid `project.json` and a `CMakeLists.txt` at its root.
  * The `project.json` file gives it simple properties like its `name`, simple description, author, license, etc.
  * `project.json` also includes a list *by name* of which Gems should be active for this project.
  * `project.json` also includes a list *by relative path* of folders containing additional Gems that are project-specific.

* When you tell a project to build, the build system will search for any matching gems that the project wants, in all the known folders where gems are found, including any that are listed in `project.json`.  When it finds a match, it executes that Gem's `CMakeLists.txt` build script as part of building the project.
* The Gem's `CMakeLists.txt` describes which c++ files (if any) are to be compiled into which libraries (`.dll`, `.so` files), and which libraries should be loaded into which programs that are part of O3DE.  
  * For example, a 'Weather' gem might inform the build system that `Weather.dll` must load into the game runtime, but `Weather.Tools.dll` must load into the Editor and Material Editor instead.

Given the Background Information above, you can understand how this works via the below exercise which is the first step in this walk through:

### Step 1 - Create a new project for this walk-through, and inspect it

You can skip this the first step below if you already have an example project you have created using the Project Manager. 
1. create a project based on the Default Template.  You don't have to build it to follow the next steps, it is enough to just create it.
2. look at that project's `project.json` file

(example below, with `...` ellipsis to skip parts we don't currently care about)

```json
{
    "project_name": "ExampleFlash",
    "version": "1.0.0",
    ...
    "external_subdirectories": [
        "Gem"
    ],
    ...
    "gem_names": [
        "ExampleFlash",
        "Atom",
        "AudioSystem",
        "CameraFramework",
        ...
    ],
    ...
}
```

3. Notice that `project.json` will have a gem in its `gem_names` list **named the same** as the project, `ExampleFlash` in the above snippet.
4. Notice that `project.json` will have a subfolder called 'Gem' listed in `external_subdirectories` - this is the extra folders for the build system to scan for gems that are project specific.  These paths are relative to the project, so `"Gem"` means its talking about the `project folder/Gem` subdirectory.
5. Notice that the project does indeed have a `Gem` subfolder.  That folder has a `gem.json` and a `CMakeLists.txt` in it, which means its a valid Gem.
6. Notice that the `gem.json` in the Gem subfolder gives the gem the same name as the project.

```json
{
    "gem_name": "ExampleFlash",
    ...
}
```

This all means that when building the project, o3de will read `project.json` and add the `Gem` subfolder of the project to the list of all the places it looks for gems.  It will then step through the list of Gems active for the project (`gem_names` property) and try to find each one by name, in all the places it looks for gems.   It will find a Gem with the matching name as expected, so it will activate the `CMakeLists.txt` in that folder as part of the build process.

Note that this gem could have been called anything.  It did not have to be named the same as the project, and it did not have to be in a folder called `Gem`.  

Projects can also contain more than one gem, or even zero gems.

7. Now let's look at the `CMakeLists.txt` for the gem for curiosity's sake.  The important lines are where it declares `targets`.  Targets are how CMake declares things like executables, `dll` or `so` files, or `lib` or `.a` static libraries.  

```cmake
# The ${gem_name}.Private.Object target is an internal target
# It should not be used outside of this CMakeLists.txt
ly_add_target(
    NAME ${gem_name}.Private.Object STATIC
    NAMESPACE Gem
    FILES_CMAKE
        exampleflash_files.cmake
        ${pal_dir}/exampleflash_${PAL_PLATFORM_NAME_LOWERCASE}_files.cmake
    INCLUDE_DIRECTORIES
        PUBLIC
            Include
    BUILD_DEPENDENCIES
        PRIVATE
            AZ::AzGameFramework
            Gem::Atom_AtomBridge.Static
)
```

### Step 2 - 'Architect' your new component
Specifying the basics what you need for your component before you begin can help plan it out.

In our case, I went with a simple component that is theoretically useful and reusable but not particularly complicated - something which has an API, and when triggered, will cause the attached entity to 'flash'.  To be more specific, it will animate a material parameter of the attached entity, when triggered by an EBUS event.

I'll plan for it to take the following parameters
* Color
* Material Parameter Name
* Duration of effect (from activation to it being faded completely)

In order to keep this simple I'm not going to offer options like pulsing/repeating/etc but it would not be hard to do that.

If that was the only effect I wanted, I would not need an editor component.  It doens't technically need to do anything in the editor to function, except offer the above properties.  It can flash in game when triggered.

But, for the purposes of this walkthrough, and for easy tweaking, I want to add a "preview it" option that makes it actually show its effect in the editor.


