# 宇树无线遥控器

[English](gamepad.md) | [简体中文](gamepad_zh.md) · [部署安装](../README_zh.md)

下方机载命令在部署仓库根目录执行。启动前请将发布模型及外部权重下载到 `policy/`。默认读取 `policy/depth_student.onnx`，也可通过 `--policy-file` 指定其他模型。[下载说明](../policy/README_zh.md)

程序直接读取 G1 无线遥控器的数据（`LowState.wireless_remote`），无需连接 USB 手柄。选择 `gamepad` 可以播放参考动作，并按需切换到 Planner；选择 `gamepad_manager` 则以 Planner 遥控为主。下方两种模式都显式指定部署目录内的 `depth_student.onnx`；使用其他模型时可替换该路径。

## Planner 模式

### 下载 Planner 模型

下载 NVIDIA 的 Planner 模型。如果使用其他目录，请在路径中保留 `V2`，程序会据此识别模型版本。

```bash
python -m pip install -U huggingface_hub
hf download nvidia/GEAR-SONIC planner_sonic.onnx --local-dir planner/target_vel/V2
```

### 启动手柄 Planner 模式

看到 `[DepthCamera] READY` 和 `Init Done` 后，保持摇杆回中，再按 **Start** 启动控制并进入 Planner。左摇杆回中时，默认行走模式保持空闲。

```bash
# Depth Student policy 控制关节，G1 遥控器调节 Planner 指令。
./run.sh real "$PWD/reference/examples" \
  --policy-file "$PWD/policy/depth_student.onnx" \
  --input-type gamepad_manager \
  --planner-file "$PWD/planner/target_vel/V2/planner_sonic.onnx"
```

| 输入 | Planner 作用 |
|---|---|
| **Start** | 启控并启用 Planner |
| **A** | 立即清除运动指令 |
| **Select** | 停止控制 |
| **左摇杆** | 移动；回中后站立动作集回到空闲 |
| **右摇杆** | 调整航向 |
| **方向键上 / 下 / 左 / 右** | Locomotion / Squat / Boxing / Styled Walking 动作集 |
| **X / Y** | 切换下一个 / 上一个模式（拳击动作集见下文） |
| **B** | 回到当前动作集默认模式（拳击动作集见下文） |
| **L2 / R2** | 按模式调慢走速度或蹲姿高度 |

在 **Slow Walk** 模式下，L1/R1 调整右摇杆的转向灵敏度；其他行走模式用这两个键以 45° 为步长调整航向，拳击动作集则把肩键分配给出拳动作。终端会显示当前动作集和模式。如果按下 Start 后机器人一直站立，先检查是否选中了可移动的动作，再轻推左摇杆越过死区。

在 **Boxing** 动作集中，`B` 短暂切到拳击待机，`X` 选择拳击走，`Y` 选择随机出拳；`L1`、`R1`、`L2`、`R2` 依次对应左直拳、右直拳、左勾拳、右勾拳。待机和单次出拳约 0.5 秒后会回到拳击走。Slow Walk 下，`L2` / `R2` 每按一次约改变 0.1 m/s，速度范围为 0.2–0.8 m/s；`L1` / `R1` 调整转向灵敏度。Squat 下，`L2` / `R2` 每次约改变 0.1 m 的机身高度。

键盘操作见[键盘说明](keyboard_zh.md)；PICO/VR 的输入方式另见[遥操作说明](vr_zh.md)。

## 参考动作播放

```bash
# 从已加载的参考动作开始；无需 Planner 模型。
./run.sh real "$PWD/reference/examples" \
  --policy-file "$PWD/policy/depth_student.onnx" \
  --input-type gamepad
```

| 按键 | 参考动作模式 |
|---|---|
| **Start** | 启动控制 |
| **A** | 播放或继续参考动作 |
| **B** | 回到第 0 帧并暂停 |
| **L1 / R1** | 上一个 / 下一个参考动作 |
| **Select** | 停止控制 |
| **F1** | 已传入 `--planner-file` 时切换 Planner |
