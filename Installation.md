The simplest way to install this module is to follow the steps below:
* Create a 'modules' directory in your main premake5.lua location.
* Clone this repository in the 'modules' directory under the 'fastbuild' location. ``cd modules && git clone https://github.com/Dandielo/premake5-fastbuild.git fastbuild``
* Add in your main premake5.lua file the following line ``require "fastbuild"``

Next you need to define compilers that will be available for use with the ``fbcompilers`` function. 