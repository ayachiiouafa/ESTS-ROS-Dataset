# ESTS-ROS-Dataset

## A ROS 2-Based Indoor Mapping Dataset Acquired in an Academic Building Using TurtleBot4

## 1. Introduction

This repository presents a multi-sensor indoor dataset collected using a TurtleBot 4 mobile robot at the Higher School of Technology of Salé (ESTS), Mohammed V University in Rabat, Morocco.

The dataset was designed to support research and experimental evaluation in indoor mobile robotics, particularly in the fields of Simultaneous Localization and Mapping (SLAM), robot localization, mapping, and autonomous navigation.

Data acquisition was carried out in real academic indoor environments across multiple buildings and floors. These environments include corridors, classrooms, laboratories, rooms, and large open halls, providing different indoor layouts and geometric configurations.

The dataset was collected using a TurtleBot 4 Standard platform running ROS 2 Humble. It contains multiple sensor streams, including:

- 2D LiDAR scans.
- Wheel-encoder odometry.
- Inertial Measurement Unit (IMU) data.
- RGB camera streams.
- TF transformations.
- Occupancy-grid maps generated using SLAMToolbox.

The recorded sensor data are provided in ROS 2 bag format, accompanied by CSV exports, map files, and video recordings of the acquisition sessions.

## 2. Dataset Overview

The dataset consists of six acquisition sequences recorded across three buildings of the Higher School of Technology of Salé:

- Administration building.
- Bloc Pédagogique 1.
- Département building.

Each building was explored floor by floor, with one acquisition session conducted on each floor.

The six sequences cover different indoor configurations, including interconnected corridors, enclosed rooms, central halls, open spaces, and architectural structures with more complex geometries.

For each acquisition session, the robot recorded its sensor data while being manually driven through the environment. The resulting LiDAR measurements and wheel odometry were used with SLAMToolbox to generate two-dimensional occupancy-grid maps.

The dataset provides the original ROS 2 recordings, exported sensor measurements in CSV format, generated maps, and videos showing the robot's traversal of each environment.

The six acquisition sequences are summarized below:


| Sequence | Building           | Floor        |
| -------- | ------------------ | ------------ |
| S1       | Administration     | Ground Floor |
| S2       | Administration     | First Floor  |
| S3       | Bloc Pédagogique 1 | Ground Floor |
| S4       | Bloc Pédagogique 1 | First Floor  |
| S5       | Département        | Ground Floor |
| S6       | Département        | First Floor  |


## 3. Experimental Platform and Sensor Configuration

### 3.1 TurtleBot 4 Hardware

![TurtleBot4 mobile robot used for dataset acquisition](images/turtlebot4.png)

Data acquisition was performed using a TurtleBot 4 Standard mobile robot, built on the iRobot Create 3 differential-drive base.

The platform is equipped with a Raspberry Pi 4B onboard computer with 4 GB of RAM, running Ubuntu 22.04 and ROS 2 Humble.

The TurtleBot 4 Standard configuration incorporates a sensor tower composed of an RPLIDAR A1M8 360° planar LiDAR and a Luxonis OAK-D-Pro RGB-D camera. The platform is also equipped with Create 3 wheel-encoder odometry and an IMU.

This hardware configuration provides the sensing and motion information used for indoor mapping, localization, and autonomous navigation experiments.

### 3.2 Sensors and ROS 2 Interfaces

The main hardware components and their corresponding ROS 2 interfaces are summarized below.

| Component | ROS 2 Topic / Interface | Role |
|---|---|---|
| Raspberry Pi 4B | DDS, lifecycle nodes | Executes SLAM and navigation nodes. |
| Create 3 base | `/odom`, `/cmd_vel` | Provides wheel odometry and receives motion control commands. |
| RPLIDAR A1M8 (2D LiDAR) | `/scan` | Provides the primary sensor input for 2D mapping, scan matching, and obstacle detection. |
| IMU (Create 3) | `/imu` | Improves rotational accuracy and helps compensate for drift. |
| RGB-D camera (OAK-D) | `/oakd/rgb/...`, `/oakd/depth/...` | Provides optional RGB and depth visual information. |
| TF tree (URDF model) | `/tf`, `/tf_static` | Maintains coordinate transformations between the robot and its sensors. |

The LiDAR provides the primary input for LiDAR-based mapping, while the RGB-D camera offers additional visual information for perception-related applications.

### 3.3 Coordinate Frame Configuration

The TurtleBot 4 uses a TF hierarchy to maintain the spatial relationships between the robot and its sensors.

The frame structure used during mapping and navigation is illustrated below:

![TF frame structure of the TurtleBot 4](<images/TF frame structure of the TurtleBot-4.png>)

This TF organization ensures proper alignment between LiDAR scans, odometry, and global localization, which is essential for consistent SLAM and navigation performance in ROS 2-based platforms.

### 3.4 Software Configuration

The experimental platform runs Ubuntu 22.04 and ROS 2 Humble on the Raspberry Pi 4B.

The following frameworks and tools were used:

- **SLAMToolbox:** Used for 2D mapping based on LiDAR measurements and wheel odometry. The SLAM node operates in synchronous mode to ensure map consistency.
- **Navigation2 (Nav2):** Used for autonomous navigation after the mapping stage. It provides localization, global planning, costmaps, and motion control.
- **RViz2:** Used to visualize sensor data and real-time mapping results during the experiments.

The generated occupancy-grid maps were exported in `.pgm` and `.yaml` formats and stored in the dataset folder structure for subsequent localization and navigation experiments.
