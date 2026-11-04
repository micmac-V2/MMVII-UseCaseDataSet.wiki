# Ramses

This tutorial presents a close-range photogrammetric workflow using the
[`Ramses`](https://github.com/micmac-V2/MMVII-UseCaseDataSet/tree/main/Ramses)
dataset. The images show a statue captured in a convergent circular
sequence with loop closure. Existing tie points are used to estimate relative
poses, which are then combined into a global hierarchical orientation.

<p align="center">
  <img src="https://raw.githubusercontent.com/micmac-V2/MMVII-UseCaseDataSet/main/Ramses/IMG_0303.jpg"
       alt="Ramses statue, image IMG_0303"
       width="350"
       style="transform: rotate(-90deg);">
  <img src="https://raw.githubusercontent.com/micmac-V2/MMVII-UseCaseDataSet/main/Ramses/IMG_0304.jpg"
       alt="Ramses statue, image IMG_0304"
       width="350"
       style="transform: rotate(-90deg);">
</p>

The commands in this tutorial follow the repository script
[`cmds_Ramses.sh`](https://github.com/micmac-V2/MMVII-UseCaseDataSet/blob/main/Ramses/cmds_Ramses.sh).
This page describes the main processing steps.

## What you will learn

- Import existing tie points previously computed with [MicMac-v1](https://github.com/micmacIGN/micmac) into [MMVII](https://github.com/micmac-V2/MMVII/).
- Set camera metadata and create an initial calibration.
- Estimate relative orientations from image pairs and triplets.
- Build a global hierarchical orientation.
- Visualize the result in 3D.

## Dataset contents

The [`Ramses/`](https://github.com/micmac-V2/MMVII-UseCaseDataSet/tree/main/Ramses) folder contains:

- 71 images in `.jpg` format.
- [`input_data/Homol.zip`](https://github.com/micmac-V2/MMVII-UseCaseDataSet/blob/main/Ramses/input_data/Homol.zip),
  an archive of existing homologous-point measurements in
  [MicMac-v1](https://github.com/micmacIGN/micmac) format.
- [`cmds_Ramses.sh`](https://github.com/micmac-V2/MMVII-UseCaseDataSet/blob/main/Ramses/cmds_Ramses.sh),
  a script containing the complete processing workflow.

## Workflow

### Script parameters

The script uses three parameters: a regular expression that selects the images to process, a representative image used when editing metadata, and the path to the archive containing the tie points previously extracted.

```bash
image_pattern='.*jpg'
img_test='IMG_0319.jpg'
homol_archive='input_data/Homol.zip'
```

### 1. Import the existing tie points

The tie points are provided as an archive file. First, extract the archive into
the dataset folder. Then use the `MMVII TiePConvert` command to convert the tie
points from `MicMac-v1` format to `MMVII` format. The result is stored under
`MMVII-PhgrProj/TieP/TiePts_2D/`.

```bash
unzip -oq "$homol_archive" -d .
MMVII TiePConvert "$image_pattern" MMV1 TiePts_2D
```

The `MicMac-v1` command used to compute these tie points was:
```bash
mm3d Tapioca Line ".*jpg" 1000 10 Circ=1 ExpTxt=1
```

### 2. Setting camera metadata

The `MMVII EditCalcMTDI` commands set the camera model, focal length, and
principal point for the selected images. The values in this example are a
Canon EOS 5D Mark II, a 50 mm focal length, and a principal point of
`[1404,936]` pixels. The original image size is `5616 x 3744` pixels; the
images were reduced by a factor of 2 in each dimension, to `2808 x 1872`, to
keep the files small enough for GitHub. `IMG_0319.jpg` is used as the
representative image when editing this metadata.

```bash
MMVII EditCalcMTDI ModelCam Modif=["$image_pattern","Canon EOS 5D Mark II",0] Save=1 ImTest="$img_test"
MMVII EditCalcMTDI Focalmm Modif=["$image_pattern",50,0] Save=1 ImTest="$img_test"
MMVII EditCalcMTDI PPPix Modif=["$image_pattern","[1404,936]",0] Save=1 ImTest="$img_test"
```

### 3. Create an initial calibration

Create the initial calibration from the image metadata:

```bash
MMVII OriCreateCalib "$image_pattern" CalibInit
```

The result is stored under `MMVII-PhgrProj/Ori/CalibInit/`.

### 4. Estimate relative orientations

To estimate the relative exterior orientations, first use
`MMVII OriPoseSelecAllPAir` to select overlapping image pairs based on the
previously extracted tie points. The results are stored under
`MMVII-PhgrProj/OriRel/RelAllPairs/`.

```bash
MMVII OriPoseSelecAllPAir "$image_pattern" RelAllPairs InTieP=TiePts_2D
```

`MMVII OriPoseEstimRelAllPairs` computes the relative orientations for the
selected image pairs.
```bash
MMVII OriPoseEstimRelAllPairs RelAllPairs CalibInit InTieP=TiePts_2D
```
The relative orientation for each image pair is stored in a separate `.xml`
file under `MMVII-PhgrProj/OriRel/RelAllPairs/`. For example, the result for
the image pair `IMG_0311.jpg` and `IMG_0312.jpg` is shown below:
```xml
...
<Data>
      <Im1>"IMG_0311.jpg"</Im1>
      <Im2>"IMG_0312.jpg"</Im2>
      <VCdts>
         <el>
            <Pose>
               <Center>0.019872339785083 0.999175480683059 0.035404080460364</Center>
               <RotMatrix>
                  <AxeI>0.999966239818792 0.004060528791103 0.007143621532768</AxeI>
                  <AxeJ>-0.004850499393242 0.993435289987374 0.114292594962843</AxeJ>
                  <AxeK>-0.006632637356509 -0.114323386556036 0.993421447024402</AxeK>
               </RotMatrix>
            </Pose>
            <PixRnkScore>0.828592218673616</PixRnkScore>
            <Origin>"L2Ransac 39"</Origin>
         </el> <!--Kth=0-->
      </VCdts>
   </Data>
   ...
```
Likewise, `MMVII OriPoseEstimRelAllTriplets` computes the relative
orientations for the selected image triplets.

```bash
MMVII OriPoseEstimRelAllTriplets RelAllPairs CalibInit InTieP=TiePts_2D
```
The triplet results are stored in
`MMVII-PhgrProj/OriRel/RelAllPairs/Orient_AllTripletsOfIm.xml`.

### 5. Build the global orientation

The `MMVII OriPoseEstimGlobHierarchical` command builds a global orientation from all relative motions computed previously.

```bash
MMVII OriPoseEstimGlobHierarchical "$image_pattern" RelAllPairs CalibInit All InTieP=TiePts_2D
```

The global hierarchical orientation for the image sequence is saved under `MMVII-PhgrProj/Ori/All/`.

### 6. Visualize the result

Finally, visualize the estimated camera poses and tie-point observations using
`MMVII VisuPose3D`:

```bash
MMVII VisuPose3D "$image_pattern" All InMulTieP=TiePts_2D
```

<p align="center">
  <img
    src="https://raw.githubusercontent.com/micmac-V2/MMVII-UseCaseDataSet/main/results/Ramses/VisuPose3D_Ramses.png"
    alt="Visualize 3D poses from Ramses dataset"
    width="500">
</p>