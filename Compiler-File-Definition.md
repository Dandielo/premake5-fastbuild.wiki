## Why not discovering available compilers?

To keep this module simple, it wont provide any compiler discovery mechanism when generating fastbuild projects. This topic is too broad and would only be helpful for a handful of people. 

Because of this you need to provide the compiler definitions yourself and inform the module about these definitions. 

## The compiler file 

Each compiler file needs only to provide one FastBuild structure named in a certain way. 
The structure name needs to start with the 'platform' prefix followed by the `system` and `architecture` it's going to be used for, everything joined with a underscore character. 

So in the end we get the following structure template `.platform_{system}_{architecture}`. 

_**Note:** The 'platform' prefix does not refer to a premake 'platform', because the later is just a configuration construct._

The `{system}` refers to premake5's `system` function, which defines the system for which a particular configuration will be compiled, and the `{architecture}` should be the same value which is used for premake5's `architecture` function. 

Both functions need to be set in your premake5 configuration explicitly to make sure this module can find a valid compiler for each configuration. _(either globally or for each configuration)_
 