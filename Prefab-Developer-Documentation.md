#### Table of Contents:
- [Glossary](#glossary)
- [Overview](#overview)
- [Loading and Saving Prefab](#loading-and-saving)
- [Prefab Serialization and Deserialization](#serialization-and-deserialization)
- [Level as Prefab](#level-as-prefab)
- [Propagation](#propagation)
    - [Patch Generation](#patch-generation)
    - [Template-Template Propagation](#template-template-propagation)
    - [Template-Instance Propagation](#template-instance-propagation)
- [Prefab Editor Workflow](#prefab-editor-workflow)

## Glossary
<a name="glossary">

| Name            | Description |
| :-------------- | :---------- |
| Entity          | A collection of components that define the properties and behavior of the entity. |
| Component       | A grouping of properties that helps define the behavior of the entity. |
| Prefab Template | An in-memory representation of the prefab. It represents the current state of prefab loaded in-memory. This includes the file loaded from disk and any changes the user applied on top of it. |
| Prefab Instance | The actual prefab game object that is instantiated by using the prefab template. A single prefab template can be used to instantiate any number of prefab instances. |
| Link            | An object used to express the connection between a source template and a target template. It contains a list of patches. |
| Patch           | Represents a JSON patch that get applied on top of the nested prefab instance to distinguish it from other nested instances that are instantiated from the same template (i.e. the source template). |
| DOM             | Stands for Document Object Model. It's a language agnostic logical model that represents any object data in a tree-like hierarchical structure where each node in the tree holds some relevant information about the data. In prefab system, DOM values are represented by [RapidJSON](https://rapidjson.org/) objects. Prefab DOM types are defined in [PrefabDomTypes.h](https://github.com/o3de/o3de/blob/development/Code/Framework/AzToolsFramework/AzToolsFramework/Prefab/PrefabDomTypes.h). |

## Overview
<a name="overview">

To get an understanding of what prefabs are, we first need to understand what entities are. Entities are the foundational game objects that encapsulate logic required to build game worlds. An entity is made up of components that define its properties. More information about entities and components can be found [Guide to Component Development](https://www.o3de.org/docs/user-guide/programming/components/). 

Prefabs serve the purpose of easily building and modifying large and complex worlds for games. Creating large worlds often requires duplicating a lot of entities in the world. While this can be done by simply creating a bunch of entities and duplicating them in the editor, modifying them becomes a pain point since you would have to go into each of those entities and make the same changes. You would also have to come up with custom tracking mechanisms to identify which entities to modify in which areas of the world. In addition, you may also want some entities to retain their old properties and not to change along with other entities. All of these problems are resolved by prefabs.

Simply put, a prefab is a collection of entities and nested prefabs. The further sections will explain how this collection of entities and nested prefabs are used to solve the above problems and many more.


### Prefab File Format
<a name="prefab-file-format">

Prefab files use a JSON format. A prefab file will have the following fields within it:

- **Container Entity:** A wrapper entity, which is the parent of all other entities and nested prefabs contained within a prefab. This is also used to distinguish prefabs from regular entities in the [Entity Outliner](https://www.o3de.org/docs/user-guide/editor/entity-outliner/). A prefab must have a single container entity.
- **Entities:** A container for entities owned by a prefab. A prefab may contain zero or more nested entities.
- **Instances:** A container for nested prefabs owned by a prefab. A prefab may contain zero or more nested prefabs.
  - **Source:** The relative path to the prefab file that this nested prefab needs to load from.
  - **Patches:** A list of changes that get applied on top of the nested prefab.

Here is an example of a prefab that contains a single entity and a single nested prefab in it.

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

To see what prefab entities look like in the outliner, see [Entity and Prefab Basics](https://www.o3de.org/docs/learning-guide/tutorials/entities-and-prefabs/entity-and-prefab-basics/).

### Prefab Template
<!-- <a name="prefab-template"> -->

A prefab Template class is an in-memory representation of the prefab. It represents the current state of prefab loaded in memory. This includes the file DOM loaded from disk and additional metadata as needed. Once loaded, a user can keep making more changes to the template DOM without needing to save the template to file for each edit. The template object also stores a container of link objects which represent the connection between this template and other templates. Links will be discussed in detail in the following sections.

Templates have a unique identifier associated with them, which is an unsigned integer assigned by the PrefabSystemComponent. The mapping of a template id to a a template object is also maintained in the system component. A prefab template has a one-to-one relationship with the prefab file it is associated with.

For example, if there is one prefab file called Bike.prefab, there will be only one template associated with it. A template will only be created if a prefab is loaded into the editor.

(image)

***Show me the code:***
- [Template](https://github.com/o3de/o3de/blob/development/Code/Framework/AzToolsFramework/AzToolsFramework/Prefab/Template/Template.h) - Class that represents the template objects created while loading prefabs.
- [PrefabSystemComponent](https://github.com/o3de/o3de/blob/development/Code/Framework/AzToolsFramework/AzToolsFramework/Prefab/PrefabSystemComponent.h) - Singleton system component that manages prefab objects like templates, links and instances.

### Prefab Instance
<!-- <a name="prefab-instance"> -->

A prefab Instance class defines the prefab objects that represent the DOM stored in the prefab templates. Just like the template DOM, the prefab instance has member variables for the container entity, entities and nested instances. There is a one-to-many relationship between a prefab template and prefab instances.

For example, if there is a car prefab on file, there will be one car template defined but many instances can be generated using that single car template. Prefab instances can be populated by deserializing a DOM into an instance object using the InstanceSerializer::Load() method. They can also be built from the ground up by adding entities to them directly. Similar to templates, prefab instances can be converted into a DOM format as well by using the InstanceSerializer::Store() method. Prefab serialization and deserialization will be discussed in detail in a following section.

(image)

***Show me the code:***
- [Instance](https://github.com/o3de/o3de/blob/development/Code/Framework/AzToolsFramework/AzToolsFramework/Prefab/Instance/Instance.h) - Class that represents the instance objects instantiated from prefab templates.
- [InstanceSerializer](https://github.com/o3de/o3de/blob/development/Code/Framework/AzToolsFramework/AzToolsFramework/Prefab/Instance/InstanceSerializer.cpp) - Class that helps load a DOM into a prefab instance and store a prefab instance into a DOM.


### Prefab Link
<!-- <a name="prefab-link"> -->

A prefab Link defines how two templates are connected. A link exists between two templates, identified by a LinkId (a unique integer like TemplateId) and defined by a source TemplateId and a target TemplateId. The target template is the one which has a nested instance in it that points to a source template.

In the "SingleEntitySingleNestedPrefab" example above, the target template would be the one corresponding to SingleEntitySingleNestedPrefab.prefab file and the source template would be the one corresponding to SimplePrefab.prefab file. When the target template is loaded, the prefab system component creates a link between the two relevant templates and maintains a mapping of link id to link objects.

One of the key members of a link object is the link DOM, which contains a file path to the source template and a list of patches to be applied on the source template. A link DOM may or may not contain patches in it. In the case where there are no patches, the target template would simply fetch the template DOM of the source template.

(image)

***Show me the code:***
- [Link](https://github.com/o3de/o3de/blob/development/Code/Framework/AzToolsFramework/AzToolsFramework/Prefab/Link/Link.h) - Class that represents the link objects connecting two prefab templates.

## Loading and Saving Prefab
<!-- <a name="loading-and-saving"> -->

When a prefab file is loaded, we create a prefab template associated with it. Similarly, when a prefab needs to be stored into a file, we take the corresponding template and store (i.e. saving) it into the file. This process is achieved by implementation in PrefabLoader and it follows three key steps of manipulating template DOMs:

1. Creating Template DOM from JSON String
1. Unfolding of Nested Instances
1. Sanitization of Prefab Templates

### Creating Template DOM from JSON String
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
            "Source": <filepath>,
            "Patches": {
                // ...
            }
        }
    }
}
```

After the conversion, the DOM is just a 1-1 representation of the JSON string and the actual content does not change. If there is any nested instance, the DOM is not ready and the loader will follow the next step to expand the content in each nested instance. 


### Unfolding of Nested Instances
<!-- <a name="unfolding-of-nested-instances"> -->

As seen in the example above, the file only stores the path to the nested prefab file and the patches. However, for a prefab template to be fully loaded, we need to unfold the nested instance DOM and replace the condensed version of the nested instance DOM with the fully expanded instance DOM generated from the source template. The unfolding is required because we need to work with the exact entities and components described in the nested template during editor operations. The PrefabLoader::LoadNestedInstances() method defines how to unfold all the nested instances. If the source template of a nested instance is not loaded yet, it will recursively loads the source template before unfolding. To avoid cyclical dependency issue, the loading method maintains a file path set to check if the template file is being processed.

After a nested instance is unfolded successfully, a link object will be created to represent the relationship between the target template and the nested instance of the source template. You can think there is a 1-1 mapping between an instance and a link and a target template may contain multiple nested instances/links.

When saving the template to disk later, we condense the instance DOM back to the state where it only shows the 'Source' and 'Patches' fields as it is in the nested template.

(image)

### Sanitization of Prefab Templates
<!-- <a name="sanitization-of-prefab-templates"> -->

The default behavior of the JSON serializer will exclude default values of types from being serialized to JSON. For example, if you have a component with a property whose default value is zero, unless the value is non-zero, the property will be stripped out when the component is serialized to produce JSON. The idea behind this is to keep the serialized JSON string in files compact. Unfortunately, this makes loading JSON string from files a bit tricky. If a value is not present in a file, then it cannot be read at all.

To prevent this from happening, users can define custom serializers to indicate what default values a certain field should take while loading. However, we cannot expect all components and types to have one custom serializer defined for sure. Therefore, during loading we add a sanitization phase where we temporarily serialize the same file with default values written out in place so that we can read from them. The opposite is done during saving where we temporarily serialize the file to strip out default values.

(image)

***Show me the code:***
- [PrefabLoader](https://github.com/o3de/o3de/blob/development/Code/Framework/AzToolsFramework/AzToolsFramework/Prefab/PrefabLoader.h) - Class that does the heavy lifting for loading prefab files to templates and saving templates to prefab files.

## Prefab Serialization and Deserialization
<!-- <a name="serialization-and-deserialization"> -->

## Level as Prefab
<!-- <a name="level-as-prefab"> -->

## Propagation
<!-- <a name="propagation"> -->

### Patch Generation
<!-- <a name="patch-generation"> -->

### Template-Template Propagation
<!-- <a name="template-template-propagation"> -->

### Template-Instance Propagation
<!-- <a name="template-instance-propagation"> -->

## Prefab Editor Workflow
<!-- <a name="prefab-editor-workflow"> -->
