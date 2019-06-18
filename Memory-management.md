# Memory management

There are 2 aspects to memory management in spasm:

* memory allocated in D
* references to javascript/host objects

## Allocations

Currently spasm contains an allocator which allows you to construct and free objects manually, as well as an convenient dynamic array object that uses said allocator.

There is an experimental working mark-and-sweep GC that avoids the need to manually free objects.

### GC

WebAssembly has properties that simplify writing a GC a lot. For instance, there is no TLS, it is inherently singlethreaded and most of the time the stack is empty.

The GC in spasm requires the user to add roots to live objects themselves, and is currently not written to be called from D, but rather from JavaScript when there is no stack.

The `addRoot` function is templated and allows the GC to construct a type aware mark function that allows the GC to do precise scanning. The allocator is segregated into known sizes, which allows efficient setting of marking bits. Currently destructor are not called, but this will be enabled once spasm switches to an object specific allocators.

Since the mark functions runs when there is little to no stack, the only place where application state can be stored (or a pointer to it) is in a mutable global. The spa framework that is part of spasm automatically adds the root for you.

### Scheduling the GC

Currently the GC isn't scheduled and it requires the user to call the mark and free functions themselves.

## Referenced JS objects

Spasm maintains a list of js objects that are referenced by D. Objects in this list need to be removed to allow the javascript GC to free them. Currently they need to be manually released, but there is work done in master that adopts unique semantics for the D struct (JsHandle) that references JavaScript objects.

### Unique references

By making the JsHandle struct non-copyable there can only ever be one (owning) reference to a javascript object. Dip1000 and @safe allows the JsHandle struct to be passed to functions as a `scope ref` parameter, effectively allowing a temporary second or third reference that isn't allowed to escape. This way we can be sure there is still only one reference once the program flow returns to the function containing the original reference. Ultimately this avoids reference counting at the cost of making moving the JsHandle around a little bit harder. If required, the object could be boxed in a reference counted object, and passed around thusly.

## Convenience

While there are some small hurdles to take, together the GC and unique typed JsHandle solve the current memory management issues and make it very hard  for the user to leak memory.