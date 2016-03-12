> If you want to compile the plugin as a VST, you should put the VST SDK in the *ThirdParty/Vst* folder. VST is a trademark of Steinberg Media Technologies GmbH. Please register the SDK via the 3rd party developper license on Steinberg site.

 - On Linux:
  - *X11* must be installed:
    - sudo apt-get install libx11-dev
    - sudo apt-get install libxrandr-dev
    - sudo apt-get install libxinerama-dev
    - sudo apt-get install libxcursor-dev
  - *Freetype* must be installed:
    - sudo apt-get install python-dev libfreetype6-dev
  - Available architectures:
    - m32
    - m64
    - arm v6
    - arm v7
  - Available configurations:
    - Debug
    - Release
  - Instructions example:
    - cd Builds/LinuxMakefile
    - make (default) or make TARGET_ARCH=-m64 CONFIG=Release

 - On Mac:
  - Use the Xcode project.

- On Windows:
  - *pthread-win32* must be installed:
   - 
