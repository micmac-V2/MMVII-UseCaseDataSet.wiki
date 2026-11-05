# Circular Coded Targets

This tutorial walks through the circular coded target workflow in
[`Circular-Coded-Targets`](https://github.com/micmac-V2/MMVII-UseCaseDataSet/tree/main/Circular-Coded-Targets).
It uses a panel with known 3D target coordinates and a set of images to detect
targets, estimate image exterior orientations, and adjust a two-camera block.

<p align="center">
  <img src="https://github.com/micmac-V2/MMVII-UseCaseDataSet/blob/main/results/Circular-Coded-Targets/043_0005_Scaled.jpg"
       alt="Circular Coded Target, image 043_0005_Scaled"
       width="300";">
  <img src="https://github.com/micmac-V2/MMVII-UseCaseDataSet/blob/main/results/Circular-Coded-Targets/671_0005_Scaled.jpg"
       alt="Circular Coded Target, image 671_0005_Scaled"
       width="300";">
</p>

The commands and parameter values below follow the repository script
[`cmds_Circular-Coded-Targets.sh`](https://github.com/micmac-V2/MMVII-UseCaseDataSet/blob/main/Circular-Coded-Targets/cmds_Circular-Coded-Targets.sh).
This page explains each stage of the workflow.

## What you will learn

- Set camera metadata to initialize calibration.
- Import known 3D ground control points.
- Generate a coded-target specification file.
- Detect circular coded targets and select images suitable for pose estimation.
- Estimate initial poses and refine them with bundle adjustment.
- Complete uncoded target observations and adjust a camera/instrument block.
- Generate GCP and block reports to assess the results.

## Dataset contents

The folder contains:

- Subsampled `.tif` images of a calibration panel, with filenames ending in
  `_Scaled.tif`.
- `input_data/Panel_3D_coordinates.txt`, the 3D coordinates of the targets on the panel.
- `cmds_Circular-Coded-Targets.sh`, a script containing the complete processing workflow.

## Workflow

### 0. Processing parameters

The workflow uses three parameters: a regular expression that selects the
images to process, a representative image used when editing metadata, and the
path to the file containing the 3D ground control point coordinates.

```bash
image_pattern='.*tif'
img_test='043_0005_Scaled.tif'
gcp_coordinates_file='input_data/Panel_3D_coordinates.txt'
```

### 1. Setting camera metadata

The `MMVII EditCalcMTDI` commands assign the camera model and focal length,
then extract an additional name from each image filename. In this dataset,
`043` and `671` identify the two cameras, while the remaining number identifies
the synchronized capture index. The additional name provides the camera
identifier used later when defining the camera block. By default, these
metadata edits are stored in
`MMVII-PhgrProj/MetaData/Std/CalcMTD.xml`.

```bash
MMVII EditCalcMTDI ModelCam ImTest="$img_test" Modif=["$image_pattern","NIKON D5600",0] Save=1

MMVII EditCalcMTDI Focalmm ImTest="$img_test" Modif=["$image_pattern",24,0] Save=1

MMVII EditCalcMTDI AdditionalName ImTest="$img_test" Modif=["(.*)_.*_.*","\$1",0] Save=1
```

### 2. Create an initial calibration

With the metadata in place, MMVII can create an initial interior calibration
for the images. These values provide a starting point for the later adjustment;
the bundle adjustment can refine the calibration parameters. The optional
`Degree` parameter specifies the degrees used for the model components: radial,
decentering, and polynomial distortion. The resulting `.xml` calibration files
are stored under `MMVII-PhgrProj/Ori/CalibInit_311/` and use the `CalibIntr_`
prefix.

```bash
MMVII OriCreateCalib "$image_pattern" CalibInit_311 Degree=[3,1,1]
```

### 3. Import the calibration panel coordinates and generate the target specification

The calibration panel contains targets whose 3D coordinates are known. The
`MMVII ImportGCP` command imports these coordinates and assigns their coordinate
system using the `ChSys` argument. The imported points are stored in
`MMVII-PhgrProj/ObjCoordWorld/Panel_3D/`.

```bash
MMVII ImportGCP "$gcp_coordinates_file" "NXYZ" Panel_3D NumL0=0 ChSys=[LocalPanel]
```

Next, generate the circular coded-target encoding and its full specification.
This example uses the `CERN` target type with a 14-bit encoding. The optional
`GCPNames` argument restricts the generated specification to the targets in
`Panel_3D`.

```bash
MMVII CodedTargetGenerateEncoding CERN 14 GCPNames=Panel_3D Out=Targets_Encoding_Panel.xml

MMVII CodedTargetGenerate Targets_Encoding_Panel.xml Out=Targets_FullSpecif_Panel.xml
```

The `MMVII CodedTargetGenerate` command can also generate target images using
the optional `PatIm` parameter. For example, adding `PatIm=".*"` generates
images for all coded-target indices and stores them under
`MMVII-PhgrProj/VISU/CodedTargetGenerate`. The image below shows coded target 30.

<p align="center">
  <img
    src="https://raw.githubusercontent.com/micmac-V2/MMVII-UseCaseDataSet/main/results/Circular-Coded-Targets/CERN_Nbb14_Freq14_Hamm1_Run1000_1000_Target_30.png"
    alt="CERN coded target 30 with a 14-bit encoding"
    width="250">
</p>

### 4. Circular coded targets detection and image selection

The `MMVII CodedTargetCircExtract` command detects circular coded targets. The
measurements are stored in `MMVII-PhgrProj/ObjMesInstr/Panel_2D` in `.xml` and
`.csv` formats.

```bash
MMVII CodedTargetCircExtract "$image_pattern" Targets_FullSpecif_Panel.xml OutObjMesInstr=Panel_2D ZoomVisuEllipse=1
```

The optional `ZoomVisuEllipse` parameter generates visualizations of the
detections. These images are stored in
`MMVII-PhgrProj/VISU/CodedTargetCircExtract/`. The example below shows
detections in `043_0015_Scaled.tif`.

<p align="center">
  <img
    src="https://raw.githubusercontent.com/micmac-V2/MMVII-UseCaseDataSet/main/results/Circular-Coded-Targets/CircTarget_043_0015_Scaled_Ellipses.jpg"
    alt="Circular target detections in 043_0015_Scaled.tif"
    width="300">
</p>

At this point, each image may have 2D-to-3D correspondences that can be used to
estimate its exterior orientation. Before estimating poses, check that each
image has enough correspondences and that they are distributed suitably for
space resection. `MMVII OriPoseEstimCheckGCPDist` performs these checks and
generates two image-set files, with the suffixes `_OK_Resec` and
`_OK_11Param`. The first contains images suitable for calibrated space
resection; the second contains images suitable for the 11-parameter
uncalibrated case.

```bash
MMVII OriPoseEstimCheckGCPDist "$image_pattern" Panel_3D Panel_2D PrefSave=imgs
```

### 5. Estimate initial poses and adjust the observations

Although the cameras do not yet have a refined calibration, the metadata
provides an initial calibration. This workflow uses the images suitable for
calibrated space resection, listed in `imgs_OK_Resec.xml`. The initial
orientations are stored under `MMVII-PhgrProj/Ori/SR_311/`. This step estimates
the exterior orientations using `CalibInit_311` as the calibration input. For
the uncalibrated case, use `MMVII OriPoseEstim11P` instead.

```bash
MMVII OriPoseEstimSpaceResection imgs_OK_Resec.xml Panel_3D Panel_2D CalibInit_311 SR_311
```

With the initial exterior orientations available, run a first bundle
adjustment using the circular coded-target measurements from the panel. The
result is stored under `MMVII-PhgrProj/Ori/BA0_311/`; this adjustment also
refines the interior parameters.

```bash
MMVII OriBundleAdj imgs_OK_Resec.xml SR_311 BA0_311 GCP3D=[[Panel_3D,0.001]] GCP2D=[[Panel_2D,0.1,1,-1,1]] NbIter=20
```

### 6. Complete uncoded targets and refine the adjustment

The panel also contains uncoded targets. `MMVII CodedTargetCompleteUncoded`
uses the current orientation to project the 3D target coordinates into each
image. It associates image measurements with the projected targets when they
fall within the specified distance threshold, here `1.0` pixel.

```bash
MMVII CodedTargetCompleteUncoded imgs_OK_Resec.xml BA0_311 1.0 Panel_3D Panel_2D Panel_2D_Completed
```

The completed measurements provide additional observations for a second bundle
adjustment. The `MMVII ReportGCP` command generates reports that help assess
the adjustment. In this example, the reports are stored under
`MMVII-PhgrProj/Reports/ReportGCP/BA1_311_Mes-Panel_3D-Panel_2D_Completed/`.

```bash
MMVII OriBundleAdj imgs_OK_Resec.xml BA0_311 BA1_311 GCP3D=[[Panel_3D,0.001]] GCP2D=[[Panel_2D_Completed,0.1,1,-1,1]] NbIter=10

MMVII ReportGCP imgs_OK_Resec.xml Panel_3D Panel_2D_Completed BA1_311
```

### 7. Create and adjust the camera block

The `MMVII BlockInstrEdit` command creates and edits an instrument block. In
this dataset, the block contains two cameras. The `PatsIm4Cam` pattern assigns
each image to a camera based on its filename. The block is then initialized
from the `BA1_311` adjustment.

```bash
MMVII BlockInstrEdit block_init FromScratch=true

MMVII BlockInstrEdit block_init "PatsIm4Cam=[imgs_OK_Resec.xml,.*_(.*)_Scaled.tif]"

MMVII BlockInstrInitCam imgs_OK_Resec.xml block_init BA1_311 block_init
```

Run a final bundle adjustment with all observations and the initialized block.
This refines the interior and exterior orientation parameters as well as the
relative camera-block parameters. The adjusted block is saved under
`MMVII-PhgrProj/InstrBlock/block_adj/`.

```bash
MMVII OriBundleAdj imgs_OK_Resec.xml BA1_311 BA2_311 GCP3D=[[Panel_3D,0.001]] GCP2D=[[Panel_2D_Completed,0.1,1,-1,1]] InInstrBlock=block_init OutInstrBlock=block_adj BOI=[[,0.1,0.1,1],[]] NbIter=10
```

Finally, generate reports to assess the final adjustment, the 2D-to-3D
correspondences, and the adjusted camera block.

```bash
MMVII ReportGCP imgs_OK_Resec.xml Panel_3D Panel_2D_Completed BA2_311

MMVII ReportBlock imgs_OK_Resec.xml BA2_311 Panel_2D_Completed block_adj
```
