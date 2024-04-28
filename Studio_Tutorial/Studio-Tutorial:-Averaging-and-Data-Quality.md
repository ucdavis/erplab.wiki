Now that we have assigned events to bins, epoched the EEG, and performed artifact detection, we’re ready to create averaged ERP waveforms for all the bins. First, go to the **ERP** tab and make sure that no ERPsets are currently loaded in the **ERPsets** panel. If one or more ERPsets are present, select them and click the **Clear** button.

Now go back to the **EEG** tab and make sure that **6_N400_filt_elist_bins_be_ar** is selected in the **EEGsets** menu, and then go to the **Compute Averaged ERPs** panel. 

You should set it up as shown in the screenshot below. It should be set to exclude epochs that were marked during artifact detection. You should also exclude epochs that have a [boundary event](./Boundary-Events-and-Disabled-Events) in them (indicating a discontinuity in the data) or invalid events. Invalid events are extremely rare and are possible only for a few EEG recording systems, so you probably won’t need to worry about them.

![Averaging Panel](./Studio_Tutorial/Images_Part_2_EEG/28-Averaging_Panel.png)  

The averaging tool also runs a set of functions to estimate the data quality of the averaged ERPs. To find out about these functions, you can read the [manual page about ERPLAB’s data quality metrics](./ERPLAB-Studio-Panels:-Data-Quality-Metrics). For now, you can leave the panel set to **On – default parameters**. Note that you can use the **Compute Data Quality Metrics** panel to compute the data quality metrics without averaging.

Click **Run** to create an ERPset containing the averaged ERPs for this subject. You will see a window that will allow you to name the ERPset and (optionally) save it to disk. Change the ERP name to **6_N400** and click **Okay**.

![Save ERPsets](./Studio_Tutorial/Images_Part_2_EEG/36-Save_ERPsets_Window.png)   

After a brief delay, you will see a summary of information about the ERPset (see screenshot). This includes a summary of how many trials were included versus rejected from each bin and a summary of the aSME data quality metric (the bin and channel with the best, worst, and median aSME value).

![Trial Information Table](./Studio_Tutorial/Images_Part_2_EEG/28b-Trial_Information_Table.png)  

You should now close the window with the ERPset summary. If you want to see this summary again later, you can select one or more ERPsets in the **ERPsets** panel, go to the **ERP & Bin Information** panel, and click the **Bin Info Table** button.

The **ERP** tab should now be visible in the main ERPLAB Studio window. As shown in the screenshot, you can see that the new ERPset (**6_N400**) is now visible in the ERPsets panel. The averaged ERP waveforms should also be visible, with all channels and all bins selected in the **Bin and Channel Selection** panel. You can get various useful pieces of information about the ERPset in the **ERP & Bin Information** panel.

![Averaged ERPs](./Studio_Tutorial/Images_Part_2_EEG/28c-Averaged_ERPs_6_N400.png)  

Select the Cz, CPz, and Pz channels (channels 21, 13, and 14) and Bins 3 and 4 in the **Bin and Channel Selection** panel. Now you can see the classic N400 effect: a more negative (less positive) voltage from ~300-500 ms for the targets preceded by an unrelated prime than for the targets preceded by a related prime.

![Cz Cpz Pz](./Studio_Tutorial/Images_Part_2_EEG/28d-Cz_Cpz_Pz.png)  

> *Multiple EEGsets per Subject*

> Imagine that you run an experiment with 10 different trial blocks, and you create a different EEG recording file for each block, resulting in 10 different EEGsets for each subject. You will want to average the data across these 10 EEGsets. You have two main options for this.
> - You can combine the single-block EEGsets into a single EEGset by loading the EEGsets in the **EEG** tab, selecting all of them in the **EEGsets** panel, and then clicking on the **Append** button in the panel. This will append them all into a single EEGset, which you can then average.
> - If you want to keep the EEGsets separate for some reason, you can compute a separate ERPset for each EEGset and then average the ERPsets together using the **Average Across ERPsets** panel in the **ERP** tab. Make sure to select the Use weighted average based on trial numbers option in this situation, so that each trial within a bin is given equal weight in the averages.

### Viewing Data Quality Metrics

