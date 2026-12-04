# Perceptive SONIC 部署

[English](README.md) | [简体中文](README_zh.md)

这里提供运行 Depth Student policy 的 G1 机载代码。ONNX 会从 data 文件读取权重，请将两个文件保持在一起。程序以 50 Hz 读取机器人状态和运动参考，采集 RealSense 深度图，再通过 Unitree SDK2 下发 29 个关节的目标位置。

模型接收 `proprio[1,930]`、`encoder_obs[1,1751]` 和 `depth[1,10,18,32]`，输出 29 维 `action`。深度图先重采样到 64×36，填补无效像素，再经过 3×3 高斯模糊、裁剪至 18×32，最后归一化到 `[0,1]`。RealSense 以 30 Hz 采集，历史缓存默认按训练时实际生效的 25 Hz 更新。

需要调整采集帧率、最大深度或历史更新方式时，可使用 `--depth-camera-fps`、`--depth-max`、`--no-depth-isaaclab-lazy-25hz`。

## 部署前确认 JetPack 版本

开始部署前，请先确认 Unitree G1 的 Jetson Orin NX 已升级到 **JetPack 6.2**。如需升级，请先按 NVIDIA 的 [G1 JetPack 6 刷机指南](https://nvlabs.github.io/GR00T-WholeBodyControl/references/jetpack6.html)完成。实机部署也已在 JetPack 6.2.1 SDK 软件包、CUDA 12.6 和 TensorRT 10.3 的环境下验证。

```bash
cat /etc/nv_tegra_release
dpkg-query -W nvidia-jetpack cuda-toolkit-12-6 libnvinfer-dev
```

如果 G1 已运行对应的 Jetson Linux 镜像，但缺少 JetPack SDK 软件包，请在 G1 上依次执行 `sudo apt update` 和 `sudo apt-get install -y nvidia-jetpack`。

以下命令在本仓库根目录执行。如果使用从原仓库单独复制的 `deploy/` 目录，就在该目录内执行。请在机器人上安装下列平台依赖并编译。部署无需 Isaac Lab 或训练用 Python 环境。VR 发送端使用独立的 GEAR-SONIC 环境。

## 准备策略文件

从 Hugging Face 下载发布的 ONNX 与外部权重。下载后的目录结构如下。

```text
deploy/
  run.sh
  policy/
    depth_student.onnx
    depth_student.onnx.data
  config/observation.yaml
  reference/examples/        # 随仓库提供的 CSV 参考动作
```

在部署仓库根目录执行下载和校验命令。[策略文件说明](policy/README_zh.md)

`run.sh` 默认读取脚本所在目录下的 `policy/depth_student.onnx`，从其他工作目录启动也可正确定位。其他模型可通过 `--policy-file /path/to/model.onnx` 指定，或设置 `PERCEPTIVE_SONIC_ONNX` 环境变量，命令行参数优先；`model.onnx.data` 必须放在模型旁边。Git 会忽略本地模型和生成的 TensorRT 引擎。

## 编译

请在 G1 机载计算机或配有相应 CUDA 工具链的机器上编译，使用 CMake 3.20 或更高版本及支持 C++20 的编译器。依赖包括 [Unitree SDK2](https://github.com/unitreerobotics/unitree_sdk2)、[TensorRT](https://docs.nvidia.com/deeplearning/tensorrt/latest/installing-tensorrt/overview.html)、librealsense2、OpenCV、Eigen3、ZLIB、ZeroMQ，以及 cppzmq、msgpack 和 nlohmann/json 头文件。DDS 库由 SDK2 提供；这些平台依赖需要单独安装。

在 Ubuntu 22.04 上，Eigen3、ZLIB、ZeroMQ、cppzmq、msgpack 和 nlohmann/json 对应的开发包是 `libeigen3-dev`、`zlib1g-dev`、`libzmq3-dev`、`cppzmq-dev`、`libmsgpack-dev` 和 `nlohmann-json3-dev`。OpenCV 需要包含 `core`、`imgproc` 和 `photo` 模块。已验证的 D435i 配置使用 librealsense 2.56.5 的 V4L2 后端及 G1 现有相机驱动。若将 librealsense 安装到自定义目录，请把安装前缀加入 `CMAKE_PREFIX_PATH`。 [RealSense Jetson 安装指南](https://github.com/realsenseai/librealsense/blob/master/doc/installation_jetson.md)

```bash
# 指定依赖路径，生成构建文件。
cmake -S . -B build \
  -DUNITREE_SDK2_ROOT=/path/to/unitree_sdk2
```

```bash
# 编译 Depth Student policy 的机载程序。
cmake --build build -j
```

项目要求 TensorRT 10.0 或更高版本。若使用自定义安装路径，可在配置时加上 `-DTensorRT_ROOT=/path/to/TensorRT`。如果旧 CMake 缓存仍指向其他 JetPack 环境，请使用干净的构建目录。`run.sh` 从 `build/perceptive_sonic_deploy` 启动程序。

## 实际部署

使用 `real` 启动时，脚本会自动选择唯一一张 IP 为 `192.168.123.x` 的机器人通信网卡；也可以直接传入网卡名。脚本会加载 Depth Student policy 的 ONNX 文件，打开深度相机，并读取 [`config/observation.yaml`](config/observation.yaml)。相机开始稳定输出深度图后，程序才允许启控。

首次实机运行前，请将 G1 固定在防跌倒支架上，并清空周围空间。程序启动后会在按下 **Start** 前初始化关节姿态。

以下命令从部署仓库根目录执行。按指南准备好模型和设备后，即可启动 Planner 或 VR 遥操作。

### Planner 模式

[宇树无线手柄](docs/gamepad_zh.md#planner-模式) · [键盘](docs/keyboard_zh.md#planner-模式)

### VR 遥操作

[PICO / VR 操作说明](docs/vr_zh.md)

### 播放参考动作

#### 启动播放

仓库自带 Perceptive SONIC 采集的 PICO 参考动作，已导出为 50 Hz CSV，可直接播放。该样例采用 CC BY-NC 4.0，允许署名后的非商业使用和再分发。[样例许可](reference/examples/pico_vr_example/LICENSE)

用键盘启动播放。其他策略的加载方式见[策略文件说明](policy/README_zh.md)。

```bash
# 用键盘播放参考动作。
./run.sh real "$PWD/reference/examples" \
  --input-type keyboard
```

[键盘播放操作](docs/keyboard_zh.md#参考动作播放) · [手柄播放操作](docs/gamepad_zh.md#参考动作播放)

#### 播放自定义动作

在 GEAR-SONIC Python 环境中，将自己的 G1 动作库 PKL 转成 50 Hz CSV。转换后，把播放命令中的 `reference/examples` 换成输出目录 `reference/generated`。如果在另一台机器上转换，把生成的 CSV 目录复制到机载计算机。[GEAR-SONIC](https://github.com/NVlabs/GR00T-WholeBodyControl)

```bash
# 把一段 G1 动作转成机载 CSV。
export GEAR_SONIC_ROOT=/path/to/GR00T-WholeBodyControl
python "$GEAR_SONIC_ROOT/gear_sonic/data_process/export_motion_to_deploy.py" \
  /path/to/source_motion.pkl \
  --output-dir "$PWD/reference/generated" \
  --asset-root "$GEAR_SONIC_ROOT/gear_sonic/data/assets/robot_description/mjcf/" \
  --target-fps 50
```

## 许可证

[许可证文件](LICENSE)包含源码适用的 Apache 2.0，以及模型权重适用的 NVIDIA Open Model License。Unitree SDK2、TensorRT 和运动数据各有自己的许可条款。
