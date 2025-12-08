# Lightning-LM Module Overview

## Directory Structure and Module Organization

```
lightning-lm/
├── src/                          # Source code
│   ├── core/                     # Core SLAM algorithms
│   │   ├── lio/                  # Lidar-Inertial Odometry (FasterLIO)
│   │   ├── loop_closing/         # Loop closure detection and correction
│   │   ├── localization/         # Localization algorithms
│   │   ├── maps/                 # Map storage and management
│   │   ├── g2p5/                 # 3D to 2D grid map conversion
│   │   ├── ivox3d/               # Incremental voxel data structure
│   │   ├── miao/                 # Lightweight optimization library
│   │   └── system/               # System coordination and configuration
│   ├── app/                      # Executable applications
│   │   ├── run_slam_online.cc    # Online SLAM
│   │   ├── run_slam_offline.cc   # Offline SLAM
│   │   ├── run_loc_online.cc     # Online localization
│   │   ├── run_loc_offline.cc    # Offline localization
│   │   └── test_ui.cc            # UI testing
│   ├── ui/                       # User interface (Pangolin-based)
│   │   ├── pangolin_window*      # 3D visualization window
│   │   ├── ui_cloud.*            # Point cloud visualization
│   │   ├── ui_trajectory.*       # Trajectory visualization
│   │   └── ui_car.*              # Robot/vehicle visualization
│   ├── common/                   # Common utilities
│   ├── io/                       # Input/Output operations
│   │   ├── file_io.*             # File reading/writing
│   │   ├── yaml_io.*             # YAML configuration parsing
│   │   └── dataset_type.h        # Dataset type definitions
│   ├── wrapper/                  # ROS2 interface wrappers
│   │   ├── bag_io.*              # ROS2 bag file operations
│   │   └── ros_utils.h           # ROS utility functions
│   └── utils/                    # Utility functions
│       ├── pointcloud_utils.*    # Point cloud utilities
│       ├── timer.*               # Timing utilities
│       ├── sync.h                # Synchronization primitives
│       └── async_message_process.h  # Async message processing
├── config/                       # Configuration files
│   ├── default_nclt.yaml         # NCLT dataset config
│   ├── default_livox.yaml        # Livox LiDAR config
│   └── ...                       # Other dataset configs
├── thirdparty/                   # Third-party libraries
│   ├── Pangolin-0.9.3.zip        # Visualization library
│   ├── Sophus/                   # Lie algebra library
│   └── livox_ros_driver/         # Livox driver
├── cmake/                        # CMake modules
│   └── packages.cmake            # Package finding and configuration
├── scripts/                      # Utility scripts
│   ├── install_dep.sh            # Dependency installation
│   ├── merge_bags.py             # Merge multiple bag files
│   └── save_default_map.sh       # Save map helper
├── docker/                       # Docker configuration
│   ├── Dockerfile                # Docker build file
│   └── README.md                 # Docker usage guide
├── doc/                          # Documentation and media
├── srv/                          # ROS2 service definitions
├── pcd/                          # Point cloud data storage
└── data/                         # Runtime data (maps, etc.)
```

## Core Module Details

### 1. LIO (Lidar-Inertial Odometry) - `src/core/lio/`
**Purpose**: Front-end odometry estimation using LiDAR and IMU fusion

**Key Files**:
- Point cloud preprocessing
- IMU pre-integration
- State estimation
- Feature extraction and matching

**Interfaces**:
- Input: Raw LiDAR scans, IMU measurements
- Output: Odometry poses, processed point clouds

**Performance**: Real-time at LiDAR frequency (10-20 Hz)

### 2. Loop Closing - `src/core/loop_closing/`
**Purpose**: Detect and correct loop closures for global consistency

**Key Components**:
- **Scan Context**: Place recognition algorithm
- **Pose Graph**: Graph structure for optimization
- **Height Constraint**: Optional Z-axis drift prevention

**Interfaces**:
- Input: Keyframe poses and scans
- Output: Loop closure constraints, optimized poses

**Trigger**: Runs in background, triggered by place recognition

### 3. Localization - `src/core/localization/`
**Purpose**: Localize robot against pre-built map

**Key Components**:
- **Matcher**: ICP/NDT point-to-map matching
- **Extrapolator**: High-frequency pose prediction
- **Smoother**: Trajectory smoothing
- **Dynamic Layer Handler**: Manage dynamic objects

