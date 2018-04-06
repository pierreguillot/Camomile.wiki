Work in progress. For the moment, please refer to this issue: [How to create a plugin #73](https://github.com/pierreguillot/Camomile/issues/73).

## Menu

* [How to manage audio](#how-to-manage-audio)
* [How to use openpanel and savepanel](#how-to-use-openpanel-and-savepanel)
* How to save and load extra data with the state information of the plugin

---
### How to manage audio

To process audio, the an audio buses supported by the plugin must be defined. An audio bus is a channels configuration and corresponds to a number of input audio channels and a number of output audio channels. In the plugin properties' text file, use the entry `bus` followed by the number of input audio channels and the number of output audio channels to add a new bus to the plugin. Then, simply use the objects `[adc~]` and `[dac~]`with the standard syntax of arguments to receive and to send the audio signals.  

Here are examples:  

| Configuration | 2 input channels <p> </p> 2 output channels | 0 input channel <p> </p> 2 output channels | 1 input channel <p> </p> 2 output channels | 4 input channels <p> </p> 0 output channel |
| :-------------: | :-------------: | :-------------: | :-------------: | :-------------: |
| **Properties File** |    `bus 2 2;`   |    `bus 0 2;`   |    `bus 1 2;`   |    `bus 4 0;`   |
| **Patch** |  <img width="161" alt="screen shot 2018-04-06 at 5 36 15 pm" src="https://user-images.githubusercontent.com/1409918/38430269-187daaa8-39c1-11e8-98cb-9db98d14579f.png"> | <img width="153" alt="screen shot 2018-04-06 at 5 39 08 pm" src="https://user-images.githubusercontent.com/1409918/38430411-77adc026-39c1-11e8-9efb-5d8f74e46957.png"> | | |


Important, the plugin should not be have the MIDI only option true.

#### Side-chain and multichannel support

In theory, a plugin accepts any number of input audio channels and any number of output audio channels but in practice, most of the digital audio workstations highly restrict the possible configurations. Nevertheless with digital audio workstation that well supports multichannel, the audio buses can be very varied. Some digital audio workstations also support several buses that could be useful if the patch adapts the processing to the channels configurations or to add a side-chain. For example:   

Adds support for the main bus defined by two input channels with two output channels and a side-chain defined by one input channel with zero output channel:
```
bus 2 2;
bus 1 0;
```

Adds support for one input channels with two output channel with two, eight, sixteen or sixty four output channels:
```
bus 1 2;
bus 1 8;
bus 1 16;
bus 1 64;
```


### How to use openpanel and savepanel

From the patch, send the message `[openpanel(` or `[savepanel(` to the plugin via the object `[send camomile]`. The plugin will show a dialog window and once a file has been selected, it will send back a message containing the path of the file selected that can be received via respectively the objects `[receive openpanel]` and `[receive savepanel]`. In the message, you can use an optional argument to use a default path, for example `[openpanel ~/Desktop/(`. Here is an example: [patch](https://github.com/pierreguillot/Camomile/files/1727317/Panel.zip).


<img width="213" alt="Panel" src="https://user-images.githubusercontent.com/1409918/38365227-d2251e8c-38db-11e8-98f5-f482210464a5.png">

A small patching trick can be used to route the path received depending on which graphical object is clicked. These can be useful if the openpanel or savepanel functionalities must be used for several purposes, for example to load several sound files. Here is an example: [patch](https://github.com/pierreguillot/Camomile/files/1879970/PanelDouble.zip).


<img width="145" alt="PanelMulti" src="https://user-images.githubusercontent.com/1409918/38365384-6314e09e-38dc-11e8-930b-cf89307504ab.png">


**Important**: Loading or saving a file from or to your hard drive is time expensive and the operation can generate crackles and glitches and even crashes because audio doesn't wait! To avoid such problem, you should use the flag **-s** in the message sent to camomile to suspend the processing when the plugin send back the results: `[openpanel -s(` or `[savepanel -s(`.  Here is an example: [patch](https://github.com/pierreguillot/Camomile/files/1880001/PanelSuspend.zip)

<img width="146" alt="panelSuspend" src="https://user-images.githubusercontent.com/1409918/38365987-a7a389a2-38de-11e8-91d2-a88a987feab5.png">

---
### How to save and load extra data with the state information of the plugin

When saving its state information, the plugin sends a bang to the patch via the object `[receive save]`. The patch can use this notification to send back data that should be saved to the plugin. Use the message `[save(` followed by arguments via the object `[send camomile]`. Several messages `[save(` can be used to save a list of distinct data.

Here a simple example that demonstrate how the plugin can save the content of two arrays with the plugin state information:

![Save](https://user-images.githubusercontent.com/1409918/36374817-04676c16-156d-11e8-9eef-1c7c8ab1ff86.png)

When loading a state, the plugin sends back the messages via the symbol `load`. If several messages have been saved with the state, all these messages will be sent back in the same order.

Here a simple example that demonstrate how the plugin can set the content of two arrays with the plugin state information:

![Load](https://user-images.githubusercontent.com/1409918/36374834-14890398-156d-11e8-8467-0763ab7ed7ff.png)

**Important:  Some DAW don't load the state information of the plugin if the plugin doesn't have any parameter. To ensure that the method will be called, you can create a dummy parameter (with the property `-auto false` if you don't want it to be automatable). Most of the time, the DAW will save the state information just after loading them, so you should avoid using mechanism that implies a delay.**

Here another example with a text object:

![Text](https://user-images.githubusercontent.com/1409918/36414285-0fb938fa-1622-11e8-9223-3814777be145.png)