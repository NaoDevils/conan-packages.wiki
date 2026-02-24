
# Build Conan packages locally for Windows
* You need to have set up the NaoDevil framework [setup](https://github.com/NaoDevils/NDevils2015/wiki/setup) (at least the Windows part of it)
* Make sure that you have conan version <2.00 installed: ``` pip show conan ```
    * Otherwise do ``` pip uninstall conan ``` and then ``` pip install "conan==1.*" ```
* Check your conan profile (should be in ```C:\Users\<username>\.conan\profiles\default```) to be like this:
```
[settings]
os=Windows
os_build=Windows
arch=x86_64
arch_build=x86_64
compiler=Visual Studio
compiler.version=17
compiler.cppstd=20
compiler.runtime=MD
build_type=Release
[options]
[build_requires]
[env]
```
* Hint: when running cmake configuration in Visual Studio, cmake prints the required profile. Example:
```
1> [CMake] Configuration:
1> [CMake] [settings]
1> [CMake] arch=x86_64
1> [CMake] arch_build=x86_64
1> [CMake] build_type=RelWithDebInfo
1> [CMake] compiler=Visual Studio
1> [CMake] compiler.cppstd=20
1> [CMake] compiler.runtime=MD
1> [CMake] compiler.version=17
1> [CMake] os=Windows
1> [CMake] os_build=Windows
1> [CMake] *:build_type=Release
1> [CMake] [options]
1> [CMake] [build_requires]
1> [CMake] [env]
```
* Note: ```*:build_type=Release``` causes cmake to use Release as build type when searching for delendencies 
* open a "x64 Native Tools Command Promt for VS 2022" Shell from the Start Menu
* cd to the recipe directory (example: conan-packages/ode)
* run ```conan create . <version>@_/_```

# Build Conan packages locally for Linux

* You need to have set up the NaoDevil framework [setup](https://github.com/NaoDevils/NDevils2015/wiki/setup) (the full installation)
* open a linux shell
* check you conan profile (typically in ```~/.conan/profiles/default```) to look like this:
```
[settings]
os=Linux
os_build=Linux
arch=x86_64
arch_build=x86_64
compiler=gcc
compiler.version=11
compiler.libcxx=libstdc++
build_type=Release
[options]
[build_requires]
[env]
```
* cd to the recipe directory (example: conan-packages/ode)
* note: You must not reuse the directory used for building the windows version - copy the recipe files to a separate directory
* run ```conan create . <version>@_/_```

# Upload conan packages to NaoDevils repo

* before doing this: ask Arne or Aaron
* make changes to the existing recipe or create a new one and test that compilation on Windows and Linux works
* clean up the recipe directory (remove build folders, etc)
* commit and push the changes to the recipe
* cd to the recipe directory
* run ```conan export . <packagename>/<version>@/```
* run ```conan upload -r naodevils --all <packagename>/<version>```
* (note: you need to know username / password to do so)
* this will upload the recipe
* Optionally: upload binary packages for Windows / Linux:
* Build the conan recipe locally for Windows (see above)
* cd to the recipe directory
* run ```conan upload -r naodevils --all <packagename>/<version>@_/_```
* Build the conan recipe locally for Linux (see above)
* cd to the recipe directory
* run ```conan upload -r naodevils --all <packagename>/<version>@_/_```