The cross-platform dependencies (libPd, Pure Data, JUCE and the VST SDK), are integrated as submodules to the repository. You need to pull the repository and its submodules:

```
git clone --recursive https://github.com/pierreguillot/Camomile.git  
cd Camomile
```

#### MacOS
To compile the AU, VST & VST3 plugins on MacOS, you first need to compile the static version of libPd for multi instances and multi threads. The static library is expected to be in the folder *libpd/libs*. At the root of this directory, you can do the two following commands to generate the libpd project using CMake:
```
mkdir Dependencies/LibPd/build 
mkdir Dependencies/LibPd/build/xcode/ 
cd Dependencies/LibPd/build/xcode
cmake -GXcode ../..
cd ../../../..
```

Thereafter, you can compile both libpd and the Camomile plugins using the scheme *Camomile-libpd* from the Xcode workspace *Camomile* or using the command: 
```
xcodebuild -workspace Camomile.xcworkspace -scheme Camomile-libpd -configuration Release
```

If you want to modify the Camomile projects, you should use *Camomile.jucer* and *CamomileFx.jucer* located in the *Instrument* and the *Effect* folders with the Juce's projucer application. If you want to compile the Audio Unit, after generating the XCode projects, you must change the type of the *include_juce_audio_plugin_client_AU.r* located in the folder *JuceLibraryCode* to *Objective-C++ preprocessor*.

#### Linux
To compile VST plugins on Linux, JUCE requires a large set of dependencies, to install everything you should do this command (for further information you should refer to the JUCE documentation):
```bash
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
#### Windows

First, you should compile libPd with multi instance and multi threads support. The static library is expected to be in the folder *libpd/libs*. For this, you can follow the libPd documentation. You have to use [MinGW-w64](http://mingw-w64.org/doku.php) and to install [msys2](http://msys2.github.io/). The batch scripts offered by the libPd distribution are made for the csharp version without multi instance and multi thread supports. To compile the appropriate c version of libPd, you have change the script (or to use *libpd_mingw64_build.bat*):
```makefile
make -C libpd libpd MULTI=true ADDITIONAL_LDFLAGS="-static -static-libgcc" ADDITIONAL_CFLAGS='-DPD_LONGINTTYPE="long long"'
```

Then you can compile the Camomile plugin. The Visual Studio 2015 solution and projects are located in the folder *Builds\VisualStudio2015*. With command, you can do
```bash
msbuild Builds\VisualStudio2015\Camomile.sln /property:Configuration=Release /property:Platform=x64
```