The last step before using the plugin is the installation in the audio plugins' location specific to the digital audio workstation (please refer to the digital audio workstation documentation) or to the operating system's default audio plugins' location.

---
**Important: If you didn't read the previous section [How to generate plugins](https://github.com/pierreguillot/Camomile/wiki/How-to-generate-plugins), you won't be able to use Camomile properly. MacOS users can also watch this [tutorial](https://vimeo.com/253586694).**

#### MacOS

Copy the VST (*.vst*), VST3 (*.vst3*) or Audio Unit (*.component*) packages to their respectives locations ([Default VST & VST3 location](https://helpcenter.steinberg.de/hc/fr/articles/115000171310-VST-plug-in-locations-on-Mac-OS-X-and-macOS) and [Default Audio Unit location](https://support.apple.com/en-us/HT201532)).

![tutorial 1 11](https://user-images.githubusercontent.com/1409918/34666477-e1521bc8-f464-11e7-93b7-70aba976c54d.png)     

#### Linux
 
Copy the plugin folder that now contains the VST plugin itself (*.lib*) and its dependencies (the patches, the text file, etc.) to its specific location ([Default VST location](http://www.manual.ardour.org/working-with-plugins/getting-plugins)).

###### **Important**: On Linux, the file **libpd.so** must be installed. Unfortunately, I forgot to add it to the distribution. I will fix this for the version 1.0.3 but for the moment, please refer to this issue: [#89](https://github.com/pierreguillot/Camomile/issues/89).

![tutorial 1 12](https://user-images.githubusercontent.com/1409918/34666622-896819b6-f465-11e7-95ca-a08cfd558a70.png)  

#### Windows
   
Copy the plugin folder that now contains the VST (*.dll*) and/or VST3 (*.vst3*) plugin and its dependencies (the patches, the text file, etc.) to its specific location ([Default VST & VST3 location](https://helpcenter.steinberg.de/hc/fr/articles/115000177084-VST-plug-in-locations-on-Windows)).

###### **Important**: On Windows, the file **libpd.dll** offered by the distribution must be installed. If you use the 32bits plugins on Windows 32bits or the 64bits plugins on Windows 64bits, the  file **libpd.dll** must be installed in the folder **C:\Windows\System32**. If you use the 32bits plugins on Windows 64bits (if your digital audio workstation is 32bits), the  file **libpd.dll** must be installed in the folder **C:\Windows\SysWOW64**.

![tutorial 1 13](https://user-images.githubusercontent.com/1409918/34666758-2b434c38-f466-11e7-8d0e-cc250f48e7bd.png)

---

The plugin is now installed and ready to use. The plugin should be visible in the plugins' list of the digital audio workstation. If not, please ensure that you followed the previous steps to [generate](https://github.com/pierreguillot/Camomile/wiki/How-to-generate-plugins) and to [install](https://github.com/pierreguillot/Camomile/wiki/How-to-install-plugins) the plugin. If the problem persist, look for it in [pre-existing issues](https://github.com/pierreguillot/Camomile/issues) perhaps a solution has already been found. Otherwise, feel free to open a [new issue](https://github.com/pierreguillot/Camomile/issues/new).

![tutorial 1 10](https://user-images.githubusercontent.com/1409918/34649328-3de93794-f3ad-11e7-9415-a647cf9254bc.png)

Once loaded, the graphical user interface of the plugin should be visible with a flower button at the top-left corner. If the rest of the graphical user interface only displays the message *Plugin Not Valid*, it means configuration text file of the plugin has been not found. Most likely, an error has been made while generating the plugin. Click on the flower and select the console to display further information (the path where the configuration text file is expected). Here again, ensure that you followed the previous steps to [generate](https://github.com/pierreguillot/Camomile/wiki/How-to-generate-plugins) and to [install](https://github.com/pierreguillot/Camomile/wiki/How-to-install-plugins) the plugin, check for the [pre-existing issues](https://github.com/pierreguillot/Camomile/issues) and feel to create a [new one](https://github.com/pierreguillot/Camomile/issues/new) if you still need help.

Even if the plugin is well loaded and functional, it is wise to check errors in the console. The plugin notifies if the type defined in the configuration text file is different from the type of the plugin. Other errors can also have been done by the patch creator, in this case you should contact him. At last, if the rest of the graphical user interface only displays the message *No Graph On Parent Available*, it means that the user graphical interface has not been defined in the patch but plugin should still be functional, the audio engine should work properly and you should have access to the available parameters and presets.

---

Now that you know how to create and install plugins, you should want to create your own one. Please read the following section: [How to create new plugins](https://github.com/pierreguillot/Camomile/wiki/How-to-create-new-plugins).