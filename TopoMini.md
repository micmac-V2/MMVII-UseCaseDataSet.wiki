# Topometric Network Adjustment

This tutorial presents a small topometric network adjustment using the dataset in
[`TopoMini`](https://github.com/micmac-V2/MMVII-UseCaseDataSet/tree/main/TopoMini).
Starting from approximate coordinates and topometric observations, we estimate
adjusted coordinates and export the results.

The workflow follows the repository script
[`cmds_TopoMini.sh`](./TopoMini/cmds_TopoMini.sh). This page explains each
processing stage.

## What you will learn

- Import coordinates and transform them into a local RTL coordinate system.
- Import topometric observations and run an adjustment.
- Transform the adjusted coordinates back to the original coordinate system.

## Dataset contents

The [`TopoMini/`](./TopoMini/) folder contains:

- [`input_data/initial_coordinates.txt`](./TopoMini/input_data/initial_coordinates.txt):
  initial 3D coordinates of four points (`PtA`, `PtB`, `PtC`, and `PtD`).
- [`input_data/topometric_measurements.obs`](./TopoMini/input_data/topometric_measurements.obs):
  topometric observations between the points (horizontal angles, zenith angles,
  and 3D distances).
- [`cmds_TopoMini.sh`](./TopoMini/cmds_TopoMini.sh): the complete processing
  script.

In the coordinate file, the first column indicates whether a point is free:
`0` marks a free point and `1` a constrained point. Thus, `PtB` and `PtC` are
approximate free points, while `PtA` and `PtD` are constrained. The observations
file contains measurement records with point names, measured values, and
associated uncertainties. The topometric network configuration is shown in the image below:

<p align="center">
  <img
    src="https://raw.githubusercontent.com/micmac-V2/MMVII-UseCaseDataSet/main/results/TopoMini/topo_mini_network_configuration.png"
    alt="CERN coded target 30 with a 14-bit encoding"
    width="300">
</p>

## Workflow

### Script parameters

The script defines paths to the coordinate and observation files:

```bash
coordinates_file='input_data/initial_coordinates.txt'
measurements_file='input_data/topometric_measurements.obs'
```

### 1. Import coordinates and create a local RTL reference coordinate system

The coordinate file uses the `ANXYZ` format: additional information (`A`),
point name (`N`), and coordinates (`X`, `Y`, and `Z`).

| A | N | X | Y |  Z |
| :---: | :---: | :---: | :---: | :---: |
| 1 | PtA | 657700.000 | 6860700.000 | 10.000 |
| 0 | PtB | 657710.000 | 6860700.000 | 10.000 |
| 0 | PtC | 657710.000 | 6860710.000 | 10.000 |
| 1 | PtD | 657700.000 | 6860690.000 | 10.000 |

The `MMVII ImportGCP` command imports the initial coordinates:

```bash
MMVII ImportGCP "$coordinates_file" ANXYZ InitRTL ChSys=[L93,RTL] AddInfoFree=0 Sigma=0.001 Comment=*
```

The `ANXYZ` format uses `A` for additional information. The argument
`ChSys=[L93,RTL]` tells `MMVII` that the input coordinates use the Lambert-93
projection based on the RGF93 geodetic reference system, and transforms them
into a local RTL coordinate system. `Sigma=0.001` sets the coordinate
uncertainty, while `AddInfoFree=0` marks points whose first-column value is `0`
as free points. The imported points are saved under
`MMVII-PhgrProj/ObjCoordWorld/InitRTL/`. Free points do not have an a priori
sigma field in the `MesGCP-initial_coordinates.xml` file.

### 2. Import topometric observations

The `MMVII ImportOBS` command imports topometric measurements in the `.obs`
format:

```bash
MMVII ImportOBS "$measurements_file" Obs
```

The imported observations are saved under `MMVII-PhgrProj/Topo/Obs`. For more
information about this format, see the [Comp3D
documentation](https://ignf.github.io/Comp3D/doc/).

### 3. Adjust the topometric network

The `MMVII OriBundleAdj` command can perform a topometric adjustment without
images. Its first three parameters refer to images and orientations, so they
are set to `NONE`. `GCP3D` specifies the input coordinate set (`InitRTL`), the
associated parameter (`1`), and the output coordinate set (`FinalRTL`).
`TopoDirIn` specifies the input observations, and `TopoDirOut` specifies where
to save the observation adjustment results, including residuals and a
posteriori uncertainties.

```bash
MMVII OriBundleAdj NONE NONE NONE GCP3D=[[InitRTL,1,FinalRTL]] TopoDirIn=Obs TopoDirOut=Obs_out
```

The adjusted point coordinates are saved under
`MMVII-PhgrProj/ObjCoordWorld/FinalRTL/`.

### 4. Transform the adjusted coordinates back to Lambert-93

The adjustment is performed in the local RTL coordinate system. The
`MMVII GCPChSysCo` command transforms the adjusted coordinates back to the
original Lambert-93 coordinate system:

```bash
MMVII GCPChSysCo L93 FinalRTL FinalL93
```

The final coordinates are saved under
`MMVII-PhgrProj/ObjCoordWorld/FinalL93/`.

## Additional resources

For more information about topometric adjustment in `MMVII`, see the
[MMVII user and programming session on topometric surveying (September 2024)](https://github.com/user-attachments/files/17221558/mmvii_topo_20240930.pdf).
