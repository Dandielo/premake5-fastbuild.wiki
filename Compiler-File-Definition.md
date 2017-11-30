## Why not discovering available compilers?

To keep this module simple, it wont provide any compiler discovery mechanism when generating fastbuild projects. This topic is too broad and would only be helpful for a handful of people. 

Because of this you need to provide the compiler definitions yourself and inform the module about these definitions. 

## The compiler file 

Each compiler file needs only to provide one FastBuild structure named in a certain way. 
The structure name needs to start with the 'platform' prefix followed by the `system` and `architecture` it's going to be used for, everything joined with a underscore character. 

So in the end we get the following structure template `.platform_{system}_{architecture}`. 

_**Note:** The 'platform' prefix does not refer to a premake 'platform', because the later is just a configuration construct._


 
Because how premake5 treats **'platforms'** in general the 