This document serves as a crash course for all the memory related functionality NabiAllocator offers. Basically, everything inside the [`Memory`](https://github.com/WzrdIsTaken/Nabi-Allocator/tree/main/NabiAllocator/NabiAllocator/Memory) folder.

_Note: Aside from this document, there is also inline documentation in the code as well as a description of the contents of each file at the top of the `.h`._

# MemoryCommand
The memory command is the centre point for NabiAllocator's functionality and allows its different functionality to work together. It is a singleton and can be accessed through `MemoryCommand::Instance`.

However, for the most part you can just leave it be and don't have to worry about it. If [`NA_OVERRIDE_NEW_DELETE`](https://github.com/WzrdIsTaken/Nabi-Allocator/wiki/Configuration#na_override_new_delete) is defined allocations and frees will be automatically routed through it, and `HeapZoneScopes` will automatically push and pop themselves using `RAII`.

# UnmanagedHeap
Custom memory allocation is great, but sometimes you just want to allocate some memory with good old `malloc`. If you do, you can use the `UnmanagedHeap` and call `Allocate` or `Free`. You can access the `UnmanagedHeap` through `MemoryCommand::GetUnmanagedHeap` or use the global `c_UnmanagedHeap` constant.

For example: <br>
`NA_SET_HEAP_ZONE_SCOPE(&c_UnmanagedHeap, c_NullMemoryTag);` <br>
`int* i = reinterpret_cast<int*>(MemoryCommand::Instance().GetUnmanagedHeap().Allocate(sizeof(int)));`

# HeapZone
Another name for the `HeapZone` would be a memory arena. `HeapZones` own blocks of memory allocated on the heap, and are templated with an allocator which manages how that memory is used. You can have multiple heap zones in a project, and even have heap zones within heap zones! `HeapZones` can be make thread safe via the [`NA_THREAD_SAFE_HEAP_ZONE`](https://github.com/WzrdIsTaken/Nabi-Allocator/wiki/Configuration#na_thread_safe_heap_zone) define.

# HeapZoneScope
`HeapZoneScopes` are used to swap between `HeapZones` or change the memory tag. They use RAII, so when a `HeapZoneScope` goes out of scope then it falls back to the previous scope. You can think of it like a stack (because, well, it is!). The `MemoryCommand` manages this stack and uses it to determine which zone to allocate to.

The NA_SET_HEAP_ZONE_SCOPE can be used to simplify the creation of a `HeapZoneScope`. 

**TODO: CODE SNIPPIT OF MULTIPLE HEAP ZONE SCOPES IN ACTION**

# Allocators
In NabiAllocator, you template a `HeapZone` with an allocator. The `HeapZone` owns a block of memory and the allocator manages the block. All allocators are templated with a settings struct, but if you just want the default behaviour you can use the `Default[AllocatorName]` typedef.

All allocators inherit from `AllocatorBase`. If you want to write your own allocator, that means all you need to do to write your own allocator is inherit from `AllocatorBase` and override the pure virtual `Allocate`, `Free`, `Reset` and `IterateThroughHeapZone` functions. Then you can just template a `HeapZone` with your allocator, and it will work like any of the prebuilt ones. Remember to override the virtual destructor and call the constructor as well.

All of these functions take the `HeapZoneInfo` struct, which contains the start and end pointer of the `HeapZone` the allocator is being used with. This can be used, for example, to check if an allocation will exceed the memory in the heap zone.

* `Allocate` takes in an `AllocationInfo` struct, which contains the size of the allocation and if [`NA_MEMORY_TAGGING`](https://github.com/WzrdIsTaken/Nabi-Allocator/wiki/Configuration#na_memory_tagging) is defined the memory tag to pack with the allocations.
* `Free` takes in the pointer to the memory to free. Note: If the free request comes through the `MemoryCommand` then the pointer will always be valid.
* `Reset` only takes in the `HeapZoneInfo`. It should reset the allocator and heapzone to its default state.
* `IterateThroughHeapZone` should return a `std::deque<AllocatorBlockInfo>` of all of the blocks of memory (allocated or free) in the heap zone.

## FreeListAllocator
A free list allocator works my maintaining a linked list of all of the free blocks of memory in an arena. When an allocation request comes in, the list is traversed to find a free block of suitable size. I found [this](https://www.youtube.com/watch?v=UTii4dyhR5c) video particularly helpful for understanding how they work.

The traversal algorithm can be customised to favour speed or space efficiency. 
* `BestFit`, the default algorithm, will find the block of memory which is the closest to the requested blocks size.
* `FirstFit` will find the first block which is large enough to fit the allocation. 

In NabiAllocator, the FreeListAllocator has a memory layout like so:
* Allocated block: `BlockHeader struct -> Payload -> Padding -> BlockPadding struct -> BlockFooter struct`
* Free block: `BlockHeader struct -> FreeListNode struct -> BlockFooter struct`

The FreeListAllocator is templated with `FreeListAllocatorSettings`. You can use this struct to set the search algorithm and leniency for the allocator. 

## StackAllocator
A stack allocator works line a stack! Memory can only be allocated and freed from the top of the stack. It is much less flexible than the free list allocator, but potentially faster in certain situations. 

In NabiAllocator, the `StackAllocator` has a memory layout like so:
* `Payload -> Padding -> BlockPadding Struct -> BlockHeader Struct`

# Memory Tagging



rememeber to order these pages

remember to mention there is lots of inline documentation in the form of comments