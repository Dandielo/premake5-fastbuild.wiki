Installation



You can also follow the steps below:

* Create a 'modules' directory in your main premake5.lua location.
* Clone this repository in the 'modules' directory under the 'fastbuild' location. ``cd modules && git clone https://github.com/Dandielo/premake5-fastbuild.git fastbuild``
* Add in your main premake5.lua file the following line ``require "fastbuild"``


After thinking through how to refactor the compiler discovery functions I've decided to drop this feature because there are too many cases to cover. 
Instead I've decided to provide an utility to provide your own compiler.