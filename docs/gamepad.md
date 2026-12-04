# Unitree wireless remote

[English](gamepad.md) | [简体中文](gamepad_zh.md) · [Deployment setup](../README.md)

Run the onboard commands below from the deployment repository root. Download the released model and external weights into `policy/` before launching. The default model is `policy/depth_student.onnx`. Use `--policy-file` to select another model. [Download instructions](../policy/README.md)

The controller reads the G1 remote from Unitree `LowState.wireless_remote`; it does not need a separate USB gamepad. Use `gamepad` for reference playback with optional planner switching, or `gamepad_manager` for planner-first control. Both examples pass the local `depth_student.onnx` explicitly; replace its path to use a newly exported policy.

## Planner mode

### Download the planner model

Download the NVIDIA planner model. If you use another directory, keep `V2` in the model path so the controller can identify the model version.

```bash
python -m pip install -U huggingface_hub
hf download nvidia/GEAR-SONIC planner_sonic.onnx --local-dir planner/target_vel/V2
```

### Start gamepad planner control

Wait for `[DepthCamera] READY` and `Init Done`. Center the sticks, then press **Start** to start control and enter planner mode. The default locomotion mode stays idle while the left stick is centered.

```bash
# Run the Depth Student policy with planner commands from the G1 wireless remote.
./run.sh real "$PWD/reference/examples" \
  --policy-file "$PWD/policy/depth_student.onnx" \
  --input-type gamepad_manager \
  --planner-file "$PWD/planner/target_vel/V2/planner_sonic.onnx"
```

| Input | Planner action |
|---|---|
| **Start** | Start control and enable planner |
| **A** | Clear motion immediately |
| **Select** | Stop control |
| **Left stick** | Move; centered stick returns locomotion to idle |
| **Right stick** | Adjust heading |
| **D-pad up / down / left / right** | Locomotion / Squat / Boxing / Styled Walking set |
| **X / Y** | Next / previous mode (see below for Boxing) |
| **B** | Return to the set's default mode (see below for Boxing) |
| **L2 / R2** | Slow-walk speed or squat height, depending on mode |

In the **Slow Walk** mode, L1/R1 adjust right-stick turn gain. In other moving modes they adjust heading in 45-degree steps; the boxing set assigns shoulder buttons to punches. The current planner set and mode are printed in the terminal. If the robot stands still after Start, confirm the left stick is beyond its dead zone and a moving mode is selected.

In the **Boxing** set, `B` briefly selects Idle Boxing, `X` selects Walk Boxing, `Y` selects Random Punch, and `L1`/`R1`/`L2`/`R2` select Left Punch, Right Punch, Left Hook, and Right Hook. Idle Boxing and single punches return to Walk Boxing after about 0.5 seconds. In Slow Walk, `L2`/`R2` change speed by approximately 0.1 m/s per press within 0.2–0.8 m/s; `L1`/`R1` change right-stick turn gain. In Squat, `L2`/`R2` change height by approximately 0.1 m.

The [keyboard guide](keyboard.md) lists planner speed and height keys; [VR operation](vr.md) uses a different input path.

## Reference playback

```bash
# Start with a loaded reference motion; the planner model is optional.
./run.sh real "$PWD/reference/examples" \
  --policy-file "$PWD/policy/depth_student.onnx" \
  --input-type gamepad
```

| Button | Reference mode |
|---|---|
| **Start** | Start control |
| **A** | Play or resume the reference |
| **B** | Restart at frame zero and pause |
| **L1 / R1** | Previous / next reference |
| **Select** | Stop control |
| **F1** | Toggle planner if `--planner-file` was supplied |
