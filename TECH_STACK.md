# Lightning-LM Technical Stack

## Overview
Lightning-LM is a high-performance Lidar Localization and Mapping system built on ROS2, designed for real-time 3D SLAM with loop closure detection and localization capabilities.

## Programming Languages
- **C++17**: Primary programming language
- **Python**: Build scripts and utilities
- **CMake**: Build system configuration

## Core Dependencies

### ROS2 Ecosystem
- **ROS2 Humble** (or above): Core framework
  - `rclcpp`: ROS2 C++ client library
  - `std_msgs`: Standard ROS message types
  - `geometry_msgs`: Geometric message types
  - `sensor_msgs`: Sensor data message types
  - `nav_msgs`: Navigation message types
  - `std_srvs`: Standard ROS services
  - `tf2` & `tf2_ros`: Coordinate transformation library
  - `pcl_conversions`: PCL-ROS conversion utilities
  - `pcl_ros`: Point Cloud Library ROS interface
  - `message_filters`: Message synchronization
  - `visualization_msgs`: Visualization messages
  - `rosbag2_cpp`: ROS2 bag file reading/writing

### Mathematical and Scientific Libraries
- **Eigen3**: Linear algebra library for matrix operations
- **PCL (Point Cloud Library)**: 3D point cloud processing
- **OpenCV**: Computer vision and image processing
- **Sophus**: Lie group library for 3D transformations (included in thirdparty)

### Optimization and SLAM
- **miao**: Lightweight optimization library (custom, derived from g2o)
  - Supports incremental optimization
  - Used in loop closure and localization
- **g2o**: Graph optimization framework (miao is derived from this)

### Logging and Configuration
- **glog**: Google's logging library
- **gflags**: Google's command-line flag processing library
- **yaml-cpp**: YAML configuration file parsing

### Visualization
- **Pangolin**: 3D visualization library
  - Version: 0.9.3 (included in thirdparty)
  - Used for real-time 3D UI rendering
- **OpenGL**: Graphics rendering API

### Performance and Parallelization
- **OpenMP**: Multi-core parallel computing
- **TBB (Threading Building Blocks)**: Intel's parallel programming library
- **SSE/SSE2/SSE3/SSE4**: SIMD instruction sets for optimization

### Data Structures
- **iVox3D**: Custom 3D voxel data structure for efficient point cloud management

### LiDAR Drivers
- **Livox ROS Driver**: Driver for Livox LiDAR sensors (included in thirdparty)
  - Supports Livox series LiDAR
  - Custom message types for Livox point clouds

## Build System

### CMake Configuration
- Minimum version: 3.16
- Build types:
  - Release: `-O2 -fopenmp -fPIC -g -ggdb`
  - Debug: `-ggdb -g -fopenmp -fPIC`
- Compiler flags:
  - C++17 standard
  - OpenMP enabled
  - Position Independent Code (PIC)
  - SSE optimizations (when not using native march)

### Package Management
- **colcon**: ROS2 build tool
- **ament_cmake**: CMake build system for ROS2 packages

## Third-Party Components

### Included Libraries
1. **Pangolin-0.9.3.zip**: Visualization library
2. **Sophus**: Lie algebra library for SE(3) transformations
3. **livox_ros_driver**: Livox LiDAR ROS2 driver

## Operating System
- **Ubuntu 22.04** (recommended)
- **Ubuntu 20.04** (should work, not tested)

## Container Support
- **Docker**: Containerization support
  - Base image: `ros:humble-perception`
  - Pre-built images available on Tencent Cloud

## Development Tools

### Code Quality
- **clang-format**: Code formatting (configuration provided)
- **ament_lint**: ROS2 linting tools

### Version Control
- **Git**: Source control
- `.gitignore`: Excludes build artifacts and dependencies

## Compilation Optimization Features
- Position Independent Code (PIC)
- OpenMP parallelization
- SSE instruction set optimization
- Optional native architecture optimization (`-march=native`)
- Debug symbols in both Release and Debug builds

## Data Formats
- **ROS2 bag (.db3)**: Primary data format for recording and playback
- **PCD (Point Cloud Data)**: Point cloud storage format
- **PGM (Portable Gray Map)**: 2D grid map storage format
- **YAML**: Configuration file format

## Network and Communication
- **ROS2 DDS**: Distributed Data Service for inter-process communication
- Topic-based publish/subscribe architecture
- Service-based request/response patterns

## Supported LiDAR Types
1. **Livox series** (lidar_type = 1)
2. **Velodyne** (lidar_type = 2)
3. **Ouster** (lidar_type = 3)

## Key Technology Stack Summary

| Category | Technologies |
|----------|-------------|
| Framework | ROS2 Humble |
| Language | C++17 |
| Build System | CMake 3.16+, colcon |
| Point Cloud | PCL, Custom iVox3D |
| Linear Algebra | Eigen3, Sophus |
| Optimization | miao (derived from g2o) |
| Visualization | Pangolin, OpenGL |
| Configuration | yaml-cpp |
| Logging | glog, gflags |
| Parallelization | OpenMP, TBB |
| Computer Vision | OpenCV |
| Container | Docker |

## Performance Characteristics
- **CPU Usage**: 
  - Online localization: ~0.8 cores
  - Mapping: ~1.2 cores
  - 32-line LiDAR, without UI
- **Output Frequency**: 
  - IMU-synchronized output: 50-100Hz
  - High-frequency output with extrapolator: 100Hz+
- **Optimization**: Pure CPU implementation with high performance
