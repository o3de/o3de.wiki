This page outlines basic information about a DCC-Agnostic Python Framework (as a Gem) known as the DccScriptingInterface (aka DCCsi)

The DCCsi is located in a location similar to the following:
    C:\Depot\o3de-engine\Gems\AtomLyIntegration\TechnicalArt\DccScriptingInterface

The DCCsi is related to multiple light-weight integrations for DCC applications and their Python APIs/SDKs.

# Introduction

The DCCsi is a 'Digital Content Creation' (DCC) independent solution for working with O3DE Atom assets such as meshes, materials and textures. In Atom, we are providing a Python driven arbitrary data layer for technical artists to create multi-point pipelines and workflow tools that provide inter-op between O3DE editors and multiple DCC applications, as well as a framework for standalone or embedded utils and tools (Qt\PySide2.) We intend to provide sample DCC module templates, for instance theoretically a 'Substance Builder' (API and tools for materials, which would use the Substance Automation Toolkit 'SAT' python API to gen Atom materials.)

Providing this framework promotes and assists with the creation of custom tools and pipeline processes for content creators. The framework intends to support many DCC tools and their source files like Substance .sbsar (materials) and Maya for mesh/scene intermediate formats such as FBX and glTF.

## Brief
Why the name 'DCC Scripting Interface'?  Atom calls a lot of their APIs an 'Interface', and we are collaborating with other initiatives in O3dE such as the 'Python Editor Bindings' (editor scripting initiative) to flesh out some initial use-cases and prototyping using DDC tools like Maya (for modeling), and Substance (materials), and Python to prototype a full-fledged material authoring workflow. So 'DCC Tools' + 'Python Scripting' + 'Atom Interface'.

### Goals
We intend to develop the DCCsi with goals similar to the following:

* An out-of-box, shared development environment for technical artists, oriented to working with Python across a number of DCC tools.
Leverage the existing python ecosystem for technical art.
* Use DCC apps like Blender, Maya or Substance in the Python driven VFX and Games ecosystem, to 'extend O3DE', and unlock its potential for content creators, and the Technical Artists that service them.
* Show how to deepen 'DCC Tool Integrations' by building custom solutions and workflows utilizing extensibility like the 'Substance Automation Toolkit' (A python based ASK and APIs for working with substance files.)
* Full material and workflow validation for 'PBR Rendering', and 'End-to-End Substance Workflow', and WYSIWYG 'Synced Look Development' across the tool chain.

### Tenets
* Interoperability - Design modules to work together efficiently and intuitively.
* Encapsulation - Define a module in terms of its essential features and interface to other components, to facilitate logical layered design and easy maintenance.
* Extensibility - Design the tool set to be easily extensible with new functionality and new tools. Individual pieces should have a generic communication mechanism to allow newly written tools to slot cleanly and transparently into the tool chain.

***

(More to come)
