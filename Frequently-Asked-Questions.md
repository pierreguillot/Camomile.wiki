**Can I use third-party objects ?**

No, a least not for the moment. This is due to the internal mechanism of plugins. This restriction can be avoid but the necessary modifications make more complex the code. Thus, this feature won't be available before that Camomile has been well tried and tested.

**Can I use abstractions ?**

Yes but the Pure Data's search paths are no more valid inside Camomile. So you should always put the abstractions in the same directory as the main patch. Furthermore, you should always prefer to use sub-patches when this is possible. That will simplify the sharing of Camomile patches.

**Why should I use $0 for the symbols of send and receive ?**

All the Camomile instances share the same Pure Data mechanism. Each plugin acts like a top-level patch. So if you use the same symbol in two different instances of the plugin, both the instances will receive the messages attached to this symbol.  The symbol $0 is linked to an internal mechanism in Pure Data that generates a unique id and allows to limit the scope of the symbols to a patch.

**Can I send MIDI events ?**

Yes, with the version 0.0.7.