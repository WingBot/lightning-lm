# Lightning-LM 技术栈

## 概述
Lightning-LM 是一个基于 ROS2 的高性能激光雷达定位与建图系统，专为实时 3D SLAM 设计，具备回环检测和定位功能。

## 编程语言
- **C++17**: 主要编程语言
- **Python**: 构建脚本和工具
- **CMake**: 构建系统配置

## 核心依赖

### ROS2 生态系统
- **ROS2 Humble** (或更高版本): 核心框架
  - `rclcpp`: ROS2 C++ 客户端库
  - `std_msgs`: 标准 ROS 消息类型
  - `geometry_msgs`: 几何消息类型
  - `sensor_msgs`: 传感器数据消息类型
  - `nav_msgs`: 导航消息类型
  - `std_srvs`: 标准 ROS 服务
  - `tf2` & `tf2_ros`: 坐标变换库
  - `pcl_conversions`: PCL-ROS 转换工具
  - `pcl_ros`: 点云库 ROS 接口
  - `message_filters`: 消息同步
  - `visualization_msgs`: 可视化消息
  - `rosbag2_cpp`: ROS2 bag 文件读写

### 数学和科学计算库
- **Eigen3**: 矩阵运算的线性代数库
- **PCL (Point Cloud Library)**: 3D 点云处理
- **OpenCV**: 计算机视觉和图像处理
- **Sophus**: 3D 变换的李群库 (包含在 thirdparty 中)

### 优化与 SLAM
- **miao**: 轻量级优化库 (自研，源自 g2o)
  - 支持增量式优化
  - 用于回环和定位
- **g2o**: 图优化框架 (miao 源自此库)

### 日志和配置
- **glog**: Google 日志库
- **gflags**: Google 命令行标志处理库
- **yaml-cpp**: YAML 配置文件解析

### 可视化
- **Pangolin**: 3D 可视化库
  - 版本: 0.9.3 (包含在 thirdparty 中)
  - 用于实时 3D UI 渲染
- **OpenGL**: 图形渲染 API

### 性能与并行化
- **OpenMP**: 多核并行计算
- **TBB (Threading Building Blocks)**: Intel 并行编程库
- **SSE/SSE2/SSE3/SSE4**: SIMD 指令集优化

### 数据结构
- **iVox3D**: 自定义 3D 体素数据结构，用于高效点云管理

### 激光雷达驱动
- **Livox ROS Driver**: Livox 激光雷达驱动 (包含在 thirdparty 中)
  - 支持 Livox 系列激光雷达
  - Livox 点云的自定义消息类型

## 构建系统

### CMake 配置
- 最低版本: 3.16
- 构建类型:
  - Release: `-O2 -fopenmp -fPIC -g -ggdb`
  - Debug: `-ggdb -g -fopenmp -fPIC`
- 编译器标志:
  - C++17 标准
  - 启用 OpenMP
  - 位置无关代码 (PIC)
  - SSE 优化 (不使用 native march 时)

### 包管理
- **colcon**: ROS2 构建工具
- **ament_cmake**: ROS2 包的 CMake 构建系统

## 第三方组件

### 包含的库
1. **Pangolin-0.9.3.zip**: 可视化库
2. **Sophus**: SE(3) 变换的李代数库
3. **livox_ros_driver**: Livox 激光雷达 ROS2 驱动

## 操作系统
- **Ubuntu 22.04** (推荐)
- **Ubuntu 20.04** (应该可以工作，未测试)

## 容器支持
- **Docker**: 容器化支持
  - 基础镜像: `ros:humble-perception`
  - 腾讯云上有预构建镜像

## 开发工具

### 代码质量
- **clang-format**: 代码格式化 (提供配置)
- **ament_lint**: ROS2 代码检查工具

### 版本控制
- **Git**: 源代码控制
- `.gitignore`: 排除构建产物和依赖项

## 编译优化特性
- 位置无关代码 (PIC)
- OpenMP 并行化
- SSE 指令集优化
- 可选的本地架构优化 (`-march=native`)
- Release 和 Debug 构建中都包含调试符号

## 数据格式
- **ROS2 bag (.db3)**: 记录和回放的主要数据格式
- **PCD (Point Cloud Data)**: 点云存储格式
- **PGM (Portable Gray Map)**: 2D 栅格地图存储格式
- **YAML**: 配置文件格式

## 网络和通信
- **ROS2 DDS**: 进程间通信的分布式数据服务
- 基于主题的发布/订阅架构
- 基于服务的请求/响应模式

## 支持的激光雷达类型
1. **Livox 系列** (lidar_type = 1)
2. **Velodyne** (lidar_type = 2)
3. **Ouster** (lidar_type = 3)

## 技术栈核心总结

| 类别 | 技术 |
|------|------|
| 框架 | ROS2 Humble |
| 语言 | C++17 |
| 构建系统 | CMake 3.16+, colcon |
| 点云处理 | PCL, 自定义 iVox3D |
| 线性代数 | Eigen3, Sophus |
| 优化 | miao (源自 g2o) |
| 可视化 | Pangolin, OpenGL |
| 配置 | yaml-cpp |
| 日志 | glog, gflags |
| 并行化 | OpenMP, TBB |
| 计算机视觉 | OpenCV |
| 容器 | Docker |

## 性能特征
- **CPU 使用率**: 
  - 在线定位: ~0.8 核
  - 建图: ~1.2 核
  - 32线激光雷达，无UI情况
- **输出频率**: 
  - IMU 同步输出: 50-100Hz
  - 带外推器的高频输出: 100Hz+
- **优化**: 纯 CPU 实现，高性能
