# Real Vehicle Datasets for SafePulse Validation

This document summarizes the specifications, sources, and licenses of the public driving and CAN datasets used for real-vehicle data validation and replay in the SafePulse embedded safety monitoring system.

---

## 1. Primary Dataset: comma2k19 (comma.ai)

- **Dataset Name**: `comma2k19` (Highway 280 Real-Vehicle Driving & CAN Dataset)
- **Provider / Copyright**: comma.ai Inc.
- **Source (URLs)**:
  - Repository: https://github.com/commaai/comma2k19
  - Paper: [comma2k19: a dataset of highway driving (arXiv:1812.05752)](https://arxiv.org/abs/1812.05752)
  - Processed CAN Segment: `Example_1/b0c9d2329ad1606b|2018-08-02--08-34-47/40/processed_log/CAN/`
- **License**: **MIT License** (Permits commercial use, redistribution, research, and modification)
- **Dataset Characteristics**:
  - Real Vehicle: Toyota RAV4 2017
  - Driving Environment: California I-280 highway real-vehicle driving
  - CAN Signal Specifications:
    - `steering_angle` (deg / 100 Hz): 4,974 samples
    - `speed` / `wheel_speed` (m/s / 100 Hz): 4,974 samples
    - `raw_can` (raw CAN traffic): 135,468 frames, 165 CAN IDs
  - SafePulse Signal Mapping & Provenance Policy:
    - **Direct Sensor Measurements**: Steering angle (`steering_angle`) and vehicle speed (`speed`) are directly recorded from the Toyota RAV4 CAN bus. (Steering and speed are real measured signals; brake and throttle are derived from speed.)
    - **Derived / Computed Signals**: Brake pressure (`SENSOR_TYPE_BRAKE`) and throttle (`SENSOR_TYPE_THROTTLE`) are computed from the speed derivative (deceleration) and speed conversion formulas.
    - `steering_angle` -> `SENSOR_TYPE_STEERING` (ID: 0x01, Range: -45.0 deg to +45.0 deg, directly measured)
    - `speed` (m/s -> km/h conversion) -> `SENSOR_TYPE_THROTTLE` / powertrain speed (ID: 0x03, Range: 0 to 200 km/h, derived from speed)
    - Deceleration (hard braking) -> `SENSOR_TYPE_BRAKE` (ID: 0x02, Range: 0 to 100%, derived from speed derivative)

---

## 2. Secondary Dataset: OpenXC Vehicle Traces (Ford Motor Company)

- **Dataset Name**: `OpenXC Vehicle Trace Data`
- **Provider / Copyright**: Ford Motor Company
- **Source (URLs)**:
  - Repository: https://github.com/openxc/openxc-python
  - Specification: https://github.com/openxc/openxc-message-format
  - Sample Trace: `tests/trace.json`
- **License**: **BSD 3-Clause License** (Permits redistribution and research use)
- **Dataset Characteristics**:
  - Format: Newline-delimited JSON (NDJSON)
  - Signal Specifications:
    - `steering_wheel_angle`
    - `vehicle_speed`
    - `accelerator_pedal_position`
    - `torque_at_transmission`
    - `engine_speed`

---

## 3. Raw Dataset Management Policy

1. **No Raw Binaries in Git**: Large binary and raw driving log files (`.npy`, `.json`, `.bz2`, `.hevc`) are never committed to Git and are excluded via `_work/datasets/` in `.gitignore`.
2. **Automated Download**: Developers can reproducibly download the original datasets at any time using `tools/fetch_dataset.ps1` or `tools/fetch_dataset.sh`.
3. **Deterministic Conversion**: Collected data is converted via `host/replay/can_replay.py` into 64-byte AUTOSAR E2E packets synchronized for `/dev/safepulse` and safely injected into the QNX microkernel.
