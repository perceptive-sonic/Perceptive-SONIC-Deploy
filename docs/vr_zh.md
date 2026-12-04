# PICO / VR 遥操作

[English](vr.md) | [简体中文](vr_zh.md) · [部署安装](../README_zh.md)

下方机载命令在部署仓库根目录执行。启动前请将发布模型及外部权重下载到 `policy/`。默认读取 `policy/depth_student.onnx`，也可通过 `--policy-file` 指定其他模型。[下载说明](../policy/README_zh.md)

PICO 头显和脚部 tracker 采集动作，经 ZMQ 发送给 G1 的部署程序。发送端使用 GEAR-SONIC 提供的工具；机载程序接收动作后，由 `depth_student.onnx` 计算关节目标。XRoboToolkit、tracker 配对和 PICO 服务的安装步骤见 GEAR-SONIC 的 [VR 安装说明](https://github.com/NVlabs/GR00T-WholeBodyControl/blob/main/docs/source/getting_started/vr_teleop_setup.md)。

## 启动发送端和部署端

启动前请下载 Planner 模型。等待 RealSense 深度流就绪再启动控制。[Planner 模型](gamepad_zh.md#下载-planner-模型)

PICO App 的 **PC Service IP** 填头显可访问的发送端地址。以下命令默认在同一台机器上运行收发两端。分机运行时，在终端 A 将 `receiver_host` 改为发送端可访问的机载地址，在终端 B 将 `sender_host` 改为机载机可访问的发送端地址。动作流使用 TCP 5556，三点遥操作的关节状态反馈使用 TCP 5557。

```bash
# 终端 A：在 GEAR-SONIC 环境中发布 PICO 跟踪数据。
export GEAR_SONIC_ROOT=/path/to/GR00T-WholeBodyControl
cd "$GEAR_SONIC_ROOT"
source .venv_teleop/bin/activate
receiver_host=localhost
python gear_sonic/scripts/pico_manager_thread_server.py --manager --port 5556 \
  --zmq_feedback_host "$receiver_host"
```

```bash
# 终端 B：接收动作流并运行 Depth Student policy。
sender_host=localhost
./run.sh real "$PWD/reference/examples" \
  --policy-file "$PWD/policy/depth_student.onnx" \
  --input-type zmq_manager --zmq-host "$sender_host" --zmq-port 5556 \
  --zmq-topic pose --planner-file "$PWD/planner/target_vel/V2/planner_sonic.onnx" \
  --output-type zmq --network-obs-logdir "$PWD/logs/network_obs"
```

## PICO 操作与 encoder 模式

标定时站直、双脚并拢，按 PICO 的提示摆好手臂。在 PICO App 中启用头部和手柄跟踪，将 Motion Tracker 设为 **Full body**，再开始发送数据。

| PICO 操作 | 控制状态 | ONNX encoder 模式 |
|---|---|---|
| **A+B+X+Y** | 启控、全身标定并进入 Planner | G1 (`0`) |
| **A+X** | 在 Planner 和全身 `POSE` 之间切换 | `POSE` 下为 SMPL (`2`) |
| **按下左摇杆** | 从 Planner 进入上身 `VR_3PT` 并标定手腕，再按一次返回 | Teleop (`1`) |
| 再按 **A+B+X+Y** | 停止控制 | — |
| 部署终端按 **`O`** | 停止并退出 | — |

`POSE` 使用脚部 tracker 在内的全身 SMPL 动作；`VR_3PT` 跟踪上身目标，下半身则沿用运动参考。切换模式前，先让自身姿态与机器人当前姿态对齐。ZMQ 中的 `pose` topic 发送动作，`command` 发送模式切换和启停事件，`planner` 发送规划指令。

启用观测日志后，程序会在每个控制步记录 `proprio`、`encoder_obs` 和 `depth`。查看 `encoder_mode` 可确认当前使用的是 G1、teleop 还是 SMPL 输入。日志写在 `logs/`，不会被 Git 跟踪。[无线遥控器](gamepad_zh.md)的操作方式与 PICO 输入不同。