The ERPset summary table that appeared when you averaged the data contains a tiny bit of information about data quality (the minimum, maximum, and median aSME values). To see all the data quality information, you can go to the **View Data Quality Metrics** panel in the **ERP** tab and click the **Show in a Table** button. This will bring up a window like the one shown in the screenshot below.

![Data Quality Table](./Studio_Tutorial/Images_Part_2_EEG/40-Data_Quality_Table.png)  

At present, three different metrics of data quality are automatically computed when you average the data, and you can select which to view with the **Select DQ Measure** menu. The **aSME** value is the analytic standardized measurement error, which gives you a measure of data quality for the mean amplitude in a given time window. For example, if we were quantifying the N400 as the mean voltage from 300-500 ms, we would use the aSME for 300-500 ms as our metric of data quality. By default, ERPLAB will give you the aSME values for consecutive 100-ms time periods (but you can adjust this by selecting custom values when you compute the averaged ERPs).

As you can see from the screenshot above, there is a separate aSME value for each time window at each electrode site for a given bin. That’s a lot of information, so you can have it highlight problematic values (large values) by selecting the **Color heatmap** option. As shown in the screenshot, the F4 electrode site has fairly large values in the later time windows. This suggests that something might be problematic with the data from that electrode site. You can also highlight potentially problematic values by selecting the **Outliers** option.
 
![Data Quality Heat Map](./Studio_Tutorial/Images_Part_2_EEG/41-Data_Quality_Table_heat_map.png) 

***
|Previous Page|Next Page|:house:|
|---------|--------|-------|
|:arrow_backward: [Artifact Detection](./Studio-Tutorial:-Artifact-Detection)|[Artifact Correction](./Studio-Tutorial:-Artifact-Correction-and-Related-Operations) ▶️ |[Home](./ERPLAB-Studio-Tutorial)|

|Part 1|Part 2|Part 3|Part 4|
|------|---------|--------|-------|
|[General Overview](./Studio-Tutorial:-General-Overview)|[Filtering EEG](./Studio-Tutorial:-Filtering-the-EEG)|[Plotting ERPs](./Studio-Tutorial:-Plotting-Averaged-ERPs) |[Shifting Event Codes](./Studio-Tutorial:-Shifting-Event-Codes)|
|[Importing EEG Data](./Studio-Tutorial:-Importing-EEG-Data)|[The EventList](./Studio-Tutorial:-Events-and-the-EventList)|[ERP Information](./Studio-Tutorial:-Viewing-ERP-Info)|[Epoch Continuous EEG](./Studio-Tutorial:-Converting-Epoched-EEG-to-Continuous-EEG)|
|[Example Experiment](./Studio-Tutorial:-Design-of-the-Example-Experiment)|[BINLISTER](./Studio-Tutorial:-Assigning-Events-to-Bins)|[Grand Average](./Studio-Tutorial:-Making-a-Grand-Average)|[Spectral Data Quality](./Studio-Tutorial:-Spectral-Data-Quality)|
|[Load and View Data](./Studio-Tutorial:-Loading-and-Viewing-the-Data)|[Epoch and Baseline](./Studio-Tutorial:-Epoching-and-Baseline-Correction)|[Bin Operations](./Studio-Tutorial:-Making-Difference-Waves-and-Other-Bin-Operations)|[Channels and Locations](./Studio-Tutorial:-Editing-Channel-Locations)|
||[Artifact Detection](./Studio-Tutorial:-Artifact-Detection)|[Filtering ERPs](./Studio-Tutorial:-Filtering-ERPs)|[Re-Sampling; Re-Epoching](./Studio-Tutorial:-Resampling-and-Reepoching)|
||:arrow_right: [Averaging (ERPs)](./Studio-Tutorial:-Averaging-and-Data-Quality)|[Averaging (Channels)](./Studio-Tutorial:-Averaging-Across-Channels-with-Channel-Operations)|[Converting to CSD](./Studio-Tutorial:-Converting-Voltage-to-CSD)|
||[Artifact Correction](./Studio-Tutorial:-Artifact-Correction-and-Related-Operations)|[Channel Operations](./Studio-Tutorial:-ReReferencing-with-Channel-Operations)||
||[Interpolation](./Studio-Tutorial:-Interpolating-Bad-Channels)|[Measurement Tool](./Studio-Tutorial:-Scoring-Amplitudes-and-Latencies-with-the-Measurement-Tool)||