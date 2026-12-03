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
  reference/generated/       # 转换后的 CSV 动作子目录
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

## 准备参考动作

机载程序读取 50 Hz 的 CSV 动作文件。复制 `deploy/` 到机器人前，可以把已转换好的动作子目录放进 `reference/generated/`，也可以在启动时指定其他路径。每段动作单独占一个子目录，包含 `joint_pos.csv`、`body_quat.csv`、`metadata.txt` 等文件。

如果只有源动作文件，可以使用 [GEAR-SONIC](https://github.com/NVlabs/GR00T-WholeBodyControl) 提供的导出脚本。这一步可以在其他机器完成，机器人播放参考动作时只需要生成的 CSV，无需源数据或导出环境。下面的输入可以是本地准备的 G1 样例动作，也可以是你自己的动作：

```bash
# 把一段 G1 动作转成机载 CSV。
export GEAR_SONIC_ROOT=/path/to/GR00T-WholeBodyControl
python "$GEAR_SONIC_ROOT/gear_sonic/data_process/export_motion_to_deploy.py" \
  /path/to/source_motion.pkl \
  --output-dir "$PWD/reference/generated" \
  --asset-root "$GEAR_SONIC_ROOT/gear_sonic/data/assets/robot_description/mjcf/" \
  --target-fps 50
```

## 运行

使用 `real` 启动时，脚本会自动选择 IP 为 `192.168.123.x` 的机器人通信网卡；也可以直接传入网卡名。脚本会加载 Depth Student policy 的 ONNX 文件，打开深度相机，并读取 [`config/observation.yaml`](config/observation.yaml)。相机开始稳定输出深度图后，程序才允许启控。

首次实机运行前，请将 G1 固定在防跌倒支架上，并清空周围空间。程序启动后会在按下 **Start** 前初始化关节姿态。

下面的默认命令直接读取下载后的模型对。新训练的 Student policy 需要先在训练环境中导出并核验，再通过 `--policy-file` 指定 ONNX，data 文件仍需保留在模型旁边：

```bash
# 用键盘播放参考动作。
./run.sh real "$PWD/reference/generated" \
  --input-type keyboard
```

```bash
# 使用其他位置经过核验的 Student 导出模型。
./run.sh real "$PWD/reference/generated" \
  --policy-file /path/to/student-run/depth_student.onnx \
  --input-type keyboard
```

如需接收外部动作或遥操作流，可使用 `--input-type zmq`。`run.sh` 会把其余参数直接传给机载程序。在本目录运行时，日志写入 `logs/`，不会进入 Git。

## 可选 Planner 模型

键盘、遥控器和 PICO 都能切到 Planner 模式，但需要另行下载 NVIDIA 的 [GEAR-SONIC Planner 模型](https://huggingface.co/nvidia/GEAR-SONIC/blob/main/planner_sonic.onnx)。Planner 负责生成运动指令；关节动作仍由 `policy/depth_student.onnx` 输出。只播放参考动作或使用 VR 姿态跟踪时，可以跳过这一步。

```bash
# 下载 Planner 模型，文件不会进入 Git。
pip install huggingface_hub
hf download nvidia/GEAR-SONIC planner_sonic.onnx --local-dir planner/target_vel/V2
```

编译完成并备齐 Student 模型及权重、Planner 模型和至少一段转换后的参考动作后，可以用以下已验证的命令启用宇树无线遥控器的 Planner 模式。

```bash
./run.sh real "$PWD/reference/generated" \
  --input-type gamepad_manager \
  --planner-file "$PWD/planner/target_vel/V2/planner_sonic.onnx"
```

等终端显示 `[DepthCamera] READY` 和 `Init Done`，保持摇杆回中，再按 **Start** 启用 Planner。**A** 清除运动指令，**Select** 停止程序。 [手柄操作说明](docs/gamepad_zh.md)

## 模式操作

- [键盘：参考动作与可选 Planner 模式](docs/keyboard_zh.md)
- [宇树无线遥控器：参考动作与可选 Planner 模式](docs/gamepad_zh.md)
- [PICO/VR：全身及上身遥操作](docs/vr_zh.md)

Planner 的按键分别写在键盘和遥控器文档里。每份操作说明都有对应的英文版。

## 许可证

[许可证文件](LICENSE)包含源码适用的 Apache 2.0，以及模型权重适用的 NVIDIA Open Model License。Unitree SDK2、TensorRT 和运动数据各有自己的许可条款。
