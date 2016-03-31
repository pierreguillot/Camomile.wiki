The Camomile plugin is a bridge between a Pure Data patch and the DAW. This connection implies to define a system to exchange information. There are three kind of information that can be exchanged: the audio signal, the parameters and the MIDI events.  

The audio signal can be sent by the plugin to the patch and the patch can transform or generate audio signal that will be sent to the plugin. Like for a top-level patch, use the adc~ object to receive audio signal and the dac~ object to send signal. The maximum number of input and output signal is 16.

![simpleinout](https://cloud.githubusercontent.com/assets/1409918/14183094/b0c32d66-f76e-11e5-82a8-c5eecc6f0850.png)

The parameters are the type of data used in a plugin to save the states or to create automations. 

![automation](https://cloud.githubusercontent.com/assets/1409918/14183379/4db1bf06-f770-11e5-9098-874460958f14.png)

To add a parameter to the plugin, you must first create a GUI like a toggle, a slider, a radio or a numbox in the top-level patch (and only in the top-level patch) that will be used as a link between Pure Data and the DAW. At the loading, the plugin looks for the GUIs in the top-level patch but not all the GUIs are interpreted as parameters. 

![toplevelgui](https://cloud.githubusercontent.com/assets/1409918/14183630/7b480d02-f771-11e5-9070-226514df3f26.png)  
To activate this option, you first must add a receive symbol to the GUI. The value of the parameter will be sent by the plugin via its receive symbol. You can also use this receive symbol somewhere else if you want to use a GUI as an alias of this parameter or if you want to avoid chord connections (see below for further explanation). To avoid conflicts between several instances of the plugin, you must always use $0 in the receive symbol. This rule is not only valid for parameters but also for all the send and receive symbol of the patches (see the FAQ for further information). 

* Add a label, the first word is the name of the parameter and the second word is the label of the parameter, and a receive symbol to a GUI object to create a parameter. The minimum and maximum values will be used for the range of the parameter.   
![](https://cloud.githubusercontent.com/assets/1409918/13611062/eb6348a4-e560-11e5-8c62-b41803183783.png)

* Add only a receive symbol to a GUI object if you want to use it as a second interfaces to control a parameter. It can be useful if you want to associate a slider with a numbox for example.   
![](https://cloud.githubusercontent.com/assets/1409918/13611063/eb74e08c-e560-11e5-8d34-4df8559bbb8d.png)

* Activate the  "Graph-On-Parent" option in your patch as and use the size and the offset to define the visible area of the patch. If you want your GUIs or comments to be visible, you must place them in this area.  
![](https://cloud.githubusercontent.com/assets/1409918/13611033/c48b69fa-e560-11e5-9ab8-3950adba08f0.png)

> You should always ensure that the send and receive symbols are specifics to the patch instance by using *$0*.