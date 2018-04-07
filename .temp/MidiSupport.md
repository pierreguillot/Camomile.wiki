### MIDI

By default, the MIDI support is disabled to avoid handling unnecessary information in order to optimize the plugin. To use MIDI events in the plugin, the MIDI input and/or the MIDI output must be enabled. If the plugin handles only MIDI event and no audio signal the plugin can also be optimized by disabling audio processing. MIDI support can be enabled regardless of whether the plugin is an effect or an instrument.

#### MIDI In

To support input MIDI events, the properties file of the plugin must contains the entry `midiin true` (default is `midiin false`). In the patch, use the MIDI objects `[notein]`, `[ctlin]`, `[bendin]`, `[touchin]`, `[polytouchin]`, `[pgmin]`, `[midiin]`, `[sysexin]` and `[midirealtimein]` with the standard syntax of arguments to receive MIDI events. The  MIDI port of the objects `[midiin]`, `[sysexin]` and `[midirealtimein]` doesn't seem to be supported by the digital audio workstation so their port numbers are always set to zero.

<img width="584" alt="MIDI In Example" src="./Images/MIDI-In.png">

**Important**: The objects `[midiin]`, `[sysexin]` and `[midirealtimein]` have not been well tested yet. If you encounter any issue, feel free to report it.

#### MIDI Out

To support output MIDI events, the properties file of the plugin must contains the entry `midiout true` (default is `midiout false`). In the patch, use the MIDI objects `[noteout]`, `[ctlout]`, `[bendout]`, `[touchout]`, `[polytouchout]`, `[pgmout]` and `[midiout]` with the standard syntax of arguments to send MIDI events. The  MIDI port of the object `[midiout]` doesn't seem to be supported by the digital audio workstation so the port number is always set to zero.

<img width="427" alt="MIDI In Example" src="./Images/MIDI-Out.png">

**Important**: The objects `[midiout]` has not been well tested yet. If you encounter any issue, feel free to report it.

#### MIDI Only

If the plugin doesn't process any audio signal, the audio processing can be bypassed using the entry `midionly true`  in the properties file of the plugin (default is `midionly false`). This option optimizes the plugin and help the digital audio workstation to manage the audio chain.
