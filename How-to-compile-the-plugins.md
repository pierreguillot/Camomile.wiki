The cross-platform dependencies (libPd, Pure Data, JUCE and the VST SDK), are integrated as submodules to the repository. You need to pull the repository and its submodules:

```makefile
git clone --recursive https://github.com/pierreguillot/Camomile.git  
cd Camomile
```

### MacOS
To compile the AU, VST & VST3 plugins on MacOS, you first need to compile the static version of libPd for multi instances and multi threads. The static library is expected to be in the folder *libpd/libs*.  Thereafter, you can compile the Camomile plugins. There two options:

- Manual  
For the first step, you can compile the *libpd-osx-multi* from the project *libpd.xcodeproj* located in the *libpd* folder (don't forget to change the destination folder). Then you can compile all the targets of the the project *Camomile.xcodeproj* located in *Builds/MacOSX*. If you want the Fx version of the plugin, you must change the configuration to *ReleaseFx* or *DebugFx*.

- Command Line  
 At the root of this directory, you can do the two following commands
```makefile
xcodebuild -project libpd/libpd.xcodeproj -target libpd-osx-multi -configuration Release ONLY_ACTIVE_ARCH=NO CONFIGURATION_BUILD_DIR="./libs" | egrep -A 5 "(error|warning):"
xcodebuild -project Builds/MacOSX/Camomile.xcodeproj -configuration Release
```
And/or for the Fx version of the plugin:
```makefile
xcodebuild -project Builds/MacOSX/Camomile.xcodeproj -configuration ReleaseFx
```

If you want to modify the Camomile project, you should use *Camomile.jucer* with the Juce's projucer application. If you want to compile the Audio Unit, after generating the XCode project, you must change the type of the *include_juce_audio_plugin_client_AU.r* located in the folder *JuceLibraryCode* to *Objective-C++ preprocessor*.

### Linux
To compile VST plugins on Linux, JUCE requires a large set of dependencies, to install everything you should do this command (for further information you should refer to the JUCE documentation):
```makefile
sudo apt-get -qq update
sudo apt-get install -y libx11-dev libxrandr-dev libxinerama-dev libxcursor-dev python-dev libfreetype6-dev libgtk-3-dev libcurl4-gnutls-dev alsa libasound2-dev
sudo add-apt-repository -y ppa:webkit-team/ppa
sudo apt-get -qq update
sudo apt-get install -y libwebkit2gtk-4.0-37 libwebkit2gtk-4.0-dev
```

First, you should compile libPd with multi instance and multi threads support. The static library is expected to be in the folder *libpd/libs*. For this, you can follow the libPd documentation or do:

```makefile
make -C libpd/ UTIL=true EXTRA=true ADDITIONAL_CFLAGS="-DPDINSTANCE=1 -DPDTHREADS=1"
```
Then you can compile the Camomile plugin. The makefile are located in the folder *Builds/LinuxMakefile*. You can specify the target with with *TARGET_ARCH* (-m32 or -m64) and the configuration with *CONFIG* (Debug, DebugFx, Releaseo r ReleaseFx). For example:
```makefile
make -C Builds/LinuxMakefile/ TARGET_ARCH=-m64 CONFIG=Release
make -C Builds/LinuxMakefile/ TARGET_ARCH=-m64 CONFIG=ReleaseFx
```
### Windows

First, you should compile libPd with multi instance and multi threads support. The static library is expected to be in the folder *libpd/libs*. For this, you can follow the libPd documentation. You have to use [MinGW-w64](http://mingw-w64.org/doku.php) and to install [msys2](http://msys2.github.io/). The batch scripts offered by the libPd distribution are made for the csharp version without multi instance and multi thread supports. To compile the appropriate c version of libPd, you have change the script (or to use *libpd_mingw64_build.bat*):
```makefile
make -C libpd libpd MULTI=true ADDITIONAL_LDFLAGS="-static -static-libgcc" ADDITIONAL_CFLAGS='-DPD_LONGINTTYPE="long long"'
```

Then you can compile the Camomile plugin. The Visual Studio 2015 solution and projects are located in the folder *Builds\VisualStudio2015*. With command, you can do
```makefile
msbuild Builds\VisualStudio2015\Camomile.sln /property:Configuration=Release /property:Platform=x64
```