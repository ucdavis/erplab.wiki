ERPLAB Studio contains a **Convert Voltage to CSD** panel in both the **EEG** tab and the **ERP** tab, which is used to transform voltage values into current source density (CSD) values.

![Convert Voltage to CSD](./Studio_Tutorial/Images_Part_4_Other/81-Convert-Voltage-to-CSD-Panel.jpg)  

This operation makes use of Kayser & Tenke’s [CSD Toolbox](https://psychophysiology.cpmc.columbia.edu/software/CSDtoolbox/index.html), which computes a surface Laplacian function to the data at each time point after applying a spherical spline interpolation. We recommend using the default parameters in most situations. You simply click **Run**, and it will create a new EEGset or ERPset with CSD values instead of voltage values.
