## Background: EEGLAB, ERPLAB Classic, and ERPLAB Studio

[EEGLAB](https://doi.org/10.1016/j.jneumeth.2003.10.009) is a Matlab package that was created by Scott Makeig and Arnaud Delorme in 2001 for processing and analyzing EEG data. Javier Lopez-Calderon and Steve Luck created [ERPLAB](https://doi.org/10.3389/fnhum.2014.00213) in 2010 to add a broader set of routines for processing and analyzing ERPs. ERPLAB started out as a plugin that operated within the EEGLAB graphical user interface (GUI). We call that version *ERPLAB Classic*. In 2024, we released a standalone version of ERPLAB with a more user-friendly user interface. We call that version *ERPLAB Studio*.

ERPLAB Studio makes use of the same underlying code as EEGLAB and ERPLAB Classic. It is largely a different user interface for the same functions. You will therefore get identical results with ERPLAB Studio and ERPLAB Classic, and scripting is the same for both packages.

Many EEGLAB operations can be called from ERPLAB Studio. However, some of the more advanced EEGLAB operations are unavailable from ERPLAB Studio. If you want to take advantage of those operations, you can do some of your processing in EEGLAB and some in ERPLAB Studio. They use the same EEG data structures and file formats, so you can read EEGLAB files into ERPLAB Studio.

### Using EEGLAB and ERPLAB Studio Simultaneously

If you want to use both the EEGLAB GUI and ERPLAB Studio, you should run them sequentially rather than simultaneously. They use memory structures with identical names, and they may behave unpredictably if used simultaneously. 

Here’s a little trick that can make it easier: If you have two versions of Matlab (e.g., the current version and the previous version), you may be able to run both versions of Matlab simultaneously, with EEGLAB and the ERPLAB Classic plugin running in the older version and ERPLAB Studio running in the newer version. There is a small chance of conflicts between the two versions of ERPLAB when they run simultaneously in this manner, so if you encounter strange behavior, you should quit from one of them.

### Installing ERPLAB Studio

ERPLAB Studio requires that you have a recent version of Matlab and a recent version of EEGLAB. ERPLAB Studio and ERPLAB Classic share a great deal of code are downloaded together. [Click here](./Installation) for detailed installation instructions.

### Troubleshooting and Other Resources

If ERPLAB Studio gets slow after you have processed a bunch of data, this probably means that Matlab’s memory is getting filled up or fragmented. Quitting and restarting ERPLAB Studio will usually solve this problem.

If ERPLAB Studio freezes or starts acting strangely, quitting and restarting will often solve the problem. If it doesn’t, make sure you have [installed ERPLAB correctly](./Installation) and then check out our [Troubleshooting and Frequently Asked Questions](https://github.com/ucdavis/erplab/wiki/Troubleshooting-and-Frequently-Asked-Questions) page. Here are some other useful resources:

- [ERPLAB Manual](./ERPLAB-Studio-Manual) (detailed information about each of ERPLAB’s processing operations)
- [EEGLAB Wiki](https://eeglab.org/)
- [ERPLAB email list](https://erpinfo.org/erplab-email-list)
- [EEGLAB email list](https://eeglab.org/others/EEGLAB_mailing_lists.html)

### Scripting and History

ERPLAB Studio is designed to make it easy to visualize each processing step. We recommend doing the initial processing of each subject’s data using ERPLAB Studio so you can verify that everything is working appropriately. However, it can also be valuable to create Matlab scripts that automatically process the data (so that, for example, you can quickly reprocess all the data with different filter settings). 

To make this easy for both beginners and experts, EEGLAB and ERPLAB have a *history* feature. Every processing step you apply using the GUI has an equivalent script command, and we provide a history of the sequence of script commands corresponding to your GUI actions (which you can see in the **History** panel in ERPLAB Studio). You can process the data for a given subject using the GUI and then use the history to create a script that performs the equivalent set of processing steps. We have created a [Scripting Guide](./Scripting-Guide) to help you learn how to write scripts in this manner.

### EEGsets and ERPsets

We can divide the typical processing steps into three stages with different types of data: continuous EEG, epoched EEG, and averaged ERPs. Both continuous and epoched EEG data are stored in memory using a data structure called a **dataset** or **EEGset**, which can be stored as a **.set** file on your computer’s hard drive. Averaged ERPs are stored in memory using a data structure called an **ERPset**, and can be stored as a **.erp** file on your computer’s hard drive.

ERPLAB Studio’s GUI is divided into two tabs, an **EEG** tab and an **ERP** tab. Each tab contains a set of panels that control the various processing and analysis operations for that type of data. The EEG tab is shown in the screenshot below.

![EEG Tab Example](./Studio_Tutorial/Images_Part_1_Background/1-EEG_Tab_Example.png) 

### Automatic Plotting of EEGsets and ERPsets

When an EEGset or ERPset is selected in the **EEGsets** or **ERPsets** menu, that EEGset/ERPset is automatically plotted in the plotting region of the ERPLAB Studio GUI (unless you have disabled plotting using the Plotting Options menu). In the screenshot above, you can see that the EEGset named **6_N400** is selected in the EEGsets panel, and the EEG data are shown in the plotting region.

Most processing operations (e.g., filtering) create a new EEGset or ERPset, which then becomes the selected EEGset/ERPset and is plotted in the main ERPLAB Studio GUI. This makes it easy for you to see the effects of each processing step and, when necessary, back up to a previous processing stage. 

There is a **Plotting Options** popup menu at the bottom of the plotting area with several useful options:
- The Window Size option allows you to control the size of the main ERPLAB Studio window (expressed as a percentage of the screen size)
- The **Automatic Plotting** option allows you to temporarily disable the automatic plotting of new EEGsets and ERPsets. This can speed up processing.
- The **Save Figure As** option saves an image of the plotting area as a file.
- The **Create Static/Exportable Figure** option shows the current plot in a new window, using the standard Matlab plotting routine.
- The **Advanced Waveform Viewer** option (ERP tab only) launches a more sophisticated tool for making ERP waveform plots.

### Typical Sequence of Processing Steps

To process the data from a single participant, you will typically start by importing the continuous data from that participant (in the **EEG** tab, as in the screenshot above). You’ll then do a series of processing operations on the continuous data (e.g., filtering, re-referencing, ICA-based artifact correction). The next step is to assign events to “bins” (e.g., to determine which events will be averaged together for a given condition). You’ll then create an *epoched EEGset* by extracting fixed-duration epochs of the data surrounding each event of interest (e.g., the time period from -200 to +800 ms relative to stimulus onset). Baseline correction is typically performed at this time. You will then perform some additional processing operations (e.g., finding events with artifacts and marking them for rejection).

The next step is to create averaged ERP waveforms by averaging multiple EEG epochs together. When you do this, an ERPset will be created, and you’ll automatically be taken to the ERP tab (see screenshot below). 

![ERP Tab Example](./Studio_Tutorial/Images_Part_1_Background/1b-ERP_Tab_Example.png) 

You may then perform additional processing operations (e.g., filtering, making difference waves). You can then measure the amplitudes and latencies of the ERP components using the [**Measurement Tool**](./ERPLAB-Studio-Panels:-Measurement-Tool). You can make publication-quality ERP waveform figures using the **Advanced Waveform Viewer** (accessed from the [**Plotting Options**](./ERPLAB-Studio-Panels:-Plotting-Options-Popup-Menu) popup menu).


***
### Navigation

|Next Page: [Example Experiment](./Studio-Tutorial:-Design-of-the-Example-Experiment) ▶️ |:house:[Home](./ERPLAB-Studio-Tutorial)|
|---------|--------|

|Part 1|Part 2|Part 3|Part 4|
|------|---------|--------|-------|
|[General Overview](./Studio-Tutorial:-General-Overview) :arrow_left:|[Filtering EEG](./Studio-Tutorial:-Filtering-the-EEG)|[Plotting ERPs](./Studio-Tutorial:-Plotting-Averaged-ERPs) |[Shifting Event Codes](./Studio-Tutorial:-Shifting-Event-Codes)|
|[Importing EEG Data](./Studio-Tutorial:-Importing-EEG-Data)|[Events and the EventList](./Studio-Tutorial:-Events-and-the-EventList)|[Viewing ERP Information](./Studio-Tutorial:-Viewing-ERP-Info)|[Convert Epoched to Continuous EEG](./Studio-Tutorial:-Converting-Epoched-EEG-to-Continuous-EEG)|
|[Example Experiment](./Studio-Tutorial:-Design-of-the-Example-Experiment)|[BINLISTER](./Studio-Tutorial:-Assigning-Events-to-Bins)|[Making a Grand Average](./Studio-Tutorial:-Making-a-Grand-Average)|[Spectral Data Quality](./Studio-Tutorial:-Spectral-Data-Quality)|
|[Loading and Viewing Data](./Studio-Tutorial:-Loading-and-Viewing-the-Data)|[Epoching and Baseline Correction](./Studio-Tutorial:-Epoching-and-Baseline-Correction)|[Bin Operations](./Studio-Tutorial:-Making-Difference-Waves-and-Other-Bin-Operations)|[Editing Channels and Locations](./Studio-Tutorial:-Editing-Channel-Locations)|
||[Artifact Detection](./Studio-Tutorial:-Artifact-Detection)|[Filtering ERPs](./Studio-Tutorial:-Filtering-ERPs)|[Re-Sampling and Re-Epoching](./Studio-Tutorial:-Resampling-and-Reepoching)|
||[Averaging and Data Quality](./Studio-Tutorial:-Averaging-and-Data-Quality)|[Averaging Across Channels](./Studio-Tutorial:-Averaging-Across-Channels-with-Channel-Operations)|[Converting Voltage to CSD](./Studio-Tutorial:-Converting-Voltage-to-CSD)|
||[Artifact Correction](./Studio-Tutorial:-Artifact-Correction-and-Related-Operations)|[Channel Operations](./Studio-Tutorial:-ReReferencing-with-Channel-Operations)||
||[Interpolation](./Studio-Tutorial:-Interpolating-Bad-Channels)|[Measurement Tool](./Studio-Tutorial:-Scoring-Amplitudes-and-Latencies-with-the-Measurement-Tool)||

