# Comparative experiments for Visual-SLAM pipeline
In this page we will collect a set of comparative experiments for our Visual-SLAM pipeline (both stereo and RGB-D).
The comparison has been performed with the following state-of-the-art systems:
- ProSLAM (open-source and available at [this link](https://gitlab.com/srrg-software/srrg_proslam))
- ORB-SLAM2 (modified version to compile on GCC 7 available at [this link](https://gitlab.com/srrg-software/srrg_orbslam))

We used the open-source python tool [EVO](https://github.com/MichaelGrupp/evo) to generate all the following evaluation and plots.

## Stereo
The dataset used are KITTI and EuROC, using only their respective stereo images. We converted such datasets from their original data format into our BOSS format and made them available at the following links:
- EuROC: [BOSS](https://drive.google.com/drive/folders/1C4eDSpR2tASllj5atIt1CiIxy1iSmVm9?usp=sharing)
- KITTI: [BOSS](https://drive.google.com/drive/folders/1oclt483BUNtD1tQrD80F9pOoHUe0BUqF?usp=sharing)

We also developed some useful tools for conversion from our format into rosbag available [here](https://github.com/srrg-sapienza/srrg2_core) (srrg2_core_ros/src/app/srrg_to_rosbag_converter_app.cpp)

#### KITTI-00
###### ProSLAM
[[images/stereo/kitti_00/plot_ape_proslam_map.png]]
[[images/stereo/kitti_00/plot_ape_proslam_raw.png]]
###### ORB-SLAM2
[[images/stereo/kitti_00/plot_ape_orbslam2_map.png]]
[[images/stereo/kitti_00/plot_ape_orbslam2_raw.png]]
###### Our
[[images/stereo/kitti_00/plot_ape_proslam2_map.png]]
[[images/stereo/kitti_00/plot_ape_proslam2_raw.png]]

#### KITTI-01
###### ProSLAM
[[images/stereo/kitti_01/plot_ape_proslam_map.png]]
[[images/stereo/kitti_01/plot_ape_proslam_raw.png]]
###### ORB-SLAM2
[[images/stereo/kitti_01/plot_ape_orbslam2_map.png]]
[[images/stereo/kitti_01/plot_ape_orbslam2_raw.png]]
###### Our
[[images/stereo/kitti_01/plot_ape_proslam2_map.png]]
[[images/stereo/kitti_01/plot_ape_proslam2_raw.png]]

#### KITTI-04
###### ProSLAM
[[images/stereo/kitti_04/plot_ape_proslam_map.png]]
[[images/stereo/kitti_04/plot_ape_proslam_raw.png]]
###### ORB-SLAM2
[[images/stereo/kitti_04/plot_ape_orbslam2_map.png]]
[[images/stereo/kitti_04/plot_ape_orbslam2_raw.png]]
###### Our
[[images/stereo/kitti_04/plot_ape_proslam2_map.png]]
[[images/stereo/kitti_04/plot_ape_proslam2_raw.png]]

#### KITTI-06
###### ProSLAM
[[images/stereo/kitti_06/plot_ape_proslam_map.png]]
[[images/stereo/kitti_06/plot_ape_proslam_raw.png]]
###### ORB-SLAM2
[[images/stereo/kitti_06/plot_ape_orbslam2_map.png]]
[[images/stereo/kitti_06/plot_ape_orbslam2_raw.png]]
###### Our
[[images/stereo/kitti_06/plot_ape_proslam2_map.png]]
[[images/stereo/kitti_06/plot_ape_proslam2_raw.png]]

#### KITTI-10
###### ProSLAM
[[images/stereo/kitti_10/plot_ape_proslam_map.png]]
[[images/stereo/kitti_10/plot_ape_proslam_raw.png]]
###### ORB-SLAM2
[[images/stereo/kitti_10/plot_ape_orbslam2_map.png]]
[[images/stereo/kitti_10/plot_ape_orbslam2_raw.png]]
###### Our
[[images/stereo/kitti_10/plot_ape_proslam2_map.png]]
[[images/stereo/kitti_10/plot_ape_proslam2_raw.png]]