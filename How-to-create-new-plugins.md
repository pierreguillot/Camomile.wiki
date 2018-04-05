Work in progress. For the moment, please refer to this issue: [How to create a plugin #73](https://github.com/pierreguillot/Camomile/issues/73).

## Menu


### How to use openpanel and savepanel

From the patch, send the message `[openpanel(` or `[savepanel(` to the plugin via the object `[send]` with the symbol **camomile**: `[send camomile]`. In the message, you can use an optional argument for the default path, for example `[openpanel ~/Desktop/(`. The plugin will show a dialog window and once a file has been selected, it will send back a message containing the path of the file selected that can be received via the `[receive]` with the  symbols **openpanel** or **savepanel**: `[receive openpanel]` or `[receive savepanel]`.  Here is an example: [patch](https://github.com/pierreguillot/Camomile/files/1727317/Panel.zip).


<img width="213" alt="Panel" src="https://user-images.githubusercontent.com/1409918/38365227-d2251e8c-38db-11e8-98f5-f482210464a5.png">

A small patching trick can be used to route the path received depending on which graphical object is clicked. These can be useful if the openpanel or savepanel functionalities must be used for several purposes, for example to load several sound files. Here is an example: [patch](https://github.com/pierreguillot/Camomile/files/1879970/PanelDouble.zip).


<img width="145" alt="PanelMulti" src="https://user-images.githubusercontent.com/1409918/38365384-6314e09e-38dc-11e8-930b-cf89307504ab.png">


**Important**: Loading or saving a file from or to your hard drive is time expensive and the operation can generate crackles and glitches and even crashes because audio doesn't wait! To avoid such problem, you should use the flag **-s** in the message sent to camomile to suspend the processing when the plugin send back the results: `[openpanel -s(` or `[savepanel -s(`.  Here is an example: [patch](https://github.com/pierreguillot/Camomile/files/1880001/PanelSuspend.zip)

<img width="146" alt="panelSuspend" src="https://user-images.githubusercontent.com/1409918/38365987-a7a389a2-38de-11e8-91d2-a88a987feab5.png">