[ERPLAB Toolbox](https://doi.org/10.3389/fnhum.2014.00213) is an open-source Matlab package for analyzing event-related potentials (ERPs). The original version of ERPLAB, now called **ERPLAB Classic**, is a plugin that operates within the [EEGLAB](https://eeglab.org) package. **ERPLAB Studio** is a standalone application that implements the same underlying ERPLAB and EEGLAB code from a more user-friendly GUI. 

This manual is for ERPLAB Studio; there is a separate manual for [ERPLAB Classic](./Manual)  and a detailed wiki for [EEGLAB](https://eeglab.org). Additional ERPLAB documentation is available on our [GitHub Wiki page](https://github.com/lucklab/erplab/wiki). If you are new to ERPLAB Studio but are already familiar with ERPLAB Classic, you can rapidly learn to use ERPLAB Studio by reading our [Transition Guide](https://ucdavis.app.box.com/v/studiotransition).

Many EEGLAB operations can be called from ERPLAB Studio. However, some of the more advanced EEGLAB operations are unavailable from ERPLAB Studio. If you want to use those operations, you can do some of your processing in EEGLAB and some in ERPLAB Studio. They use the same EEG data structures and file formats, so you can read EEGLAB files into ERPLAB Studio. You can also write scripts that access all the EEGLAB functions and all the ERPLAB functions.

If you are new to ERPLAB, please go through the [ERPLAB Studio Tutorial](./ERPLAB-Studio-Tutorial) before attempting to use our software. This will require some initial investment of time, but it will end up saving you time and frustration in the long run. If you have already used ERPLAB Classic but are new to ERPLAB Studio, you can instead read the brief [ERPLAB Studio Transition Guide](https://ucdavis.box.com/s/i4jfv22gv6rj9t5obctuk6yaruxqomcc) and [ICA-Based Artifact Correction Tutorial](./Studio-Tutorial:-Artifact-Correction-and-Related-Operations). If you are new to ERP research, you can read [An Introduction to the Event-Related Potential Technique](https://mitpress.mit.edu/books/introduction-event-related-potential-technique-second-edition) to learn the general theory behind ERP research and [Applied Event-Related Potential Data Analysis](https://doi.org/10.18115/D5QG92) to learn how to apply that theory to real data.

If you run into problems using ERPLAB Studio, please see our [Troubleshooting and Frequently Asked Questions](./Troubleshooting-and-Frequently-Asked-Questions) page. If you have questions about using the software or comments of general interest, please post them to the [ERPLAB email List](https://github.com/ucdavis/erplab/wiki/ERPLAB-email-list). To report bugs, please send an email to erplab-bugreports@ucdavis.edu (including as much detail as possible so that we can reproduce the problem).

## Table of Contents

### Essential Background Information

- [Installation Information](./Installation)
- [Release Notes For This Version](https://github.com/ucdavis/erplab/releases)
- [Learning To Use ERPLAB Studio](./ERPLAB-Studio:-Learning-to-Use-ERPLAB-Toolbox)
- [Basic Processing Steps](./ERPLAB-Studio:-Basic-Processing-Steps)
- [Important Background Concepts and Data Structures](./Important-Background-Concepts-and-Data-Structures)
- [Using EEGLAB and ERPLAB Classic in Conjunction with ERPLAB Studio](./ERPLAB-Studio:-Combining-ERPLAB-Classic-and-ERPLAB-Studio)

### General Information

- [Scripting](./Scripting-Guide)
- [Boundary Events and Disabled Events](./ERPLAB-Studio:-Boundary-Events-and-Disabled-Events)
- [The EventList Structure](./ERPLAB-Studio:-EVENTLIST-Structure)
	- [Creating an EventList](./ERPLAB-Studio:-Creating-An-EVENTLIST)
	- [Exporting, Importing, and Editing an EventList](./ERPLAB-Studio:-Exporting,-Editing,-and-Importing-EVENTLISTS)
- [Filtering Overview](./ERPLAB-Studio:-Filtering-Overview)
- [BINLISTER Overview](./ERPLAB-Studio:-BINLISTER-Overview)
- [Artifact Correction and Rejection](./ERPLAB-Studio:-Artifact-Correction-and-Rejection)
	- [Artifact Correction with ICA](./ERPLAB-Studio-Panels:-Artifact-Correction-with-ICA)
	- [Artifact Rejection in Continuous EEG](./ERPLAB-Studio-Panels:-Artifact-Rejection-in-Continuous-EEG)
	- [Artifact Detection in Epoched EEG](./ERPLAB-Studio-Panels:-Artifact-Detection-in-Epoched-EEG)
- [ERP Bin Operations](./ERP-Bin-Operations)
- [EEG and ERP Channel Operations](./EEG-and-ERP-Channel-Operations)
- [Behavioral Analyses](./Behavioral-Analyses)
- [Data Quality Metrics](./ERPLAB-Studio:-Data-Quality-Metrics)
- [Timing Details](./Timing-Details)
- [Selecting Optimal Filters](./Selecting-Optimal-Filters-with-ERPLAB-Toolbox)
- [Statistical Analysis](./Statistical-Analysis)

### Panels for Importing, Loading, and Plotting EEG and ERP Data

- [EEGsets](./ERPLAB-Studio-Panels:-EEGsets)
- [ERPsets](./ERPLAB-Studio-Panels:-ERPsets)
- [Channel and IC Selection for EEG Tab](./ERPLAB-Studio-Panels:-Channel-and-IC-Selection)
- [Bin and Channel Selection for ERP Tab](./ERPLAB-Studio-Panels:-Bin-and-Channel-Selection)
- [Plot Settings for EEG Tab](./ERPLAB-Studio-Panels:-Plot-Settings-for-EEG)
- [Plot Settings for ERP Tab](./ERPLAB-Studio-Panels:-Plot-Settings-for-ERP)
- [Plotting Options Popup Menu](./ERPLAB-Studio:-Plotting-Options-Popup-Menu)
- [Plot ERP Scalp Maps](./ERPLAB-Studio-Panels:-Plot-ERP-Scalp-Maps)

### EEG Processing Panels

- [Edit/Delete Channels & Locations](./ERPLAB-Studio-Panels:-Edit-Channels)
- [Interpolate Channels](./ERPLAB-Studio-Panels:-Interpolate-Channels)
- [Channel Operations](./ERPLAB-Studio-Panels:-Channel-Operations)
- [EEG & Bin Information](./ERPLAB-Studio-Panels:-EEG-and-Bin-Information)
- [Sampling Rate & Epoch](./ERPLAB-Studio-Panels:-Samping-Rate-and-Epoch)
- [EventList](./ERPLAB-Studio-Panels:-EventList)
- [Filtering](./ERPLAB-Studio-Panels:-Filtering)
- [EEGLAB Tools](./ERPLAB-Studio-Panels:-EEGLAB-Tools)
- [EEGLAB ICA](./ERPLAB-Studio-Panels:-EEGLAB-ICA)
- [Assign Events to Bins (BINLISTER)](./ERPLAB-Studio-Panels:-Assign-Events-to-Bins)
- [Extract Bin-Based Epochs](./ERPLAB-Studio-Panels:-Extract-Epochs)
- [Delete Time Segments](./ERPLAB-Studio-Panels:-Delete-Time-Segments)
- [Reject Artifactual Time Segments](./ERPLAB-Studio-Panels:-Reject-Artifactual-Time-Segments)
- [Shift Event Codes](./ERPLAB-Studio-Panels:-Shift_Event_Codes)
- [Convert Voltage to CSD](./ERPLAB-Studio-Panels:-Convert-Voltage-to-CSD)
- [Spectral Data Quality](./ERPLAB-Studio-Panels:-Spectral-Data-Quality)
- [Baseline Correction & Linear Detrend](./ERPLAB-Studio-Panels:-Baseline-Correction-and-Linear-Detrending)
- [Artifact Detection](./ERPLAB-Studio-Panels:-Artifact-Detection)
- [Artifact Info & Tools](./ERPLAB-Studio-Panels:-Artifact-Info-and-Tools)
- [Compute Data Quality Metrics](./ERPLAB-Studio-Panels:-Compute-Data-Quality-Metrics)
- [Compute Averaged ERPs](./ERPLAB-Studio-Panels:-Compute-Averaged-ERPs)
- [Extract Bin-Based Single Trials (BEST)](./ERPLAB-Studio-Panels:-Extract-BESTsets)
- [Convert Voltage to CSD](./ERPLAB-Studio-Panels:-Convert-Voltage-to-CSD)
- [EEG Utilities](./ERPLAB-Studio-Panels:-EEG-Utilities)
- [History](./ERPLAB-Studio-Panels:-History)

### ERP Processing Panels

- [Edit/Delete Channels & Locations](./ERPLAB-Studio-Panels:-Edit-Channels)
- [Channel Operations](./ERPLAB-Studio-Panels:-Channel-Operations)
- [ERP & Bin Information](./ERPLAB-Studio-Panels:-ERP-and-Bin-Information)
- [Sampling Rate & Epoch](./ERPLAB-Studio-Panels:-Samping-Rate-and-Epoch)
- [Bin Operations](./ERPLAB-Studio-Panels:-Bin-Operations)
- [Filtering](./ERPLAB-Studio-Panels:-Filtering)
- [Baseline Correction & Linear Detrend](./ERPLAB-Studio-Panels:-Baseline-Correction-and-Linear-Detrending)
- [Average Across ERPsets](./ERPLAB-Studio-Panels:-Average-Across-ERPsets)
- [Append ERPsets](./ERPLAB-Studio-Panels:-Append-ERPsets)
- [Measurement Tool](./ERPLAB-Studio-Panels:-Measurement-Tool)
- [EventList](./ERPLAB-Studio-Panels:-EventList)
- [View Data Quality Metrics](./ERPLAB-Studio-Panels:-View-Data-Quality-Metrics)
- [Convert Voltage to CSD](./ERPLAB-Studio-Panels:-Convert-Voltage-to-CSD)
- [Spectral Analysis](./ERPLAB-Studio-Panels:-Spectral-Analysis)
- [Create Artificial ERP Waveform](./ERPLAB-Studio-Panels:-Create-Artificial-ERP-Waveform)
- [History](./ERPLAB-Studio-Panels:-History)

### Pattern Classification (Decoding) Panels

- [BESTsets](./ERPLAB-Studio-Panels:-BESTsets)
- [Multivariate Pattern Classification](./ERPLAB-Studio-Panels:-Multivariate-Pattern-Classification)
- [MVPCsets](./ERPLAB-Studio-Panels:-MVPCsets)
- [Plot Settings (MVPCsets)](./ERPLAB-Studio-Panels:-Plot-Settings-for-MVPC)
- [Plot Confusion Matrices](./ERPLAB-Studio-Panels:-Plot-Confusion-Matrices)
- [Average Across MVPCsets (Grand Average)](./ERPLAB-Studio-Panels:-Average-Across-MVPCsets)

