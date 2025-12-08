# Lightning-LM 技术文档总览 / Technical Documentation Index

[English](#english) | [中文](#中文)

---

## English

This directory contains comprehensive technical documentation for the Lightning-LM project, a high-performance Lidar-Inertial SLAM system built on ROS2.

### 📚 Documentation Structure

#### 1. **TECH_STACK.md** - Technology Stack Overview
Comprehensive overview of all technologies, libraries, and dependencies used in Lightning-LM.

**Contents:**
- Programming languages and build system
- ROS2 ecosystem dependencies
- Mathematical and scientific libraries
- Optimization and SLAM libraries
- Visualization and UI frameworks
- Performance optimization techniques
- Supported hardware and platforms

**Target Audience:** Developers, system administrators, researchers evaluating the project

#### 2. **ARCHITECTURE.md** - System Architecture
Detailed description of the system architecture, module design, and data flow.

**Contents:**
- System architecture diagram
- Core module descriptions (LIO, Loop Closing, Localization, Maps, G2P5, iVox3D, miao)
- Application modes (online/offline SLAM and localization)
- Data flow diagrams
- Configuration system
- UI system design
- ROS2 integration
- Performance optimization strategies

**Target Audience:** Software architects, developers implementing features, researchers

#### 3. **MODULE_OVERVIEW.md** - Module Organization
Complete guide to the codebase organization, directory structure, and module interactions.

**Contents:**
- Detailed directory structure
- Core module details with file locations
- Application layer architecture
- UI, I/O, and wrapper layer descriptions
- Module communication patterns
- Build system organization
- Extensibility points
- Testing and debugging guidelines
- Best practices

**Target Audience:** Developers working on the codebase, contributors, code reviewers

#### 4. **README.md** - User Guide
User-facing documentation with setup, build, and usage instructions.

**Contents:**
- Features overview
- Installation and build instructions
- Dataset information
- Mapping and localization tutorials
- Configuration parameters
- Fine-tuning guide

**Target Audience:** End users, researchers running experiments

### 📖 Documentation Matrix

| Document | Focus | Level | Primary Purpose |
|----------|-------|-------|-----------------|
| README.md | Usage | User | How to use the system |
| TECH_STACK.md | Technologies | Overview | What technologies are used |
| ARCHITECTURE.md | Design | System | How the system is designed |
| MODULE_OVERVIEW.md | Implementation | Code | How the code is organized |

### 🎯 Quick Start by Role

**For New Users:**
1. Start with **README.md** to understand features and usage
2. Review **TECH_STACK.md** to understand prerequisites
3. Follow build and test instructions

**For Developers:**
1. Read **ARCHITECTURE.md** to understand system design
2. Study **MODULE_OVERVIEW.md** for code organization
3. Review **TECH_STACK.md** for development dependencies
4. Refer to **README.md** for configuration options

**For Researchers:**
1. Review **ARCHITECTURE.md** for algorithmic components
2. Check **TECH_STACK.md** for mathematical libraries used
3. Use **README.md** for dataset testing
4. Refer to **MODULE_OVERVIEW.md** for module details

**For System Administrators:**
1. Review **TECH_STACK.md** for system requirements
2. Check Docker documentation in **docker/README.md**
3. Use **README.md** for deployment procedures

### 🔍 Key Concepts

**Lightning-LM** is a complete laser SLAM system featuring:
- **Fast LIO Frontend**: AA-FasterLIO for real-time odometry
- **Loop Closure**: Real-time loop detection and correction
- **High-precision Localization**: Smooth 3D LiDAR localization
- **Dynamic Map Management**: Submap-based loading for large scenes
- **Dynamic/Static Separation**: Adaptable to dynamic environments
- **High-frequency Output**: IMU-synchronized 100Hz output
- **Lightweight Optimization**: Custom miao library (derived from g2o)
- **High Performance**: Runs on less than 1 CPU core

### 🏗️ System Architecture at a Glance

```
┌─────────────────────────────────────────────────┐
│          Applications (online/offline)          │
│   SLAM (Mapping)  |  Localization              │
└───────────────────┬─────────────────────────────┘
                    │
┌───────────────────▼─────────────────────────────┐
│              Core Modules                       │
│  LIO | Loop Closing | Localization | Maps      │
│  G2P5 | iVox3D | miao Optimization             │
└───────────────────┬─────────────────────────────┘
                    │
┌───────────────────▼─────────────────────────────┐
│         Support (UI, I/O, ROS2 Wrapper)        │
└─────────────────────────────────────────────────┘
```

### 📦 Technology Stack Summary

| Category | Key Technologies |
|----------|------------------|
| Framework | ROS2 Humble |
| Language | C++17 |
| Build | CMake, colcon |
| Point Cloud | PCL, iVox3D |
| Math | Eigen3, Sophus |
| Optimization | miao (from g2o) |
| Visualization | Pangolin, OpenGL |
| Config | yaml-cpp |

### 🚀 Performance Characteristics

- **CPU Usage**: 0.8-1.2 cores (32-line LiDAR, no UI)
- **Output Rate**: 50-100Hz (IMU-synced)
- **Supported LiDARs**: Livox, Velodyne, Ouster
- **Platforms**: Ubuntu 22.04+ (also Docker)

### 📝 Version History

Note: Dates use YYYY.MM.DD format as shown in the original README.

- **2025.11.27**: Added Cauchy's kernel, self-extrapolation option, Livox config
- **2025.11.13**: Fixed FasterLIO logic, added height constraint

### 🔗 Related Resources

- **Source Code**: [GitHub Repository](https://github.com/gaoxiang12/lightning-lm)
- **Docker Guide**: See `docker/README.md`
- **Configuration Examples**: See `config/` directory
- **Dataset Downloads**: OneDrive and BaiduYun links in README.md

---

## 中文

本目录包含 Lightning-LM 项目的完整技术文档，这是一个基于 ROS2 构建的高性能激光雷达-惯性 SLAM 系统。

### 📚 文档结构

#### 1. **TECH_STACK_CN.md** - 技术栈概览
Lightning-LM 中使用的所有技术、库和依赖项的综合概述。

**内容：**
- 编程语言和构建系统
- ROS2 生态系统依赖
- 数学和科学计算库
- 优化和 SLAM 库
- 可视化和 UI 框架
- 性能优化技术
- 支持的硬件和平台

**目标读者：** 开发人员、系统管理员、评估项目的研究人员

#### 2. **ARCHITECTURE_CN.md** - 系统架构
系统架构、模块设计和数据流的详细描述。

**内容：**
- 系统架构图
- 核心模块描述（LIO、回环检测、定位、地图、G2P5、iVox3D、miao）
- 应用模式（在线/离线 SLAM 和定位）
- 数据流图
- 配置系统
- UI 系统设计
- ROS2 集成
- 性能优化策略

**目标读者：** 软件架构师、实现功能的开发人员、研究人员

#### 3. **MODULE_OVERVIEW.md** - 模块组织
代码库组织、目录结构和模块交互的完整指南（英文）。

**内容：**
- 详细的目录结构
- 核心模块详情及文件位置
- 应用层架构
- UI、I/O 和封装层描述
- 模块通信模式
- 构建系统组织
- 扩展点
- 测试和调试指南
- 最佳实践

**目标读者：** 在代码库上工作的开发人员、贡献者、代码审查员

#### 4. **README.md** - 用户指南
面向用户的文档，包含设置、构建和使用说明（中英双语）。

**内容：**
- 功能概述
- 安装和构建说明
- 数据集信息
- 建图和定位教程
- 配置参数
- 微调指南

**目标读者：** 最终用户、进行实验的研究人员

### 📖 文档矩阵

| 文档 | 焦点 | 层次 | 主要目的 |
|------|------|------|----------|
| README.md | 使用 | 用户 | 如何使用系统 |
| TECH_STACK_CN.md | 技术 | 概览 | 使用了哪些技术 |
| ARCHITECTURE_CN.md | 设计 | 系统 | 系统如何设计 |
| MODULE_OVERVIEW.md | 实现 | 代码 | 代码如何组织 |

### 🎯 角色快速入门

**新用户：**
1. 从 **README.md** 开始了解功能和用法
2. 查看 **TECH_STACK_CN.md** 了解前置条件
3. 遵循构建和测试说明

**开发人员：**
1. 阅读 **ARCHITECTURE_CN.md** 了解系统设计
2. 学习 **MODULE_OVERVIEW.md** 了解代码组织
3. 查看 **TECH_STACK_CN.md** 了解开发依赖
4. 参考 **README.md** 了解配置选项

**研究人员：**
1. 查看 **ARCHITECTURE_CN.md** 了解算法组件
2. 检查 **TECH_STACK_CN.md** 了解使用的数学库
3. 使用 **README.md** 进行数据集测试
4. 参考 **MODULE_OVERVIEW.md** 了解模块详情

**系统管理员：**
1. 查看 **TECH_STACK_CN.md** 了解系统要求
2. 检查 **docker/README.md** 中的 Docker 文档
3. 使用 **README.md** 了解部署程序

### 🔍 核心概念

**Lightning-LM** 是一个完整的激光 SLAM 系统，特性包括：
- **快速 LIO 前端**: AA-FasterLIO 实时里程计
- **回环检测**: 实时回环检测和修正
- **高精度定位**: 流畅的 3D 激光雷达定位
- **动态地图管理**: 基于子图的大场景加载
- **动静态分离**: 适配动态环境
- **高频率输出**: IMU 同步 100Hz 输出
- **轻量级优化**: 自研 miao 库（源自 g2o）
- **高性能**: 不到 1 个 CPU 核心运行

### 🏗️ 系统架构一览

```
┌─────────────────────────────────────────────────┐
│          应用程序（在线/离线）                   │
│   SLAM（建图）  |  定位                          │
└───────────────────┬─────────────────────────────┘
                    │
┌───────────────────▼─────────────────────────────┐
│              核心模块                            │
│  LIO | 回环检测 | 定位 | 地图                   │
│  G2P5 | iVox3D | miao 优化                      │
└───────────────────┬─────────────────────────────┘
                    │
┌───────────────────▼─────────────────────────────┐
│         支持层（UI、I/O、ROS2 封装）            │
└─────────────────────────────────────────────────┘
```

### 📦 技术栈总结

| 类别 | 关键技术 |
|------|----------|
| 框架 | ROS2 Humble |
| 语言 | C++17 |
| 构建 | CMake, colcon |
| 点云 | PCL, iVox3D |
| 数学 | Eigen3, Sophus |
| 优化 | miao (源自 g2o) |
| 可视化 | Pangolin, OpenGL |
| 配置 | yaml-cpp |

### 🚀 性能特征

- **CPU 使用率**: 0.8-1.2 核心（32线激光雷达，无UI）
- **输出频率**: 50-100Hz（IMU同步）
- **支持的激光雷达**: Livox、Velodyne、Ouster
- **平台**: Ubuntu 22.04+ (也支持 Docker)

### 📝 版本历史

注：日期使用 YYYY.MM.DD 格式（与原 README 保持一致）

- **2025.11.27**: 添加 Cauchy's kernel，自外推选项，Livox 配置
- **2025.11.13**: 修复 FasterLIO 逻辑，添加高度约束

### 🔗 相关资源

- **源代码**: [GitHub 仓库](https://github.com/gaoxiang12/lightning-lm)
- **Docker 指南**: 见 `docker/README.md`
- **配置示例**: 见 `config/` 目录
- **数据集下载**: README.md 中的 OneDrive 和百度云链接

---

## Contributing to Documentation

If you find any issues or want to improve the documentation:

1. Create an issue on GitHub
2. Submit a pull request with improvements
3. Ensure documentation stays synchronized between English and Chinese versions

## 文档贡献

如果您发现任何问题或想要改进文档：

1. 在 GitHub 上创建 issue
2. 提交改进的 pull request
3. 确保英文和中文版本的文档保持同步

---

**Last Updated / 最后更新**: 2025-12-08
