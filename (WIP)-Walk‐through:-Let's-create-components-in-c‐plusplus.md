In this document, I create a set of c++ components step by step, and integrate it with O3DE, as a tutorial for others to follow and learn.

This document is not just to give the TLDR bare minimum steps to follow without understanding anything, but instead to guide the person following along with it, with an understanding of how it actually works so that they can make choices for their game and plugins that make sense.

# End Goal
* A C++ component which is 'full featured' enough to give someone the basics of common interaction with the engine and tools
* Somewhat useful component if possible, not a hello world
* Exposed to scripting, ebus, etc.
* Tools and Game component, so that it does something in the editor when not in "Run in editor" CTRL+G mode.

## Background Info: Gems, Components, Modules

Components are the primary way to add new functionality to O3DE.  It doesn't matter if what you're making is a new always-on system (Such as an audio backend or service that is globally available) or a single piece of functionality you want to put on a single entity somewhere in a single level, it always starts with a component.   

The O3DE documentation does go over this here: https://www.docs.o3de.org/docs/user-guide/programming/gems/overview/ but I will try to simplify and summarize:

* O3DE's plugin system is driven by "Gems".  A Gem is a plugin for O3DE.  A gem is defined literally as any folder containing a `gem.json` at its root (which gives it a `gem_name` among other properties), as well as `CMakeLists.txt` which declares its contents via the CMake language.
* Each game project (such as the ones you create by clicking 'create project' in the project manager) has a list of which Gems are active for that project, based on the in its root `project.json` file.  When you are using the Project Manager GUI to activate / deactivate Gems, the Project Manager GUI is modifying `project.json` on your behalf and adding/removing gems from the same list.
* A single Gem can contain multiple individual binary modules (that is, `.dll` files, `.so` on linux) meant for different parts of O3DE.  For example, a hypothetical 'Weather' simulation Gem might contain a module (`.dll`file ) meant only for the Editor, which adds components to visualize clouds, so that you can click on them and drag them around while in edit mode... and that same Gem might contain a *different* module meant only for the game runtime which simulates cloud evolution as the game runs, but does not contain any 'editor' stuff like mouse click, draggable gizmos.  The `CMakeLists.txt` file controls what different modules are inside the Gem, what they are called, and also which executables (Like the Editor, the Server, Game Runtime, AssetProcessor, etc) loads which ones.  
* The `project.json` file only specifies the list of Gems to activate for the project, by name.  When the Gem is active for a project, the project will follow the instructions in the gem's `CMakeLists.txt` to make sure the appropriate modules are loaded into the appropriate tools.
* Each game project `project.json` file also lists any optional additional directories to search for Gems (which are in addition to the Gems that are in the engine, as well as any additional hand-registered gem in the global O3DE configuration file, usually in your home folder, in the `.o3de` subfolder.

So to summarize the above,
* Projects list which Gems are active for them as well as folders to search for more gems specific to the project itself in `project.json`
* Gems declare what modules (`.dlls`) exist inside them in their `CMakeLists.txt` scripts.  The same script files declare which parts of O3DE load each module in the Gem (for example, specifying that `Weather.dll` loads in the game runtime while `Weather.Editor.dll` loads in tools).
* Component C++ code will be compiled into in one or more of those module in the gem.

Given the Background Information above, you can understand how this works via the below exercise which is the first step in this walk through:

### Step 1 - Create a new project for this walk-through, and inspect it

You can skip this the first step below if you already have an example project you have created using the Project Manager. 
1. create a project based on the Default Template.  You don't have to build it to follow the next steps, it is enough to just create it.
2. look at that project's `project.json` file
3. Notice that `project.json` will have a gem in its 'active gems' list **named the same** as the project.
4. Notice that `project.json` will have a subfolder called 'Gem' listed as an additional subdirectory to scan for gems.  These paths are relative to the project, so its talking about the `project folder/Gem` subdirectory.
5. Notice that the project does indeed have a `Gem` subfolder.  That folder has a `gem.json` and a `CMakeLists.txt` in it, which means its a valid Gem.
6. Notice that the `gem.json` in the Gem subfolder gives the gem the same name as the project.

This all means that when building the project, o3de will read `project.json` and add the `Gem` subfolder of the project to the list of all the places it looks for gems.  It will then step through the list of Gems active for the project, and try to find each one by name, in all the places it looks for gems.   It will find a Gem that matches this name in that subfolder, so it will activate the `CMakeLists.txt` in that folder as part of the build process.

Projects can contain more than one gem, or zero gems.  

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


