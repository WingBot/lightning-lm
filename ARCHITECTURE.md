# Lightning-LM Technical Architecture

## System Overview
Lightning-LM is a modular Lidar-Inertial Odometry (LIO) based SLAM system with localization capabilities. The system is designed with a clear separation of concerns, allowing components to be enabled or disabled through configuration.

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                        Application Layer                         │
├──────────────┬──────────────┬──────────────┬────────────────────┤
│ run_slam_    │ run_slam_    │ run_loc_     │ run_loc_           │
│ online       │ offline      │ online       │ offline            │
└──────────────┴──────────────┴──────────────┴────────────────────┘
                              │
┌─────────────────────────────▼─────────────────────────────────────┐
│                         System Layer                              │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │         System Manager (system/)                          │    │
│  │  - Configuration Management                               │    │
│  │  - Module Coordination                                    │    │
│  │  - State Management                                       │    │
│  └──────────────────────────────────────────────────────────┘    │
└───────────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────▼─────────────────────────────────────┐
│                         Core Modules                              │
│  ┌───────────┐  ┌──────────┐  ┌──────────────┐  ┌─────────────┐ │
│  │   LIO     │  │  Loop    │  │ Localization │  │   Maps      │ │
│  │  (FasterLIO)  │  Closing │  │              │  │  Management │ │
│  │           │  │          │  │              │  │             │ │
│  │ - Front-end│  │- Scan    │  │- Point-to-   │  │- Submap     │ │
│  │ - IMU     │  │  Context │  │  map match   │  │  storage    │ │
│  │   Pre-int.│  │- Pose    │  │- ICP/NDT     │  │- Dynamic    │ │
│  │ - Feature │  │  Graph   │  │- Extrapolator│  │  loading    │ │
│  │   Extract │  │  Optim.  │  │- Smoother    │  │- Static/Dyn │ │
│  └───────────┘  └──────────┘  └──────────────┘  └─────────────┘ │
│  ┌──────────────────────────┐  ┌──────────────────────────────┐ │
│  │         G2P5             │  │        iVox3D                │ │
│  │  (Grid-to-Point-5cm)     │  │  (Incremental Voxel)         │ │
│  │  - 3D to 2D conversion   │  │  - Fast nearest neighbor     │ │
│  │  - Floor estimation      │  │  - Dynamic point management  │ │
│  │  - Grid map generation   │  │  - Memory efficient          │ │
│  └──────────────────────────┘  └──────────────────────────────┘ │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │         miao (Optimization Library)                       │   │
│  │  - Incremental pose graph optimization                   │   │
│  │  - Derived from g2o, lighter and faster                  │   │
│  │  - Used in loop closing and localization                 │   │
│  └──────────────────────────────────────────────────────────┘   │
└───────────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────▼─────────────────────────────────────┐
│                        Support Modules                            │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────────┐ │
│  │   UI     │  │  Common  │  │   IO     │  │     Wrapper      │ │
│  │          │  │          │  │          │  │                  │ │
│  │- Pangolin│  │- Math    │  │- File IO │  │- ROS2 Interface  │ │
│  │  3D View │  │  Utils   │  │- YAML    │  │- Bag IO          │ │
│  │- 2D Grid │  │- Point   │  │  Parser  │  │- Message Convert │ │
│  │  View    │  │  Cloud   │  │- Dataset │  │- TF Broadcast    │ │
│  │- Traj.   │  │  Utils   │  │  Loader  │  │                  │ │
│  │  Visual. │  │- Timer   │  │          │  │                  │ │
│  └──────────┘  └──────────┘  └──────────┘  └──────────────────┘ │
└───────────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────▼─────────────────────────────────────┐
│                        Data Flow Layer                            │
│                                                                   │
│  Input: LiDAR PointCloud + IMU → Processing → Output: Pose/TF    │
│                                                                   │
└───────────────────────────────────────────────────────────────────┘
```

## Core Components

### 1. LIO (Lidar-Inertial Odometry) Module
**Location**: `src/core/lio/`

**Components**:
- **AA-FasterLIO**: Advanced version of FasterLIO for fast odometry
  - IMU pre-integration
  - Point cloud preprocessing
  - Feature extraction
  - State estimation
  - Cauchy's kernel for robustness (added in v2025.11.27)

**Key Features**:
- Supports multiple LiDAR types (Livox, Velodyne, Ouster)
- Real-time performance
- IMU-based motion prediction
- Adaptive point filtering

**Configuration**:
- `fasterlio.lidar_type`: LiDAR type selection
- `fasterlio.point_filter_num`: Point sampling rate
- `fasterlio.time_scale`: Timestamp scaling

### 2. Loop Closing Module
**Location**: `src/core/loop_closing/`

**Components**:
- **Scan Context**: Place recognition for loop detection
- **Pose Graph Optimization**: Backend optimization using miao library
- **Height Constraint**: Optional global height constraint (added in v2025.11.13)

**Key Features**:
- Real-time loop detection
- Automatic loop closure correction
- Height constraint to prevent Z-axis drift
- Optional feature (configurable)

**Configuration**:
- `system.with_loop_closing`: Enable/disable loop closure
- `loop_closing.with_height`: Enable/disable height constraint

### 3. Localization Module
**Location**: `src/core/localization/`

**Components**:
- **Point-to-Map Matching**: ICP/NDT-based localization
- **Extrapolator**: High-frequency pose extrapolation
- **Smoother**: Smooth trajectory output
- **Dynamic/Static Layer Management**: Separate handling of dynamic objects

**Key Features**:
- High-frequency output (100Hz+)
- Smooth localization results
- Dynamic object handling with three strategies:
  - Short-term
  - Medium-term
  - Permanent (default)
- Self-extrapolation option (configurable, default off)

**Configuration**:
- `localization.try_self_extrap`: Enable self-extrapolation (default: false)
- Dynamic layer strategy selection

### 4. Maps Management
**Location**: `src/core/maps/`

**Components**:
- **Submap Structure**: Divided map storage
- **Dynamic Loading**: Load/unload map sections on demand
- **Static/Dynamic Layers**: Separate static and dynamic elements

**Key Features**:
- Efficient memory usage for large-scale scenes
- Dynamic map partition loading
- Support for both static and dynamic environments
- Persistent storage format

**File Formats**:
- `global.pcd`: Full map visualization
- Block storage: Actual map data
- `map.pgm`: 2D grid map

### 5. G2P5 (Grid-to-Point 5cm) Module
**Location**: `src/core/g2p5/`

**Components**:
- **3D to 2D Conversion**: Convert 3D point cloud to 2D grid
- **Floor Estimation**: Dynamic ground plane estimation
- **Grid Map Generation**: Real-time 2D occupancy grid

**Key Features**:
- Real-time 2D grid map output
- Configurable resolution
- Optional floor estimation
- ROS-compatible grid map format

**Configuration**:
- `system.with_g2p5`: Enable/disable grid map generation
- `g2p5.esti_floor`: Enable/disable floor estimation
- `g2p5.grid_map_resolution`: Grid resolution setting

### 6. iVox3D (Incremental Voxel)
**Location**: `src/core/ivox3d/`

**Components**:
- **Voxel Structure**: Efficient 3D spatial data structure
- **Nearest Neighbor Search**: Fast KNN search
- **Incremental Update**: Dynamic point insertion/deletion

**Key Features**:
- O(1) insertion and deletion
- Fast nearest neighbor queries
- Memory efficient
- Supports incremental updates

### 7. miao Optimization Library
**Location**: `src/core/miao/`

**Components**:
- **Graph Optimization**: Pose graph optimization
- **Incremental Solver**: Incremental optimization without rebuilding
- **Derived from g2o**: Lighter and faster than g2o

**Key Features**:
- Incremental optimization support
- No need to rebuild optimization model
- Used in both loop closing and localization
- Lightweight implementation

## Application Modes

### 1. Online SLAM (`run_slam_online`)
- Real-time mapping with sensor data
- Multi-threaded processing
- Dynamic frame skipping
- Suitable for live robot operation

### 2. Offline SLAM (`run_slam_offline`)
- Process recorded bag files
- Faster than real-time
- Breakpoint debugging support
- Consistent results
- Automatic map saving

### 3. Online Localization (`run_loc_online`)
- Real-time localization against pre-built map
- High-frequency pose output
- Suitable for live navigation

### 4. Offline Localization (`run_loc_offline`)
- Process recorded bag files for localization
- Evaluation and testing
- Trajectory analysis

## Data Flow

### SLAM Mode
```
LiDAR PointCloud ──┐
                   ├──> Preprocessing ──> FasterLIO ──> Odometry
