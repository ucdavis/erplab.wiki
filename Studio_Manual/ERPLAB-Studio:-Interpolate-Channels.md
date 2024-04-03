The **Interpolate Channels** panel allows you to interpolate bad channels using a spherical spline algorithm (recommended for datasets containing approximately 25 or more channels) or an inverse distance algorithm (recommended for datasets containing less than approximately 25 channels). 

![Interpolation Panel](./Images-Panels/4_interpolation.jpg)

You specify which channel(s) should be interpolated by listing the channel number(s) in the **Interpolated chan** box. If you want to use a subset of the other channels to compute the interpolated values, selected the **Ignored chans** option and list the to-be-ignored channels in the corresponding box. This is often used to exclude channels that have a different reference from the to-be-interpolated channels (e.g., to exclude bipolar EOG channels).

For epoched data, selecting the **Interpolate marked epochs** option allows to you limit interpolation to epochs that have been marked as containing artifacts. This can be useful when a channel is only occasionally “bad”. In other words, you can use the [Artifact Detection](https://github.com/ucdavis/erplab/wiki/Artifact-Detection-in-Epoched-Data) routines to mark epochs in which the voltage in a given channel shows evidence of artifacts and then interpolate those epochs. You’ll need to then clear those artifact marks prior to averaging so they are not excluded from averaging.