**Interfaces**:
- Input: Current scan, pre-built map, IMU
- Output: High-frequency localized poses (50-100 Hz)

**Performance**: Sub-10ms per scan matching

### 4. Maps Management - `src/core/maps/`
**Purpose**: Efficient map storage and retrieval

**Key Components**:
- **Submap**: Individual map patches
- **Map Manager**: Load/unload submaps based on location
- **Static/Dynamic Layers**: Separate persistent and temporary features

**Storage Format**:
- Submaps stored as individual PCD files
- Metadata in configuration files
- 2D grid maps in PGM format

**Memory Optimization**: Only loads nearby submaps

### 5. G2P5 (Grid-to-Point 5cm) - `src/core/g2p5/`
**Purpose**: Convert 3D point clouds to 2D occupancy grids

**Key Components**:
- **Floor Estimator**: Detect ground plane
- **Projector**: Project 3D points to 2D
- **Grid Manager**: Maintain 2D occupancy grid

**Interfaces**:
- Input: 3D point cloud
- Output: 2D occupancy grid (nav_msgs/OccupancyGrid)

**Parameters**:
- Grid resolution (default: 5cm)
- Height range for projection
- Floor estimation enabled/disabled

### 6. iVox3D - `src/core/ivox3d/`
**Purpose**: Fast spatial data structure for point cloud operations

**Key Features**:
- **Voxel-based**: 3D space divided into voxels
- **Incremental**: O(1) insert/delete operations
- **KNN Search**: Fast nearest neighbor queries
- **Memory Efficient**: Dynamic memory allocation

**Used By**:
- LIO module (for map matching)
- Localization module (for scan matching)

**Advantages**: Faster than KD-tree for dynamic point clouds

### 7. miao Optimization Library - `src/core/miao/`
**Purpose**: Lightweight graph optimization

**Key Features**:
- **Incremental**: Add constraints without full rebuild
- **Sparse Solver**: Efficient sparse matrix operations
- **Derived from g2o**: Lighter and faster

**Graph Elements**:
- Vertices: Poses (SE(3))
- Edges: Constraints (odometry, loop closures)

**Used By**:
- Loop closing optimization
- Localization refinement

### 8. System - `src/core/system/`
**Purpose**: Overall system coordination

**Responsibilities**:
- Module initialization
- Configuration loading
- Inter-module communication
- State management

## Application Layer - `src/app/`

### Online vs Offline Architecture

**Online Mode** (`run_*_online.cc`):
- Subscribes to ROS2 topics
- Real-time processing
- Multi-threaded
- Dynamic frame skipping
- Suitable for live operation

**Offline Mode** (`run_*_offline.cc`):
- Reads from bag files
- Can run faster than real-time
- Sequential processing
- Better for debugging
- Deterministic results

### Application Programs

1. **run_slam_online**: Real-time mapping with sensors
2. **run_slam_offline**: Batch mapping from bag files
3. **run_loc_online**: Real-time localization
4. **run_loc_offline**: Batch localization from bag files
5. **test_ui**: UI component testing

## UI Layer - `src/ui/`

### Pangolin-based Visualization

**Components**:
- **pangolin_window**: Main visualization window
- **ui_cloud**: Point cloud rendering
- **ui_trajectory**: Trajectory visualization
- **ui_car**: Robot/vehicle model display

**Features**:
- Real-time 3D rendering
- Interactive camera control
- Multiple viewports
- Performance optimized

**Toggle Options**:
- 3D UI: `system.with_ui`
- 2D UI: `system.with_2dui`

## I/O Layer - `src/io/`

### File Operations
- **file_io**: Generic file reading/writing
- **yaml_io**: YAML configuration parsing

### Dataset Support
- NCLT dataset
- UrbanLoco dataset
- VBR dataset
- Custom datasets

### Data Formats
- Input: ROS2 bag (.db3)
- Map: PCD files (submaps)
- Grid map: PGM files
- Config: YAML files

## Wrapper Layer - `src/wrapper/`

### ROS2 Integration
- **bag_io**: Read/write ROS2 bags offline
- **ros_utils**: ROS message conversion, TF publishing

### Message Types
- Standard ROS2 messages
- Custom Livox messages
- Custom service definitions

### Topics and Services
- LiDAR input topic (configurable)
- IMU input topic (configurable)
- TF output (map → base_link)
- `/lightning/save_map` service

## Utilities - `src/utils/`

### Point Cloud Utilities
- Downsampling
- Transformation
- Filtering
- Conversion between formats

