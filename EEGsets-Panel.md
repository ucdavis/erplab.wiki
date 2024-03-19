### EEGsets Panel

The **EEGsets** panel in the **EEG** tab allows you to see and control which EEGsets are currently loaded, select which EEGsets are currently active, and perform simple operations on these EEGsets. The Import button gives you easy access to importing the most common formats, and it also lets you access EEGLAB’s regular FILE-IO and BIOSIG tools (see the [Importing Tutorial](./Studio-Tutorial-Importing) for details). The Load button allows you to load an existing EEGLAB-formatted dataset (.set file). You can load multiple files at once.

You select an EEGset by clicking on it, and you can select multiple EEGsets by shift-clicking, control-clicking, option-clicking, etc. Selecting one or more EEGsets causes them to be plotted in the plotting area and to be used as the inputs to ERPLAB’s processing functions.

You can **Duplicate** or **Rename** the selected EEGsets, and you can click **Add Suffix** to add the same suffix to the EEGset name for each selected EEGset. You can **Append** multiple EEGsets together (assuming they have the same number of channels, the same sampling rate, etc.). You can also change Matlab’s **Current Folder** (the folder where it will first look for files).

Some operations are available for both continuous and epoched EEG data, but many are available for only one of these data types. You can have both types loaded, but only one type can be active at a given time. You will use the **Continuous EEG** and **Epoched EEG** options in the EEGsets menu to control which type is active. In the example screenshot, Continuous EEG has been selected, and you can see that the inactive datasets are grayed out. Panels that are relevant only for the inactive type will also be grayed out.

![EEGsets Panel](./images/Studio-Manual/Panels_EEGsets.png)