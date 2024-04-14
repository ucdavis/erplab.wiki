The **EEGLAB ICA** panel in the **EEG** tab allows you to access the most widely used ICA tools from EEGLAB. When you click the button for a tool, the EEGLAB GUI for that tool will be launched. Because these tools use EEGLAB’s code, they can operate on only a single dataset (and will be grayed out if you have multiple datasets selected). See the [EEGLAB Wiki](https://eeglab.org/tutorials/06_RejectArtifacts/RunICA.html) for details about these tools, and see the [ERPLAB Studio Tutorial on Artifact Correction](./Studio_Tutorial/Studio-Tutorial:-Artifact-Correction-and-Related-Operations) to see an example of how these tools can combined together with real data.

![EEGLAB ICA](./Studio_Manual/Image-Panels/12_EEGLAB_ICA.png)
![EEGLAB Tools](./Studio_Manual/Images-Panels/11_EEGLAB_Tools.png)

The **Decompose data** button is used to compute the ICA weights for a given EEGset. Note that the other buttons will be inactive for EEGsets that have not had ICA weights computed.

The **Inspect/label ICs** button is used to view the scalp maps and frequency content of each independent component (IC). The **Classify IC by ICLabel** button is used to apply the ICLabel algorithm, which attempts to determine whether a given IC reflects brain activity or an artifact.

The panel also includes a **Transfer ICA Weights** section that allows you to quickly transfer the weights from one dataset to another.

The Remove ICs button is used to remove the artifactual ICs from the selected EEGset.
