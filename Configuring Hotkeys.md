# Configuring Hotkeys #

The first time you run TouhouSplits.exe, it will create a **TouhouSplits\Hotkeys.xml** file in your %APPDATA% path (usually C:\Users\\[Your user name]\Roaming). You can edit this file to configure the program hotkeys.

Each *Hotkey* node represents one available hotkey. Each node must have a corresponding *method* and *keys* attribute. Except for the ToggleHotkeys method, each method can have any number of hotkeys associated with it (including 0).

To include key modifiers in your hotkeys (ie. Shift, Ctrl, ect.), separate the keys using the + symbol. For example, Ctrl+Alt+F1.

A listing of all of the available keys values can be found here: [link](https://msdn.microsoft.com/en-us/library/system.windows.forms.keys(v=vs.110).aspx) 


## Methods ##

**ToggleHotkeys (default: NumPad+)**

Toggles all other hotkeys on or off. This can be useful if you need to disable all other hotkeys temporarily (for example, to type in stream chat). Unlike other methods, the ToggleHotkeys method cannot have more than one hotkey associated with it.

**StartOrStopRecordingAplits (default: NumPad7)**

Either starts recording splits, or stops the current recording session depending on whether recording is currently taking place.

**SplitToNextSegment (default: NumPad0)**

If splits recording is currently in progress, this hotkey will split to the next segment. If you are on the last segment, then this will end the current recording session.