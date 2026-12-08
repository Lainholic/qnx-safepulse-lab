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
| **Total Injected / Inspected Frames** | **39,668 TX / 39,668 RX** | >= 30,000 frames & TX == RX | **PASS** |
| **1:1 Sequence Match (TX == RX)** | **39,668 / 39,668 (EQUAL)** | 100% 1:1 match | **PASS** |
| **False Positives (Normal Driving)** | **0** | 0 (Zero-FP) | **PASS** |
| **Detected Anomalies** | **4** (all 4 injected faults) | 4/4 immediate capture | **PASS** |
| **Average Inspection Latency** | **1.598 ms** | <= 5.0 ms | **PASS** |
| **P99 Latency** | **3.114 ms** | <= 10.0 ms | **PASS** |
| **Max Measured Latency** | **15.661 ms** | <= 50.0 ms | **PASS** |

---

## 2. 4-Fault Cross-Verification Matrix (Real-Vehicle Replay)

Four critical faults were dynamically injected during the real-vehicle CAN replay, with detection/recovery latency measured via an independent Host Monotonic Clock.

| Fault Type | Injection Time | Detected Violation Code / Kernel Response | Latency (Host Clock) | Status |
|---|---|---|---|---|
| **1. Bitflip (AUTOSAR CRC-32)** | T=120s | `VIOLATION_CRC_CORRUPTED (0x1004)` -> Score=0 | **3.03 ms** | **PASS** |
| **2. Counter Skip (Alive Skip)** | T=240s | `VIOLATION_E2E_SEQ_LOSS (0x1007)` -> Score=60 | **2.21 ms** | **PASS** |
| **3. Bus Silence (Starvation)** | T=360s | Bus Silence -> `EMERGENCY_STOP(3)` | **63.19 ms** | **PASS** |
| **4. Driver Crash (SIGSEGV)** | T=480s | Watcher Respawn -> First packet from new process | **62.44 ms** | **PASS** |

---

## 3. Snapshot of Detected Anomalies

Below are the raw recorded measurements and timestamps captured during the real-vehicle CAN replay.

### Sample 1: AUTOSAR_CRC32_BITFLIP (0x1004)
- **Timestamp**: T=13800.59s
- **Measured Values & Kernel State**: `Sensor=1, Angle=-0.00 deg, Score=0.0, FSM=3`
- **Detection Latency**: `3.03 ms`

### Sample 2: ALIVE_COUNTER_SKIP (0x1007)
- **Timestamp**: T=13920.59s
- **Measured Values & Kernel State**: `Sensor=3, Score=60.0, FSM=1`
- **Detection Latency**: `2.21 ms`

### Sample 3: BUS_SILENCE_STARVATION (FSM EMERGENCY_STOP)
- **Timestamp**: T=14040.65s
- **Measured Values & Kernel State**: `Bus silence, Kernel FSM=3`
- **Detection Latency**: `63.19 ms`

### Sample 4: RESMGR_KERNEL_SIGSEGV (Self-Healing Watcher Respawn)
- **Timestamp**: T=14160.65s
- **Measured Values & Kernel State**: `New process respawned, Epoch 0 -> 1, RxSeq=31829`
- **Recovery Latency**: `62.44 ms`

---

## 4. Conclusion & Verdict

- **Overall Result**: **ALL GATES PASS (100%)**
- **Normal Driving Stability**: After applying the `dt < 1ms` duplicate/jitter frame filter, **0 false positives** were recorded across the full soak run.
- **Self-Healing Verification**: Following `SIGSEGV`, the first packet from the newly respawned process (incremented epoch) was received in **62.44 ms**.
