TL;DR gems can have their own pass templates mappings which contains their own pass templates but they also response to load them; gems could create a python script using Atom.Pass library to make modifications to main (default) render pipeline.

# Load Pass Template Mappings

The Pass System need to have pass template data for a specified pass template name to create a pass from the pass template. The names to pass template assets mapping information is from loading a pass template mappings asset (azasset).

For gems which have their own pass template assets, they could create their own pass template mappings file(s). And they should be responded to load these files.

The pass template mappings files should be loaded before the RenderPipelines which may use their pass templates are created. To load the pass template mappings at earliest time when it's possible, a RPI::PassSystemInterface::OnReadyLoadTemplatesEvent::Handler can be added to the gem's system component.

For example, the Atom Feature Common gem adds a  m_loadTemplatesHandler in its CommonSystemComponent.
```
// Gems\Atom\Feature\Common\Code\Source\CommonSystemComponent.h
RPI::PassSystemInterface::OnReadyLoadTemplatesEvent::Handler m_loadTemplatesHandler;

// Gems\Atom\Feature\Common\Code\Source\CommonSystemComponent.cpp
// setup handler for load pass template mappings
m_loadTemplatesHandler = RPI::PassSystemInterface::OnReadyLoadTemplatesEvent::Handler([this]() { this->LoadPassTemplateMappings(); });
RPI::PassSystemInterface::Get()->ConnectEvent(m_loadTemplatesHandler);

void CommonSystemComponent::LoadPassTemplateMappings()
{
   const char* passTemplatesFile = "Passes/PassTemplates.azasset";
   RPI::PassSystemInterface::Get()->LoadPassTemplateMappings(passTemplatesFile);
}


// In your gem system component ::Deactivate method add the disconnect call
m_loadTemplatesHandler.Disconnect()
```

# Naming

There is no restriction with pass template mappings file as long as it's *.azasset file. Gems may want to use unique prefix or sub-folder for the file to avoid it's overridden by the file from other gems. For example, the AtomSampleViewer project has a pass template mappings file at Assets/Passes/ASV/PassTemplates.azasset while the Atom Common Feature gem has a pass template mappings file at Assets/Passes/PassTemplates.azasset. 

Another potential naming conflict gems should avoid is the pass template naming conflict. Since the pass system is loading all pass template mappings files to one mapping (for faster search and simpler management) each gem may want to use unique names for their pass templates. Using a prefix might always be a good idea to name those templates. The pass system will report warnings duplicate named templates and only use the first loaded template with same name.
# Number of Mappings files

There is no limitation on how many pass template mappings files can one gem have since the gem has full control on how to load those mappings.

This means gem may create different pass template mappings for different platform and only load the mappings for current platform if there is some complicated use case.

# Gems Require Render Pipeline Change

Some gems may need to add and modify the main(default) render pipeline which is defined in Atom common feature gem. But it would be difficult to merge changes from two (or more) different gems into the final render pipeline used by the game project. It usually requires people know those changes from all the gems.

The solution Atom suggests is to have each gem creates a python script when will be run when the gem is enabled. When run the script, it would automatically apply the changes this gem need to the passes main render pipeline use.

This script should be located in the gem and written by gem owner who knows the best on how to apply changes properly.

Atom RPI would provide a helper library which provide functions to make modifications to pass assets.

For example, the PopcornFx gem's enable python script may look like this which insert a distortion pass after transparent pass and update all the passes which use transparent pass' output attachment to use the distortion pass' output attachment. 
```
import os

from atom_rpi_tools.pass_data import PassTemplate
import atom_rpi_tools.utils as utils

# Run this script from project's folder when enable this gem
# Commond line: %engineFolder/python/python.cmd %engineFolder\Gems\Atom\Feature\Scripts\MergePipeline.py

# Folder of this py file
dir_name = os.path.dirname(os.path.realpath(__file__))
engine_path = os.getcwd()

# project path
project_path = os.path.join(engine_path,'AtomSampleViewer/')

# Gem::Atom_Feature_Common gem's path since default render pipeline is comming from this gem
source_gem = 'Gem::Atom_Feature_Common'
gem_assets_path = os.path.join(engine_path,'Gems/Atom/feature/Common/Assets/')

pipeline_relatvie_path = 'Passes/MainPipeline.pass'
srcRenderPipeline = os.path.join(gem_assets_path, pipeline_relatvie_path)
destRenderPipeline = os.path.join(project_path, pipeline_relatvie_path)
# If the project doesn't have a customized main pipeline
# copy the default render pipeline from Atom_Common_Feature gem to same path in project folder
utils.find_or_copy_file(destRenderPipeline, srcRenderPipeline)

# Load project render pipeline
renderPipeline = PassTemplate(destRenderPipeline)

# Skip if DistortionPass already exist
newPassName = 'DistortionPass'
if renderPipeline.find_pass(newPassName)>-1:
    print('Skip merging. DistortionPass already exists')
    exit()
 
# Insert DistortionPass after TransparentPass
refPass = 'TransparentPass'
# The data file for new pass request is in the same folder of the py file
newPassRequestFilePath = os.path.join(dir_name, 'DistortionPass.data') 
newPassRequestData = utils.load_json_file(newPassRequestFilePath)
insertIndex = renderPipeline.find_pass(refPass)
if insertIndex>-1:
    renderPipeline.insert_pass_request_after_pass(insertIndex, newPassRequestData)
else:
    print('Failed to find ', refPass)
    exit()
 
# Update connections for all the passes after TransparentPass
renderPipeline.replace_references_after(refPass, 'TransparentPass', 'InputOutput', 'DistortionPass', 'OutputColor')

# Save the updated render pipeline
renderPipeline.save()
```

The python script for TressFx gem:
```
import Atom.Pass //helper library

// Run this script for the project when this gem is enabled
// dest pipeline folder
destRenderPipeline = "%project/Passes/MainPipeline.pass"
srcRenderPipeline = "Gems/Atom/Feature/Common/Assets/Passes/MainPipeline.pass"// Check whether dest pipeline folder exist. if it doesn't exist, copy source render pipeline to dst render pipeline
FindOrCopy(destRenderPipeline, srcRenderPipeline);renderPipeline = LoadJson(destRenderPIpeline);

// Insert hair parent pass before transparentPass
refPass = "TransparentPass"
newPassDataFile = "HairParentPass.data"
newPassName = "DistortionPass"
renderPipeline.InsertPassBefore(newPassDataFile, refPassName);

// Replace all DepthPrePass.Depth with HairParentPass.Depth from the ref location
startPos = renderPipeline.FindPass(newPassName);
renderPipeline.ReplaceAttachmentRef(startPos, "DepthPrePass", "Depth ", "HairParentPass", "Depth ");
// Replace all TransparentPass.InputOutput with HairParentPass.RenderTargetInputOutput from the ref location
renderPipeline.ReplaceAttachmentRef(startPos, "TransparentPass", "InputOutput", "HairParentPass", "RenderTargetInputOutput");
```

Using python script of modify main render pipeline is a short term solution. For long term, we want to use Pass/Render Pipeline editor tool to build render pipeline, or we may want to have a framework to modify the render pipeline when a gem module is loaded. 