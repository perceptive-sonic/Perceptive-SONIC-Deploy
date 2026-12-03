# Perceptive SONIC Deploy

[English](README.md) | [简体中文](README_zh.md)

This directory contains the G1 onboard control path for the released Depth Student policy. ONNX stores its weights in the data file; keep both files together. The executable reads 50 Hz proprioception and motion reference inputs, captures RealSense depth, and sends 29 joint targets through Unitree SDK2.

The model accepts `proprio[1,930]`, `encoder_obs[1,1751]`, and `depth[1,10,18,32]`; it returns one 29-joint `action`. The depth pipeline resamples RealSense frames to 64×36, fills holes, applies a 3×3 Gaussian blur, crops to 18×32, and normalizes to `[0,1]`. Its default history reproduces the Depth Student policy's 25 Hz effective update cadence while the camera captures at 30 Hz.

Use `--depth-camera-fps`, `--depth-max`, or `--no-depth-isaaclab-lazy-25hz` to adjust the supported runtime settings.

## Prerequisites

Before starting deployment, confirm that the Unitree G1's Jetson Orin NX is running **JetPack 6.2**. If the device needs an upgrade, follow NVIDIA's [G1 JetPack 6 Flashing Guide](https://nvlabs.github.io/GR00T-WholeBodyControl/references/jetpack6.html) first. The deployment has also been verified with the JetPack 6.2.1 SDK packages, CUDA 12.6, and TensorRT 10.3.

```bash
cat /etc/nv_tegra_release
dpkg-query -W nvidia-jetpack cuda-toolkit-12-6 libnvinfer-dev
```

If the G1 already runs the matching Jetson Linux image and the JetPack SDK packages are missing, install them on the G1 with `sudo apt update` followed by `sudo apt-get install -y nvidia-jetpack`.

Run the commands below from this repository's root. For a standalone copy of the original deployment directory, use the root of that copy. Build on the robot with the platform libraries listed below. Isaac Lab and the training environment are unnecessary for deployment. The VR sender uses a separate GEAR-SONIC environment.

## Prepare policy files

Download the released ONNX and its external weights from Hugging Face. The resulting directory layout is shown below.

```text
deploy/
  run.sh
  policy/
    depth_student.onnx
    depth_student.onnx.data
  config/observation.yaml
  reference/generated/       # Converted CSV motion directories
```

Follow the download and checksum commands from the deployment repository root. [Policy files](policy/README.md)

`run.sh` defaults to `policy/depth_student.onnx` relative to its own location, even when launched from another working directory. To select another file, use `--policy-file /path/to/model.onnx` or `PERCEPTIVE_SONIC_ONNX`; the command-line option takes precedence. Keep `model.onnx.data` beside it. Git ignores local models and generated TensorRT engines.

## Build

Build on the G1 onboard computer or another machine with the corresponding CUDA toolkit, CMake 3.20 or newer, and a C++20 compiler. Install [Unitree SDK2](https://github.com/unitreerobotics/unitree_sdk2), [TensorRT](https://docs.nvidia.com/deeplearning/tensorrt/latest/installing-tensorrt/overview.html), librealsense2, OpenCV, Eigen3, ZLIB, ZeroMQ, and the cppzmq, msgpack, and nlohmann/json headers. The SDK2 checkout supplies its DDS libraries. This repository keeps those platform libraries external.

On Ubuntu 22.04, the development packages for Eigen3, ZLIB, ZeroMQ, cppzmq, msgpack, and nlohmann/json are `libeigen3-dev`, `zlib1g-dev`, `libzmq3-dev`, `cppzmq-dev`, `libmsgpack-dev`, and `nlohmann-json3-dev`. OpenCV must provide the `core`, `imgproc`, and `photo` modules. The tested D435i setup used librealsense 2.56.5 with the V4L2 backend and the G1's existing camera driver. For a local librealsense installation, add its install prefix to `CMAKE_PREFIX_PATH`. [RealSense Jetson installation guide](https://github.com/realsenseai/librealsense/blob/master/doc/installation_jetson.md)

```bash
# Configure the onboard executable using installed platform libraries.
cmake -S . -B build \
  -DUNITREE_SDK2_ROOT=/path/to/unitree_sdk2
```

```bash
# Build the Depth Student policy deployment executable.
cmake --build build -j
```

For a custom TensorRT installation, add `-DTensorRT_ROOT=/path/to/TensorRT` to the configure command. This project requires TensorRT 10.0 or newer. Use a fresh build directory if an earlier CMake cache points to a different JetPack installation. The launcher expects `build/perceptive_sonic_deploy`.

## Prepare a reference motion

The onboard reader consumes 50 Hz CSV motion references. Copy prepared motion directories into `reference/generated/` before moving `deploy/` to the robot, or pass their location to `run.sh`. Each motion has its own subdirectory containing files such as `joint_pos.csv`, `body_quat.csv`, and `metadata.txt`.

If you need to convert source motions, the [GEAR-SONIC](https://github.com/NVlabs/GR00T-WholeBodyControl) checkout includes the exporter and CSV writer. This preparation can run on another machine; only its CSV output is needed for reference playback on the robot. The source below can be a locally prepared G1 example or your own motion:

```bash
# Export a G1 motion to the onboard CSV layout.
export GEAR_SONIC_ROOT=/path/to/GR00T-WholeBodyControl
python "$GEAR_SONIC_ROOT/gear_sonic/data_process/export_motion_to_deploy.py" \
  /path/to/source_motion.pkl \
  --output-dir "$PWD/reference/generated" \
  --asset-root "$GEAR_SONIC_ROOT/gear_sonic/data/assets/robot_description/mjcf/" \
  --target-fps 50
```

## Run

Pass `real` to select the robot network interface with a `192.168.123.x` address automatically, or pass the interface name directly. The launcher loads the Depth Student policy ONNX, enables its depth camera, and applies [`config/observation.yaml`](config/observation.yaml). The robot must have a working RealSense depth stream before the policy starts.

For a first hardware run, secure the G1 on a fall-arrest support and clear the area. The executable starts its joint initialization before the operator presses **Start**.

The default command below uses the downloaded model pair. For a newly trained Student, export and verify it in the training environment, then pass its ONNX path with `--policy-file`, keeping its data file beside it:

```bash
# Run the Depth Student policy with keyboard motion selection.
./run.sh real "$PWD/reference/generated" \
  --input-type keyboard
```

```bash
# Use a verified Student export at another location.
./run.sh real "$PWD/reference/generated" \
  --policy-file /path/to/student-run/depth_student.onnx \
  --input-type keyboard
```

The optional `--input-type zmq` path accepts an external motion or teleoperation stream. The launcher forwards additional options to the onboard executable. When run from this directory, recorded logs go under `logs/` and remain outside Git.

## Optional planner model

Keyboard, remote-control, and PICO planner modes use NVIDIA's separate [GEAR-SONIC planner model](https://huggingface.co/nvidia/GEAR-SONIC/blob/main/planner_sonic.onnx). The Depth Student policy remains `policy/depth_student.onnx`; the planner supplies motion commands. Download the planner only if you use those modes:

```bash
# Download the optional planner model; this directory is ignored by Git.
pip install huggingface_hub
hf download nvidia/GEAR-SONIC planner_sonic.onnx --local-dir planner/target_vel/V2
```

For the verified Unitree wireless remote workflow, use the following command once the deployment is built and the two Student files, planner model, and at least one converted motion are in place.

```bash
./run.sh real "$PWD/reference/generated" \
  --input-type gamepad_manager \
  --planner-file "$PWD/planner/target_vel/V2/planner_sonic.onnx"
```

Wait for `[DepthCamera] READY` and `Init Done`. Center the sticks, then press **Start** to enable the planner. **A** clears the movement command and **Select** stops the program. [Gamepad controls](docs/gamepad.md)

Reference playback and VR pose tracking can run without the planner.

## Controls

- [Keyboard: reference playback and optional planner modes](docs/keyboard.md)
- [Unitree wireless remote: reference playback and optional planner modes](docs/gamepad.md)
- [PICO/VR: full-body and upper-body teleoperation](docs/vr.md)

Planner modes require a separate planner ONNX supplied with `--planner-file /path/to/planner.onnx`; the Depth Student policy ONNX remains the control policy. All three guides have Chinese counterparts.

## License

The [license file](LICENSE) covers source code under Apache 2.0 and model weights under the NVIDIA Open Model License. Unitree SDK2, TensorRT, and source motion data have separate licenses.
