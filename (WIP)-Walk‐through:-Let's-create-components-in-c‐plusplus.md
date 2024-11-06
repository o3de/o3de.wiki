In this document, I create a set of c++ components step by step, and integrate it with O3DE, as a tutorial for others to follow and learn.

This document is not just to give the TLDR bare minimum steps to follow without understanding anything, but instead to guide the person following along with it, with an understanding of how it actually works so that they can make choices for their game and plugins that make sense.

## End Goal
* A C++ component which is 'full featured' enough to give someone the basics of common interaction with the engine and tools
* Somewhat useful component if possible, not a hello world
* Exposed to scripting, ebus, etc.
* Tools and Game component that does something in the editor when not in "Run in editor" mode.

## Background information before we begin

Components are the primary way to add new functionality to O3DE.  It doesn't matter if what you're making is a new always-on system (Such as an audio backend or service that is globally available) or a single piece of functionality you want to put on a single entity somewhere in a single level, it always starts with a component.   

The O3DE documentation does go over this here: https://www.docs.o3de.org/docs/user-guide/programming/gems/overview/ but I will try to simplify and summarize:

* O3DE's plugin system is driven by "Gems".  A Gem is a plugin for O3DE.  A gem is defined literally as any folder containing a `gem.json` at its root (which gives it a `name` among other properties), as well as `CMakeLists.txt` which declares its contents via the CMake language.
* Each game project (such as the ones you create by clicking 'create project' in the project manager) has a list of which Gems are active for that project, in its root `project.json` file, as well as an optional list of additional directories to scan for Gems in.  Only when building that project, does O3DE look in those extra project-specific folders.  When you are using the Project Manager GUI to activate / deactivate Gems, the Project Manager GUI is modifying `project.json` on your behalf.
* A single Gem can contain multiple individual binary modules (that is, `.dll` files, `.so` on linux) meant for different parts of O3DE.  For example, a hypothetical 'Weather' simulation Gem might contain a module meant only for the Editor, which adds components to visualize clouds, so that you can click on them and drag them around while in edit mode... and that same Gem might contain a *different* dynamic library meant for only for the game runtime which simulates cloud evolution as the game runs, but does not contain any 'edit' stuff like draggable gizmos, to keep the runtime small and lean.  The `CMakeLists.txt` file controls what different modules are inside the Gem, what they are called, and which tools load which ones.  The project only decides whether to turn on or off a Gem.  When the Gem is active for a project, the project will follow the instructions in the gem's CMakeLists.txt to make sure the appropriate modules are loaded into the appropriate tools.
* The actual internal architecture of a gem (in terms of static libraries that share code, APIs, how many modules there are for different tools, etc.) are all up to the person implementing that gem, and can be whatever achieves their goals, but following existing patterns (Like all of the Gems inside the engine/Gems folder) is probably recommended.  
* Each game project `project.json` file also lists any optional additional directories to search for Gems (which are in addition to the Gems that are in the engine, as well as any additional hand-registered gem in the global O3DE configuration file, usually in your home folder, in the `.o3de` subfolder.

So to summarize:
* Projects list which Gems are active for them as well as folders to search for more gems specific to the project itself in `project.json`
* Gems declare what modules (.dlls) exist inside them, and which parts of O3DE load each module (for example, do they load in the Editor, the Game Runtime, etc) in their `CMakeLists.txt`
* Component C++ code will be compiled into in one or more of those module in the gem.

## Step 1 - "Design" the component
For the sake of getting into this walk-through quickly, I will place the components inside a project.  
Projects created by the O3DE Project Manager include a project-specific Gem inside their `Gem` folder.  

Given the Background Information above, you can understand how this works via the below exercise which is the first step in this walk through:

1. create a project based on the Default Template.  You don't have to build it to follow the next steps, it is enough to just create it.
2. look at that project's `project.json` file
3. Notice that `project.json` will have a gem in its 'active gems' list **named the same** as the project.
4. Notice that `project.json` will have a subfolder called 'Gem' listed as an additional subdirectory to scan for gems.  These paths are relative to the project, so its talking about the `project folder/Gem` subdirectory.
5. Notice that the project does indeed have a `Gem` subfolder.  That folder has a `gem.json` and a `CMakeLists.txt` in it, which means its a valid Gem.
6. Notice that the `gem.json` in the Gem subfolder gives the gem the same name as the project.

This all means that when building the project, o3de will read `project.json` and add the `Gem` subfolder of the project to the list of all the places it looks for gems.  It will then step through the list of Gems active for the project, and try to find each one by name, in all the places it looks for gems.   It will find a Gem that matches this name in that subfolder, so it will activate the `CMakeLists.txt` in that folder as part of the build process.

Projects can contain more than one gem, or zero gems.  

