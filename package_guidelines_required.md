## build.py
The standard for this file is fully generic and requires no modifications between libraries. Of course, some libraries are special, but it's very helpful for libraries to use the generic template when possible.

### `--build missing`
Do not use `--build missing` in your `build.py` files.  This is not the default for a reason.  It might be useful to turn this on temporarily for testing, but it should not be left turned on in `build.py` long-term. 

### filtering builds
Please pull out filter logic into a separate function which return bools, and use python's "filter" method. Example: 
```python
def _is_valid_abi(build):
    compiler = build.settings['compiler']
    version = build.settings['compiler.version']
    libcxx = build.settings['compiler.libcxx']
    if compiler == 'gcc' and float(version) > 5:
        return libcxx == 'libstdc++11'
    return True
```
And then in the `if __name__ == "__main__":` block: 
```
    builder.add_common_builds(shared_option_name=name + ":shared")
    if get_os() == "Linux":
        builder.builds = filter(_is_valid_abi, builder.builds)
```

## appveyor.yml
The standard for this file is fully generic and requires no modifications between libraries.  Of course, some libraries are special, but it's very helpful for libraries to use the generic template when possible. 

## .travis.yml
The standard for this file is fully generic and requires no modifications between libraries. Of course, some libraries are special, but it's very helpful for libraries to use the generic template when possible.

## LICENSE
The policy has on LICENSE has changed recently. Bincrafters recipe files should always be MIT license, and that is what should exist in the repository in a file by the name `LICENSE`. 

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

    msys2_installer/20161025@bincrafters/stable 

#### Conan "latest" version convention
In some cases a version alias of “latest” is added to packages. Users can reference this version in requirements as shown in the example below to get the latest release without specifying a specific version or range:

    msys2_installer/latest@bincrafters/stable

** Note that using the latest alias will cause your projects to download and use an updated version as soon as it becomes available. Such library updates can potentially be breaking, so users should consider this before referencing the latest alias in a project.

### CMake
The template repository now features `CMakeLists.txt` template, which is listed in an `export` in the template `conanfile.txt`.  This is a wrapper that should be used when building all libraries which use CMake for the build, even when it has no dependencies.  You can tweak and add flags in this file, but most times it just serves to enforce the "Conan-managed" settings and attributes during the build. 

https://github.com/bincrafters/conan-templates/blob/master/CMakeLists.txt

### settings.compiler
Windows does not necessarily imply Visual Studio, there are at least GCC (e.g. MinGW) and Clang for Windows.  Thus, don't write conditions like:  

    if self.settings.os == "Windows": 
        self.run("cl")

write instead:  

    if self.settings.compiler == "Visual Studio": 
        self.run("cl")

### settings.arch
Don't assume there are only two architectures like x86 and x64, there are at least many variations of ARM (even on Windows, yes) so don't write conditions like:

    flags = "-m32" if self.settings.arch = 'x86' else = "-m64"

write instead:  

    flags = {'x86': '-m32', 'x86_64': '-m64'}.get(str(self.settings.arch))

### settings - restrictions
Don't restrict operating system and arch with the following strategy, even though I think this is in the Conan documentation as a suggestion.  It turns out that this prevents cross-building scenarios. 

    settings = {"os" : ["Windows", "Macos", "Linux"], "arch" : ["x86_64"]}

Instead, do this: 
```
    def config_options(self):
        # Checking against self.settings.* would prevent cross-building profiles from working
        if tools.detected_architecture() != "x86_64":
            raise Exception("Unsupported Architecture.  This package currently only supports x86_64.")
        if platform.system() not in ["Windows", "Darwin", "Linux"]:
            raise Exception("Unsupported System. This package currently only support Linux/Darwin/Windows")
```

### source() method

1. Favor `tools.get()` on an archive over git clone. 
1. Most times you can use a `.tar.gz` for windows and linux 
1. Validate checksums when they are provided by upstream, pass as parameter to `tools.get()`
1. We have a convention now: rename the directory that gets extracted or downloaded to "sources".  This simplifies several elements in our standard recipes. There's a feature request in progress to add a param to `tools.get()` to automate this. 

### package() method
Don't do `with tools.chdir("sources")`, it doesn't do what you want it to

## README.MD & LICENSE.MD
### General
Please use the bincrafter's README generator to generate a README.md and LICENSE.md for your conan recipe repository.

The tool can be downloaded from: https://github.com/bincrafters/conan-readme-generator

To install it, clone the repository and use pip to install it locally:
```
git clone https://github.com/bincrafters/conan-readme-generator
cd conan-readme-generator
pip install .
```
You need a working "git" installation in your environment PATH.

To use it you need to: 

* ```cd your-conan-recipe-project```
* optionally checkout the branch you want to generate a README.md for. 
* Just execute: ```conan-readme-generator```

Note that a valid conan recipe (conanfile.py) must be present in the directory you execute the generator in.

Also be aware that the generator will overwrite your existing README.md.

Apart from the README.md generated, a LICENSE.md file with an MIT license will be generated.
Remember to rerun ```conan-readme-generator``` if you make changes to your recipe or you add CI to your repository.
You can also use your own template (see the command line options with ```conan-readme-generator --help```.

The generator will automatically add to your README.md suitable Appveyor and Travis badges, provided this is setup properly.

### Badges
Please try to add the following banners after you've got the recipe mostly working: 
1. Bintray - Use the _latest
1. Travis - Use the latest stable branch
1. Appveyor - Use the badge that doesn't have the version in it

The following additional license badge is optional, please see LICENSE note above:
https://gist.github.com/lukas-h/2a5d00690736b4c3a7ba

## test_package

Our standard for test_package are nice in that you only need to change `test_package.cpp` contents in most cases. The `conanfile.py` and `CMakeLists.txt` are made to be generic.  Special circumstances might require some changes to the other files such as for C only libraries, but try to avoid if possible.

Please write the actual minimum contents of a file you can to prove that `include` and linking works.  Do not use examples from the author, do not test that methods do the right thing. Do not use a test framework, even Catch.  Just use a `main()` method that gets fun from the `test()` method in `conanfile.py`.  

