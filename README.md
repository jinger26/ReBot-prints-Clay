# ReBot prints Clay

**Turning the Seeed Studio reBot Arm B601-RS into a clay 3D printer — open hardware & software documentation.**

Community documentation for setting up and using the **Seeed Studio reBot Arm B601-RS** (6 joints + gripper, RobStride motors, CAN bus), written during *Fabricademy — Week 11: Open Source Hardware*.

The repository is intended to serve as a living, open-source resource covering:

- Robotic arm hardware and software configuration
- Motion control and trajectory generation
- Clay extrusion mechanism
- Mechanical design and end-effector development
- 3D printable components and CAD files
- System integration and experimentation
- Troubleshooting and lessons learned

Through this project, we hope to make robotic ceramic fabrication more accessible, reproducible, and adaptable within the global Fab Lab and maker community.

> This is an unofficial, community project. The official source of truth is the [Seeed Studio wiki](https://wiki.seeedstudio.com/rebot_b601_rs_getting_started/) and the [reBot-DevArm repository](https://github.com/Seeed-Projects/reBot-DevArm).

<p align="center">
<img src="images/concept.svg" alt="Concept: a 6-DOF robotic arm with a motor-driven auger extruder printing a stoneware vase" width="520">
</p>

## Current status — arm modification

**As of 2026-11-24, 13:55 EST:** the printed clay extruder body (with side feed inlet and nozzle) is mounted on the reBot B601-RS wrist. Not yet tested with clay.

<p align="center">
<img src="images/status/arm-status-2026-11-24-1355.jpg" alt="reBot B601-RS (ARM3) with the printed clay extruder body mounted on the wrist, 2026-11-24 13:55 EST" width="480">
</p>

### 🥔 2026-11-24, ~16:20–17:01 EST — First extrusion works!

📍 Fab Hub Kendall, Cambridge, MA

We extruded **mashed potato** (a stand-in for clay) through the arm's extruder. Compressed air pushed it from a cartridge through the hose, and **motor 7 turned the auger** (`motor7_test.py --spin`, arm held still). Extruder: [Myles's CLAB flange + auger coupler](hardware/clab-extruder-flange/), SLS printed at Fab Hub Kendall. → [Mashed potato test write-up](docs/05-mashed-potato-test.md) · 🎥 [Video on YouTube](https://youtu.be/5tuex_aNPKw)

<p align="center">
<img src="images/mashpotato-test/PXL_20261124_215111917.jpg" alt="Mashed potato extruded from the hose and nozzle onto the print bed" width="320">
<img src="images/mashpotato-test/PXL_20261124_214040450.jpg" alt="The team after the first extrusion test" width="320">
</p>

### Progress — as of 2026-11-24, 16:18 EST

What we've done so far:

- ✅ **Mac set up and talking to the arm:** Miniforge + MotorBridge, PCAN-USB driver (PCBUSB). All 7 RobStride motors answer on the CAN bus.
- ✅ **Calibration:** zero calibration and motor parameters in MotorBridge Studio. Per-motor zero re-set after swapping arms.
- ✅ **Teleoperation** with the reBot Arm 102 leader arm in SenseCraft Robotics.
- ✅ **Motor 7 (auger drive) tests:** 90° turn, a full 360° revolution, and a **continuous 30 s spin at 7.5 RPM (≈ 3.9 turns)**, run from our own Python script. **We can now run auger spin tests.**
- ✅ **First extrusion (mashed potato)** through the auger, fed by compressed air ([write-up](docs/05-mashed-potato-test.md)).
- 🔜 Next: steady flow (air pressure + RPM), real clay, then moving the arm while extruding (`circle_test.py` + auger).

Scripts and how to run them: [software/](software/). Full status log: [docs/03-clay-extruder.md](docs/03-clay-extruder.md#status-log).

## Contents

| Doc | What's inside |
|---|---|
| [docs/01-getting-started.md](docs/01-getting-started.md) | Kit contents, safety, assembly overview, wiring, power, CAN setup |
| [docs/02-software.md](docs/02-software.md) | SenseCraft Robotics (no-code), MotorBridge, calibration, LeRobot, ROS 2 |
| [docs/03-clay-extruder.md](docs/03-clay-extruder.md) | Auger extruder end-effector: parts, coupler iterations, CAD review, open questions |
| [docs/04-troubleshooting.md](docs/04-troubleshooting.md) | Common problems and fixes |
| [docs/05-mashed-potato-test.md](docs/05-mashed-potato-test.md) | First extrusion test with mashed potato: setup, steps, results |
| [software/](software/) | Python scripts: motor 7 test, home, circle path test |
| [hardware/bom/](hardware/bom/) | Bill of materials for the extruder (Markdown, .xlsx, .csv) |
| [hardware/](hardware/) | Printable files: **[CLAB extruder flange + auger coupler](hardware/clab-extruder-flange/)** (current design, STL + STEP), early couplers, Seeed CAD |
| [images/](images/) | Build photos |

## At a glance

| | |
|---|---|
| Arm | reBot Arm B601-RS (RS = RobStride motor version; a Damiao "DM" version also exists) |
| Joints | 6-DOF arm + gripper → motors ID 1–7 |
| Bus | CAN, 1 Mbps, via USB-CAN (PCAN-compatible) adapter, SocketCAN `can0` on Linux |
| Power | 48 V / 12.5 A supply (XT30). Not included in every kit — check your SKU |
| Leader arm (teleop) | reBot Arm 102, USB-C serial, 12 V / 2 A |
| Software | SenseCraft Robotics (Win/macOS, no-code) · MotorBridge (Python) · LeRobot · ROS 2 Jazzy/Humble |
| Upstream hardware license | CERN-OHL-W-2.0 ([reBot-DevArm](https://github.com/Seeed-Projects/reBot-DevArm)) |

## Quick start (TL;DR)

```bash
# 1. Python env (Miniforge/conda)
conda create -y -n rebot python=3.12
conda activate rebot
pip install motorbridge

# 2. Bring up CAN (Linux, PCAN-USB)
sudo ip link set can0 down 2>/dev/null
sudo ip link set can0 type can bitrate 1000000
sudo ip link set can0 up

# 3. Check that all 7 motors answer
motorbridge-cli scan --vendor robstride --channel can0 --start-id 1 --end-id 7 --timeout-ms 300
```

Then zero-calibrate and write default parameters in [MotorBridge Studio](https://motorbridge.github.io/motorbridge-studio/) — see [docs/02-software.md](docs/02-software.md).

## Bill of Materials (BOM)

**[Preliminary BOM for the paste/clay extruder](hardware/bom/)**, 2026-11-27, compiled by Kim Ducharme: air circuit, paste circuit, auger, fasteners and clay, with suppliers, prices and status. Also as [.xlsx](hardware/bom/BOM-ReBot-Prints-Clay.xlsx) and [.csv](hardware/bom/BOM.csv).

About **$333** for the current design, on top of the arm itself. Watch out for NPT vs BSP threads: see the [thread notes](hardware/bom/README.md#thread-types-important).

## Upstream resources

- Seeed wiki — [Getting started](https://wiki.seeedstudio.com/rebot_b601_rs_getting_started/) · [LeRobot](https://wiki.seeedstudio.com/rebot_arm_b601_rs_lerobot/) · [ROS 2](https://wiki.seeedstudio.com/rebot_arm_b601_rs_ros2_integration/) · [SenseCraft Robotics](https://wiki.seeedstudio.com/sensecraft_robotics_rebot_arm_102_b601_rs/)
- Hardware, BOM, CAD — [Seeed-Projects/reBot-DevArm](https://github.com/Seeed-Projects/reBot-DevArm)
- ROS 2 — [reBotArmController_ROS2](https://github.com/Seeed-Projects/reBotArmController_ROS2) · Python SDK [reBotArm_control_py](https://github.com/Seeed-Projects/reBotArm_control_py)
- LeRobot — [Seeed fork](https://github.com/Seeed-Projects/lerobot) · [B601 robot plugin](https://github.com/Seeed-Projects/lerobot-robot-seeed-b601) · [Arm 102 teleop plugin](https://github.com/Seeed-Projects/lerobot-teleoperator-rebot-arm-102)

## Team

Built by a Fabricademy 2027 team:

- [Jinger Zeng](https://class.textile-academy.org/2027/jinger-zeng/)
- [Myles Lack-Zell](https://class.textile-academy.org/2027/myles-zell/)
- [Prapawit Intun Pam](https://gitlab.fabcloud.org/academany/fabricademy/2027/students/prapawit-pam)
- [Kim Ducharme](https://class.textile-academy.org/2026/kim-ducharme/)

## Contributing

Issues and pull requests are welcome — especially corrections from people running the arm on different OSes, and alternative end-effectors.

## License

Hardware files: [CERN-OHL-W-2.0](LICENSE-HARDWARE) · Docs & photos: [CC BY 4.0](LICENSE-DOCS). See [LICENSE](LICENSE). The reBot STEP file is © Seeed Studio, CERN-OHL-W-2.0.
