### Installing the module 

The simplest way to install this module is to follow the steps below:
* Create a 'modules' directory in your main premake5.lua location.
* Clone this repository in the 'modules' directory under the 'fastbuild' location. ``cd modules && git clone https://github.com/Dandielo/premake5-fastbuild.git fastbuild``
* Add in your main premake5.lua file the following line ``require "fastbuild"``

### Prerequisites 
As because it's a bit too hard to create a compiler discovery function for each fastbuild supported compiler this module requires you to provide a ``bff`` file which will define one structure for a given compiler. 

Registering a compilers can be done with the following function in premake's global scope.

```lua
fbcompilers { 
    { 
        name = "msc64", -- Name for logging purposes 
        system = "windows", -- The compilers target machine (eg. windows, linux, etc).
        architecture = "x86_64", -- The compilers target architecture (eg. x86, x64)
        path = ".fbuild/compilers/msc64.bff" -- The file with the compiler struct definition
    }
}
```


Next you need to define compilers that will be available for use with the ``fbcompilers`` function. 