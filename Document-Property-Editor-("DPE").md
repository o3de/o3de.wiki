(This is a work in progress and is an attempt to gather all relevant material about the property inspector control in O3DE)

### What is The DPE?

The DPE is a "Model / View" approach to editing properties in a typical property inspector style, treating the model and view similar to how [Qt treats the model view architecture.](https://doc.qt.io/qt-6/model-view-programming.html)  If you use O3DE's inspector, or the O3DE cvar list, these are examples of DPE controls, showing a grid of properties, and allowing you to edit them in place.

The twist on that architecture, and the reason it is called a "Document" property editor, is that the model in this case, known as an "Adapter" constructs a tree of DOM nodes (think like an XML document or a JSON document, etc), and presents that document to the view (The DPE itself) to render.  The document looks very similar to what you might expect a UI layout document to be, for example, listing rows of controls, with the controls being buttons, sliders, labels, spacers, etc, very similar to what Qt's own UI editor makes.

The Adapter is called this because it takes arbitrary data and "adapts it" for display int he DPE by generating such a layout document for it.  For example, there is an adapter that queries all of the Console Variables (CVARS) in O3DE, and generates a DPE document that lists each CVAR as a row with the appropriate control to modify it.  There is an adapter which can take a pointer and type to a C++ class, and use [O3DE's Reflection System](https://www.docs.o3de.org/docs/user-guide/programming/components/reflection/) to query what member variables, and their types are, and construct a DPE document that lays them out as a property editor.  

You can actually cause the DPE in the Editor to pop a window up with the fully constructed document contents whenever a DPE is constructed, by turning on the ed_DebugDPE console variable.

#### Example DPE row for a mesh asset assignment
If you enable ed_DebugDPE and open a mesh component you might see something like this appear:

* Row
  * PropertyEditor Type="PrefabOverrideLabel" (represents the dot that appears for overridden properties you can click on to revert overrides)
  * PropertyEditor ValueType="Asset<ModelAsset>" (represents the model asset browser)

```xml
  <Row>
    <PropertyEditor  
        Type="PrefabOverrideLabel" 
        Value="Model Asset" 
        RelativePath="/Components/Component_[9922994635792843826]/Controller/Configuration/ModelAsset" 
        RevertOverride={ $type="BoundAdapterMessage" adapter={ $type="pointer" value="20147378304176"} messageName="RevertOverride" messageOrigin="/1/0" contextData="null"} 
        IsOverridden="false" 
    />
    <PropertyEditor 
        Value={ assetId={ guid="{1201406D-FB20-5B5F-B9B5-6A6E8DE00A14}" subId="276506120"} assetHint="assets/objects/foliage/bush_privet_01.fbx.azmodel"} 
        2307667420="" 
        2605867850="Open in Scene Settings" 
        2123925072="true" SerializedPath="/Controller/Configuration/ModelAsset" 
        ParentInstance={ $address="20138795319408" $type="{63737345-51B1-472B-9355-98F99993909B}"} 
        ParentClassData={ $address="20095839357536" $type="{20EB8E2E-D807-4039-84E2-CE37D7647CD4}"} 
        Description="Model asset reference" 
        ValueType="Asset<ModelAsset>" 
        ParentValue={ $address="20138795319408" $type="{63737345-51B1-472B-9355-98F99993909B}"} 
        ChangeNotify={ $type="AZ::Attribute" attribute={ $type="pointer" value="19958400980048"} instance={ $type="pointer" value="20138795318912" pointerType="AZ::Render::EditorMeshComponent"}} 
        OnChanged={ $type="BoundAdapterMessage" adapter={ $type="pointer" value="20147378304176"} messageName="OnChanged" messageOrigin="/1/1" contextData="null"} 
        RequestTreeUpdate={ $type="BoundAdapterMessage" adapter={ $type="pointer" value="20147378304176"} messageName="RequestTreeUpdate" messageOrigin="/1/1" contextData="null"} />
  </Row>
... more Rows follow, one for each row in the editor for the properties of it.
```

Each DOMValue tree is going to be one of the following:
* Plain Values (String, Number, bool and a few other basic types)
* A child Object (Which is a dictionary of Key-value pairs, where the key is a string, and the value is another DOMValue)
* An Array of DOMValues (so no key for each element, just a Value)
* An Opaque Object.

Thus, the following snippet from the debugger:
```
 <PropertyEditor 
        Value={ assetId={ guid="{1201406D-FB20-5B5F-B9B5-6A6E8DE00A14}" subId="276506120"} assetHint="assets/objects/foliage/bush_privet_01.fbx.azmodel"} 
```

Is much better represented in JSON than XML:
```jsonc
{
  "PropertyEditor" : {     // key is str`PropertyEditor`, value is an Object with is own Key/value pairs
      "Value" : {         // key is str`Value` and the Value is an Object with its own key/value pairs
          "assetId" : {  // key is str`assetId`, value is Object
             "guid"  : "{1201406D-FB20-5B5F-B9B5-6A6E8DE00A14}", // `key is str`guid` value is plain string 
             "subId" : 276506120        // key is str`subid` value is a Number literal
          },
          "assetHint" : "assets/objects/foliage/bush_privet_01.fbx.azmodel" // key is assetHint, value is string.
   }
