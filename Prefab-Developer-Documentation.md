**Table of Contents:**

* [Glossary](#glossary)
* [Overview](#overview)
    * [Prefab file format](#prefab-file-format)
    * [Prefab template](#prefab-template)
    * [Prefab instance](#prefab-instance)
    * [Prefab link](#prefab-link)
* [Loading and saving prefab](#loading-and-saving)
    * [Creating template DOM from JSON string](#creating-template-dom-from-json-string)
    * [Unfolding of nested instances](#unfolding-of-nested-instances)
    * [Sanitization of prefab templates](#sanitization-of-prefab-templates)
* [Level as prefab](#level-as-prefab)
* [Propagation](#propagation)
    * [Patch generation](#patch-generation)
    * [Template-template propagation](#template-template-propagation)
    * [Template-instance propagation](#template-instance-propagation)
* [Prefab editor workflow](#prefab-editor-workflow)
    * [Create entity](#create-entity)
    * [Create prefab](#create-prefab)
    * [Instantiate prefab](#instantiate-prefab)
    * [Delete entities and nested prefabs](#delete-entities-and-nested-prefabs)
    * [Detach prefab](#detach-prefab)
    * [Duplicate entities and prefabs](#duplicate-entities-and-prefabs)

## Glossary
<!-- <a name="glossary"> -->

| Name            | Description |
| :-              | :-          |
| Entity          | A collection of components that define the properties and behavior of the entity. |
| Component       | A grouping of properties that helps define the behavior of the entity. |
| Prefab Template | An in-memory representation of the prefab. It represents the current state of prefab loaded in memory. This includes the file loaded from disk and any changes you applied on top of it. |
| Prefab Instance | The actual prefab game object that is instantiated by using the prefab template. A single prefab template can be used to instantiate any number of prefab instances. |
| Link            | An object used to express the connection between a source template and a target template. It contains a list of patches. |
| Patch           | Represents a JSON patch that is applied on top of the nested prefab instance to distinguish it from other nested instances that are instantiated from the same template (the source template). |
| DOM             | Stands for Document Object Model. It is a language agnostic logical model that represents any object data in a tree-like hierarchical structure where each node in the tree holds some relevant information about the data. In prefab system, DOM values are represented by [RapidJSON](https://rapidjson.org/) objects. Prefab DOM types are defined in [`PrefabDomTypes`](https://github.com/o3de/o3de/blob/development/Code/Framework/AzToolsFramework/AzToolsFramework/Prefab/PrefabDomTypes.h). |




## Overview
<!-- <a name="overview"> -->

To get an understanding of what prefabs are, we first need to understand what entities are. Entities are the foundational game objects that encapsulate logic required to build game worlds. An entity is made up of components that define its properties. More information about entities and components can be found in [Guide to Component Development](https://www.o3de.org/docs/user-guide/programming/components/). 

Prefabs serve the purpose of easily building and modifying large and complex worlds for games. Creating large worlds often requires duplicating a lot of entities in the world. While this can be done by simply creating a bunch of entities and duplicating them in the editor, modifying them becomes a pain point since you would have to go into each of those entities and make the same changes. You would also have to come up with custom tracking mechanisms to identify which entities to modify in which areas of the world. In addition, you may also want some entities to retain their old properties and not to change along with other entities. All of these problems are resolved by prefabs.

Simply put, a prefab is a collection of entities and nested prefabs. The further sections will explain how this collection of entities and nested prefabs are used to solve the above problems and many more.


### Prefab file format
<!-- <a name="prefab-file-format"> -->

Prefab files use JSON format. A prefab file has the following fields.

<dl>
  <dt>Container Entity</dt>
  <dd>A wrapper entity, which is the parent of all other entities and nested prefabs contained within a prefab. This is also used to distinguish prefabs from regular entities in the <a href="https://www.o3de.org/docs/user-guide/editor/entity-outliner/"><b>Entity Outliner</b></a>. A prefab must have a single container entity.</dd>

  <dt>Entities</dt>
  <dd>A container for entities owned by a prefab. A prefab may contain zero or more nested entities.</dd>

  <dt>Instances</dt>
  <dd>A container for nested prefabs owned by a prefab. A prefab may contain zero or more nested prefabs.</dd>

  <dt>Source</dt>
  <dd>The relative path to the prefab file that the nested prefab needs to load from.</dd>

  <dt>Patches</dt>
  <dd>A list of changes that get applied on top of the nested prefab.</dd>
</dl>

For example, this is a prefab that contains a single entity and a single nested prefab:

<details>
<summary>Car.prefab</summary>

```json
{
    "ContainerEntity": {
        "Id": "ContainerEntity",
        "Name": "Car",
        "Components": {
            "Component_[12748530028122391598]": {
                "$type": "SelectionComponent",
                "Id": 12748530028122391598
            },
            "Component_[13392385766383931996]": {
                "$type": "EditorOnlyEntityComponent",
                "Id": 13392385766383931996
            },
            "Component_[14257310886211380255]": {
                "$type": "EditorInspectorComponent",
                "Id": 14257310886211380255
            },
            "Component_[14614886844957924847]": {
                "$type": "EditorEntitySortComponent",
                "Id": 14614886844957924847,
                "Child Entity Order": [
                    "Entity_[1245636963768]"
                ]
            },
            "Component_[14902063945494347948]": {
                "$type": "EditorPendingCompositionComponent",
                "Id": 14902063945494347948
            },
            "Component_[1719713518280800294]": {
                "$type": "EditorVisibilityComponent",
                "Id": 1719713518280800294
            },
            "Component_[1762295132015522048]": {
                "$type": "EditorEntityIconComponent",
                "Id": 1762295132015522048
            },
            "Component_[17657882952245439542]": {
                "$type": "{27F1E1A1-8D9D-4C3B-BD3A-AFB9762449C0} TransformComponent",
                "Id": 17657882952245439542,
                "Parent Entity": ""
            },
            "Component_[18430199545970438248]": {
                "$type": "EditorLockComponent",
                "Id": 18430199545970438248
            },
            "Component_[4138408407469934805]": {
                "$type": "EditorDisabledCompositionComponent",
                "Id": 4138408407469934805
            },
            "Component_[6522218679447316383]": {
                "$type": "EditorPrefabComponent",
                "Id": 6522218679447316383
            }
        }
    },
    "Entities": {
        "Entity_[1245636963768]": {
            "Id": "Entity_[1245636963768]",
            "Name": "Engine",
            "Components": {
                "Component_[10189105590972799159]": {
                    "$type": "EditorInspectorComponent",
                    "Id": 10189105590972799159,
                    "ComponentOrderEntryArray": [
                        {
                            "ComponentId": 15807988307212229253
                        }
                    ]
                },
                "Component_[1115340051766175588]": {
                    "$type": "EditorVisibilityComponent",
                    "Id": 1115340051766175588
                },
                "Component_[11897666328730413911]": {
                    "$type": "EditorDisabledCompositionComponent",
                    "Id": 11897666328730413911
                },
                "Component_[12786378132283821322]": {
                    "$type": "EditorEntitySortComponent",
                    "Id": 12786378132283821322
                },
                "Component_[1300055106168418593]": {
                    "$type": "EditorPendingCompositionComponent",
                    "Id": 1300055106168418593
                },
                "Component_[15030307130975739594]": {
                    "$type": "SelectionComponent",
                    "Id": 15030307130975739594
                },
                "Component_[15807988307212229253]": {
                    "$type": "{27F1E1A1-8D9D-4C3B-BD3A-AFB9762449C0} TransformComponent",
                    "Id": 15807988307212229253,
                    "Parent Entity": "ContainerEntity",
                    "Transform Data": {
                        "Translate": [
                            0.0,
                            -4.999996185302734,
                            0.0
                        ]
                    }
                },
                "Component_[5492938519155614766]": {
                    "$type": "EditorEntityIconComponent",
                    "Id": 5492938519155614766
                },
                "Component_[8499539744869616376]": {
                    "$type": "EditorOnlyEntityComponent",
                    "Id": 8499539744869616376
                },
                "Component_[9386536730188669959]": {
                    "$type": "EditorLockComponent",
                    "Id": 9386536730188669959
                }
            }
        }
    },
    "Instances": {
        "Instance_[1211277225400]": {
            "Source": "Prefabs/Wheel.prefab",
            "Patches": [
                {
                    "op": "replace",
                    "path": "/ContainerEntity/Components/Component_[16182207544533401071]/Parent Entity",
                    "value": "../ContainerEntity"
                },
                {
                    "op": "replace",
                    "path": "/ContainerEntity/Components/Component_[16182207544533401071]/Transform Data/Translate/1",
                    "value": 4.999995231628418
                },
                {
                    "op": "replace",
                    "path": "/ContainerEntity/Components/Component_[16182207544533401071]/Transform Data/Translate/2",
                    "value": 0.012969493865966797
                }
            ]
        }
    }
}
```
</details>

To see what prefabs and entities look like in the Entity Outliner, see [Entity and Prefab Basics](https://www.o3de.org/docs/learning-guide/tutorials/entities-and-prefabs/entity-and-prefab-basics/).

### Prefab template
<!-- <a name="prefab-template"> -->

A *prefab template* is an in-memory representation of the prefab. It represents the current state of prefab loaded in memory. This includes the file DOM loaded from disk and additional metadata as needed. When loaded, you can keep making more changes to the template DOM without needing to save the template to file for each edit. In addition, the template object stores a container of link objects which represent the connection between this template and other templates.

Each template has a unique identifier `TemplateId`, which is an unsigned integer assigned by `PrefabSystemComponent`. The mapping of a template id to a a template object is maintained in the system component. A prefab template has a one-to-one relationship with the prefab file.

Example: If there is one prefab file called `Bike.prefab`, there will be only one template associated with it. A template will only be created if a prefab is loaded into the editor.

![Template-File Relationship](https://user-images.githubusercontent.com/11157226/211912839-aeae793b-b1a9-46e0-a737-468353b7b234.png)

| Code | Description |
| :-   | :-          |
| [Template](https://github.com/o3de/o3de/blob/development/Code/Framework/AzToolsFramework/AzToolsFramework/Prefab/Template/Template.h) | Class that represents the template objects created while loading prefabs. |
| [PrefabSystemComponent](https://github.com/o3de/o3de/blob/development/Code/Framework/AzToolsFramework/AzToolsFramework/Prefab/PrefabSystemComponent.h) | Singleton system component that manages prefab objects like templates, links and instances. |


### Prefab instance
<!-- <a name="prefab-instance"> -->

A *prefab instance* defines a prefab object that represents the DOM stored in the prefab templates. Similar to the template DOM, the prefab instance has member variables for the container entity, entities and nested instances. There is a one-to-many relationship between a prefab template and prefab instances.

For example, if there is a Car prefab on file, there will be one Car template defined. Many instances can be generated using that single car template. Prefab instances can be populated by deserializing DOM into instance objects using `InstanceSerializer::Load()` method. Prefab instances can also be built from the ground up by adding entities to them directly. Similar to templates, prefab instances can be converted into DOM format by using `InstanceSerializer::Store()` method. Prefab serialization and deserialization will be discussed in detail in a following section.

![Prefab-Instance Relationship](https://user-images.githubusercontent.com/11157226/211913022-489f5485-40ac-4b55-9404-b2bbbf4b7430.png)

| Code | Description |
| :-   | :-          |
| [Instance](https://github.com/o3de/o3de/blob/development/Code/Framework/AzToolsFramework/AzToolsFramework/Prefab/Instance/Instance.h) | Class that represents the instance objects instantiated from prefab templates. |
| [InstanceSerializer](https://github.com/o3de/o3de/blob/development/Code/Framework/AzToolsFramework/AzToolsFramework/Prefab/Instance/InstanceSerializer.cpp) | Class that loads DOMs into prefab instances and stores prefab instances into DOMs. |


### Prefab link
<!-- <a name="prefab-link"> -->

A *prefab link* defines how two templates are connected. A link exists between two templates, identified by a `LinkId` (a unique integer like `TemplateId`) and defined by a source template id and a target template id. The target template is the one which has a nested instance in it that points to a source template.

```
Bike        (Bike.prefab)
|- Wheel   (Wheel.prefab)
```

In the above example of link between Bike and Wheel templates, the target template would be the one corresponding to `Bike.prefab` file and the source template would be the one corresponding to `Wheel.prefab` file. When the target template is loaded, the prefab system component creates a link between the two relevant templates and maintains a mapping of link ids to link objects.

One of the key members of a link object is the link DOM, which contains a file path to the source template and a list of patches to be applied on the source template. A link DOM may or may not contain patches in it. In the case where there are no patches, the target template would simply fetch the template DOM of the source template.

> **Note**
> In the latest development branch, a link maintains a `PrefabOverridePrefixTree` rather than a link DOM. The link DOM will be generated from the tree on the fly. This supports the new prefab override feature.

![Link Creation](https://user-images.githubusercontent.com/11157226/211913093-b666207c-b7e8-4bf0-bf10-4ae92cc1c921.png)

| Code | Description |
| :-   | :-          |
| [Link](https://github.com/o3de/o3de/blob/development/Code/Framework/AzToolsFramework/AzToolsFramework/Prefab/Link/Link.h) | Class that represents the link objects connecting two prefab templates. |





## Loading and saving prefab
<!-- <a name="loading-and-saving"> -->

When a prefab file is loaded, we create a prefab template associated with it. Similarly, when a prefab needs to be stored into a file, we take the corresponding template and store (i.e. saving) it into the file. This process is achieved by implementation in PrefabLoader and it follows three key steps of manipulating template DOMs:

1. Creating template DOM from JSON string
1. Unfolding of nested instances
1. Sanitization of prefab templates

### Creating template DOM from JSON string
<!-- <a name="creating-template-dom-from-json-string"> -->

Given a file path, PrefabLoader is able to read raw JSON string from a prefab file. In order to easily and efficiently manipulate data in the string, the loader converts the string to a PrefabDom (i.e. rapidjson::Document) object. To learn more about operations on RapidJSON objects, see the [RapidJSON documentation](https://rapidjson.org/).

**Example:** Below is an DOM example of Level.prefab before any further processing.

```json

{
    "ContainerEntity": {
        "Id": "Entity_[1146574390643]",
        "Name": "Level",
        "Components": { }
    },
    "Entities": { }
    "Instances": {
        "Nested_Instance_1": {
            "Source": "filepath",
            "Patches": [ ]
        }
    }
}
```

After the conversion, the DOM is just a 1-1 representation of the JSON string and the actual content does not change. If there is any nested instance, the DOM is not ready and the loader will follow the next step to expand the content in each nested instance. 


### Unfolding of nested Ijinstances
<!-- <a name="unfolding-of-nested-instances"> -->

As seen in the example above, the file only stores the path to the nested prefab file and the patches. However, for a prefab template to be fully loaded, we need to unfold the nested instance DOM and replace the condensed version of the nested instance DOM with the fully expanded instance DOM generated from the source template. The unfolding is required because we need to work with the exact entities and components described in the nested template during editor operations. The PrefabLoader::LoadNestedInstances() method defines how to unfold all the nested instances. If the source template of a nested instance is not loaded yet, it will recursively loads the source template before unfolding. To avoid cyclical dependency issue, the loading method maintains a file path set to check if the template file is being processed.

After a nested instance is unfolded successfully, a link object will be created to represent the relationship between the target template and the nested instance of the source template. You can think there is a 1-1 mapping between an instance and a link and a target template may contain multiple nested instances/links.

When saving the template to disk later, we condense the instance DOM back to the state where it only shows the 'Source' and 'Patches' fields as it is in the nested template.

![Conversion between Prefab File and Template](https://user-images.githubusercontent.com/11157226/211913181-f967a911-9b16-4e2e-96da-1a4f1f4e4444.png)

### Sanitization of prefab templates
<!-- <a name="sanitization-of-prefab-templates"> -->

The default behavior of the JSON serializer will exclude default values of types from being serialized to JSON. For example, if you have a component with a property whose default value is zero, unless the value is non-zero, the property will be stripped out when the component is serialized to produce JSON. The idea behind this is to keep the serialized JSON string in files compact. Unfortunately, this makes loading JSON string from files a bit tricky. If a value is not present in a file, then it cannot be read at all.

To prevent this from happening, you can define custom serializers to indicate what default values a certain field should take while loading. However, we cannot expect all components and types to have one custom serializer defined for sure. Therefore, during loading we add a sanitization phase where we temporarily serialize the same file with default values written out in place so that we can read from them. The opposite is done during saving where we temporarily serialize the file to strip out default values.

![Prefab Sanitization](https://user-images.githubusercontent.com/11157226/211913300-955dcd30-4ae1-4524-9dcc-01753a6321b4.png)

***Show me the code:***
- [PrefabLoader](https://github.com/o3de/o3de/blob/development/Code/Framework/AzToolsFramework/AzToolsFramework/Prefab/PrefabLoader.h) - Class that does the heavy lifting for loading prefab files to templates and saving templates to prefab files.

## Level as prefab
<!-- <a name="level-as-prefab"> -->

All entities and prefabs are placed under a level. A level is just another prefab. Like other prefabs, the level prefab must have one container entity and can include entities and instances if any.

```json
{
    "ContainerEntity": {
        "Id": "Entity_[1146574390643]",
        "Name": "Level",
        "Components": { }
    },
    "Entities": { },
    "Instances": { }
}
```

Unlike other prefabs, there can be only one instance created from the level template, which is the root instance. It is an Instance object owned and managed by PrefabEditorEntityOwnershipService and the name of its container entity is hard coded to "Level".

The process of loading and saving a level follows what we have described above about loading and saving templates. Since it is the one that owns everything, it is loaded first and all other nested templates are then recursively loaded.

***Show me the code:***
- [PrefabEditorEntityOwnershipService](https://github.com/o3de/o3de/blob/development/Code/Framework/AzToolsFramework/AzToolsFramework/Entity/PrefabEditorEntityOwnershipService.h) - Singleton class that owns and manages the level prefab instance.

## Propagation
<!-- <a name="propagation"> -->

One of the key mechanisms prefabs support is propagation, which means modifying one prefab instance and easily replicating the same changes to all the other prefab instances; eg: modifying the color of one wheel instance and replicating the change to all the wheels in the level. There can be different types of changes we may want to propagate like modifying entities, removing components, adding nested prefabs, etc. But irrespective of the type of change, a propagation event follows the below flow:

![High-Level Propagation Workflow](https://user-images.githubusercontent.com/11157226/211913369-fd7554e0-5737-4368-8b70-7d39feff870a.png)

Propagation is an important mechanism that keeps templates, instances and links in sync after changes are applied. We start by making changes to an instance, then bringing the changes to the template it belongs to, and finally propagating the changes to all instances registered by the template. The flow of changes can be divided into three categories:
1. Patch Generation
1. Template-Template Propagation
1. Template-Instance Propagation

### Patch generation
<!-- <a name="patch-generation"> -->

After we make changes to an instance, e.g. updating its owning entity’s position, we want to bring these changes to its corresponding template. InstanceToTemplatePropagator provides a couple of helper functions that generate DOMs from an instance object before and after the changes are applied, create JSON patches between the generated DOMs, as well as apply the patches to the template DOM.

```
Level
|-- Car.prefab
    |-- Engine entity
```

**Example:** We have a car prefab instance that contains an engine entity. We update the position of the engine. Two instance DOMs are generated before and after the changes are applied to the car instance object. A JSON patch is generated that represents the difference between the two DOMs, i.e. the changing position of the engine. The patch will then be applied to the car template DOM so the template will reflect the latest state. Once the template is updated, it should be ready for template-template propagation, which is covered in the next section.

#### Multiple ways to generate patches

Note that the objective here is to generate a patch and there are multiple ways to do that. Over the time, we have done multiple optimizations to the patch generation process to make it faster for some operations. A patch can be generated in any of the below ways:

##### By serializing instances
1. Serialize the instance before applying the change to generate 'BeforeDom'
1. Apply the change.
1. Serialize the instance after applying the change to generate 'AfterDom'
1. Compare both and generate patch

![Patch Generation By Serializing Instances](https://user-images.githubusercontent.com/11157226/211913444-7be2c28c-18b4-45cf-8cf7-177338fafeb5.png)


##### By serializing relevant entities

The above approach works but has the downside of taking a lot of time to convert an instance object into a DOM, particularly when we make a small change like modifying a single entity among 1000 entities in the prefab. To get around that,

1. Serialize the entity before applying the change to generate 'BeforeEntityDom'
1. Apply the change
1. Serialize the entity after applying the change to generate 'AfterEntityDom'
1. Compare both and generate patch
1. Add required prefix to make the patches valid. For example, the patches would be generated with paths like 'ComponentA/....' but we also need to add the entity prefix to it to know which entity within the prefab we are referring to ('Entities/Entity1/Components/ComponentA/...')

To be able to do something like this though, we need to know that we'd be only modifying a single entity or a group of entities. So this is used only for changes like entity updates.

![Patch Generation By Serializing Relevant Entities](https://user-images.githubusercontent.com/11157226/211913732-04625f87-03ab-4ed0-9e51-13fc6cb8b8c4.png)


##### By using template DOM as before state 

One interesting observation is that we don't need to serialize the instance or entity to get a 'BeforeDom' because that information should already be present in the corresponding template. So we can skip that step.

1. Get before state of DOM by fetching it from the corresponding template
1. Apply the change
1. Serialize the entity/instance after applying the change to generate 'AfterEntityDom'
1. Compare both and generate patch
1. Add required prefix to make the patches valid just like the previous case


##### By generating patches without serializing

If we know what operation the user wants to do like adding or removing an entity, we don't have to serialize the entire instance/entity to get the after state of DOM. We can be smart about it and create a patch ourselves:

Based on the operation, create a patch that has 'op', 'path' and 'value' fields to match JsonPatch standards
This works for simple operations like adding or removing an entity but may not work for more complex use cases like modifying a particular component. With DPE patches, this can change in the future though.

#### Best effort patching

We use the Json serializer's default patch application mechanism to apply patches on a DOM. If an error occurs while applying an array of patches, the patch application will immediately halt. But for prefabs, there could be stale patches or the system might have generated an incorrect patch due to a bug. In these cases, to prevent data loss, we implement best effort patching wherein we apply one patch at a time and skip the patches that result in an error. At the end of the patch application function, we send a warning indicating what patches couldn't be applied.

***Show me the code:***

- [InstanceToTemplatePropagator](https://github.com/o3de/o3de/blob/development/Code/Framework/AzToolsFramework/AzToolsFramework/Prefab/Instance/InstanceToTemplatePropagator.h) - Class that defines helper functions that generate DOM values from instances and entities.

### Template-template propagation
<!-- <a name="template-template-propagation"> -->

In template-template propagation, we update all dependent templates with the latest DOM values. Target template DOM includes instance DOMs that are generated from source template DOMs. Source template DOMs have to be up to date in the first place in order to allow target template DOM to pick up the latest changes.

```
Level.prefab
|-- Bike1 (Bike.prefab)
    |-- Wheel1 (wheel.prefab)
    |-- Wheel2 (wheel.prefab)
|-- Bike1 (Bike.prefab)
    |-- Wheel1 (wheel.prefab)
    |-- Wheel2 (wheel.prefab)
```

**Example:** Let's say we have a level like above and we updated the DOM of the wheel prefab's template. This is what the template-template propagation process would look like.

![Template-Template Propagation](https://user-images.githubusercontent.com/11157226/211913987-dc520c7f-9762-4d64-a5ab-6b6bc074dd9f.png)

***Show me the code:***
- [PrefabSystemComponent](https://github.com/o3de/o3de/blob/development/Code/Framework/AzToolsFramework/AzToolsFramework/Prefab/PrefabSystemComponent.h) - The PrefabSystemComponent::PropagateTemplateChanges() method does the work of re-generating all nested instance DOMs by updating the links with latest DOM values


### Template-instance propagation
<!-- <a name="template-instance-propagation"> -->

As seen above, when a template gets updated, it will trigger the updates for dependent templates. After that finishes, we still need to update the actual prefab instances in the scene. This is where template to instance propagation comes into the picture. All the prefab instances that are created from a prefab template will be put into a queue. Upon next system tick, all instances in the queue will be updated by selectively deserializing template DOMs to the prefab instance objects.

**Example:** Based on the same example above of the level having 2 bike prefabs, this is what the template to instance propagation would look like:

![Template-Instance Propagation](https://user-images.githubusercontent.com/11157226/211914043-53796a94-c155-4d20-a533-4aa9eb922f3f.png)

The DOM used for deserialization corresponds to the instance as seen from the topmost(level) template in the hierarchy since it accounts for all possible overrides that may be applied to the instance. When the prefab being edited is not the level but some nested prefab(say 'prefabX') within the level, then 'prefabX' will become the topmost template and the DOM used will be the DOM as seen from the template of 'prefabX'.

#### Selective deserialization

The JSON de-serializer is additive and doesn't provide an out-of-the box solution to selectively de-serialize only the modified values. So the contents of a prefab instance used to be cleared out and de-serialized from scratch. However, this didn't scale as prefabs grew in size or the number of prefab instances grew in size. Moreover, several other systems listen and respond to changes to entities and recreating them from scratch added more computational cost coming from those systems too. To solve these issues, selective deserialization was introduced which covers the following features:

1. We cache the DOM used for deserialization in the instance object. If the instance didn't have a cached DOM, we'll clear and reload everything just like before. But if there was a cached DOM, we use it to compare against the current DOM and generate a JsonPatch.
1. We then iterate through the set of patches created and identify which entities need to be reloaded by inspecting the patch paths.
1. The de-serializer only clears the contents of those particular entities and deserialize them from the DOM provided.
1. For adding and deleting entities, it takes advantage of the 'EntityAliases' already stored under the instance to modify the entities container without affecting other entities.
1. Repeat steps 3 and 4 for nested prefab instances stored under a prefab instance using 'InstanceAliases' instead of 'EntityAliases'.

***Show me the code:***

At the end of PrefabComponentSystem::PropagateTemplateChanges() method, it delegates the template-instance propagation job to InstanceUpdateExecutor. Deserialization happens in the PrefabDomUtils::LoadInstanceFromPrefabDom() method and the JSON serializer is defined by InstanceSerializer.cpp.

- [InstanceUpdateExecutor](https://github.com/o3de/o3de/blob/development/Code/Framework/AzToolsFramework/AzToolsFramework/Prefab/Instance/InstanceUpdateExecutor.h) - Class that manages template-to-instance propagation.
- [InstanceSerializer](https://github.com/o3de/o3de/blob/development/Code/Framework/AzToolsFramework/AzToolsFramework/Prefab/PrefabPublicInterface.h) - Class that defines how to deserializes DOMs into instance objects.

## Prefab editor workflow
<!-- <a name="prefab-editor-workflow"> -->

The above sections cover core API features of prefabs and give an idea of how the prefab system works. This section will cover how prefabs are integrated into the O3DE editor and how to create, modify and delete prefabs in the editor.

In general, all of these below workflows follow this pattern:

![Prefab Editor Workflow](https://user-images.githubusercontent.com/11157226/211914137-b3911fd1-533b-46ad-84e1-e857e0430784.png)

**Note:** The only exceptions to this are the duplicate workflows where instead of updating the prefab instances first, we take a DOM authoritative approach where we let propagation create the duplicate objects.

***Show me the code:***

PrefabPublicHandler is the class that implements the editor workflows. Internally, it calls prefab APIs defined in PrefabEditorEntityOwnershipService and PrefabSystemComponent. The publicly exposed functions in PrefabPublicInterface can be called through Python scripting and are used to write automated tests for prefabs.

- [PrefabPublicHandler](https://github.com/o3de/o3de/blob/development/Code/Framework/AzToolsFramework/AzToolsFramework/Prefab/PrefabPublicHandler.cpp) - Class that implements the prefab editor workflows.
- [PrefabPublicInterface](https://github.com/o3de/o3de/blob/development/Code/Framework/AzToolsFramework/AzToolsFramework/Prefab/PrefabPublicInterface.h) - Interface that the public handler implements.


### Create entity
<!-- <a name="create-entity"> -->

A user can create a new entity owned by a prefab. The prefab is called the owning prefab instance. The new entity is by default created under the container entity of the prefab being edited, otherwise the new entity is created under the entity selected by user.

The following diagram demonstrates how a new Engine is added to a Car prefab instance.

![Editor Workflow - Create Entity](https://user-images.githubusercontent.com/11157226/211914292-f7b3a942-3312-4e1d-a0e0-5e2302a8f572.png)


### Create prefab
<!-- <a name="create-prefab"> -->

A user can select a number of entities and prefabs that share a common owning prefab and share a common root parent and convert them to a prefab. In order to do so, the selected entities and prefabs should be removed from the owning template and moved into the newly created template.

```
RaceTrack.prefab
|-- Wheel.prefab  (select this)
|-- Engine        (select this)
|-- Road
```

In the above scenario, if the user wants to select the wheel prefab and engine entity and make a prefab out of them, this is what the workflow would look like:

![Editor Workflow - Create Prefab](https://user-images.githubusercontent.com/11157226/211914255-09b515d9-a537-413e-84b9-5a480ca1aead.png)

A couple of things to note here:

1. When a prefab is removed from another prefab, we need to remove the link between the 2 templates too. It means deleting the Link object held in PrefabSystemComponent. In the above example, the link between 'Wheel.prefab' and 'RaceTrack.prefab' is deleted in the process
1. Similarly, a new link must be created between the newly created prefab and the owning prefab it is put under. In the above example, a new link is created between 'Car.prefab' and 'RaceTrack.prefab'
1. After propagation, all other instances of RaceTrack prefab will get these changes too. If there are 10 race tracks, in all of them, a new car instance will appear.


### Instantiate prefab
<!-- <a name="instantiate-prefab"> -->

A user can create a new prefab instance (i.e. instantiate) from a prefab template on disk. The template can be loaded or not loaded before instantiation; if not loaded, Prefab Loader will load the template first. The new prefab instance is by default created under the container entity of the prefab being edited, otherwise the new instance is created under the entity selected by user.

Unlike 'Create Entity', this workflow includes extra work on creating a link between the template being instantiated from and the owning prefab it is put under.

The following diagram demonstrates how a Wheel prefab is instantiated and added to a Car prefab as a nested instance.

![Editor Workflow - Instantiate Prefab](https://user-images.githubusercontent.com/11157226/211914361-62045fcf-36da-457b-9468-e4d87951356e.png)


### Delete entities and nested prefabs
<!-- <a name="delete-entities-and-nested-prefabs"> -->

A user can select a number of entities and prefabs and remove them from the owning template. Note that the selected items need to share a common owning prefab, otherwise the operation would not succeed.

As of an entity being deleted, the workflow will also delete all the entity's descendant entities and prefab instances.

```
Car.prefab
|-- Wheel.prefab
|-- Engine           (select this)
    |-- Piston
    |-- Distributor
|-- Seats
    |-- Seat.prefab  (select this)
```

In the below example, if the user selects Engine entity and Seat prefab instance, two lists will be generated for deletion:
1. **Entity List:** Engine, Piston, Distributor
1. **Nested Prefab Instance List:** Seat prefab instance

The following diagram demonstrates how the workflow looks like.

![Editor Workflow - Delete Entities and Nested Prefabs](https://user-images.githubusercontent.com/11157226/211914406-2018e325-467b-4d2e-b98c-b6e3bfb4a92f.png)


### Detach prefab
<!-- <a name="detach-prefab"> -->

A user can select a prefab instance and detach it in Entity Outliner. By detaching, it means:

1. Converting the container entity of the selected prefab into a regular entity. This entity has the same parent as the container entity did have.
1. Putting all entities and nested prefab instances (owned by the selected prefab) under the entity.
It is an opposite operation of 'Create Prefab'.

Note that a user can detach only one prefab at a time. If multiple prefabs are selected, the 'Detach Prefab' option won't appear in the context menu.

```
Car.prefab
|-- Wheel.prefab   (select this)
 
Wheel.prefab
|-- Tire.prefab
|-- Rim
|-- Hub
```

In the above example, if the user selects the Wheel prefab under the Car prefab and detach it, all descendants of Wheel prefab will be put under a new Wheel entity under Car prefab instance. The following workflow demonstrates how this looks like.

![Detach Prefab](https://user-images.githubusercontent.com/11157226/211914501-75bdc5d8-e881-4f19-ba01-7a0f2b5cfc9f.png)


### Duplicate entities and prefabs
<!-- <a name="duplicate-entities-and-prefabs"> -->

A user can select a number of entities and prefabs and duplicate them in Entity Outliner. All selected should be owned by the same prefab instance, otherwise the operation would fail.

Note that duplication of an entity will duplicate all its descendants.

```
Garage_Small
|-- Brooms         (select this)
    |-- Broom_1
    |-- Broom_2
Garage_Large
|-- Car.prefab     (select this)
```

In the above example, if the user selects the 'Brooms' entity and the Car prefab and duplicate them, the duplication will lead to the entity and prefab instance creation:

1. A new entity Brooms (with Broom_1 and Broom_2) will be created. Brooms' parent is Garage_Small.
1. A new nested prefab instance Car.prefab will be created. The prefab's parent is Garage_Large.

The following diagram demonstrates how the workflow looks like.

![Duplicate Entities and Prefabs](https://user-images.githubusercontent.com/11157226/211914525-07065603-a642-479a-a46a-bde48fdc1abe.png)

Note that the second step is surrounded with dot lines. As we mentioned above, for this particular operation, we currently generate patches and apply the patches directly on the template DOM. It is a template DOM authoritative approach. The prefab instance object will be updated during propagation.