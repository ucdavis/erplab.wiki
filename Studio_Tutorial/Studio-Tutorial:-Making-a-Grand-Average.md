Our next step will be to make a grand average of the data from the six participants provided in the tutorial dataset. Go to the **ERPsets** panel in the **ERP** tab and click **Load**. Your operating system’s standard window for opening files will appear, and you should select the ERP files from the other five participants in the folder (1_N400, 7_N400, 12_N400, 15_N400, 16_N400). The result should look the screenshot, with 16_N400 being selected and shown in the plotting region.

![ERPsets](./Studio_Tutorial/Images_Part_3_ERP/8-ERPsets.png) 

Now select all six ERPsets by shift-clicking, option-clicking, control-clicking, or whatever works in your operating system. Next, open the **Average Across ERPsets** panel and make sure it is set up as shown in the screenshot. Click **Run** to make the grand average of these six ERPsets. The standard window for naming and saving ERPsets will appear, and you should name the ERPset **grand**. Click **OK**. 

![Average Across ERPsets](./Studio_Tutorial/Images_Part_3_ERP/8b-Average-Across-ERPsets.jpg) 

You will now see **grand** as the selected ERPset in the **ERPsets** panel, and you will see the grand average ERPs shown in the plotting region. It should look like the screenshot below (assuming you still have the custom grid layout set from the [page on plotting ERPs](./Studio-Tutorial:-Plotting-Averaged-ERPs)).

![ERPsets](./Studio_Tutorial/Images_Part_3_ERP/9-grand.png)  

You can see that the unrelated targets produce a more negative voltage than the related targets, especially at midline central and parietal electrode sites (the classic N400 priming effect).

Notice that the standard error shading here represents the standard error of the average across participants. By contrast, when you plotted the data from a single participant, the standard error shading represented the standard error of the average across trials.

In ERPLAB, a grand average ERPset is just another ERPset. That is, ERPLAB doesn’t “know” that it’s an average across participants. It’s just a file with a mean voltage value at each time point for each channel, along with the standard error of that mean voltage.

***
|Previous Page|Next Page|:house:|
|---------|--------|-------|
|:arrow_backward: [ERP Information](./Studio-Tutorial:-Viewing-ERP-Info)|[Bin Operations](./Studio-Tutorial:-Making-Difference-Waves-and-Other-Bin-Operations) ▶️ |[Home](./ERPLAB-Studio-Tutorial)|

|Part 1|Part 2|Part 3|Part 4|
|------|---------|--------|-------|
|[General Overview](./Studio-Tutorial:-General-Overview)|[Filtering EEG](./Studio-Tutorial:-Filtering-the-EEG)|[Plotting ERPs](./Studio-Tutorial:-Plotting-Averaged-ERPs) |[Shifting Event Codes](./Studio-Tutorial:-Shifting-Event-Codes)|
|[Importing EEG Data](./Studio-Tutorial:-Importing-EEG-Data)|[The EventList](./Studio-Tutorial:-Events-and-the-EventList)|[ERP Information](./Studio-Tutorial:-Viewing-ERP-Info)|[Epoch Continuous EEG](./Studio-Tutorial:-Converting-Epoched-EEG-to-Continuous-EEG)|
|[Example Experiment](./Studio-Tutorial:-Design-of-the-Example-Experiment)|[BINLISTER](./Studio-Tutorial:-Assigning-Events-to-Bins)|:arrow_right: [Grand Average](./Studio-Tutorial:-Making-a-Grand-Average)|[Spectral Data Quality](./Studio-Tutorial:-Spectral-Data-Quality)|
|[Load and View Data](./Studio-Tutorial:-Loading-and-Viewing-the-Data)|[Epoch and Baseline](./Studio-Tutorial:-Epoching-and-Baseline-Correction)|[Bin Operations](./Studio-Tutorial:-Making-Difference-Waves-and-Other-Bin-Operations)|[Channels and Locations](./Studio-Tutorial:-Editing-Channel-Locations)|
||[Artifact Detection](./Studio-Tutorial:-Artifact-Detection)|[Filtering ERPs](./Studio-Tutorial:-Filtering-ERPs)|[Re-Sampling; Re-Epoching](./Studio-Tutorial:-Resampling-and-Reepoching)|
||[Averaging (ERPs)](./Studio-Tutorial:-Averaging-and-Data-Quality)|[Averaging (Channels)](./Studio-Tutorial:-Averaging-Across-Channels-with-Channel-Operations)|[Converting to CSD](./Studio-Tutorial:-Converting-Voltage-to-CSD)|
||[Artifact Correction](./Studio-Tutorial:-Artifact-Correction-and-Related-Operations)|[Channel Operations](./Studio-Tutorial:-ReReferencing-with-Channel-Operations)||
||[Interpolation](./Studio-Tutorial:-Interpolating-Bad-Channels)|[Measurement Tool](./Studio-Tutorial:-Scoring-Amplitudes-and-Latencies-with-the-Measurement-Tool)||
