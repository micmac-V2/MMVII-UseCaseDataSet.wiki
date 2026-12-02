# MMVII Use Case Tutorials

Welcome to the tutorial wiki for the
[MMVII Use Case Dataset repository](https://github.com/micmac-V2/MMVII-UseCaseDataSet).
[MMVII](https://github.com/micmac-V2/MMVII) is an open-source photogrammetry software developed by the
[LASTIG laboratory](https://www.umr-lastig.fr/) at
[IGN](https://www.ign.fr/).

These tutorials walk through practical workflows using real datasets and
processing scripts are provided for each one. Each Wiki page introduces the data, describes the processing steps, and shows the commands used in the workflow.

## Tutorials

The list of available tutorials is given below:

| Tutorial | Description |
| --- | --- |
| [Ramses](https://github.com/micmac-V2/MMVII-UseCaseDataSet/wiki/Ramses) | A sequence of a close-range convergent acquisition performed in a circular geometry around a statue with loop closure. |
| [Circular Coded Targets](https://github.com/micmac-V2/MMVII-UseCaseDataSet/wiki/Circular-Coded-Targets) | Images from two cameras of a calibration panel with coded and uncoded circular targets whose 3D coordinates are known. The workflow detects targets, estimates image poses, refines them with bundle adjustment, and estimates the camera block. |
| [Aerial-Satellite](https://github.com/micmac-V2/MMVII-UseCaseDataSet/wiki/Aerial-and-Satellite-Hybrid-Adjustment) | A hybrid dataset containing aerial and satellite images of the same scene. It demonstrates a global bundle adjustment combining perspective aerial cameras and pushbroom satellite cameras. |
| [TopoMini](https://github.com/micmac-V2/MMVII-UseCaseDataSet/wiki/TopoMini) | A minimal example of a topometric network adjustment using angular and distance observations and approximate coordinates. |
| [Mix TLS Photo Survey](https://github.com/micmac-V2/MMVII-UseCaseDataSet/wiki/Mix-TLS-Photo-Survey) | An example of global adjustment between terrestrial laser scanning, photogrammetry and geodetic survey. |


## Getting started

1. Build [MMVII](https://github.com/micmac-v2/mmvii) and make the `MMVII`
   executable available on your `PATH`.
2. Choose a tutorial above.
3. Read the content of the Wiki page to better understand the global workflow.
4. Run the Bash processing script from the corresponding dataset directory.

The tutorials are independent. You can follow them in the order you like.