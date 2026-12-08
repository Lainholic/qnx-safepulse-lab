# Real-Vehicle Data Soak & Safety Verification Report

- **Date**: 2026-11-11
- **Driving Dataset**: comma2k19 (Toyota RAV4 2017 Highway 280 Real-Vehicle CAN Logging)
- **License**: MIT License (comma.ai Inc.)
- **Target OS / Kernel**: BlackBerry QNX 8.0 SDP Microkernel (x86_64 Virtualized)
- **Duration**: 602.00 s (10.03 min)
- **Data Provenance**: Steering and speed are directly measured from the Toyota RAV4 CAN bus; brake and throttle are derived from speed and speed deceleration.

---

## 1. Empirical Summary

| Metric | Measured | Target | Status |
|---|---|---|---|
| **Total Injected / Inspected Frames** | **48,675 TX / 48,675 RX** | >= 30,000 frames & TX == RX | **PASS** |
| **1:1 Sequence Match (TX == RX)** | **48,675 / 48,675 (EQUAL)** | 100% 1:1 match | **PASS** |
| **False Positives (Normal Driving)** | **39** | 0 (Zero-FP) | **FAIL** |
| **Detected Anomalies** | **4** (all 4 injected faults) | 4/4 immediate capture | **PASS** |
| **Average Inspection Latency** | **1.844 ms** | <= 5.0 ms | **PASS** |
| **P99 Latency** | **3.659 ms** | <= 10.0 ms | **PASS** |
| **Max Measured Latency** | **129.021 ms** | <= 50.0 ms | **FAIL** |

---

## 2. 4-Fault Cross-Verification Matrix (Real-Vehicle Replay)

Four critical faults were dynamically injected during the real-vehicle CAN replay, with detection/recovery latency measured via an independent Host Monotonic Clock.

| Fault Type | Injection Time | Detected Violation Code / Kernel Response | Latency (Host Clock) | Status |
|---|---|---|---|---|
| **1. Bitflip (AUTOSAR CRC-32)** | T=120s | `VIOLATION_CRC_CORRUPTED (0x1004)` -> Score=0 | **2.63 ms** | **PASS** |
| **2. Counter Skip (Alive Skip)** | T=240s | `VIOLATION_E2E_SEQ_LOSS (0x1007)` -> Score=60 | **2.67 ms** | **PASS** |
| **3. Bus Silence (Starvation)** | T=360s | Bus Silence -> `EMERGENCY_STOP(3)` | **77.05 ms** | **PASS** |
| **4. Driver Crash (SIGSEGV)** | T=480s | Watcher Respawn -> First packet from new process | **57.78 ms** | **PASS** |

---

## 3. Snapshot of Detected Anomalies

Below are the raw recorded measurements and timestamps captured during the real-vehicle CAN replay.

### Sample 1: AUTOSAR_CRC32_BITFLIP (0x1004)
- **Timestamp**: T=47673.03s
- **Measured Values & Kernel State**: `Sensor=1, Angle=-0.00 deg, Score=0.0, FSM=3`
- **Detection Latency**: `2.63 ms`

### Sample 2: ALIVE_COUNTER_SKIP (0x1007)
- **Timestamp**: T=47793.02s
- **Measured Values & Kernel State**: `Sensor=3, Score=60.0, FSM=1`
- **Detection Latency**: `2.67 ms`

### Sample 3: BUS_SILENCE_STARVATION (FSM EMERGENCY_STOP)
- **Timestamp**: T=47913.10s
- **Measured Values & Kernel State**: `Bus silence, Kernel FSM=3`
- **Detection Latency**: `77.05 ms`

### Sample 4: RESMGR_KERNEL_SIGSEGV (Self-Healing Watcher Respawn)
- **Timestamp**: T=48033.08s
- **Measured Values & Kernel State**: `New process respawned, Epoch 0 -> 1, RxSeq=34465`
- **Recovery Latency**: `57.78 ms`

---

## 4. Conclusion & Verdict

- **Overall Result**: **FAILED REQUIREMENTS**
- **Normal Driving Stability**: After applying the `dt < 1ms` duplicate/jitter frame filter, **39 false positives** occurred in this run.
- **Self-Healing Verification**: Following `SIGSEGV`, the first packet from the newly respawned process (incremented epoch) was received in **57.78 ms**.

### Result Clarification
The boilerplate 60,000-frame reference in earlier templates does not apply here; actual TX count for this run was 48,675 frames. Recovery epoch reception was verified, while shared-memory zero-loss retention was not directly measured in this specific run.