### Timing and Profiling
- **timer**: Performance measurement
- Execution time tracking

### Synchronization
- **sync**: Thread synchronization primitives
- **async_message_process**: Asynchronous message handling

## Configuration System - `config/`

### YAML Configuration Structure
```yaml
common:
  lidar_topic: /lidar_points      # ROS2 topic for LiDAR input
  imu_topic: /imu_data            # ROS2 topic for IMU input

system:
  with_loop_closing: true         # Enable loop closure detection
  with_ui: true                   # Enable 3D Pangolin visualization
  with_2dui: false                # Enable 2D grid map visualization
  with_g2p5: true                 # Enable grid map generation
  map_path: new_map               # Directory to store/load maps

fasterlio:
  lidar_type: 2                   # 1=Livox, 2=Velodyne, 3=Ouster
  point_filter_num: 4             # Point downsampling factor (higher = fewer points)
  time_scale: 1.0                 # Timestamp scaling factor

loop_closing:
  with_height: false              # Enable height constraint to prevent Z-drift

g2p5:
  esti_floor: true                # Dynamically estimate ground plane
  grid_map_resolution: 0.05       # Grid cell size in meters (5cm)

localization:
  try_self_extrap: false          # Use self-extrapolation for localization (default: off)
```

**Note**: See `config/default_*.yaml` files for complete examples with all parameters.

### Dataset-Specific Configs
- **default_nclt.yaml**: NCLT dataset (Velodyne)
- **default_livox.yaml**: Livox LiDAR
- Custom configs for specific robots/sensors

## Data Flow Through Modules

### SLAM Pipeline
```
Sensor Data → Preprocessing → LIO (Front-end)
                                ↓
                           Odometry Poses
                                ↓
                    ┌───────────┴───────────┐
                    ↓                       ↓
              Loop Closing              G2P5 (opt)
                    ↓                       ↓
            Optimized Poses          2D Grid Map
                    ↓
              Map Management
                    ↓
            Submap Storage
```

### Localization Pipeline
```
Sensor Data → Preprocessing → Point-to-Map Match
                                      ↓
Pre-built Map → [Load nearby submaps] → Matched Pose
                                      ↓
                                 Extrapolator
                                      ↓
                                   Smoother
                                      ↓
                              High-freq Pose Output
```

## Build System - CMake

### Build Targets
- **lightning**: Main library
- **run_slam_online**: Online SLAM executable
- **run_slam_offline**: Offline SLAM executable
- **run_loc_online**: Online localization executable
- **run_loc_offline**: Offline localization executable
- **test_ui**: UI test executable

### Dependencies Management
- System libraries: apt packages
- Third-party: included in `thirdparty/`
- ROS2 packages: found via `find_package()`

### Compiler Settings
- C++17 standard
- Release optimization: -O2
- OpenMP enabled
- Debug symbols included

## Module Communication

### Inter-module Data Flow
- **Shared Memory**: Efficient within process
- **Callbacks**: Event-driven processing
- **Queues**: Asynchronous message passing

### Thread Model
- Main thread: System coordination
- LIO thread: Front-end processing
- Loop closing thread: Background optimization
- UI thread: Visualization rendering
- IO thread: Bag reading/writing (offline mode)

## Extensibility Points

### Adding New LiDAR Types
1. Add preprocessing in `src/core/lio/pointcloud_preprocess`
2. Add lidar_type enum value
3. Update configuration options

### Adding New Datasets
1. Create dataset config in `config/`
2. Ensure ROS2 bag format compatibility
3. Set correct topics in config

### Adding New Features
1. Create module in `src/core/`
2. Add configuration options
3. Integrate with system manager
4. Update CMakeLists.txt

## Testing and Debugging

### Test Data
- Converted datasets available
- Sample configs provided
- Example commands in README

### Debugging Tools
- Offline mode for breakpoint debugging
- UI for visual verification
- glog for detailed logging
- ROS2 bag recording for replay

### Performance Profiling
- Timer utilities for module timing
- CPU usage monitoring
- Memory usage tracking

## Best Practices

### Configuration
- Start with provided dataset configs
- Modify incrementally
- Test offline before online
- Save working configurations

### Development
- Use offline mode for debugging
- Enable UI for visual feedback
- Check logs for errors
- Verify map quality before localization

### Deployment
- Disable UI for better performance
- Adjust point_filter_num based on CPU
- Configure dynamic layer strategy for environment
- Use appropriate localization parameters
