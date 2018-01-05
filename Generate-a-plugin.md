The Camomile plugins are a set of meta plugins. It means that the plugins of the distribution can't directly loaded in a digital audio workstation but must be used to generate new plugins associated with Pure Data patches that will be loadable in the digital audio workstations.

The Examples folder from the distribution contains a set of folders that can be used to generate example plugins (Bulgroz, Castafiore, GuyMoquet, MiniMock, etc.). This tutorial presents how to generate one of these plugins but the approach will be the same for all the other examples and the plugins that you'll create. 

The generation of the plugins is slightly different depending on the operating system (Windows, MacOS and Linux) and the type (Audio Unit or VST).

### Windows 

###### **Important**: On Windows, the file **libpd.dll** offered by the distribution must be installed. If you use the 32bits plugins on Windows 32bits or the 64bits plugins on Windows 64bits, the  file **libpd.dll** must be installed in the folder **C:\Windows\System32**. If you use the 32bits plugins on Windows 64bits (if your digital audio workstation is 32bits), the  file **libpd.dll** must be installed in the folder **C:\Windows\SysWOW64**.




### MacOS

