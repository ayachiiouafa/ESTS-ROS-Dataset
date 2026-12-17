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

## 5. Dataset Organization and File Description

The dataset is organized according to the three buildings and their corresponding floors at the Higher School of Technology of Salé (ESTS). It contains six complete acquisition sequences (S1–S6), covering the ground and first floors of the Administration building, Block 1, and the Department building.

Each acquisition sequence provides the recorded sensor data and its associated outputs, including ROS 2 bag files, CSV exports, occupancy maps, metadata, and video recordings.

### 5.1 Directory Structure

The main dataset directory, `SLAM_ESTS/`, is organized into three building folders:

```text
SLAM_ESTS/
├── ADMINISTRATION/
│   ├── RDC/
│   │   ├── RDC_ADMIN.pgm
│   │   ├── RDC_ADMIN.png
│   │   ├── RDC_ADMIN.yaml
│   │   └── odom_scan_camera/
│   │       ├── odom_scan_camera_0.db3
│   │       ├── metadata.yaml
│   │       ├── output.mp4
│   │       └── csv_output/
│   │           ├── _tb2_odom.csv
│   │           ├── _tb2_scan.csv
│   │           └── _tb2_oakd_rgb_preview_image_raw.csv
│   │
│   └── ETAGE1/
│       ├── etage1.pgm
│       ├── etage1.png
│       ├── etage1.yaml
│       └── ODOM_SCAN_CAM/
│           ├── odom_scan_cam.db3
│           ├── metadata.yaml
│           ├── output.mp4
│           └── csv_output/
│               ├── _tb2_odom.csv
│               ├── _tb2_scan.csv
│               └── _tb2_oakd_rgb_preview_image_raw.csv
│
├── BLOC_1/
│   ├── RDC/
│   │   ├── dk3.pgm
│   │   ├── dk3.png
│   │   ├── dk3.yaml
│   │   └── ODM_SCAN_CAM/
│   │       ├── ODM_SCAN_CAM_0.db3
│   │       ├── metadata.yaml
│   │       ├── output.mp4
│   │       └── csv_output/
│   │           ├── _tb2_odom.csv
│   │           ├── _tb2_scan.csv
│   │           └── _tb2_oakd_rgb_preview_image_raw.csv
│   │
│   └── ETAGE1/
│       ├── etage1_B1.pgm
│       ├── etage1_B1.png
│       ├── etage1.yaml
│       └── ODOM_SCAN_CAM/
│           ├── ODOM_SCAN_CAM_0.db3
│           ├── metadata.yaml
│           ├── output.mp4
│           └── csv_output/
│               ├── _tb2_odom.csv
│               ├── _tb2_scan.csv
│               └── _tb2_oakd_rgb_preview_image_raw.csv
│
└── DEPARTEMENT/
    ├── RDC/
    │   ├── RDC_Dep.pgm
    │   ├── RDC_Dep.png
    │   ├── RDC.yaml
    │   └── ODOM_SCAN_CAM/
    │       ├── ODOM_SCAN_CAM_0.db3
    │       ├── metadata.yaml
    │       ├── output.mp4
    │       └── csv_output/
    │           ├── _tb2_odom.csv
    │           ├── _tb2_scan.csv
    │           └── _tb2_oakd_rgb_preview_image_raw.csv
    │
    └── ETAGE1/
        ├── Dep_E1.pgm
        ├── Dep_E1.png
        ├── etage1.yaml
        └── ODOM_SCAN_CAM/
            ├── ODOM_SCAN_CAM.db3
            ├── metadata.yaml
            ├── output.mp4
            └── csv_output/
                ├── _tb2_odom.csv
                ├── _tb2_scan.csv
                └── _tb2_oakd_rgb_preview_image_raw.csv
```

*Note: The directory tree illustrates the six main acquisition sequences. The original directory and file names are retained.*

### 5.2 File Description

The dataset provides several complementary data formats to facilitate inspection, visualization, and further processing.

| File or directory | Description |
|---|---|
| `.db3` | Original ROS 2 bag recording stored using SQLite3. |
| `metadata.yaml` | ROS 2 bag metadata, including recording duration, message counts, and topic information. |
| `_tb2_odom.csv` | CSV export of wheel odometry measurements. |
| `_tb2_scan.csv` | CSV export of LiDAR scan measurements. |
| `_tb2_oakd_rgb_preview_image_raw.csv` | CSV export of RGB camera messages. |
| `.pgm` | Occupancy grid map in Portable Graymap format. |
| `.png` | Image representation of the generated occupancy map. |
| `.yaml` | Map configuration file containing the occupancy map parameters. |
| `output.mp4` | Video recording associated with the acquisition sequence. |

### 5.3 ROS 2 Bag Contents

The original sensor recordings are provided as ROS 2 bag files using the SQLite3 storage format (`.db3`).

The six main acquisition recordings contain the following sensor topics:

| ROS 2 Topic | Message Type | Description |
|---|---|---|
| `/tb2/scan` | `sensor_msgs/msg/LaserScan` | 2D LiDAR measurements. |
| `/tb2/odom` | `nav_msgs/msg/Odometry` | Wheel odometry measurements. |
| `/tb2/oakd/rgb/preview/image_raw` | `sensor_msgs/msg/Image` | RGB camera image messages. |

The ROS 2 bag files preserve the original recorded messages and their timestamps, allowing the sensor data to be replayed and processed within a ROS 2 environment.

### 5.4 CSV Data Exports

For easier access and analysis outside the ROS 2 environment, the principal sensor streams are also provided in CSV format.

Three CSV files are available for each acquisition sequence:

- **Odometry:** `_tb2_odom.csv`
- **LiDAR:** `_tb2_scan.csv`
- **RGB camera:** `_tb2_oakd_rgb_preview_image_raw.csv`

These files provide an alternative representation of the recorded sensor measurements for data inspection, analysis, and algorithm development.

### 5.5 Occupancy Maps and Video Recordings

Each acquisition sequence is accompanied by its corresponding occupancy map files in `.pgm`, `.png`, and `.yaml` formats.

The `.pgm` file stores the occupancy grid, the `.png` file provides a convenient visual representation, and the `.yaml` file contains the associated map configuration parameters.

Additionally, an MP4 video recording is provided for each acquisition sequence. These recordings offer visual documentation of the indoor environments traversed during data collection.
