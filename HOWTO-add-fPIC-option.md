in order to add fPIC options, modify your **conanfile.py** by adding highlighted lines:
<pre>
    options = {"shared": [True, False], <b>"fPIC": [True, False]</b>}
    default_options = "shared=False", <b>"fPIC=True"</b>
</pre>
also, you'll need **configure** method to skip fPIC for Visual Studio (if your recipe supports MSVC, ofcourse):
```
    def configure(self):
        if self.settings.compiler == 'Visual Studio':
            del self.options.fPIC
```
for CMake-based projects, modify your **build** method:
<pre>
    def build_cmake(self):
        cmake = CMake(self, generator='Ninja')
        <b>if self.settings.compiler != 'Visual Studio':
            cmake.definitions['CMAKE_POSITION_INDEPENDENT_CODE'] = self.options.fPIC</b>
</pre>
for autotools-based project, you may just need:
<pre>
if self.settings.compiler != 'Visual Studio':
    env_build.fpic = self.options.fPIC
</pre>
or alternatively, if configure provides **--with-pic** option:
<pre>
if self.settings.compiler != 'Visual Studio' and self.options.fPIC:
    configure_args.append('--with-pic')
</pre>