```

Example of a DPE row for a button callback, unpacked.  Note that all of these are machine generated, not human written.  The adapter creates them and populates them with attributes.

```xml
<Row>
    <PropertyEditor  
        Type="Button" 
        Value={ $type="pointer" value="20138795318912" pointerType="AZ::Render::EditorMeshComponent"} 
        ButtonText="Add Material Component" 
        ChangeNotify={ $type="AZ::Attribute" attribute={ $type="pointer" value="19975581020224"} instance={ $type="pointer" value="20138795318912" pointerType="AZ::Render::EditorMeshComponent"}} 
        ParentInstance={ $address="20138795318912" $type="{DCE68F6E-2E16-4CB4-A834-B6C2F900A7E9}"} 
        ParentClassData={ $address="20095839437408" $type="{20EB8E2E-D807-4039-84E2-CE37D7647CD4}"} 
        Description="Add Material Component" 
        ValueType="AZ::Render::EditorMeshComponent" 
        ParentValue={ $address="20138795318912" $type="{DCE68F6E-2E16-4CB4-A834-B6C2F900A7E9}"} 
        OnChanged={ $type="BoundAdapterMessage" adapter={ $type="pointer" value="20147378304176"} messageName="OnChanged" messageOrigin="/0/0" contextData="null"} 
        RequestTreeUpdate={ $type="BoundAdapterMessage" adapter={ $type="pointer" value="20147378304176"} messageName="RequestTreeUpdate" messageOrigin="/0/0" contextData="null"} />
</Row>
```



---------
(Below, are WIP sections scavenged from bug reports, RFCs, and code dives)

### How the DPE stores, and then executes callbacks (`InvokeOnDomValue`)
When the Adapter builds its document tree, it keeps track of any callback functions it needs to call, for example, Change Notify, in reflection context.

The DPE isn't limited to only the reflection context, however, but may need to notify and call back into the underlying data for a number of reasons.   The Adapter building the document can add metadata to existing nodes in the document tree for a number of purposes.  For example, to handle Prefab Overrides, 

It does so by adding additional DOM Nodes (ie, DOMValue type) in the metadata about a particular element.  For example,on an element where a change notify is bound to a function, like this
```cpp
   ->Attribute(AZ::Edit::ChangeNotify, &EditorMeshComponent::SomeFunctionToCall)
```

this is what it looks like in the DOM
```
root:  Object
   member[0] : "$type" : DOMValue("AZ::Attribute") string literal
   member[1] : "attribute" : Object
                    member[0] : "$type" : "pointer" string literal
                    member[1] : "value" : 0xf1231321321 __uintPtr64 literal
   member[2] : "instance" : Object
                    member[0] : "$type" : "pointer" string literal
                    member[1] : "value" : 0xf02313213) __uintPtr64 literal
                    member[2] : "pointerType" : "AZ::Render::EditorMeshComponent" string literal
 ```
 
 As JSON, the above would look like this
``` json
{
   "$type" : "AZ::Attribute",
    "attribute" : {
      "$type" : "pointer",
      "value" : "0xf1231321321"
    }
    "instance" : {
       "$type" : "pointer",
       "value" : "0xf02313213",
       "pointerType" : "AZ::Render::EditorMeshComponent"
       }
}
```

This encodes the function to call's address (attribute) as well as the "this" pointer (instance) to use when calling it.

Another way attributes can be expressed is literal values, for example, you can have an attribute bound to just a literal value like bool, like this in your reflection:
```cpp
   ->Attribute(AZ::EditorAttributes::AutoExpand, true)
```

In that case, the return type in question (true) is a `bool`, a bool is a primitive type in the DOM (think of the various types a json document supports natively).  So the DOM Representation of this is just a literal:
```
root:  DOMValue(true) bool literal
```

the JSON document representation would just be a bool literal (no reason to make a whole tree of objects to represent a bool):
```json
true
````

Another way attributes can be expressed is custom typed values, for example, a struct or class that isn't one of the basic types that you can store directly in a DOM node.  In the case of ChangeNotify, the return type is AZ::Crc32 and AZ::Crc32 is a `class` that has a member `m_value`.  It isn't itself a primitive type.  

In the code, this attribute looks like this
```cpp
 ->Attribute(AZ::Edit::Attributes::ChangeNotify, Edit::PropertyRefreshLevels::ValuesOnly)
```
Note that `Edit::PropertyRefreshLevels::ValuesOnly` is an AZ::Crc32 object, which is a c++ class, not a primitive type like bool or int.

Because it cannot store an AZ::Crc32 directly into a dom node directly, it uses reflection to write it to a DOM.  The "reflect" function for an AZ::Crc32 is this:
```cpp
void Crc32::Reflect(AZ::SerializeContext& context)
{
    context.Class<Crc32>()
        ->Field("Value", &Crc32::m_value);  // Crc32::m_value is an int
}
```

So written to a DOM it looks like this
```
root:  Object
   member[0] "Value" : literal uint32 1239761296213
```

or json, it looks like this (since an Object is a key-value pair dictionary)
```json
{
    "Value" : 1239761296213
}
```

The final way it can store a callback attribute value is in an opaque type.  It uses opaque types when it cannot serialize the type, its not declared to reflection, etc.  In that case, it internally stores it as an AZ::Any<T>, and the DOM cannot access the value, it an only unwrap it on demand.

e.g.
```cpp
   ->Attribute(SomeAttribute, SomeComplexType(12321, true, false));
```

If "SomeComplexType" is not reflected to the reflection system, the final DOM looks like this
```
root: OpaqueType (typeid is available)
```

It cannot store this to JSON, so there is no JSON equivalent (no serializer).  When the callback function is invoked, it directly marshals the Opaque Type into the return type, using azstd::any's marshalling.

You can also bind multiple different OnChange callbacks to one element in the document (since multiple different things might be interested in being notified).  If this is the case, then the root of the value just turns into an Array instead, and each element in the array is one of the above kinds of DOMValues.

