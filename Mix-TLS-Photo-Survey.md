# Global adjustment between terrestrial laser scanning, photogrammetry and geodetic survey

This tutorial presents terrestrial laser scanning (TLS) workflow and global adjustment
between terrestrial laser scanning, photogrammetry and geodetic survey
using the [`Staircase`](https://github.com/micmac-V2/MMVII-UseCaseDataSet/tree/main/Staircase)
dataset.

The commands in this tutorial follow the repository script
[`cmds_combi.sh`](https://github.com/micmac-V2/MMVII-UseCaseDataSet/blob/main/Staircase/cmds_combi.sh).
This page describes the main processing steps.

## What you will learn

- Import TLS scans
- Compute GCP coordinates with geodetic survey
- use a fish-eye camera
- make global adjustments between terrestrial laser scanning, photogrammetry and geodetic survey.

## Dataset contents

The [`Staircase`](https://github.com/micmac-V2/MMVII-UseCaseDataSet/tree/main/Staircase) folder contains:

 * `input_data/TPv1.zip` (tie points in MMVII format, created by MMv1)
 * `FG0A0405.JPG` - `FG0A0408.JPG` (4 fish-eye photos)
 * `input_data/20260703_dh.obs` (the geodetic survey file in Comp3D format)
 * `input_data/coord.cor` (the initial coordinates for survey points)
 * `input_data/IGNIndoor_Nbb14_Freq2_Hamm3_Run4_4_SpecEncoding_FullSpecif.xml` (the coded targets description)

The TLS scans are to be downloaded from [doi.org/10.5281/zenodo.23017421](https://doi.org/10.5281/zenodo.23017421).
The files to download are `LE03.e57` and `LE04.e57`.

Do do that only one time:
```
if [ ! -f LE03.e57 ]; then
    wget https://zenodo.org/records/23017422/files/LE03.e57
fi
if [ ! -f LE04.e57 ]; then
    wget https://zenodo.org/records/23017422/files/LE04.e57
fi

```

## Introduction

MMVII global adjustment can combine many sorts of constraints:

 * classical photogrammetry with tie points and GCPs
 * geodetic survey to determine GCPs
 * terrestrical laser scanning
 * rigid camera blocks, wires on photos etc., not covered here

We will illustrate the TLS-photo-survey combining on a small section of a staircase.


## Initialization

### Initial Coordinates

First, clean MMVII working directory `MMVII-PhgrProj/`:

```
rm -rf MMVII-PhgrProj/
```

Import starting points coordinates for survey. `coord.cor` contains the coordinates of the minimal constraints in `IGNF:RGF93CC48` projection:
```
MMVII ImportGCP input_data/coord.cor ANXYZSxSySz Init AddInfoFree=0 Comment='*' ChSys=['IGNF:RGF93CC48','RTL*1669720*7293662*0*IGNF:RGF93CC48']
```

The .cor file format is `ANXYZSxSySz`, meaning that the fields correspond to Additional info, Name, X, Y, Z, Sigma X, Sigma Y and Sigma Z.
The additional info is a code: 1 is for constrained points, 0 for free points. Thus the `AddInfoFree=0` option.
The .cor format allows comments starting with `*`, Thus the `Comment='*'` option.

The coordinates will be directly converted into a local tangent frame with its origin in `(1669720,7293662,0)` in `IGNF:RGF93CC48`.
These local coordinates will be recorded as `Init` coordinates.

### Survey
We import the geodetic survey measurements obs file `20260703_dh.obs`, as `Survey`:
```
MMVII ImportOBS input_data/20260703_dh.obs Survey
```

We compute GCP coordinates from survey for future poses initializations:
```
MMVII OriBundleAdj NONE NONE NONE TopoDirIn=Survey GCP3D=[[Init,1,SurveyGCPs]]
```
`OriBundleAdj` is the generic global adjustment function. Here we use no pictures and no input nor output orientations, thus the `NONE NONE NONE` parameters. We give our survey measurements and the initial GCP 3D coordinates, `Init`, with a `1` factor on its weights and we save the output coordinates (with the new points from survey) in `SurveyGCPs`.


### Photo
First, copy the multi-tie points data:
```
mkdir -p MMVII-PhgrProj/MulTieP/TPv1/
unzip input_data/TPv1.zip -d MMVII-PhgrProj/MulTieP/TPv1/
```

We create a default calibration named `Calib` with an equidistant fisheye projection for the photos:
```
MMVII OriCreateCalib 'FG0A040[5678].JPG' Calib Proj=FE_EquiDist
```

We compute relative poses `Rel` from tie points:
```
MMVII OriPoseEstimRelGlob 'FG0A040[5678].*.JPG' Rel Calib  InMulTieP=TPv1
```

We make an initial poses set named `Rel` from relative poses:
```
MMVII OriPoseEstimGlobHierarchical 'FG0A040[5678].*.JPG' Rel Calib Rel
```
We make an adjustment to improve calibration and create `RelAdj` poses.
```
MMVII OriBundleAdj 'FG0A040[5678].*.JPG' Rel RelAdj AddTieP=[TPv1,1,1,100]
```
The tie points parameters are: `TPv1` the multi-tie points directory, `1` the weight factor, `1` the attenuation factor, `100` the threshold in pixels to remove wrong tie points.

Here the gauge is not fixed, but OriBundleAdj detects it and add constraints to fix image 405 pose and 405-408 x distance.

To orientate the relative poses on survey, we need to extract targets:
```
MMVII CodedTargetCheckBoardExtract '.*.JPG' input_data/IGNIndoor_Nbb14_Freq2_Hamm3_Run4_4_SpecEncoding_FullSpecif.xml StrV=J
```

We can then make a 7-parameter rigid transformation on the GCPs from survey, to make `Init` poses:
```
MMVII GCPAbsOri 'FG0A040[5678].*.JPG' RelAdj Std SurveyGCPs Init
```

Compute report on GCP projection:
```
MMVII ReportGCP 'FG0A0(2.|3.|4[0-4]).*.JPG' SurveyGCPs Std Init
```
The results are in files such as `MMVII-PhgrProj/Reports/ReportGCP/Init_Mes-SurveyGCPs-Std/Detail.csv`.

And we can create a ply file with camera poses and tie points:
```
MMVII VisuPose3D 'FG0A0(2.|3.|4[0-4]).*.JPG' Init InMulTieP=TPv1 CamScale=0.03
```



### TLS

First, we import the e57 files: `LE03.e57` as scan `a` of station `LE03`, `LE04.e57` as scan `a` of station `LE04`:
```
MMVII ImportTLS LE03.e57 LE03 a
MMVII ImportTLS LE04.e57 LE04 a
```
This step creates the scans rasters, that can be found in `MMVII-PhgrProj/TLSRasters`, and Id image files, `LE03-a.tsl.gif` and `LE04-a.tsl.gif` for future reference to these scans.


Then detect the targets on the scans:
```
MMVII CodedTargetCheckBoardExtract 'LE..-a.tsl.gif' input_data/IGNIndoor_Nbb14_Freq2_Hamm3_Run4_4_SpecEncoding_FullSpecif.xml StrV='J' ModeDist=PlaneEstim
```
We refer to the scans with the regular expression `'LE..-a.tsl.gif'`. We give the coded targets encoding specification xml file.
We ask for debugging images in `MMVII-PhgrProj/VISU/CodedTargetCheckBoardExtract/Glob-*.tsl.jpg` with `StrV='J'`.
With TLS scans we can measure the target distance. Here we choose to measure the target distance via plane estimation.
As we give no 2D measurment name, they will be saved in `Std`.

With the targets detected, we can initialize the scans orientations in `Init` directory using the GCP 3D coordinates from survey:

```
MMVII InitTLS LE03-a.tsl.gif Init GCP3D=SurveyGCPs GCP2D=Std
MMVII InitTLS LE04-a.tsl.gif Init GCP3D=SurveyGCPs GCP2D=Std
```

The poses are saved in `MMVII-PhgrProj/Ori/Init/`, and debug images showing selected computation patches can be found in `MMVII-PhgrProj/VISU/InitTLS/`.

Other TLS pose initialization methods are available (see `InitTLS` help): from a *Comp3D* file, from a 4x4 matrix, from the pose read in the original point cloud file or the Id pose.

We can make a scan-to-scan fine registration with OriBundleAdj:
```
MMVII OriBundleAdj '.*.tsl.gif' Init AdjScans TLSTLS=['.*',1,[0.10,0.002],,[Lin,[3]],[Lin,[2]]] PatFzOrient='LE03.*' PatFzCenters='LE03.*'
```
Here the pictures used are the scans as gif files, the initial poses are in Init and the adjusted poses are in AdjScans.
The constraints are TLS coregistration (`TLSTLS`), with the parameters: `'.*'` to use all the scans, `1` is the weight factor, `[0.10,0.002]` the initial and final thresholds on distance residuals in meters, `,,` the initial and final normal direction tolerance in degree are not given (default `[15,15]`), `[Lin,[3]]` the weighter function for distance residual, `[Lin,[2]]` the weighter function for normal direction residual.
One scan has to be fixed in pose (translation and rotation) for the computation to be doable, we chose `LE03`.

The scans in their final pose can be exported as a ply point cloud:
```
MMVII VisuPose3D '.*.tsl.gif'  AdjScans TLScloudDezoom=6 CamScale=0.03
```
We subsample the scans by `2^6` to have a lighter output file.




## Global adjustment

With the GCP coordinates initialized and the cameras and scans poses initialized in `Init`, we can make a global adjustment with all these constraints.

```
OriBundleAdj '.*(.JPG|.gif)' Init AdjMix TopoDirIn=Survey AddTieP=[TPv1,1,1,100] TLSTLS=['.*',1,[0.10,0.002],,[Lin,[3]],[Lin,[2]]]  GCP2D=[Std,1] GCP3D=[SurveyGCPs,1] TLSPhotoTieP=['.*',1,[0.002,0.002],[Lin,[3]]]
```

The new parameter `TLSPhotoTieP` is used to adjust the tie points from photos on the scans. Its parameters are: `'.*'` to use all the scans, `1` is the weight factor, `[0.002,0.002]` the initial and final threshold on distance residual, `[Lin,[3]]` is the weighter function on distance residual.

We can compare the poses between orientations:
```
MMVII ReportPoseCmp '.*(.JPG|.gif)' Init AdjMix Verbose=1
```

An other way to adjust lidar and photo is via photometry: scan patches projected on pictures should correspond to matching sub-images.
We try to hold everything just with those constraints. Pictures should stitch scans together. We just fix one scan, to avoid using GCPs.
```
MMVII OriBundleAdj '.*(.JPG|.gif)' Init AdjPhotometry TLSPhotometry=[Correl,'.*',1] PatFzOrient='LE03.*' PatFzCenters='LE03.*' PPFzCal='.*' Cond=1 UC_UK=[]
```
With `TLSPhotometry`, the camera calibration can not be used. Adding tie points would make calibration estimation possible.
The `TLSPhotometry` parameters are: `Correl` is the matching method, here, normalized correlation. `'.*'` is the pattern to choose scans, and `1` the sigma factor.

To check that the constraints are sufficient, we compute the system conditioning number (that should not be too heigh, > 10^10 is very suspicious). We also compute the unknowns uncertainty with `UC_UK`. The results can be found in `MMVII-PhgrProj/Reports/OriBundleAdj/Init_AdjPhotometry/BundleUK.cs`.

We can compare with a compensation with the same minimal constraints based on tie points:
```
MMVII OriBundleAdj '.*(.JPG|.gif)' Init AdjTieP AddTieP=[TPv1,1,1,100] TLSTLS=['.*',1,[0.10,0.002],,[Lin,[3]],[Lin,[2]]] TLSPhotoTieP=['.*',1,[0.002,0.002],[Lin,[3]]] PatFzOrient='LE03.*' PatFzCenters='LE03.*' PPFzCal='.*' Cond=1 UC_UK=[]
```
Here we could have optimized the calibration, but we try to have the same condition as for photometric constraints.
 
We can compare the two results:
```
MMVII ReportPoseCmp '.*(.JPG|.gif)' AdjPhotometry AdjTieP Verbose=1
```
And more importantly, the GCP residuals, as they were not used:
```
MMVII ReportGCP '.*(.JPG|.gif)' SurveyGCPs Std AdjPhotometry
MMVII ReportGCP '.*(.JPG|.gif)' SurveyGCPs Std AdjTieP
```
And compare the results in `MMVII-PhgrProj/Reports/ReportGCP/AdjPhotometry_Mes-SurveyGCPs-Std/` and in `MMVII-PhgrProj/Reports/ReportGCP/AdjTieP_Mes-SurveyGCPs-Std`.


