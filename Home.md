On macOS, the JPL library does not come with the SWI installation. Some manual intervention is required. 
1. Install SWI-Prolog through [Homebrew](https://brew.sh/): `brew install swi-prolog`
2. Identify where Homebrew installed SWI: `brew --prefix swi-prolog`. In my case, it was installed in `/usr/local/opt/swi-prolog/`
3. Download the SWI install image for macOS from [here](https://www.swi-prolog.org/Download.html). Open the image and Show Package Contents of the SWI-Prolog package. Navigate to `/Contents/swipl/lib/` and copy the `jpl.jar` file to the corresponding folder from Homebrew. In my case, it was `/usr/local/Cellar/swi-prolog/8.2.4/libexec/lib/swipl/lib/`. Also copy `x86_64-darwin/libjpl.dylib` from the package to the corresponding folder. In my case, this was `/usr/local/Cellar/swi-prolog/8.2.4/libexec/lib/swipl/lib/x86_64-darwin/`.
4. At this point, all files are at their place. The remaining task is to properly link the copied dynamic library. We identify what object files are needed for `libjpl.dylib` by executing `otool -L libjpl.dylib`. In my case, this resulted in the output: 
`libjpl.dylib:
	@rpath/libjpl.dylib (compatibility version 0.0.0, current version 0.0.0)
	@rpath/libjvm.dylib (compatibility version 1.0.0, current version 1.0.0)
	@rpath/libswipl.8.dylib (compatibility version 8.0.0, current version 8.2.4)
	/usr/lib/libSystem.B.dylib (compatibility version 1.0.0, current version 1292.60.1)
	@executable_path/../Frameworks/libgcc_s.1.dylib (compatibility version 1.0.0, current version 1.0.0)`
The goal now is to make these relative paths (using the `@` symbol) absolute (except for the first one in my output as this is the file itself). This task is done by identifying where all these dylibs are located on your machine and then changing the links with the `install_name_tool` program. In my case, I executed the following commands:
- `install_name_tool -change @executable_path/../Frameworks/libgcc_s.1.dylib /usr/local/lib/gcc/10/libgcc_s.1.dylib libjpl.dylib`
- `install_name_tool -change @rpath/libjvm.dylib /Users/maxime/Library/Java/JavaVirtualMachines/openjdk-15.0.1/Contents/Home/lib/server/libjvm.dylib libjpl.dylib`
- `install_name_tool -change @rpath/libswipl.8.dylib /usr/local/Cellar/swi-prolog/8.2.4/libexec/lib/swipl/lib/x86_64-darwin/libswipl.8.dylib libjpl.dylib`

Then, finally, we need to add this to the java VM options:
`-Djava.library.path=/usr/local/Cellar/swi-prolog/8.2.4/libexec/lib/swipl/lib/x86_64-darwin/`
where you should replace the path with your corresponding installation location.

Hopefully this will be useful for future reference. I have not tried it on other platforms.