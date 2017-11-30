### Installing the module 

The simplest way to install this module is to follow the steps below:
* Create a 'modules' directory in your main premake5.lua location.
* Clone this repository in the 'modules' directory under the 'fastbuild' location. ``cd modules && git clone https://github.com/Dandielo/premake5-fastbuild.git fastbuild``
* Add in your main premake5.lua file the following line ``require "fastbuild"``

### Prerequisites 
As because it's a bit too hard to create a compiler discovery function for each fastbuild supported compiler this module requires you to provide a ``bff`` file which will define one structure for a given compiler. 

Registering a compiler can be done with the following function in premake's global scope.

```lua
fbcompilers { 
    { 
        name = "msc64", -- Name for logging purposes 
        system = "windows", -- The compilers target machine (eg. windows, linux, etc).
        architecture = "x86_64", -- The compilers target architecture (eg. x86, x64)
        path = ".fbuild/compilers/msc64.bff" -- The file with the compiler struct definition
    }, -- More available compilers...
}
```

---
After that is done the given compiler file should define a struct which is named in the following way `platform_{system}_{architecture}`, where the `{system}` and `{architecture}` values are equal to values provided in the `fbcompilers` function.

The structure needs to have 6 keys defined to be used properly by this module:
* For compilation: `.Compiler` and default `.CompilerOptions`, required are input and output arguments for [object lists](http://www.fastbuild.org/docs/functions/objectlist.html). 
* For linking executables: `.Linker` and default `.LinkerOptions` required are input and output arguments for [executables](http://www.fastbuild.org/docs/functions/executable.html) or [dlls](http://www.fastbuild.org/docs/functions/dll.html).
* For linking libraries: `.Librarian` and default `.LibrarianOptions` required are input and output arguments for [libraries](http://www.fastbuild.org/docs/functions/library.html) (.LibrarianOptions only).

```fastbuild 
.platform_windows_x86_64 = 
[
    Using( .msc64_CompilerOptions )
    Using( .msc64_LinkerOptions )
    Using( .msc64_LibrarianOptions )
]
```
