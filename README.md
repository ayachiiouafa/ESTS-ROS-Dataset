# ESTS-ROS-Dataset


## Overview

The ESTS-ROS Dataset is a multi-sensor indoor robotics dataset acquired using a TurtleBot4 mobile robot running ROS 2 Humble within the buildings of the Higher School of Technology of Sale (ESTS), Mohammed V University in Rabat, Morocco.

The dataset was collected to support research in:

* Simultaneous Localization and Mapping (SLAM)
* Robot Localization
* Autonomous Navigation
* Mobile Robotics
* ROS 2-based robotic systems

Data were recorded in realistic academic environments, including corridors, classrooms, laboratories, administrative spaces, and large open halls distributed across multiple buildings and floors.

---

## Platform

Data acquisition was performed using a TurtleBot4 Standard configuration equipped with:

* RPLIDAR A1M8 2D LiDAR
* Luxonis OAK-D-Pro RGB-D Camera
* Wheel Encoder Odometry
* IMU Sensor
* ROS 2 Humble

SLAM maps were generated using SLAMToolbox, while navigation experiments were performed using the Nav2 framework.

---

## Dataset Contents

Each acquisition sequence contains:

### Maps

* Occupancy grid maps (.pgm)
* Map configuration files (.yaml)
* Map visualizations (.png)

### ROS 2 Recordings

* ROS 2 bag files (.db3)
* Metadata files

### Sensor Data Exports

CSV exports of:

* LiDAR measurements
* Wheel odometry
* Camera data

### Video Recordings

A video recording is provided for each acquisition session to visually correlate robot motion and sensor data with the real environment.

---

## Dataset Structure

```text
SLAM_ESTS/
│
├── ADMINISTRATION/
│   ├── RDC/
│   └── ETAGE1/
│
├── BLOC_1/
│   ├── RDC/
│   └── ETAGE1/
│
└── DEPARTEMENT/
    ├── RDC/
    └── ETAGE1/
```

Each floor directory contains:

* Generated maps
* ROS 2 bag recordings
* Video recordings
* CSV sensor exports

---

## Acquisition Sequences

The dataset contains six acquisition sequences collected across three different buildings and multiple floors:

| Sequence | Building           | Floor        |
| -------- | ------------------ | ------------ |
| S1       | Administration     | Ground Floor |
| S2       | Administration     | First Floor  |
| S3       | Bloc Pédagogique 1 | Ground Floor |
| S4       | Bloc Pédagogique 1 | First Floor  |
| S5       | Département        | Ground Floor |
| S6       | Département        | First Floor  |

The environments include:

* Long corridors
* Open halls
* Door passages
* Connected rooms
* Furniture and obstacles
* Complex architectural structures

---

## Download

Dataset download:

https://drive.google.com/drive/folders/1_xHNI5xTl6IZZVRlqvXLXV2Zeh8tiRES

---

## Citation

If you use this dataset in your research, please cite:

Ouafa Ayachi and Mohamed Abouzahir,

"A ROS 2-Based Indoor Mapping Dataset Acquired in an Academic Building Using TurtleBot4",

World Conference on Complex Systems (WCCS 2026).

---

## Authors

Ouafa Ayachi
LASTIMI Laboratory
Higher School of Technology of Sale (ESTS)
Mohammed V University in Rabat, Morocco

Mohamed Abouzahir
LASTIMI Laboratory
Higher School of Technology of Sale (ESTS)
Mohammed V University in Rabat, Morocco
