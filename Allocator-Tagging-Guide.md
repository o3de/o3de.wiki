O3DE Allocators are setup to allow using a hierarchy structure for tagging memory from specific base allocators.  

The main base allocators of O3DE are
1. The [OS Allocator](https://github.com/o3de/o3de/blob/fc7f51a5748612eb069ec4623908311e2af99915/Code/Framework/AzCore/AzCore/Memory/OSAllocator.h#L19-L25) which delegates to the operating System `malloc` call.
1. The [System Allocator](https://github.com/o3de/o3de/blob/development/Code/Framework/AzCore/AzCore/Memory/SystemAllocator.h#L17-L25) which uses the memory [High Performance Allocator Schema](https://github.com/o3de/o3de/blob/fc7f51a5748612eb069ec4623908311e2af99915/Code/Framework/AzCore/AzCore/Memory/HphaAllocator.h#L16-L28) under the hood for allocating memory.
1. The [Pool Allocator](https://github.com/o3de/o3de/blob/fc7f51a5748612eb069ec4623908311e2af99915/Code/Framework/AzCore/AzCore/Memory/PoolAllocator.h#L196-L202) which uses a pool of memory for allocating specific block sizes of memory in O(1)
1. The [Thread Pool Allocator](https://github.com/o3de/o3de/blob/development/Code/Framework/AzCore/AzCore/Memory/PoolAllocator.h#L225-L228) which is a thread safe implementation of the pool allocator, where separate pools are allocated on different threads.

This guide provides examples on how to inherit an O3DE Allocator and order to track memory for a specific system(such as Animation or Prefabs)

### Piggybacking off of an Existing allocator

To piggyback off of an existing allocator, The base allocator class can be wrapped in the `AZ::ChildAllocatorSchema` template.  
An inherited class should then be added that implements the `AZ_RTTI` macro which allows providing a user readable name for the new allocator itself

#### Ex. Create an allocator for the PrefabSystem that uses the SystemAllocator for it's allocation
```c++
class PrefabSystemAllocator final
    : public AZ::ChildAllocatorSchema<AZ::SystemAllocator>
{
    using Base = AZ::ChildAllocatorSchema<AZ::SystemAllocator>;
    public:
        AZ_RTTI(PrefabSystemAllocator, "{CD8443AE-BC56-4C46-AF3A-6633C2C0E694}", Base);
    };

    using PrefabSystemStdAllocator = AZ::AZStdAlloc<AZ::PrefabSystemAllocator>;
```

The above allocator can be used with a class via specifying the `AZ_CLASS_ALLOCATOR` macro or used with an AZStd container such as an `AZStd::vector, AZStd::basic_string, AZStd::unordered_map, etc...` by using the `AZ::AZStdAlloc` template to convert the O3DE Allocator into a standard allocator.

Side Note: A random UUID should be generated for the new allocator.
This can be done on Windows using the Create GUID tool which is available in the Visual Studio Tools -> Create Guid menu.  
![image](https://github.com/o3de/o3de/assets/56135373/b02d6a62-535c-46e3-ba17-e6cfc42d25a7)

Alternatively a random UUID can be created using the Python [UUID](https://docs.python.org/3/library/uuid.html#command-line-usage) module using the  following one liner
```bash
python -c "import uuid; print(f'{{{str(uuid.uuid4()).upper()}}}');"
```

### Using the PrefabSystemAllocator for prefab classes/structures

PrefabSystemComponent.h
```c++
class PrefabLoader final
    : public PrefabLoaderInterface
{
    public:
        AZ_TYPE_INFO_WITH_NAME_DECL(PrefabLoader);
        AZ_RTTI_NO_TYPE_INFO_DECL();
        AZ_CLASS_ALLOCATOR_DECL;
};

class PrefabSystemComponent
    : public AZ::Component
{
public:
    AZ_COMPONENT_DECL(PrefabSystemComponent);
private:
    using TemplateContainerUsingCustomAllocator = AZStd::vector<Template, PrefabSystemStdAllocator>;
};
```

PrefabSystemComponent.cpp
```c++
AZ_TYPE_INFO_WITH_NAME_IMPL(PrefabLoader, "PrefabLoader", "{A302B072-4DC4-4B7E-9188-226F56A3429C}");
AZ_RTTI_NO_TYPE_INFO_IMPL(PrefabLoader, PrefabLoaderInterface);
AZ_CLASS_ALLOCATOR_IMPL(PrefabLoader, PrefabSystemAllocator)

AZ_COMPONENT_IMPL_WITH_ALLOCATOR(PrefabSystemComponent, "{27203AE6-A398-4614-881B-4EEB5E9B34E9}", PrefabSystemAllocator);
```

### Checking the allocator memory at runtime

The [sys_DumpAllocator](https://github.com/o3de/o3de/pull/16864) Console Command can be used via the AZ Console system to dump the memory allocations of any active allocations.

Sample output could look as follows
```
[CONSOLE] Executing console command 'sys_DumpAllocators'
(mem) - 3 allocators active
(mem) - Index,Name,Used kb,Reserved kb,Consumed kb
(mem) - 0,OSAllocator,2206.27,2097152.00,2097152.00
(mem) - 1,SystemAllocator,331737.88,2097152.00,2097152.00
(mem) - 2,PrefabSystemAllocator,50000.62,2097152.00,2097152.00
```

