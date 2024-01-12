# Import
The easiest way to import the library is to download (or just copy/paste the contents of!) the single header file ([!NabiAllocator.h](https://github.com/WzrdIsTaken/Nabi-Allocator/blob/main/!NabiAllocator.h)) and add it to your project. 

# Config
At the top of the single header is a list of `#defines`. By enabling or disabling these you can configure NabiAllocator. 

**Important Note:** NabiAllocator is tested and benchmarked using `GoogleTest`. If your project is not using the `GoogleTest` library, or you don't want NabiAllocator's tests to run, comment out the `NA_TESTS`, `NA_BENCHMARKS` and `NA_WORKFLOWS` defines.

To learn more about the defines, please see the [Configuration](https://github.com/WzrdIsTaken/Nabi-Allocator/wiki/Configuration) page. By default NabiAllocator is setup to be as general purpose as possible, though you may want to route asserts and logging through your projects system and use the short namespace. Details on both these topics can be found on the Configuration page.

# Initialization
_Note - in the following code snippets the `nabi_allocator` or `na` namespace has been omitted for brevity_

To initialize NabiAllocator, first create a `HeapZone`. For this to be global, do it before your main application loop. 

`HeapZone<[allocator type (1)]> heapZone = { [zone parent (2)], [zone size (3)], [zone debug name (4)] };`
1. Out of the box NabiAllocator has two types of allocators - `FreeListAllocator` and `StackAllocator`. Both allocators can be customised with their respective settings, but both also have a typedef `Default` variant for simplicity. For a global allocator, the `FreeListAllocator` is the best choice, so for a quick start template the `HeapZone` with `DefaultFreeListAllocator`. To learn more about the allocators, see the documentation [TODO LINK THIS]. 
2. A `HeapZone` by default uses `malloc` to create its pool of memory. However, if a zone has a parent then the its pool of memory will be allocated from the parents pool. If a zone does not have a parent, like in this case, use the constant `HeapZoneBase::c_NoParent`.
3. `HeapZone`s must be initialized with size. This size refers to the amount of memory the `HeapZone` will represent. You can use the operator overloads defined in the inline namespace [`memory_operators`](https://github.com/WzrdIsTaken/Nabi-Allocator/blob/main/NabiAllocator/NabiAllocator/Memory/Inc/MemoryConstants.h) for brevity. For example, the zone size could be set to `2_GB`. For an idea of how big the heap zone should be, you can use Visual Studio's [diagnostic tools](https://learn.microsoft.com/en-us/visualstudio/profiling/profiling-feature-tour?view=vs-2022) or your IDEs equivalent and profile your application. Don't worry though, if an allocation exceeds a heap zones size then it will fall back to `malloc` as long as `NA_MALLOC_IF_OUT_OF_MEMORY` is defined. 
4. Finally, a debug string name can be set for the zone. This string will only be stored if `NA_DEBUG` is defined.

After these steps, your first `HeapZone` should look something like `HeapZone<DefaultFreeListAllocator> heapZone = { HeapZoneBase::c_NoParent, 1_GB, "MyHeapZone" };`!

The second and final step is to set the `HeapZone` as the active zone. You can do this with the `NA_SET_HEAP_ZONE_SCOPE` macro. This macro takes in two arguments, a `HeapZone` and a `memory_tag`. We won't worry about memory tagging yet, so you can just use the `c_NullMemoryTag` constant like so `NA_SET_HEAP_ZONE_SCOPE(&heapZone, c_NullMemoryTag);`.

And there you have it! That's all you need to do to setup NabiAllocator. For even more brevity you can combine these two lines into one with the `NA_MAKE_HEAP_ZONE_AND_SET_SCOPE` macro like follows: `NA_MAKE_HEAP_ZONE_AND_SET_SCOPE(HeapZone<[allocator type]>, [zone parent], [zone size], [zone debug name], [memory tag]);`.

Now as long as `NA_OVERRIDE_NEW_DELETE` is defined all heap allocations will be automatically routed through the top `HeapZone`. Otherwise you can directly call `HeapZone::Allocate`.

# More Information
For more information about NabiAllocator check out the Documentation. Some pages I recommend are:
* Understanding HeapZoneScope [TODO LINK]
* Memory Tagging [TODO LINK]

For examples of NabiAllocator in use, see the [FullWorkflow.cpp](https://github.com/WzrdIsTaken/Nabi-Allocator/blob/main/NabiAllocator/NabiAllocator/Tests/Src/Workflows/FullWorkflow.cpp) file.



