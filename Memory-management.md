# Memory management

There are 2 aspects to memory management in spasm:
* memory allocated in D
* references to javascript/host objects

## Allocations

Currently spasm contains an allocator which allows you to construct and free objects manually, as well as an convenient dynamic array object that uses said allocator. There is an experimental working mark-and-sweep GC that avoids the need to manually free objects.

## Referenced JS objects

Spasm maintains a list of js objects that are referenced by D. Objects in this list need to be removed to allow the javascript GC to free them. As of yet they need to be manually released in the D code. There is  already work in master that adopts unique semantics for D objects that reference JavaScript objects. By making the JsHandle struct non-copyable  there can only be one reference to a javascript object. Dip1000 and @safe allows the JsHandle struct to be passed to functions as a `scope ref` parameter.