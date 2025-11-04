Welcome to the IML-Perception-Box wiki!

## Perception Box Overview

The **Perception Box** is an integrated SLAM and 3D semantic mapping system designed for real-time spatial understanding. It combines visual-inertial SLAM with semantic and metric reconstruction to generate labeled 3D maps of the environment. The system supports live operation over XML-RPC, enabling control and data retrieval from networked clients.

### Components

- **SLAM Module**  
  Performs real-time visual-inertial odometry, pose tracking, and loop closure.

- **Mapping Module**  
  Builds a dense Voxel Block Grid 3D map from SLAM poses, with optional semantic labeling and color integration.

### System Coordination

These modules operate in coordination, with the SLAM system providing pose and frame data to the mapping module. The Perception Box supports starting, pausing, resuming, and stopping the mapping process via API calls. It also allows retrieval of semantic and metric maps in both point cloud and mesh formats.



## Table of Contents

- [Acknowledgments](#acknowledgments)
- [Features](#features)


## Acknowledgments

We extend our gratitude to our mentors and advisors for their guidance and support:

- **Professor Kris Hauser**  
- **João Marques**

This project is built as a fork of the [stella-vslam-examples](https://github.com/stella-cv/stella_vslam_examples) repository, with contributions from members of the [IML Research Team](https://iml.lab.illinois.edu/):

- **Aaditya Voruganti** ([GitHub](https://github.com/aadityavoru))
- **Vallabh Nadgir** ([GitHub](https://github.com/vallabh1))

## Features

- **Multi-Camera Support:** Monocular, and RGB-D cameras.
- **Flexible Input:** Supports video files and live camera feeds.
- **Pangolin Viewer:** OpenGL-based viewer for real-time visualization.
- **Optimized for Embedded Systems:** Suitable for NVIDIA Jetson platforms.

---