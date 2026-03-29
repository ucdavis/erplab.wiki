This tutorial will go through the major processing steps involved in a typical ERP experiment using ERPLAB Studio, from importing the raw EEG data through creating averaged ERP waveforms and measuring the amplitudes and latencies of the ERP components. 

The tutorial assumes that you already understand the basics of EEG and ERP processing. If you need to acquire that background, here are some resources to get you started:
- [Introduction to ERPs](https://courses.erpinfo.org/courses/Intro-to-ERPs) (free online course that takes 3-4 hours to complete)
- [An Introduction to the Event-Related Potential Technique](https://mitpress.mit.edu/books/introduction-event-related-potential-technique-second-edition) (general theory behind ERP research)
- [Applied Event-Related Potential Data Analysis](https://doi.org/10.18115/D5QG92) (application of theory to real data)

We strongly recommend that you go through this tutorial before trying to use ERPLAB with your own data. At a minimum, we recommend going through Parts 1 and 2. However, if you are already familiar with ERPLAB Classic, you can rapidly learn to use ERPLAB Studio by reading our [Transition Guide](https://ucdavis.app.box.com/v/studiotransition) instead of going through this tutorial.

For a list of all ERPLAB Studio functions, along with detailed information about how to use them, please see the [ERPLAB Studio Manual](./ERPLAB-Studio-Manual). If you run into problems, make sure you have [installed ERPLAB correctly](./Installation) and then see our [Troubleshooting and Frequently Asked Questions](https://github.com/ucdavis/erplab/wiki/Troubleshooting-and-Frequently-Asked-Questions) page.

You can download the data for the tutorial from this link on Box.com: https://ucdavis.app.box.com/v/studio-tutorial. Download the entire folder, which should be named **Studio_Tutorial_Files**. If you cannot access Box.com, you can try [this link on Baidu Cloud Storage](https://pan.baidu.com/s/1bAK4RyAfSAhwcT03uO3m9Q) (password 1234).

If you have questions about using the software or comments of general interest, please post them to the [ERPLAB email List](https://github.com/ucdavis/erplab/wiki/ERPLAB-email-list). To report bugs, please send an email to erplab-bugreports@ucdavis.edu (including as much detail as possible so that we can reproduce the problem).

## Table of Contents

### Part 1- Essential Background

- [General Overview](./Studio-Tutorial:-General-Overview)
- [Importing EEG Data](./Studio-Tutorial:-Importing-EEG-Data)
- [Design of the Example Experiment](./Studio-Tutorial:-Design-of-the-Example-Experiment)
- [Loading and Viewing the Data](./Studio-Tutorial:-Loading-and-Viewing-the-Data)

### Part 2- Basic EEG Processing

- [Filtering the EEG](./Studio-Tutorial:-Filtering-the-EEG)
- [Events and the EventList](./Studio-Tutorial:-Events-and-the-EventList)
- [Assigning Events to Bins](./Studio-Tutorial:-Assigning-Events-to-Bins)
- [Epoching and Baseline Correction](./Studio-Tutorial:-Epoching-and-Baseline-Correction)
- [Artifact Detection](./Studio-Tutorial:-Artifact-Detection)
- [Averaging and Data Quality](./Studio-Tutorial:-Averaging-and-Data-Quality)
- [Artifact Correction and Related Operations](./Studio-Tutorial:-Artifact-Correction-and-Related-Operations)
- [Interpolating Bad Channels](./Studio-Tutorial:-Interpolating-Bad-Channels)

### Part 3- Basic ERP Processing

- [Plotting Averaged ERPs](./Studio-Tutorial:-Plotting-Averaged-ERPs) 
- [Viewing ERP Information](./Studio-Tutorial:-Viewing-ERP-Info)
- [Making a Grand Average](./Studio-Tutorial:-Making-a-Grand-Average)
- [Making Difference Waves and Other Bin Operations](./Studio-Tutorial:-Making-Difference-Waves-and-Other-Bin-Operations)
- [Filtering ERPs](./Studio-Tutorial:-Filtering-ERPs)
- [Averaging Across Channels with Channel Operations](./Studio-Tutorial:-Averaging-Across-Channels-with-Channel-Operations)
- [Rereferencing with Channel Operations](./Studio-Tutorial:-ReReferencing-with-Channel-Operations)
- [Scoring Amplitudes and Latencies with the Measurement Tool](./Studio-Tutorial:-Scoring-Amplitudes-and-Latencies-with-the-Measurement-Tool)

### Part 4- Other Common Operations

- [Shifting Event Codes to Deal with Stimulus Delays (EEGsets)](./Studio-Tutorial:-Shifting-Event-Codes)
- [Converting Epoched EEG to Continuous EEG (and baselining response-locked averages) (EEGsets)](./Studio-Tutorial:-Converting-Epoched-EEG-to-Continuous-EEG-(and-baselining-response%E2%80%90locked-averages))
- [Spectral Data Quality (EEGsets)](./Studio-Tutorial:-Spectral-Data-Quality)
- [Editing Channels and Locations (EEGsets and ERPsets)](./Studio-Tutorial:-Editing-Channel-Locations)
- [Re-Sampling and Re-Epoching (EEGsets and ERPsets)](./Studio-Tutorial:-Resampling-and-Reepoching)
- [Converting Voltage to Current Source Density (EEGsets and ERPsets)](./Studio-Tutorial:-Converting-Voltage-to-CSD)

