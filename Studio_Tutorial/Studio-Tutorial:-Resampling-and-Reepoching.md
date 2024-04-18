Both the EEG and ERP tabs contain a panel named **Sampling Rate & Epoch** which allow you to change the sampling rate and/or epoch length of the current EEGset or ERPset.

To see how this works, load and select **6_N400_filt_elist_bins_be**, which is an epoched EEGset (you can find it in the Extra_Files folder if you don’t still have it loaded). Go to the **Sampling Rate & Epoch** panel in the **EEG** tab. You will see that the current sampling rate is 200 Hz, and the current epoch is -200 to 795 ms.

![Sampling Rate](./Studio_Tutorial/Images_Part_4_Other/61-Sampling-Rate.jpg) 

Let’s change the sampling rate to 150 Hz. Simply check the **New sampling rate** option and enter **150** into the corresponding text box. Click **Apply**, and you’ll see the standard window for naming the new EEGset. Click **Okay** to create the new EEGset, which has a sampling rate of 150 Hz.

The resampling is accomplished using EEGLAB’s resampling routine, which applies an antialiasing filter at half the new sampling rate before doing the resampling (see the [EEGLAB Wiki](https://eeglab.org/tutorials/05_Preprocess/resampling.html) for details). You can even increase the sampling rate, but this involves interpolation and should therefore be used with caution.

Now let’s try changing the epoch length. Go back to the original **6_N400_filt_elist_bins_be** EEGset, turn off the **New sampling rate** option, turn on **New epoch**, and set the new epoch to **-400** to **1200** (see screenshot). You will probably get a warning message because the new epoch extends beyond the period of the current epoch. When you do this, ERPLAB simply puts values of zero into the new samples.

![Epoch](./Studio_Tutorial/Images_Part_4_Other/62-Epoch.jpg) 

Note that the new epoch must include time zero (i.e., it must contain a negative number in the first text box and a positive number in the second text box).

Click **Apply**. If you look at the new EEGset, you will see flat periods (voltages of 0 µV) during the new time periods (-400 to -205 ms and +800 to +1200 ms).

![Epoched Data](./Studio_Tutorial/Images_Part_4_Other/62-Epoched-Data.jpg) 

Re-epoching works in exactly the same way for epoched EEGset and ERPsets. For continuous EEGsets, you can use this tool to change the duration of the EEGset as a whole. You will specify the start and end times in seconds rather than milliseconds, and then click **Apply**. You can instead click the **Trim continuous data** button to specify the timing relative to the first and last event codes in the EEGset (in milliseconds).

***
|Previous Page|Next Page|:house:|
|---------|--------|-------|
|:arrow_backward: [Channels and Locations](./Studio-Tutorial:-Editing-Channel-Locations)|[Converting to CSD](./Studio-Tutorial:-Converting-Voltage-to-CSD) ▶️ |[Home](./ERPLAB-Studio-Tutorial)|

|Part 1|Part 2|Part 3|Part 4|
|------|---------|--------|-------|
|[General Overview](./Studio-Tutorial:-General-Overview)|[Filtering EEG](./Studio-Tutorial:-Filtering-the-EEG)|[Plotting ERPs](./Studio-Tutorial:-Plotting-Averaged-ERPs) |[Shifting Event Codes](./Studio-Tutorial:-Shifting-Event-Codes)|
|[Importing EEG Data](./Studio-Tutorial:-Importing-EEG-Data)|[The EventList](./Studio-Tutorial:-Events-and-the-EventList)|[ERP Information](./Studio-Tutorial:-Viewing-ERP-Info)|[Epoch Continuous EEG](./Studio-Tutorial:-Converting-Epoched-EEG-to-Continuous-EEG)|
|[Example Experiment](./Studio-Tutorial:-Design-of-the-Example-Experiment)|[BINLISTER](./Studio-Tutorial:-Assigning-Events-to-Bins)|[Grand Average](./Studio-Tutorial:-Making-a-Grand-Average)|[Spectral Data Quality](./Studio-Tutorial:-Spectral-Data-Quality)|
|[Load and View Data](./Studio-Tutorial:-Loading-and-Viewing-the-Data)|[Epoch and Baseline](./Studio-Tutorial:-Epoching-and-Baseline-Correction)|[Bin Operations](./Studio-Tutorial:-Making-Difference-Waves-and-Other-Bin-Operations)|[Channels and Locations](./Studio-Tutorial:-Editing-Channel-Locations)|
||[Artifact Detection](./Studio-Tutorial:-Artifact-Detection)|[Filtering ERPs](./Studio-Tutorial:-Filtering-ERPs)|:arrow_right: [Re-Sampling; Re-Epoching](./Studio-Tutorial:-Resampling-and-Reepoching)|
||[Averaging (ERPs)](./Studio-Tutorial:-Averaging-and-Data-Quality)|[Averaging (Channels)](./Studio-Tutorial:-Averaging-Across-Channels-with-Channel-Operations)|[Converting to CSD](./Studio-Tutorial:-Converting-Voltage-to-CSD)|
||[Artifact Correction](./Studio-Tutorial:-Artifact-Correction-and-Related-Operations)|[Channel Operations](./Studio-Tutorial:-ReReferencing-with-Channel-Operations)||
||[Interpolation](./Studio-Tutorial:-Interpolating-Bad-Channels)|[Measurement Tool](./Studio-Tutorial:-Scoring-Amplitudes-and-Latencies-with-the-Measurement-Tool)||
