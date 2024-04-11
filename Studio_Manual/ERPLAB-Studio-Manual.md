<h2 align="center">ERPLAB Studio Manual </h2>
<h5 align="center">
Version 11 <br><br>

[ERPLAB Toolbox](https://doi.org/10.3389/fnhum.2014.00213) is an open-source Matlab package for analyzing event-related potentials (ERPs). The original version of ERPLAB, now called **ERPLAB Classic**, is a plugin that operates within the [EEGLAB](https://eeglab.org) package. **ERPLAB Studio** is a standalone application that implements the same underlying ERPLAB and EEGLAB code from a more user-friendly GUI. This manual is for ERPLAB Studio; there is a separate manual for ERPLAB Classic and a detailed wiki for [EEGLAB](https://eeglab.org). Additional ERPLAB documentation is available on our [GitHub Wiki page](https://github.com/lucklab/erplab/wiki).

Many EEGLAB operations can be called from ERPLAB Studio. However, some of the more advanced EEGLAB operations are unavailable from ERPLAB Studio. If you want to use those operations, you can do some of your processing in EEGLAB and some in ERPLAB Studio. They use the same EEG data structures and file formats, so you can read EEGLAB files into ERPLAB Studio. You can also write scripts that access all the EEGLAB functions and all the ERPLAB functions.

If you are new to ERPLAB, please go through the [ERPLAB Studio Tutorial](./Studio_Tutorial/ERPLAB-Studio-Tutorial) before attempting to use our software. This will require some initial investment of time, but it will end up saving you time and frustration in the long run. If you have already used ERPLAB Classic but are new to ERPLAB Studio, you can instead read the brief [ERPLAB Studio Transition Guide](https://ucdavis.box.com/s/8lhi3nbrewj4o8u4qvcomc74l3mzij9o) and [ICA-Based Artifact Correction Tutorial](./Studio_Tutorial/Studio-Tutorial:-Artifact-Correction-and-Related-Operations). If you are new to ERP research, you can read [An Introduction to the Event-Related Potential Technique](https://mitpress.mit.edu/books/introduction-event-related-potential-technique-second-edition) to learn the general theory behind ERP research and [Applied Event-Related Potential Data Analysis](https://doi.org/10.18115/D5QG92) to learn how to apply that theory to real data.

If you run into problems using ERPLAB Studio, please see our [Troubleshooting and Frequently Asked Questions](./Troubleshooting-and-Frequently-Asked-Questions) page. If you have questions about using the software or comments of general interest, please post them to the [ERPLAB email List](https://github.com/ucdavis/erplab/wiki/ERPLAB-email-list). To report bugs, please send an email to erplab-bugreports@ucdavis.edu (including as much detail as possible so that we can reproduce the problem).

## Table of Contents
---

###Essential Background Information###

- [Installation Information](./Installation)
- [Release Notes For This Version](https://github.com/ucdavis/erplab/releases)
- [Learning To Use ERPLAB Studio](./ERPLAB-Studio:-Learning-to-Use-ERPLAB-Toolbox)
- [Basic Processing Steps](./ERPLAB-Studio:-Basic-Processing-Steps)
- [Important Background Concepts and Data Structures](./Important-Background-Concepts-and-Data-Structures)
- [Using EEGLAB and ERPLAB Classic in Conjunction with ERPLAB Studio](./ERPLAB-Studio:-Combining-ERPLAB-Classic-and-ERPLAB-Studio)

###General Information###

- [Scripting](./ERPLAB-Studio:-Scripting-Guide)
- [Boundary Events and Disabled Events](./ERPLAB-Studio:-Boundary-Events-and-Disabled-Events)
- [The EventList Structure](./ERPLAB-Studio:-EVENTLIST-Structure)
	- [Creating an EventList](./ERPLAB-Studio:-EVENTLIST-Structure)
	- [Exporting, Importing, and Editing an EventList](./ERPLAB-Studio:-Exporting,-Editing,-and-Importing-EVENTLISTS)
- [Filtering Overview](./ERPLAB-Studio:-Filtering-Overview)
- [BINLISTER Overview](./ERPLAB-Studio:-BINLISTER-Overview)
- [Artifact Correction and Rejection](./ERPLAB-Studio:-Artifact-Correction-and-Rejection)
	- [Artifact Correction with ICA](./ERPLAB-Studio:-Artifact-Correction-with-ICA)
	- [Artifact Rejection in Continuous EEG](./ERPLAB-Studio/-Artifact-Rejection-in-Continuous-EEG)
	- [Artifact Detection in Epoched EEG](./ERPLAB-Studio/-Artifact-Detection-in-Epoched-EEG)
- [ERP Bin Operations](./ERP-Bin-Operations)
- [EEG and ERP Channel Operations](./EEG-and-ERP-Channel-Operations)
- [Behavioral Analyses](./Behavioral-Analyses)
- [Data Quality Metrics](./ERPLAB-Studio:-Data-Quality-Metrics)
- [Timing Details](./Timing-Details)
- [Selecting Optimal Filters](./Selecting-Optimal-Filters-with-ERPLAB-Toolbox)

###Panels for Importing, Loading, and Plotting EEG and ERP Data###

- [EEGsets](./ERPLAB-Studio-Panels:-EEGsets)
- [ERPsets](./ERPLAB-Studio:-ERPsets)
- [Channel and IC Selection for EEG Tab](./ERPLAB-Studio:-Channel-and-IC-Selection)
- Bin and Channel Selection for ERP Tab
- [Plot Settings for EEG Tab](./ERPLAB-Studio:-Plot-Settings-for-EEG)
- [Plot Settings for ERP Tab](./ERPLAB-Studio:-Plot-Settings-for-ERP)
- [Plotting Options Popup Menu](./ERPLAB-Studio:-Plotting-Options-Popup-Menu)
- [Plot ERP Scalp Maps](./ERPLAB-Studio:-Plot-ERP-Scalp-Maps)

###EEG Processing Panels###

- [Edit/Delete Channels & Locations](./ERPLAB-Studio:-Edit-Channels)
- [Interpolate Channels](./ERPLAB-Studio:-Interpolate-Channels)
- [Channel Operations](./ERPLAB-Studio:-Channel-Operations)
- [EEG & Bin Information](./ERPLAB-Studio:-EEG-and-Bin-Information)
- [Sampling Rate & Epoch](./ERPLAB-Studio:-Samping-Rate-and-Epoch)
- [EventList](./ERPLAB-Studio:-EventList)
- [Filtering](./ERPLAB-Studio:-Filtering)
- [EEGLAB Tools](./ERPLAB-Studio:-EEGLAB-Tools)
- [EEGLAB ICA](./ERPLAB-Studio:-EEGLAB-ICA)
- [Assign Events to Bins (BINLISTER)](./ERPLAB-Studio:-Assign-Events-to-Bins)
- [Extract Bin-Based Epochs](./ERPLAB-Studio:-Extract-Epochs)
- [Delete Time Segments](./ERPLAB-Studio:-Delete-Time-Segments)
- [Reject Artifactual Time Segments](./ERPLAB-Studio-Panels:-Reject-Artifactual-Time-Segments)
- [Shift Event Codes](./ERPLAB-Studio:-Shift_Event_Codes)
- [Convert Voltage to CSD](./ERPLAB-Studio:-Convert-Voltage-to-CSD)
- [Spectral Data Quality](./ERPLAB-Studio:-Spectral-Data-Quality)
- [Baseline Correction & Linear Detrend](./ERPLAB-Studio:-Baseline-Correction-and-Linear-Detrending)
- [Artifact Detection](./ERPLAB-Studio:-Artifact-Detection)
- [Artifact Info & Tools](./ERPLAB-Studio:-Artifact-Info-and-Tools)
- [Compute Data Quality Metrics](./ERPLAB-Studio:-Compute-Data-Quality-Metrics)
- [Compute Averaged ERPs](./ERPLAB-Studio-Panels:-Compute-Averaged-ERPs)
- [Convert Voltage to CSD](./ERPLAB-Studio:-Convert-Voltage-to-CSD)
- EEG Utilities
- [History](./ERPLAB-Studio:-History)

###ERP Processing Panels###

- [Edit/Delete Channels & Locations](./ERPLAB-Studio:-Edit-Channels)
- [Channel Operations](./ERPLAB-Studio:-Channel-Operations)
- [ERP & Bin Information](./ERPLAB-Studio:-ERP-and-Bin-Information)
- [Sampling Rate & Epoch](./ERPLAB-Studio:-Samping-Rate-and-Epoch)
- [Bin Operations](./ERPLAB-Studio:-Bin-Operations)
- [Filtering](./ERPLAB-Studio:-Filtering)
- [Baseline Correction & Linear Detrend](./ERPLAB-Studio:-Baseline-Correction-and-Linear-Detrending)
- [Average Across ERPsets](./ERPLAB-Studio:-Average-Across_ERPsets)
- [Append ERPsets](./ERPLAB-Studio:-Append-ERPsets)
- [Measurement Tool](./ERPLAB-Studio-Panels:-Measurement-Tool)
- [EventList](./ERPLAB-Studio:-EventList)
- [View Data Quality Metrics](./ERPLAB-Studio:-View-Data-Quality-Metrics)
- [Convert Voltage to CSD](./ERPLAB-Studio:-Convert-Voltage-to-CSD)
- [Spectral Analysis](./ERPLAB-Studio:-Spectral-Analysis)
- [Create Artificial ERP Waveform](./ERPLAB-Studio:-Create-Artificial-ERP-Waveform)
- [History](./ERPLAB-Studio:-History)
