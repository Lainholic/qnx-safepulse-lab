# BlackBerry QNX SafePulse Lab
### Real-Time Microkernel Safety Linter, SDK & Self-Healing Telemetry Suite

> **SafePulse Executive Summary**:
> 1. **Ultra-Low Latency Inline Safety Linter & SDK**: Operates inside the BlackBerry QNX 8.0 microkernel at ~1 µs (median) per packet, providing an ISO 26262 ASIL-D reference rule engine, SafePulse Enhanced E2E validation library (`libsafepulse.a`), and host developer CLI (`safepulse-cli`).
> 2. **Empirically Verified on Real-World CAN Data**: Validated over a 10-minute continuous highway soak using the comma2k19 (Toyota RAV4) dataset, capturing 100% of injected anomalies with zero false positives under strict latency requirements ([`_reports/real_data_report_2026-11-11.md`](_reports/real_data_report_2026-11-11.md)).
> 3. **10-Minute Quickstart & Self-Healing Microkernel HA**: Includes an end-to-end developer guide to build and run examples within 10 minutes ([Quickstart Guide](docs/quickstart.md)), featuring an auto-recovering high-availability watcher (measured ~40.5 ms recovery on QNX 8.0 virtualized prototype).

> **BlackBerry QNX Global Hackathon 2026 Entry**  
> **Target OS**: BlackBerry QNX Neutrino RTOS 8.0 (Microkernel x86_64) on QEMU 11.1.0  
> **Developer SDK & Quickstart**: [docs/quickstart.md](docs/quickstart.md) | [docs/datasets.md](docs/datasets.md)  
> **Real-Vehicle CAN Benchmark (comma2k19)**:
> - **Ingested Frames**: **39,668 TX / 39,668 RX (1:1 Seq Match EQUAL)** (10-Minute Continuous Real-World CAN Soak)
> - **False Positive Rate**: **0 (PASS)** | **Latency**: **1.598 ms Mean / 3.114 ms P99 / 15.661 ms Max** (Target `<= 50.0 ms`)
> - **Fault Trapping Rate**: **4/4 (100.0%)** (AUTOSAR CRC: 3.03 ms, Alive Skip: 2.21 ms, Starvation: 63.19 ms, SIGSEGV: 62.44 ms)
> - **Detailed Report & Run Logs**: [`_reports/real_data_report_2026-11-11.md`](_reports/real_data_report_2026-11-11.md) | [`_reports/real_data_soak_run.log`](_reports/real_data_soak_run.log) | [`_reports/sdk_examples_run.log`](_reports/sdk_examples_run.log)
>
> **Empirical Benchmarks & Architecture (QNX 8.0 SDP)**:
> - **Linter benchmark (`benchmark_wcet`, 100,000 frames in a tight loop inside QNX)**: **0.97 µs** (p50) / **1.05 µs** (Mean) / **1.28 µs** (p99). This is not a worst-case bound: the single slowest sample in 21 local QEMU runs ranged from 270 µs to 3.8 ms. The live packet path is measured separately (see [Safety Timing](#safety-timing-card)).
> - **Heap Growth**: **0 bytes (Deterministic Zero-Leak)** across 100,000+ burst frames
> - **Multi-Fault 50-Crash Marathon (`--secpol=secure`, baseline `73a0d3b`)**: **50/50 Recovered (100.0%)** across 4 signal domains (SIGSEGV 13/13, SIGFPE 13/13, SIGABRT 12/12, SIGILL 12/12), **47.8 ms Best / 74.7 ms Mean / 77.4 ms Median (p50) / 94.6 ms p95 / 107.6 ms Max Recovery** (data-loss rate is not measured by `test_chaos_marathon.py`; single-crash E2E gate retained `622` historical packets in 2 MB SHM with `0` dropped; [`_reports/chaos_marathon_report_2026-11-11_v2.md`](_reports/chaos_marathon_report_2026-11-11_v2.md) holds the earlier pre-secpol baseline)
> - **Two-Tier Starvation Watchdog & Profile Scaling**: Global bus watchdog (**50 ms** Passenger / **100 ms** Truck) plus independent per-ECU watchdogs (**BRAKE 100 ms / STEERING 120 ms / THROTTLE 200 ms**, scaled by active profile, armed at `channel_rx_count >= 2`; baseline 50 ms 10-min soak had **0 false positives** in [`_reports/starvation_soak_report_2026-11-11.md`](_reports/starvation_soak_report_2026-11-11.md))
> - **Dynamic Rule Hot-Reload**: Runtime `PASSENGER` (`rules.json`) ↔ `TRUCK` (`examples/custom_rules/truck_rules.yaml`) switching via `DCMD_SAFEPULSE_LOAD_PROFILE` / `DCMD_SAFEPULSE_LOAD_RULES` (`SAFEPULSE_UID_BRIDGE`-restricted under `--secpol=secure`)
> - **QNX Native `_IO_NOTIFY` & `slog2`**: Event-driven `iofunc_notify` / `ionotify`wakeup replacing 5 ms bridge polling, plus `slog2` (`slogger_t`) logging across `resmgr`, `watcher`, and `bridge`
> - **Anti-Rollover Slew-Rate Limiting & E-STOP Braking**: **250 deg/s Ramped Steering**, **100%/s Throttle**, **25.0 km/h/s E-STOP braking deceleration** with `0 km/h` Reset interlock
> - **Microkernel Scheduling**: Configures **SCHED_SPORADIC (Pri 50/15, 3ms/10ms)** with **SCHED_FIFO (Pri 50)** fallback + `DCMD_SAFEPULSE_SYNC_EDGE`
> - **Verification Status**: `73a0d3b` passed **12/12 Automated E2E Gates** ([`_reports/final_evaluation_report_2026-11-11.md`](_reports/final_evaluation_report_2026-11-11.md)); live QEMU runtime re-verification after `4ee966b` + per-ECU/profile/`_IO_NOTIFY`/`slog2` upgrades is **pending (`[UNVERIFIED — Pending]`)**
> - **Official Video Demonstration (YouTube)**: [https://youtu.be/00Ga395L078](https://youtu.be/00Ga395L078) (1m 31s, 1080p, Official English Narration)

---

## 1. Executive Summary

In automotive safety-critical systems (ISO 26262 ASIL-D targeted, drive-by-wire), an unhandled sensor discrepancy, out-of-bounds steering jerk, or process crash can lead to severe failure.

**QNX SafePulse Lab** leverages the architectural capabilities of the **BlackBerry QNX Neutrino RTOS 8.0 Microkernel**:
1. **Deterministic Microsecond Inline Linter & Dynamic Profiles**: Inspects every binary telemetry frame (about **1 µs** median, p99 under 2 µs in the isolated benchmark; the live per-second worst case on QEMU is tens to hundreds of µs, see [Safety Timing](#safety-timing-card)) directly inside `/dev/safepulse` using a shared JSON/YAML rule parser (`guest/linter/linter_engine.c`) with jitter-safe deadline tolerances (`80/80/100/80 ms`) and runtime `DCMD_SAFEPULSE_LOAD_PROFILE` / `DCMD_SAFEPULSE_LOAD_RULES` hot-reload.
2. **ISO 26262 ASIL-D Targeted Safety Rules & SafePulse Enhanced E2E**: Bounds checking, angular jerk limit, periodic deadline monitoring, software CRC-32 (`0xEDB88320`) frame integrity, multi-sensor plausibility analysis, and **live inline SafePulse Enhanced E2E verification (`autosar_e2e_protect_verify`)** enforcing AUTOSAR-inspired CRC-32 (`0xF4ACFB13`), 16-bit Data ID anti-masquerade, and 4-bit modulo-16 rolling counter checks (catching 1-bit flips `0x1004`, counter jumps `0x1007`, and repeated counters `0x1006`) directly on the `/dev/safepulse` packet path.
3. **High-Availability Self-Healing (`posix_spawn` Watcher)**: When a severe memory or arithmetic fault (`SIGSEGV`, `SIGFPE`, `SIGABRT`, `SIGILL`) is induced in the resource manager, the custom `posix_spawn`-based **SafePulse Watcher** supervisor respawns the driver (measured **47.8 ms best / 74.7 ms mean / 77.4 ms median / 94.6 ms p95 / 107.6 ms max** across the `--secpol=secure` `73a0d3b` 50-crash marathon and **62.5 ms** host E2E recovery / **36.395 ms** watcher respawn in the single-crash E2E gate), preserving historical flight packets (622 retained, 0 dropped in the E2E gate) and seqlock + 64-bit timestamp CRC-protected FSM safe state in persistent kernel POSIX Shared Memory (`/safepulse_ringbuf`).
4. **Two-Tier Kernel Watchdog, Event Notification & Hardened Guards**: `safepulse_resmgr` arms a **10 ms `dispatch_timeout` watchdog tick** monitoring both the global starvation limit (`50 ms` Passenger / `100 ms` Truck) and **independent per-ECU channel watchdogs (`BRAKE 100 ms / STEERING 120 ms / THROTTLE 200 ms`)**, signals waiters cleanly via QNX **`_IO_NOTIFY` (`iofunc_notify_trigger`)**, logs safety lifecycle events via **`slog2`**, rejects `NaN`/`Inf` payloads without poisoning jerk history, clamps duplicate/backwards-timestamp slew calls, and signals virtual ECUs natively via `/proc` + `kill()`.
5. **Host 3D Digital Twin, Fault Injector & Profile Switch**: A web cockpit streaming live telemetry, supporting single-click fault injection (including **All-ECU Silence (`Chaos 11`)**, **Steer ECU Freeze (`Chaos 16`)**, and **`PASSENGER` / `TRUCK YAML` live profile toggle (`Chaos 17`)**), authoritative QNX kernel **ASIL-D Safe State FSM badge** and **Real-Time Scheduler badge** populated from `reserved[8..11]`, and `0 km/h` Reset interlock enforcement.
6. **Power-On Built-In Self-Test (BIST / POST)**: 10-stage pre-operational invariant suite verifying linter rules, software CRC-32 calculation, SafePulse Enhanced E2E (normal/bitflip/skip/repeat), dual-rail shadow registers, IEEE-754 NaN traps, and FSM latching before `/dev/safepulse` is exposed.
7. **Blackbox Flight Recorder Scrubber**: Rolling historical buffer allowing engineers to pause and scrub backward frame-by-frame to inspect pre-fault dynamics.

---

## 2. System Architecture

```mermaid
flowchart TB
    subgraph Host["Host Operating System (Windows / Linux)"]
        UI["3D Vehicle Digital Twin & Dashboard (Three.js / Port 8765)"]
        PyBridge["Telemetry Bridge & HTTP Server (host/bridge/qnx_bridge.py)"]
        Harness["Autonomous E2E Verification Harness (host/test_comprehensive_e2e.py)"]
        
        UI <-->|HTTP / JSON Stream| PyBridge
        Harness -->|TCP 9876 Raw Sockets| PyBridge
    end

    subgraph QEMU["QEMU Virtualization Layer"]
        PortFwd["VirtIO Port Forwarding (127.0.0.1:9876 <-> Guest:9876)"]
    end

    subgraph QNX["BlackBerry QNX Neutrino RTOS 8.0"]
        direction TB
        subgraph SafePulse["SafePulse Suite (Native C / Zero-Dependency)"]
            DevNode["/dev/safepulse (Microkernel Resource Manager)"]
            RingBuf["2MB Zero-Copy Ringbuffer (POSIX SHM: /safepulse_ringbuf)"]
            Linter["Deterministic Safety Linter Engine (linter_engine.c)"]
            Watcher["SafePulse Watcher Daemon (posix_spawn Supervisor)"]
            Bridge["SafePulse Guest Bridge (VirtIO TCP 9876 Streamer)"]
        end

        Watcher -->|Supervises & Respawns via posix_spawn| DevNode
        DevNode -->|Inline Verification| Linter
        DevNode -->|Atomic Push| RingBuf
        Bridge -->|Non-blocking Read| RingBuf
        Bridge <==>|Bi-directional VirtIO Socket| PortFwd
    end

    PyBridge <==>|64-Byte Wire Protocol| PortFwd
```

---

## 3. Empirical Verification Matrix (12/12 PASS)

All assertions are verified autonomously via [`host/test_comprehensive_e2e.py`](host/test_comprehensive_e2e.py):

| Test Case | Safety Requirement | Measured Metric | Status |
|:---|:---|:---:|:---:|
| **QNX TCP Bridge Socket Connection** | VirtIO Network Transport | Connect on `127.0.0.1:9876` | **PASS** |
| **Baseline 50Hz Telemetry Integrity** | Periodic Transmission | 10/10 frames, Score=100.0, 0 Violations | **PASS** |
| **Authoritative Kernel FSM & Scheduler** | Live QNX Kernel State Export | `FSM=NORMAL(0)`, `SCHED_SPORADIC(4)`, `Pri=50` | **PASS** |
| **Rule 1: Physical Out-of-Bounds Detection** | Steering Limit (`±540.0°`) | Detected `0x1001` at `850.0°` (clamped to `180.0°`) | **PASS** |
| **Rule 3: Deterministic Deadline Miss** | Period Watchdog (`< 80ms`) | Detected `0x1003` at `120ms` timestamp jump | **PASS** |
| **Rule 4: AUTOSAR E2E CRC-32 Bitflip** | Live `autosar_e2e_protect_verify()` | Detected `0x1004` 1-bit flip, `FSM=EMERGENCY_STOP(3)` | **PASS** |
| **AUTOSAR E2E Alive Counter Jump** | Modulo-16 Sequence Loss | Detected `0x1007` (`VIOLATION_E2E_SEQ_LOSS`) | **PASS** |
| **AUTOSAR E2E Alive Counter Repeat** | Modulo-16 Replay / Freeze | Detected `0x1006` (`VIOLATION_E2E_REPEATED`) | **PASS** |
| **Rule 5: Multi-Metric Plausibility** | Redundant Sensor Logic | Detected `0x1005` (95% throttle @ 0 km/h) | **PASS** |
| **FSM Starvation Watchdog (50ms)** | `STARVATION_LIMIT_NS` (`50ms`) | Bus silence `>= 50ms` latched `EMERGENCY_STOP(3)` | **PASS** |
| **Self-Healing Watcher: Respawn & Recovery** | High-Availability Recovery | **62.5 ms** epoch-verified E2E driver resurrection | **PASS** |
| **Post-Recovery Stream Continuity** | Zero Data Loss Guarantee | 5/5 frames resumed seamlessly in SHM | **PASS** |

---

## 3.1 Live QNX Checks in the Dashboard

These four features run against the live QEMU guest. Every number they show is measured inside QNX and sent to the host; nothing is simulated on the host. Numbers below are from one run on 2026-11-13 (`run_safepulse.py --no-browser`, headless Chromium at 1440x900) unless noted.

### Guided judge run

The first button in the fault injector, **Guided judge run**, runs six checks in a row and marks each one PASS or FAIL from the live telemetry:

1. **Normal drive**: FSM `NORMAL` and the vehicle moving.
2. **Alive counter skip (`0x1007`)**: `DEGRADED`, then `LIMP_HOME` with speed held at 30 km/h for 4 s, then Reset back to `NORMAL`.
3. **CRC-32 bitflip (`0x1004`)**: `EMERGENCY_STOP`, QNX brakes the vehicle to 0 km/h, then Reset back to `NORMAL`.
4. **Resource manager crash (SIGSEGV, `0x1009`)**: the watcher respawns `/dev/safepulse` and the recovery counter goes up.
5. **Rogue process attack**: write open, stats reset and SIGKILL are all refused.
6. **CPU overload (5 s)**: `/dev/safepulse` keeps inspecting packets with no violations.

Result: **6 of 6 passed in 15 s**. Step 3 braked from 29 km/h to 0 in 1.1 s. Step 6 inspected 726 packets with a longest sensor gap of 21.0 ms against the 50 ms watchdog and 0 violations.

### CPU overload attack

**CPU overload attack (5 s)** asks the guest bridge to start one QM thread per CPU (2 on the `-smp 2` image) at `SCHED_RR` priority 8, below the bridge (10), the ECUs (19–22) and `/dev/safepulse` (50). The threads do floating-point work for 5 s. The result shows how much work the QM threads did, which proves they ran, and what `/dev/safepulse` did at the same time: packets inspected, slowest inspection, longest sensor gap, violations and FSM state. The load is CPU only. A memory-thrash thread was left out because it stalls the whole QEMU process on the Windows host, which is an emulator effect rather than QNX scheduling.

| Run (2026-11-13) | QM work units | Packets inspected | Slowest inspection | Longest sensor gap | Violations | FSM |
|:---|---:|---:|---:|---:|---:|:---|
| Guided run, step 6 | 19,775 | 726 | 196.5 µs | 21.0 ms | 0 | `NORMAL` |
| Earlier guided run, step 6 | 20,084 | 710 | 721.4 µs | 16.9 ms | 0 | `NORMAL` |

### QNX Scheduler (live /proc)

Once a second the bridge walks `/proc` and reads each process it is allowed to query through `/proc/<pid>/ctl` (`DCMD_PROC_INFO`, `DCMD_PROC_TIDSTATUS`): thread count, highest and lowest thread priority with their policies, kernel state, and CPU time. The host turns the change in CPU time into a CPU %. The security policy only lets the bridge query its own UID (422), so the table lists the bridge and the three ECUs. `safepulse_resmgr` runs under UID 421, so its priority (50, `SCHED_SPORADIC`) comes from `DCMD_SAFEPULSE_GET_STATS` and is shown in the header badge.

Rows seen in the 2026-11-13 run: `ecu_braking` 22 FIFO, `ecu_steering` 21 FIFO, `ecu_powertrain` 19 FIFO, `safepulse_bridge` 10 RR.

### Safety Timing card

`/dev/safepulse` keeps two maxima on its packet path:

- **Longest sensor gap**: the longest time between two sensor packets, on the same monotonic clock the 50 ms starvation watchdog uses.
- **Slowest inspection**: `ClockCycles()` from just after the packet is copied in to just after the ring-buffer push. This covers the linter rules, the AUTOSAR E2E check, the FSM update and the push. It is wall-clock time inside the guest, so it also includes any time the thread was preempted or the QEMU vCPU was not running.

Once a second the bridge reads both values with `DCMD_SAFEPULSE_GET_STATS`, resets them and sends the window to the host. The card shows the last second and the worst of the last 30 s. During the overload run the maxima are kept for the whole 5 s.

The 2026-11-13 run produced 25 one-second windows, covering idle driving and the guided run. In normal windows the sensor gap was 16–23 ms. The worst was 32.5 ms, in the window that contained the SIGSEGV respawn. The slowest inspection per window had a median of 80.8 µs and a maximum of 299.1 µs. These live figures are far above the 1 µs benchmark median because they are per-second worst cases on the full packet path under QEMU, not the median of the linter call alone.

---

## 4. 64-Byte Deterministic Wire Protocol

Fixed-size struct packed to 64 bytes (`#pragma pack(push, 1)`):

```c
typedef struct {
    uint32_t magic;           /* 0x00: 0x53504C53 ("SPLS") */
    uint32_t seq_num;         /* 0x04: Monotonic sequence counter */
    uint64_t timestamp_ns;    /* 0x08: High-precision monotonic nanoseconds */
    uint32_t task_id;         /* 0x10: Emitting QNX Task / PID */
    uint16_t sensor_type;     /* 0x14: 1=Steering, 2=Brake, 3=Throttle, 4=IMU */
    uint16_t status_flags;    /* 0x16: Health flags + starved ECU bits 4..5 + viol bits 8..15 */
    double   val_primary;     /* 0x18: Primary metric (e.g. angle deg, %) */
    double   val_secondary;   /* 0x20: Secondary metric (e.g. rate, speed) */
    float    safety_score;    /* 0x28: Evaluated Safety Index (0.0 ~ 100.0) */
    uint32_t violation_code;  /* 0x2C: Detected violation enum */
    uint8_t  reserved[12];    /* 0x30: E2E metadata [0..7] + kernel FSM/sched [8..11] */
    uint32_t crc32;           /* 0x3C: Software CRC-32 of bytes 0x00..0x3B */
} safepulse_packet_t;
```

See [`specs/protocol_v1.md`](specs/protocol_v1.md) for the full 64-byte multiplexed `ROGUE`/`LOAD`/`PROC`/`TIME` control frames and 16-byte `chaos_command_t` (`Chaos 0..17`).

---

## 5. How to Build & Run

### Prerequisites & Environment
- **BlackBerry QNX SDP 8.0** (default path `C:\qnx800` or `$QNX_SDP`, toolchain `qcc -Vgcc_ntox86_64`)
- **QEMU 11.1.0** (`qemu-system-x86_64`, default path `C:\Program Files\qemu` or `$QEMU_DIR`)
- **Python 3.10+** with **NumPy** (required by the dashboard's REAL CAN REPLAY); full live-demo walkthrough: [`docs/codelab.md`](docs/codelab.md)

### Step 1: Build All 12 QNX Native Binaries
Activate the QNX SDP 8.0 environment and run `guest/build.bat` (Windows) or `make -C guest` (Linux/macOS):
```cmd
call C:\qnx800\qnxsdp-env.bat
guest\build.bat
```
*(Or via Make: `cd guest && make all`)*  
This compiles `safepulse_resmgr`, `safepulse_watcher`, `safepulse_bridge`, the 3 virtual ECUs (`ecu_steering`, `ecu_braking`, `ecu_powertrain`), and all 6 verification/benchmark binaries (`test_linter_qnx`, `test_resmgr_client`, `test_stress_1000hz`, `test_autosar_e2e`, `test_durability_1m`, `benchmark_wcet`, `test_ffi_isolation`) using `qcc -Vgcc_ntox86_64`.

### Step 2: Generate the QNX Boot Image (`ifs.bin` & `disk-qemu.vmdk`)
```cmd
cd guest\qemu_vm
mkqnximage --type=qemu --secpol=secure --usb=no --policy=../secpol/safepulse.secpol --clean --force
cd ..\..
```
> **Note on Credentials & Keys**: Files under `guest/qemu_vm/local/misc_files/` (`qtd_private_key.pem`, `qtd_public_key.pem`, `ssh_host_*`, `shadow`) and `guest/qemu_vm/local/ssh-ident` are **automatically generated by `mkqnximage`** during image creation and are excluded from Git tracking via `.gitignore`.

### Security policy

The QEMU image starts each SafePulse service with a QNX security type. The resource manager and watcher use separate UIDs; the bridge and ECUs share a UID but have separate types. The device permits only its owner and group to open it, and the resource manager checks QNX-supplied client credentials before granting write access. The reader can query statistics without write access. The shared-memory ring buffer is owner-only. The bridge has process-query access limited to the shared bridge/ECU UID for the pause/resume demonstration; it does not receive cross-user SIGKILL permission.

To reproduce the live check, build the secure image above, run `python run_safepulse.py`, and click **Rogue process attack** in the dashboard. The button starts the untrusted guest process and displays its actual results. A policy-on console run is recorded in [`_reports/secpol_demo_on_final.log`](_reports/secpol_demo_on_final.log):

```text
open for fake telemetry: failed (errno=13, Permission denied)
reset stats devctl: failed (errno=1, Operation not permitted)
SIGKILL resmgr: failed (errno=1, Operation not permitted)
```

The first two denials are made by the SafePulse resource manager using QNX client credentials and open-mode checks. The SIGKILL denial is made by the QNX process manager. This isolates the demonstrated untrusted process; the bridge and ECU identities are trusted writers, and the configuration is not a complete system security certification.

### Step 3: Run Autonomous E2E & Chaos Verification Suites
1. **Host Protocol & Logic Unit Test** (runs without QEMU):
   ```cmd
   python specs/test_protocol_and_logic.py
   ```
2. **12-Gate Comprehensive E2E Verification** (boots QNX 8.0 on QEMU):
   ```cmd
   python host/test_comprehensive_e2e.py
   ```
   *Writes `_reports/final_evaluation_report.md` and `_reports/final_evaluation_report_YYYY-MM-DD.md`.*
3. **50-Crash Multi-Fault Chaos Marathon**:
   ```cmd
   python host/test_chaos_marathon.py
   ```
   *Writes `_reports/chaos_marathon_report.md` and `_reports/chaos_marathon_report_YYYY-MM-DD.md`.*
4. **10-Minute (600s) Nominal Driving Soak & 50ms Starvation Watchdog Audit**:
   ```cmd
   python host/test_starvation_soak.py
   ```
   *Writes `_reports/starvation_soak_report_YYYY-MM-DD.md`.*

### Step 4: Launch Live 3D Digital Twin & Dashboard
```cmd
python run_safepulse.py
```
*Boots QNX 8.0 in the background, starts the telemetry bridge on port 8765, and opens [http://127.0.0.1:8765](http://127.0.0.1:8765) in your default web browser (pass `--no-browser` to suppress browser launch). The live checks in [section 3.1](#31-live-qnx-checks-in-the-dashboard) run from this dashboard.*

---

## 6. Project Directory Layout

```text
qnx-safepulse-lab/
├── guest/                     # QNX 8.0 C-Native Microkernel Components
│   ├── Makefile               # Native QNX qcc build rules (plus build.bat / build.sh)
│   ├── include/               # Protocol, Linter, FSM, and Devctl Headers
│   ├── resmgr/                # /dev/safepulse Resource Manager, 2MB SHM Ringbuffer & FSM
│   ├── linter/                # Inline Linter Engine & AUTOSAR E2E Library
│   ├── ecu/                   # Virtual ECUs (ecu_steering, ecu_braking, ecu_powertrain)
│   ├── safepulse_watcher.c    # posix_spawn-based Self-Healing Supervisor
│   ├── safepulse_bridge.c     # Guest VirtIO TCP 9876 Bridge & Chaos Handler
│   └── qemu_vm/               # mkqnximage Build Environment (keys/shadow auto-generated by mkqnximage)
├── host/                      # Host Tooling (Windows / Linux)
│   ├── bridge/qnx_bridge.py   # Packet unpacker & HTTP/REST Server
│   ├── dashboard/             # Three.js 3D Vehicle Digital Twin Cockpit (index.html, app.js)
│   ├── test_comprehensive_e2e.py # 12-Gate Autonomous Verification Suite
│   ├── test_chaos_marathon.py    # 50-Crash 4-Domain Chaos Marathon Suite
│   └── test_starvation_soak.py   # 10-Min Nominal Soak & 50ms Starvation Audit
├── specs/                     # Protocol & Safety Rules Specifications
│   ├── protocol_v1.md         # 64-byte Wire Protocol Specification
│   ├── safety_rules.md        # 7-Rule Linter & Safe State FSM Rules
│   └── test_protocol_and_logic.py # Host-side Wire Protocol Unit Tests
├── _reports/                  # Empirical Verification Logs & Audit Reports
│   ├── final_evaluation_report.md # Autonomous Verification Matrix Report (12/12 Gates)
│   ├── chaos_marathon_report.md   # 50-Crash 4-Domain Chaos Marathon Evidence
│   └── starvation_soak_report.md  # 10-Minute Nominal Soak & 50ms Starvation Evidence
├── run_safepulse.py           # One-Click Background Launcher & Auto-Browser
├── SUBMISSION.md              # Hackathon Technical Whitepaper
└── README.md                  # Architecture & Replication Guide
```

---

## 7. QNX 8.0 Native Architecture & Code Traceability

| QNX 8.0 Native Capability | Source Implementation Reference | Engineering Guarantee & Verification |
|:---|:---|:---|
| **User-Space Resource Manager** | [`guest/resmgr/safepulse_resmgr.c`](guest/resmgr/safepulse_resmgr.c) | `dispatch_create()`, `resmgr_attach()`, and `dispatch_timeout(10 ms)` autonomous watchdog tick |
| **Event-Driven `_IO_NOTIFY` IPC** | [`guest/resmgr/safepulse_resmgr.c`](guest/resmgr/safepulse_resmgr.c), [`guest/safepulse_bridge.c`](guest/safepulse_bridge.c) | `iofunc_notify()` / `iofunc_notify_trigger()` + bridge `ionotify()` `_NOTIFY_ACTION_POLLARM` replacing 5 ms blind poll |
| **QNX Kernel `slog2` Logging** | [`guest/resmgr/safepulse_resmgr.c`](guest/resmgr/safepulse_resmgr.c), [`guest/safepulse_watcher.c`](guest/safepulse_watcher.c), [`guest/secpol/safepulse.secpol`](guest/secpol/safepulse.secpol) | `-lslog2` system logger integration (`channel_connect:slogger_t`) across resmgr, watcher, and bridge |
| **Lock-Free Atomic POSIX SHM** | [`guest/resmgr/safepulse_resmgr.c`](guest/resmgr/safepulse_resmgr.c), [`guest/resmgr/ringbuffer.c`](guest/resmgr/ringbuffer.c) | `/safepulse_ringbuf` with odd/even `seqlock` and 64-bit timestamp CRC across crash recovery |
| **Two-Tier Starvation & Rule Hot-Reload** | [`guest/resmgr/safe_state_fsm.c`](guest/resmgr/safe_state_fsm.c), [`guest/linter/linter_engine.c`](guest/linter/linter_engine.c) | Per-ECU watchdogs (`100/120/200 ms`) + JSON/YAML `DCMD_SAFEPULSE_LOAD_PROFILE`/`RULES` (`SAFEPULSE_UID_BRIDGE`-gated) |
| **Deterministic Priority Scheduling**| [`guest/resmgr/safepulse_resmgr.c`](guest/resmgr/safepulse_resmgr.c) | `SCHED_SPORADIC` / `SCHED_FIFO` configuration at Priority 50 |
| **Nanosecond Hardware Timing** | [`guest/benchmark_wcet.c`](guest/benchmark_wcet.c) | `ClockCycles()` hardware profiling across 100,000 continuous frames |
| **Fault Injection & Signal Trap** | [`guest/resmgr/safepulse_resmgr.c`](guest/resmgr/safepulse_resmgr.c) | Induces SIGSEGV, SIGFPE, SIGABRT, SIGILL (`Chaos 3/6/7/8`) + Single-ECU Steering `SIGSTOP` (`Chaos 16`) |
| **10s Blackbox Scrubber** | [`host/dashboard/app.js`](host/dashboard/app.js) | Circular buffer scanner caching historical frames for post-fault replay |
| **10-Stage Diagnostic BIST** | [`guest/resmgr/safepulse_resmgr.c`](guest/resmgr/safepulse_resmgr.c) | Startup self-test of range, plausibility, software CRC-32, SafePulse Enhanced E2E, shadow state, and E-STOP latch |

---

## 8. Regulatory Notice & Intellectual Property Notice
- **Trademark Notice**: BlackBerry, QNX, Neutrino, and Momentics are registered trademarks of BlackBerry Limited and/or its subsidiaries. This project is independently developed for the BlackBerry QNX Global Hackathon 2026.
- **Functional Safety Engineering Scope**: SafePulse Lab is designed as an ASIL-D-targeted functional safety architectural prototype and developer diagnostic suite. It demonstrates Freedom from Interference (FFI) and deterministic recovery concepts pursuant to ISO 26262-9:2018. It does not constitute a certified Safety Element out of Context (SEooC) until undergoing accredited third-party validation.
- **License**: Released under the Permissive MIT License. QNX SDP 8.0 toolchains and header files are proprietary to BlackBerry Limited and must be obtained directly via BlackBerry Developer Channels.
