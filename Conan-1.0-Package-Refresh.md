Conan 1.0 gonna be released somewhen in December 2017 / January 2017, introducing a variety of cosmetic and maintainability improvements, and a few breaking changes for a few packages.

Bincrafters team will be updating majority of recipes in order to ensure none of the existing `stable` branch packages are broken.

# check list
## Functional
### appveyor.yml
* add MinGW to CI
### .travis.yml
* remove dot versions from GCC (except 4.x)
* add GCC 7
* add Xcode 9
* add Clang 5.0
* remove Xcode 8.2
### conanfile.py
* add attribute `source_subfolder = "sources"`
* rename downloaded sources directory to "sources" in `source()` method
* use version ranges for all dependencies
* remove build tool packages from all `build_requires`
* replace `if windows` with `if visual studio`
* add some standardized logging in recipes
* remove/replace deprecated conan methods   
  * (e.g. `ConfigureEnvironment`, `conan_info()`, `config()`, `dev_requires`, etc.)
* ensure FindXXX.cmake and xxx.pc (pkg-config) files are exported, if applicable
* deprecation: replace `conanfile_directory` with ` source_folder` or `build_folder`
* deprecation: ensure `import os` statement is used (not `from conans import os`)
* make all PATH modifications from build tools optional
### build.py
* abstract out all the code in build.py somehow

## Cosmetic
### On Github
* add the original library homepage on Github project page
### conanfile.py
* change licensing in conanfile to name of license such as "MIT"
* use parens style for `requires = (` rather than appending each line with `\`
* minor style adjustments: fix pep8, linter warnings, trailing spaces, etc.
### README.md
* Use new template
  * Put correct badge URLs in table
  * Ensure Travis badge uses `stable` branch always
  * Ensure Bintray badge uses `latest`

### Licensing
* change license filename to LICENSE.md
* change license to be captured via "exports" attribute 
* replace version-specific bintray badge in readme with latest (maybe)
* add link on readme to new community/issues page
* add author to `conanfile.py`: `author = "Bincrafters <bincrafters@gmail.com>"`
* add line in `build.py` for additional conan repo (for users to test under their own github)

## questionable

* add iOS builds?
* add Android builds?
* add Raspberry Pi builds?
* add UWP/WindowsStore/WindowsPhone/WindowsRT builds?
* add Clang/Windows builds?
* license badges?
* add arm builds - ci provided by worksonarm.com
