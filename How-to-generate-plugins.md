The Camomile plugins are a set of meta plugins. It means that the plugins of the distribution can't be directly loaded in a digital audio workstation but must be used to generate new plugins associated with Pure Data patches that will be loadable in the digital audio workstations.

<p align="center">
<img src="https://user-images.githubusercontent.com/1409918/34649620-34b5fbc0-f3b3-11e7-93dd-3ea3bd93188e.png" alt="Logo" width=320>
<\p>

---
The distribution contains a set of folders that can be used to generate plugins. This tutorial presents how to generate these examples but the approach will be the same for the plugins that you'll create. 

### Using the automatic script (since v1.0.6 for Linux and MacOS)

From the terminal application, run the **camomile** script located in distribution folder:
```
cd PATH_TO_THE_CAMOMILE_FOLDER
./camomile
```
By default, the script generates the plugins (in all the formats) for all the examples located in the Examples subfolder. So if you add a new plugin folder in the Examples subfolder, it will be generated. You can also use the facultative options:

 - `-f PATH_TO_A_PLUGIN_FOLDER` to generate a specific plugin. For example `./camomile -f ./Examples/Bulgroz` generates the Bulgroz plugin only.
 - `-d PATH_TO_A_DIRECTORY_CONTAINING_SEVERAL_PLUGIN_FOLDERS` to generate all the plugin from a directory. For example `./camomile -d ./MyExamples` generates all the plugins located in the subfolder MyExamples.
 - `-o OUTPUT_PATH` to specify the output folder. For example `./camomile -o ./MyPlugins` outputs the plugins in the subfolder MyPlugins. You can also combine with one of the previous option. For example `./camomile -f ./Examples/Bulgroz -o ./MyBulgrozOutputFolder`.
 
To display informations use the help command: `./camomile help`.

### Manual (all operating system)

MacOS users can also watch this [tutorial](https://vimeo.com/253586694). 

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

     Open the file *Info.plist* in a text editor , and change the values of the *Bundle display name* (\<key>CFBundleDisplayName\</key>\<string>*value*\</string>) and the *Bundle name* (\<key>CFBundleName\</key>\<string>*value*\</string>) to the *name* of the plugin. For example: `<key>CFBundleDisplayName</key><string>Bulgroz</string> ... <key>CFBundleName</key><string>Bulgroz</string>`.
     ![tutorial 1 14](https://user-images.githubusercontent.com/1409918/35346432-86766d64-0132-11e8-826c-95ad514d37f3.png)

     Specific to Audio Unit plugins (*.component*), the *subtype* value of the *Info.plist* must be changed to the *code* value defined in the text file of the plugin folder (see 3rd step). This value is a four characters string with at least one upper case character. And change the *name* value to the name of the plugin. 
     ![tutorial 1 9](https://user-images.githubusercontent.com/1409918/35298419-70c6f7c8-0082-11e8-9b95-61510b9f4707.png)

---
The plugin is ready to be used within a digital audio workstation. Please read the following section if you need help to install the plugin: [How to install plugins](https://github.com/pierreguillot/Camomile/wiki/How-to-install-plugins).








