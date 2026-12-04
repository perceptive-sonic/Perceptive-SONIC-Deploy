# PICO / VR teleoperation

[English](vr.md) | [简体中文](vr_zh.md) · [Deployment setup](../README.md)

Run the onboard commands below from the deployment repository root. Download the released model and external weights into `policy/` before launching. The default model is `policy/depth_student.onnx`. Use `--policy-file` to select another model. [Download instructions](../policy/README.md)

The PICO headset and trackers send full-body or upper-body motion to the G1 through a ZMQ publisher. The publisher runs in the required GEAR-SONIC checkout; this repository runs the `depth_student.onnx` receiver and joint controller. Follow GEAR-SONIC's [VR setup](https://github.com/NVlabs/GR00T-WholeBodyControl/blob/main/docs/source/getting_started/vr_teleop_setup.md) for XRoboToolkit, headset pairing, and the PICO service.

## Start the sender and receiver

Download the planner model and wait for the RealSense depth stream before starting control. [Planner download](gamepad.md#download-the-planner-model)

Set the PICO app's **PC Service IP** to the sender address reachable from the headset. These commands default to running both processes on one machine. When using two machines, set `receiver_host` in terminal A to the onboard address and `sender_host` in terminal B to the sender address. The motion stream uses TCP 5556. Joint feedback for three-point teleoperation uses TCP 5557.

```bash
# Terminal A: publish PICO tracking from the GEAR-SONIC environment.
export GEAR_SONIC_ROOT=/path/to/GR00T-WholeBodyControl
cd "$GEAR_SONIC_ROOT"
source .venv_teleop/bin/activate
receiver_host=localhost
python gear_sonic/scripts/pico_manager_thread_server.py --manager --port 5556 \
  --zmq_feedback_host "$receiver_host"
```

```bash
# Terminal B: receive the stream and run the Depth Student policy.
sender_host=localhost
./run.sh real "$PWD/reference/examples" \
  --policy-file "$PWD/policy/depth_student.onnx" \
  --input-type zmq_manager --zmq-host "$sender_host" --zmq-port 5556 \
  --zmq-topic pose --planner-file "$PWD/planner/target_vel/V2/planner_sonic.onnx" \
  --output-type zmq --network-obs-logdir "$PWD/logs/network_obs"
```

## PICO controls and encoder modes

Calibrate while standing upright, with both feet together and arms in the headset's prescribed pose. In the PICO app select head and controller tracking, set Motion Tracker to **Full body**, and start sending data.

| PICO input | Controller state | ONNX encoder mode |
|---|---|---|
| **A+B+X+Y** | Start control and full-body calibration; enter planner | G1 (`0`) |
| **A+X** | Switch between planner and full-body `POSE` | SMPL (`2`) in `POSE` |
| **Left-stick press** | Enter upper-body `VR_3PT` from planner and calibrate wrists. Press again to return | Teleop (`1`) |
| **A+B+X+Y** again | Stop control | — |
| Deployment terminal **`O`** | Stop and exit | — |

`POSE` follows the full-body SMPL stream, including leg trackers. `VR_3PT` controls upper-body targets while the lower body follows its own motion reference. Align your body with the robot's current pose before switching modes. ZMQ topics include `pose` for motion, `command` for mode and start/stop events, and `planner` for planner commands.

The optional observation log records `proprio`, `encoder_obs`, and `depth` each control tick; its `encoder_mode` field distinguishes G1, teleoperation, and SMPL inputs. Logs stay under ignored `logs/`. The planner and [wireless remote](gamepad.md) use separate input paths.