IMU Data ──────────┘                         │
                                             ├──> Loop Detection
                                             │         │
                                             │         ├──> Loop Closing
                                             │         │         │
                                             │         └─────────┘
                                             │                   │
                                             ├──> G2P5 ──> 2D Grid Map
                                             │
                                             └──> Submap Management ──> Map Storage
```

### Localization Mode
```
LiDAR PointCloud ──┐
                   ├──> Preprocessing ──> Point-to-Map Match
IMU Data ──────────┘                               │
                                                   ├──> Extrapolator ──> High-freq Pose
Map Data ──────────────────────────────────────────┘         │
                                                             │
                                                             └──> Smoother ──> TF Output
```

## Configuration System

### Configuration Hierarchy
```
config/
├── default_nclt.yaml      # NCLT dataset configuration
├── default_livox.yaml     # Livox LiDAR configuration
└── ...                    # Other dataset configs
```

### Key Configuration Categories

1. **System-level**:
   - `system.with_loop_closing`: Loop closure toggle
   - `system.with_ui`: 3D UI toggle
   - `system.with_2dui`: 2D UI toggle
   - `system.with_g2p5`: Grid map toggle
   - `system.map_path`: Map storage path

2. **Common**:
   - `common.lidar_topic`: LiDAR topic name
   - `common.imu_topic`: IMU topic name

3. **FasterLIO**:
   - `fasterlio.lidar_type`: LiDAR type (1=Livox, 2=Velodyne, 3=Ouster)
   - `fasterlio.point_filter_num`: Point sampling number
   - `fasterlio.time_scale`: Timestamp scaling

4. **Loop Closing**:
   - `loop_closing.with_height`: Height constraint toggle

5. **G2P5**:
   - `g2p5.esti_floor`: Floor estimation toggle
   - `g2p5.grid_map_resolution`: Grid resolution

6. **Localization**:
   - `localization.try_self_extrap`: Self-extrapolation toggle

## UI System

### 3D Visualization (Pangolin)
**Location**: `src/ui/pangolin_window*.cc`

**Components**:
- Point cloud rendering
- Trajectory visualization
- Car model display
- Real-time updates

**Features**:
- Interactive 3D view
- Multiple viewports
- Real-time performance

### 2D Visualization
**Features**:
- Grid map display
- Occupancy visualization
- Robot position overlay

## ROS2 Integration

### Topics
- LiDAR point cloud input
- IMU data input
- TF transformations output
- Visualization markers

### Services
- `/lightning/save_map`: Save map service
- Map management services

### Message Types
- Standard ROS2 messages
- Custom Livox messages
- Custom service definitions in `srv/`

## Performance Optimization

### Multi-threading
- Separate threads for:
  - LiDAR processing
  - IMU integration
  - Loop closure detection
  - Visualization
  - Map management

### Memory Management
- Submap-based storage
- Dynamic loading/unloading
- Efficient voxel structures (iVox3D)

### Computational Optimization
- OpenMP parallelization
- SSE instruction optimization
- Point cloud filtering
- Dynamic frame skipping

## Scalability

### Large-Scale Scenes
- Submap division
- Dynamic map loading
- Efficient memory usage
- ~1 CPU core for operation

### Dynamic Environments
- Dynamic/static layer separation
- Three dynamic layer strategies
- Real-time adaptation

## Extensibility

### Modular Design
- Clear module boundaries
- Configuration-based feature toggling
- Plugin-style architecture

### Supported Sensors
- Multiple LiDAR types
- IMU sensors
- Future: GPS (TODO)
- Future: Wheel odometry (TODO)

## Development Workflow

### Build Process
```bash
colcon build --cmake-args -DCMAKE_BUILD_TYPE=Release
source install/setup.bash
```

### Testing Workflow
1. Prepare dataset (ros2 bag format)
2. Configure parameters in yaml
3. Run offline/online mode
4. Evaluate results
5. Fine-tune parameters

### Debugging
- Offline mode for breakpoint debugging
- Logging with glog
- Visualization for verification
- UI for real-time monitoring

## Future Enhancements (TODO)

1. **GPS Integration**: Geolocation association
2. **Wheel Odometry**: Additional odometry input
3. **Force 2D Output**: Constrained 2D operation
4. **Convenience Features**:
   - Toggle localization on/off
   - Reinitialize system
   - Specify initial location
   - Runtime parameter adjustment
