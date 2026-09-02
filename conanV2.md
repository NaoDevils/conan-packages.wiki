
# Build Conan packages locally for Windows
* You need to have set up the NaoDevil framework [setup](https://github.com/NaoDevils/NDevils2015/wiki/setup) (at least the Windows part of it)
* Make sure that you have conan version >2.00 installed: ``` pip show conan ```
    * Otherwise do ``` pip uninstall conan ``` and then ``` pip install conan ```
* Check your conan profile (should be in ```C:\Users\<username>\.conan2\profiles\default```) to be like this:
```
[settings]
arch=x86_64
build_type=Release
compiler=msvc
compiler.cppstd=20
compiler.runtime=dynamic
compiler.runtime_type=Release
compiler.version=194
os=Windows
```
* Hint: when running cmake configuration in Visual Studio, cmake prints the required profile. Example:
```
1> [CMake] ======== Input profiles ========
1> [CMake] Profile host:
1> [CMake] [settings]
1> [CMake] arch=x86_64
1> [CMake] build_type=Release
1> [CMake] compiler=msvc
1> [CMake] compiler.cppstd=20
1> [CMake] compiler.runtime=dynamic
1> [CMake] compiler.runtime_type=Release
1> [CMake] compiler.version=194
1> [CMake] os=Windows
1> [CMake] [conf]
1> [CMake] tools.cmake.cmaketoolchain:generator=Ninja Multi-Config
1> [CMake] 
1> [CMake] Profile build:
1> [CMake] [settings]
1> [CMake] arch=x86_64
1> [CMake] build_type=Release
1> [CMake] compiler=msvc
1> [CMake] compiler.cppstd=20
1> [CMake] compiler.runtime=dynamic
1> [CMake] compiler.runtime_type=Release
1> [CMake] compiler.version=194
1> [CMake] os=Windows
1> [CMake] 
```
* Note: ```*:build_type=Release``` causes cmake to use Release as build type when searching for dependencies 
* open a "x64 Native Tools Command Promt for VS 2022" Shell from the Start Menu
* cd to the recipe directory (example: conan-packages/ode)
* run ```conan create . --version=<version>```
* if conan create fails because of missing dependencies you may add "--build=missing"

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
* run ```conan create . --version=<version>```
* if conan create fails because of missing dependencies you may add "--build=missing"

# Upload conan packages to RuhrbotDevils repo

* before doing this: ask Arne or Aaron
* make changes to the existing recipe or create a new one and test that compilation on Windows and Linux works
* clean up the recipe directory (remove build folders, etc)
* commit and push the changes to the recipe
* cd to the recipe directory
* run ```conan upload -r ruhrbotdevils <packagename>/<version>```
* (note: you need to know username / password to do so)
* this will upload the recipe and any binary packages that have already been built for that version
* Build the conan recipe locally for Linux (see above)
* cd to the recipe directory
* run ```conan upload -r ruhrbotdevils <packagename>/<version>```