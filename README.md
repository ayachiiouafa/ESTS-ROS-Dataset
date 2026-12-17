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
## 4. Data Acquisition Methodology

### 4.1 Acquisition Procedure

Data acquisition was performed by manually driving the TurtleBot 4 through different buildings and floors of the Higher School of Technology of Salé (ESTS).

Before each recording session, the integrity of the sensors and navigation feedback were verified using RViz2. Recording started only after checking that the sensor streams and TF transformations were correctly aligned.

Once the system was validated, the robot was driven at a controlled speed through the selected floor until the environment had been fully explored.

Each floor was explored during a continuous acquisition session. The duration of each session depended on the size and geometric complexity of the environment.

### 4.2 Recording and Data Storage

During each traversal, the active ROS 2 topics were recorded, including:

- 2D LiDAR scans.
- Wheel-encoder odometry.
- TF transformations.
- RGB camera frames.

All recorded data were stored in `.db3` format using the standard ROS 2 bag storage convention.

Each ROS 2 bag preserves the original timestamps, message formats, and temporal information of the recorded sensor streams, allowing the data to be replayed offline.

In addition to the original ROS 2 bag files, the dataset provides:

- CSV exports containing timestamped sensor measurements.
- Occupancy-grid maps generated using SLAMToolbox.
- Video recordings showing the robot traversing each environment.
- Metadata describing the recorded ROS 2 bags.

### 4.3 Acquisition Sequences

The dataset contains six acquisition sequences collected across three buildings and their respective floors.

The following table summarizes the recording sessions and the number of sensor messages collected during each traversal.

| Sequence | Building | Floor | Duration (min) | LiDAR Scans | Odometry Messages | RGB Images |
| -------- | -------- | ----- | -------------- | ----------- | ----------------- | ---------- |
| S1 | Administration | RDC | 6.5 | 807 | 7,720 | 1,416 |
| S2 | Administration | Etage 1 | 4.0 | 1,539 | 4,647 | 4,740 |
| S3 | Bloc Pédagogique 1 | RDC | 7.5 | 3,539 | 8,973 | 13,471 |
| S4 | Bloc Pédagogique 1 | Etage 1 | 15.7 | 6,573 | 16,571 | 24,728 |
| S5 | Département | RDC | 9.0 | 3,889 | 10,713 | 14,390 |
| S6 | Département | Etage 1 | 5.3 | 2,472 | 6,350 | 9,141 |

Each acquisition sequence is accompanied by a video recording providing a visual reference of the environment and the robot's motion during data collection.

### 4.4 Data Synchronization and Replay

The ROS 2 bag recordings preserve the original timestamps of the recorded sensor streams. This enables offline replay of the acquisition sessions while retaining the temporal information required to analyze the relationship between LiDAR measurements, wheel odometry, and camera data.

The original bag files can be used for:

- Replaying the recorded experiments in ROS 2.
- Evaluating SLAM and localization algorithms.
- Testing mapping approaches using recorded sensor measurements.
- Developing and benchmarking multi-sensor fusion methods.
- Analyzing robot motion and sensor measurements over time.

The accompanying CSV exports provide an alternative way to access timestamped sensor measurements outside the ROS 2 ecosystem.
## 5. Dataset Organization

The dataset is organized hierarchically according to the buildings and floors covered during the acquisition process. Each building is represented by a dedicated directory containing subdirectories for its respective floors.

Each floor directory contains the corresponding occupancy-grid maps, the original ROS 2 bag recording, exported CSV files, and a video recording of the acquisition session.

### 5.1 Directory Structure

The dataset follows the hierarchical directory organization illustrated in Fig. 3 of the accompanying research article.

![Dataset folder organization structure](images/Dataset%20folder%20organization%20structure.png)

The main directory structure is illustrated below:

```text
SLAM_ESTS/
|
|-- ADMINISTRATION/
|   |-- RDC/
|   |   |-- map.yaml
|   |   |-- map.pgm
|   |   |-- map.png
|   |   |-- Odom_Scan_Cam/
|   |       |-- odom_scan_camera_0.db3
|   |       |-- metadata.yaml
|   |       |-- video.mp4
|   |       |-- csv_output/
|   |           |-- odom.csv
|   |           |-- scan.csv
|   |           |-- camera.csv
|   |
|   |-- ETAGE1/ (same structure)
|
|-- BLOC_1/ (same structure)
|
|-- DEPARTEMENT/ (same structure)
```

Each floor directory follows the same internal organization.

### 5.2 Description of Dataset Files

The dataset provides several complementary representations of the acquired data:

| File or Directory | Description |
|---|---|
| `map.pgm` | Occupancy-grid map exported in PGM format. |
| `map.yaml` | Configuration and metadata file associated with the occupancy-grid map. |
| `map.png` | PNG visualization of the generated occupancy-grid map. |
| `Odom_Scan_Cam/` | Directory containing the recorded data collected during the corresponding acquisition session. |
| `odom_scan_camera_0.db3` | Original ROS 2 bag recording containing the recorded sensor messages. |
| `metadata.yaml` | Metadata describing the ROS 2 bag recording. |
| `video.mp4` | Video recording of the corresponding acquisition session. |
| `csv_output/` | Directory containing CSV exports of the recorded sensor measurements. |
| `odom.csv` | Exported wheel-odometry measurements. |
| `scan.csv` | Exported 2D LiDAR measurements. |
| `camera.csv` | Exported camera measurements. |

### 5.3 Data Formats and Accessibility

The dataset provides the original ROS 2 bag recordings in `.db3` format, preserving the timestamps, message formats, and publication rates of the recorded sensor streams. These recordings allow users to replay the
