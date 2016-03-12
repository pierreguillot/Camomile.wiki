 - The VST3 plugin is limited to 14 channels due to the new channel management offered by Juce. We'll try to fix it later, but for the moment we suggest to use the VST2 plugin.

 - The names and the labels of the parameters shouldn't change after the plugin creation. Since the parameters depend on the patches and that the plugin loads the patches after its creation, some DAW don't display the name and the label in their own GUI.
 
 - The plugin can't load externals see [pd-list](http://lists.puredata.info/pipermail/pd-dev/2016-03/020591.html).