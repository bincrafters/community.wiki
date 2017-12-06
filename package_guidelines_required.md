### build.py
The standard for this file is fully generic and requires no modifications between libraries. Of course, some libraries are special, but it's very helpful for libraries to use the generic template when possible.

### appveyor.yml
The standard for this file is fully generic and requires no modifications between libraries.  Of course, some libraries are special, but it's very helpful for libraries to use the generic template when possible. 

### .travis.yml
The standard for this file is fully generic and requires no modifications between libraries. Of course, some libraries are special, but it's very helpful for libraries to use the generic template when possible.

### ci credentials
Whenever you add a repo to travis or appveyor for building, notify @solvingj or @uilianries, or @grafikrobot and they will add the bintray credentials as the environment variables CONAN_LOGIN_USERNAME and CONAN_PASSWORD.   Please don't use your own credentials 

### LICENSE
The policy has on LICENSE has changed recently. Bincrafters recipe files should always be MIT license, and that is what should exist in the repository in a file by the name `LICENSE`. 


### package dependencies
1. Use version ranges for dependencies on Bincrafters packages rather than hardcoding version numbers

1. Only use dependencies from conan-center or bincrafters.  If you need a dependency which is in transit, or someone else's repository, we need to copy it, standardize it, and re-publish it under bincrafters. 

1.  Always reference the `stable` branch of a dependency.  There are exceptions, including Boost, and potentially Qt in the future, but use `stable` otherwise. 

### git submodules
A proper package defines all of it's dependencies via the Conan `requirements` mechanism.  Unfortunately, for any package we might want to build, almost none of the dependencies will be in Conan Center, or even Bincrafters (yet).  

Many C++ projects use git-submodules. While it is convenient to write the Conan package so that the `source()` method does a `git clone --recurse`, it would be better to go forward and create a Conan recipe and package for each dependency, and then return to the original package of interest once this effort is complete.  This builds towards a better long-term future, because those little dependencies are very likely to show up in the dependency tree of numerous other future packages. 

However, this is extremely time-consuming and overwhelming however when all you want to do is package "the library". But, by working together as a team in concert, Bincrafters can actually tackle a library and all of it's dependencies in potentially in a few hours.  This is intended to be the packaging paradigm moving forward. 

## conanfile.py
### url
Always use the URL of the git repo of the recipe

### version
Always use the version of the upstream package. There are some challenges in some cases, such as those which lack semver, or those that are currently un-released.  

#### Packages without official releases

The notation shown below is used for publishing packages where the original library does not make official releases. Thus we use a datestamp to show when the package was created:

    `gsl_microsoft/20171020@bincrafters/stable`

#### Packages without semantic versioning
The same notation is used for publishing packages where the original library does have official releases, but does not use semantic versioning. In this case, the version number is the one provided from the original library. In the case of msys2_installer, the library happens to use a datestamp:

    `msys2_installer/20161025@bincrafters/stable` 

#### Conan “latest” version convention
In some cases a version alias of “latest” is added to packages. Users can reference this version in requirements as shown in the example below to get the latest release without specifying a specific version or range:

    `msys2_installer/latest@bincrafters/stable`

** Note that using the latest alias will cause your projects to download and use an updated version as soon as it becomes available. Such library updates can potentially be breaking, so users should consider this before referencing the latest alias in a project.

### general
The template repository now features `CMakeLists.txt` template, which is listed in an `export` in the template `conanfile.txt`.  This is a wrapper that should be used when building all libraries which use CMake for the build, even when it has no dependencies.  You can tweak and add flags in this file, but most times it just serves to enforce the "Conan-managed" settings and attributes during the build. 

https://github.com/bincrafters/conan-templates/blob/master/CMakeLists.txt

### source() method

1. Favor `tools.get()` on an archive over git clone. 
1. Most times you can use a `.tar.gz` for windows and linux 
1. Validate checksums when they are provided, pass as paramter to `tools.get()`
1. We have a convention now: rename the directory that gets extracted or downloaded to "sources".  This simplifies several elements in our standard recipes. There's a feature request in progress to add a param to `tools.get()` to automate this. 

### package() method
1. Don't do `with tools.chdir("sources")`, it doesn't do what you want it to

## README.MD
### Badges
Please try to add the following banners after you've got the recipe mostly working: 
1. Bintray - Use the _latest
1. Travis - Use the latest stable branch
1. Appveyor - Use the badge that doesn't have the version in it

The following additional license badge is optional, please see LICENSE note above:
https://gist.github.com/lukas-h/2a5d00690736b4c3a7ba



