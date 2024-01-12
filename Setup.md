# Import
The easiest way to import the library is to download (or just copy/paste the contents of!) the single header file ([!NabiAllocator.h](https://github.com/WzrdIsTaken/Nabi-Allocator/blob/main/!NabiAllocator.h)) and add it to your project. 

# Config
At the top of the single header is a list of `#defines`. By enabling or disabling these you can configure NabiAllocator. 

**Important Note:** NabiAllocator is tested and benchmarked using `GoogleTest`. If your project is not using the `GoogleTest` library, or you don't want NabiAllocator's tests to run, comment out the `NA_TESTS`, `NA_BENCHMARKS` and `NA_WORKFLOWS` defines.

To learn more about the defines, please see the [Configuration](https://github.com/WzrdIsTaken/Nabi-Allocator/wiki/Configuration) page. By default NabiAllocator is setup to be as general purpose as possible, though you may want to route asserts and logging through your projects system and use the short namespace. Details on both these topics can be found on the Configuration page.




