# Aerial and Satellite Hybrid Adjustment

This tutorial presents a hybrid photogrammetric workflow using the
[`Aerial-Satellite`](https://github.com/micmac-V2/MMVII-UseCaseDataSet/tree/main/Aerial-Satellite/) dataset. It combines historical
aerial images acquired in 1971 with satellite image crops acquired in 2014.
The workflow imports existing tie points and orientations, expresses the
sensor models in a common local coordinate system, and runs bundle adjustment
on aerial and satellite images at the same time.

<p align="center">
  <img src="https://raw.githubusercontent.com/micmac-V2/MMVII-UseCaseDataSet/main/results/Aerial-Satellite/panel_satellite.png"
       alt="Panel of satellite images"
       width="300">
  <img src="https://raw.githubusercontent.com/micmac-V2/MMVII-UseCaseDataSet/main/results/Aerial-Satellite/panel_aerial.png"
       alt="Panel of aerial images"
       width="250">
</p>

The commands follow the repository script
[`cmds_Aerial-Satellite.sh`](https://github.com/micmac-V2/MMVII-UseCaseDataSet/tree/main/Aerial-Satellite/cmds_Aerial-Satellite.sh).
This page explains the main processing stages and the inputs expected by the
script.

## What you will learn

- Process simultaneously aerial and satellite images into MMVII.
- Import existing tie points and orientations computed by MicMac-v1.
- Create a local RTL coordinate system and convert sensor orientations into it.
- Generate reference observations and adjust a mixed aerial/satellite block.

## Dataset contents

The [`Aerial-Satellite/`](https://github.com/micmac-V2/MMVII-UseCaseDataSet/tree/main/Aerial-Satellite/) folder contains:

- Six aerial `.tif` images whose names start with
  `OIS-Reech_IGNF_PVA_1-0__1971-06-21`.
- Two satellite `.tif` crops whose names start with
  `Crop-IMG_PHR1A_P_20140612`.
- [`input_data/Homol-SG-All.zip`](https://github.com/micmac-V2/MMVII-UseCaseDataSet/tree/main/Aerial-Satellite/input_data/Homol-SG-All.zip),
  an archive containing tie points in MicMac-v1 format.
- [`input_data/Ori-Campari_Refined-SuperGlue.zip`](https://github.com/micmac-V2/MMVII-UseCaseDataSet/tree/main/Aerial-Satellite/input_data/Ori-Campari_Refined-SuperGlue.zip),
  an archive containing initial orientations.
- [`cmds_Aerial-Satellite.sh`](https://github.com/micmac-V2/MMVII-UseCaseDataSet/tree/main/Aerial-Satellite/cmds_Aerial-Satellite.sh),
  the processing script.

## Workflow

### 0. Extract input data and define the image sets

First we need to extract the content of both archives.

```bash
unzip -oq input_data/Homol-SG-All.zip -d .
unzip -oq input_data/Ori-Campari_Refined-SuperGlue.zip -d .
```
To manipulate the image patterns easily, we can use the `MMVII EditSet` command to create three image sets: satellite images, aerial images, and the complete set:

```bash
MMVII EditSet Satellite.xml = 'Crop.*tif'
MMVII EditSet Aerial.xml = 'OIS-Reech_.*tif'
MMVII EditSet AllIm.xml = '.*tif'
```


### 1. Import the tie points

`MMVII TiePConvert` command converts the existing MicMac-v1 tie points to
MMVII format. The optional argument `V1Ext=-SG-All` is used to specify the suffix associated to `Homol` folder and `Post=dat` the file format of input tie points:

```bash
MMVII TiePConvert AllIm.xml MMV1 tiePts V1Ext="-SG-All" Post=dat
```

The converted tie points are stored in the MMVII project data under
`MMVII-PhgrProj/TieP/tiePts`. For each image, a folder contains correspondences with the other images, stored in a `.csv` file.

### 2. Import the initial exterior orientation

The `MMVII V1OriConv` converts the archived MicMac-v1 orientations into MMVII format:

```bash
MMVII V1OriConv Ori-Campari_Refined-SuperGlue/ V1Conik
```

Then, the `MMVII ImportInitExtSens` command is used to import the satellite image orientations. The pattern associates each `Crop-...tif` image with its corresponding XML orientation in the extracted
archive:

```bash
MMVII ImportInitExtSens Satellite.xml '[([A-z]{4})-(.*).tif,Ori-Campari_Refined-SuperGlue/UnCorExtern-Orientation-eTIGB_MMDimap2-$1-UnCorExtern-Orientation-eTIGB_MMDimap2-$2.XML.xml.xml]' V1Sat
```

The resulting orientation sets are named `V1Conik` (aerial) and `V1Sat`
(satellite) and are stored under `MMVII-PhgrProj/Ori/`.

### 3. Create a local RTL coordinate system

We use the `MMVII SysCoCreateRTL` to create a local tangent coordinate system from the satellite orientations:

```bash
MMVII SysCoCreateRTL Satellite.xml RTL Z0=0 InOri=V1Sat
```

The definition of the RTL system is stored in `MMVII-PhgrProj/SysCo/RTL.xml`. Then, the `MMVII OriChSysCo` command converts the satellite and aerial orientations into the newly defined RTL coordinate system. An additional `MMVII OriParametrizeSensor` command parametrizes the satellite sensor by specifying the degree of correction.

```bash
MMVII OriChSysCo Satellite.xml RTL V1Sat SatRTL
MMVII OriChSysCo Aerial.xml RTL V1Conik AllRTL SysIn=L93

MMVII OriParametrizeSensor Satellite.xml SatRTL AllRTL 0
```
At this stage, all initial orientations for aerial and satellite images, expressed in the RTL coordinates system, are stored under `MMVII-PhgrProj/Ori/AllRTL/`.

### 4. Generate reference observations

The `MMVII TestSensor` command tests the direct/inverse orientation functions of a sensor and generates ground-truth 2D/3D correspondences between reference coordinates and image measurements for
the whole block and for each image group. `SzGen=[7,3]` sets the generation grid.

```bash
MMVII TestSensor Aerial.xml AllRTL OutObjCoordWorld=Conik-RTLRef OutObjMesInstr=Conik-RTLRef SzGen=[7,3] NbProc=1
MMVII TestSensor Satellite.xml AllRTL OutObjCoordWorld=Sat-RTLRef OutObjMesInstr=Sat-RTLRef SzGen=[7,3] NbProc=1
MMVII TestSensor AllIm.xml AllRTL OutObjCoordWorld=AllRTLRef OutObjMesInstr=AllRTLRef SzGen=[7,3] NbProc=1
```

These generated 2D/3D correspondences are used as reference observations in the bundle adjustments below.

### 5. Run the initial bundle adjustment

The first bundle adjustment processes all images together and uses the aerial
reference 2D/3D data `Conik-RTLRef` and the imported tie points `tiePts`:

```bash
MMVII OriBundleAdj AllIm.xml AllRTL AdjRTL_Conik GCP2D=[[Conik-RTLRef,1]] GCP3D=[[Conik-RTLRef,0]] TPDir=tiePts TiePWeight=[0.1,0.5]
```

### 6. Perturb and readjust the satellite sensor

The `MMVII OriParametrizeSensor` command introduces a small random perturbation in the satellite sensor model before running a second bundle adjustment using all images:

```bash
MMVII OriParametrizeSensor Satellite.xml SatRTL AllRTL 0 RandomPerturb=0.001
MMVII OriBundleAdj AllIm.xml AllRTL AdjRTL GCP2D=[[AllRTLRef,1]] GCP3D=[[AllRTLRef,0]] TPDir=tiePts TiePWeight=[0.1,0.5]

```

### 7. Visualize the result
Finally, we can use the `MMVII VisuPose3D` to visualize in 3D the result.

```bash
MMVII VisuPose3D AllIm.xml AdjRTL InMulTieP=tiePts
```