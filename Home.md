# Prerequisite

* clone the conan-packages repo from github

# Add a new version of a library to a recipe

* open the conandata.yml file of the recipe you want to add a version to.
* You may specify multiple versions in conandata.yml. 
* Add the version and the url of the new source tar.gz.
* Manually download the source and run 'sha256sum source-file.tar.gz' in a linux shell.
* Add the hash value from the output of sha256sum.
* Example:

```
sources:
  "0.16.2":
    url: https://bitbucket.org/odedevs/ode/downloads/ode-0.16.2.tar.gz
    sha256: b26aebdcb015e2d89720ef48e0cb2e8a3ca77915f89d853893e7cc861f810f22
  "0.16.3":
    url: https://bitbucket.org/odedevs/ode/downloads/ode-0.16.3.tar.gz
    sha256: c741dbf49bfc468ce2964824e5bc3f906ea956b1ae3594c50d351c383f03c413
```

# Build conan packages under Windows

* You need to have set up the NaoDevil framework [setup](https://github.com/NaoDevils/NDevils2015/wiki/setup) (at least the Windows part of it)
* open a "x64 Native Tools Command Promt for VS 2022" Shell from the Start Menu
* cd to the recipes directory
* run ```conan create . <version>@naodevils/stable```

# Build conan packages under Linux
* You need to have set up the NaoDevil framework [setup](https://github.com/NaoDevils/NDevils2015/wiki/setup) (the full installation)
* open a linux shell
* cd to the recipes directory
* note: You must not reuse the directory used for building the windows version - copy the recipe files to a separate directory
* run ```conan create . <version>@naodevils/stable```

# Upload conan packages to NaoDevils repo

* before doing this: ask Arne or Aaron
* make changes to the existing recipe or create a new one and test that compilation on Windows and Linux works
* clean up the recipe directory (remove build folders, etc)
* commit and push the changes to the recipe
* cd to the recipe directory
* run ```conan export . naodevils/stable```
* run ```conan upload <packagename>/<version>@naodevils/stable --all -r naodevils```
* (note: you need to know username / password to do so)
* this will upload the recipe
* Optionally: upload binary packages for Windows / Linux:
* Build the conan recipe locally for Windows (see above)
* cd to the recipe directory
* run ```conan upload <packagename>/<version>@naodevils/stable --all -r naodevils```
* Build the conan recipe locally for Linux (see above)
* cd to the recipe directory
* run ```conan upload <packagename>/<version>@naodevils/stable --all -r naodevils```
