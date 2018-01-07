The Camomile plugins are a set of meta plugins. It means that the plugins of the distribution can't be directly loaded in a digital audio workstation but must be used to generate new plugins associated with Pure Data patches that will be loadable in the digital audio workstations.

![presentation1](https://user-images.githubusercontent.com/1409918/34649620-34b5fbc0-f3b3-11e7-93dd-3ea3bd93188e.png)

The distribution contains a set of folders that can be used to generate plugins. This tutorial presents how to generate these examples but the approach will be the same for the plugins that you'll create. 

1. Open the *Examples* folder in the distribution. Each folder owns the patches and the informations of a plugin.
![tutorial 1 1](https://user-images.githubusercontent.com/1409918/34619848-d9a3926c-f243-11e7-8412-8a01e9fb2e8c.png)
2. Choose the folder of the plugin that you want to generate.
![tutorial 1 2](https://user-images.githubusercontent.com/1409918/34620221-ff159134-f244-11e7-8d65-118b9215a5d2.png)
3. Open the *txt* file that has the same name as the plugin and find the line that starts with *type*.
![tutorial 1 3](https://user-images.githubusercontent.com/1409918/34620954-8f0b7810-f247-11e7-8ff8-a6095dcc058f.png)
4. If the type is *effect*, copy the *CamomileFx* plugin that you want to create (*.dll*, *.lib*, *.vst*, *.vst3*, or *.component*), otherwise if the type is *instrument* copy the *Camomile* plugin of your choice. 
![tutorial 1 4](https://user-images.githubusercontent.com/1409918/34620898-57080910-f247-11e7-9ae0-9c3f1084ac12.png)
5. Rename the Camomile plugin with the name of the plugin folder.
![tutorial 1 5](https://user-images.githubusercontent.com/1409918/34621097-17cedfd4-f248-11e7-9781-6206e4aea9ac.png)
6. Integrate the patches and the dependencies to the new plugin. The approach is slightly different depending on the operating system (Windows, MacOS and Linux) and the type (Audio Unit or VST).

   - Windows & Linux   

     Copy the plugin (*.dll*, *.vst3* or *.lib*) in the plugin folder.
   ![tutorial 1 6](https://user-images.githubusercontent.com/1409918/34621433-6c2f89a6-f249-11e7-9b84-30a7300718cd.png)

   - MacOS

     Right click on the plugin (*.vst*, *.vst3* or *.component*) and select *Show Package Contents*.
     ![tutorial 1 7](https://user-images.githubusercontent.com/1409918/34639467-38e5e1ba-f2e1-11e7-857f-d0d0c0624712.png)

     Copy the content of the plugin folder in the *Resources* folder of the plugin package.
     ![tutorial 1 8](https://user-images.githubusercontent.com/1409918/34639533-e27099a0-f2e1-11e7-926c-15c548c84864.png)

     Specific to Audio Unit plugins (*.component*), the *subtype* value of the *Info.plist* must be changed to the *code* value defined defined in the text file of the plugin folder (see 3rd step). This value is a four characters string with at least one upper case character.
     ![tutorial 1 9](https://user-images.githubusercontent.com/1409918/34649088-fb66c0d0-f3a7-11e7-9364-f04f6adf2566.png)

The plugin is ready to be used within a digital audio workstation. Like for any plugin, the last step is to install the plugin in your operating system's default audio plugins' location or in the audio plugins' location specific to the digital audio workstation. On MacOS, you have to copy the plugin's package (*.vst*, *.vst3* or *.component*). On Windows or Linux, you have to copy the plugin folder that now contains the plugin itself (*.dll*, *.vst3* or *.lib*), the patches, the text file, etc.  

   ![tutorial 1 10](https://user-images.githubusercontent.com/1409918/34649328-3de93794-f3ad-11e7-9415-a647cf9254bc.png)

###### **Important**: On Windows, the file **libpd.dll** offered by the distribution must be installed. If you use the 32bits plugins on Windows 32bits or the 64bits plugins on Windows 64bits, the  file **libpd.dll** must be installed in the folder **C:\Windows\System32**. If you use the 32bits plugins on Windows 64bits (if your digital audio workstation is 32bits), the  file **libpd.dll** must be installed in the folder **C:\Windows\SysWOW64**.




