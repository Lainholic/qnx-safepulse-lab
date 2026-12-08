# QNX SafePulse Lab — Demo Video Script Notes (2m 30s Plan, Under 3 Minutes)

> **Purpose**: Recording outline to clearly demonstrate three core post-PR #1 capabilities (**1. Inline AUTOSAR E2E Profile 1 verification**, **2. Direct QNX kernel FSM & scheduler status display on the dashboard**, and **3. 3x faster 50 ms starvation watchdog (`STARVATION_LIMIT_NS`)**) alongside self-healing recovery within 2m 30s.

---

## Timeline Overview (2m 30s Total)

| Segment | Time | Key Scene | Screen Layout (Left: QNX Serial Console / Right: 3D Web Dashboard) |
|:---|:---:|:---|:---|
| **Scene 1** | `0:00 ~ 0:30` (30s) | **8-Stage BIST Boot & Kernel Status Badges** | QNX 8.0 boot log (`BIST 8/8 PASS`) + Dashboard `FSM: NORMAL`, `RT: SCHED_SPORADIC (Pri 50)` |
| **Scene 2** | `0:30 ~ 1:10` (40s) | **Inline AUTOSAR E2E Profile 1 Fault Catch** | Click `"AUTOSAR CRC-32 Bitflip"` -> Catch `0x1004` + sequence skip (`0x1007`) & repeat (`0x1006`) verification |
| **Scene 3** | `1:10 ~ 1:45` (35s) | **50 ms Starvation Watchdog (`STARVATION_LIMIT_NS`)** | Confirm 0 false positives during normal driving, then halt sensor stream -> Instant `EMERGENCY_STOP` in 50 ms |
| **Scene 4** | `1:45 ~ 2:30` (45s) | **Self-Healing Watcher Recovery (61.4 ms avg) & Blackbox** | Inject `SIGSEGV` driver crash -> 0% packet loss recovery & 6.0s Blackbox replay |

---

## Scene-by-Scene Visual & Narration Notes

### Scene 1: QNX 8.0 Boot, 8-Stage BIST, and Direct Kernel Status (`0:00 ~ 0:30`)
- **Visual Direction**:
  1. On the left terminal, zoom in on the QNX Neutrino 8.0 microkernel booting as `/dev/safepulse` passes the **8-stage Power-On BIST** (`[BIST 8/8] AUTOSAR E2E Profile 1 Inline Verification: PASS`).
  2. On the right 3D digital-twin dashboard, zoom into the top status badges:
     - Show real kernel-reported **`FSM: NORMAL`** and **`RT: SCHED_SPORADIC (Pri 50)`** read directly from packet `reserved[8..11]` and `DCMD_SAFEPULSE_GET_STATS` rather than host-side estimates (`FSM (Est.)`).
     - Briefly show (3s) that before bridge connection or when disconnected, the UI honestly displays **`DISCONNECTED (STANDBY)` / `UNKNOWN`** instead of fabricated defaults.
- **Narration Points**:
  > "When `/dev/safepulse` starts on QNX Neutrino 8.0, SafePulse Lab executes an 8-stage Built-In Self-Test including AUTOSAR E2E verification. The FSM state and `SCHED_SPORADIC (Pri 50)` badges on the dashboard are not host guesses—they are real kernel states stamped directly by the QNX driver on every frame."

---

### Scene 2: Inline AUTOSAR E2E Profile 1 Fault Detection (`0:30 ~ 1:10`)
- **Visual Direction**:
  1. In the bottom protocol inspector, show the three virtual ECUs (`ecu_steering` 50 Hz, `ecu_braking` 100 Hz, `ecu_powertrain` 20 Hz) stamping each packet via `autosar_e2e_stamp_packet()` with a 16-bit Data ID, 4-bit rolling counter, and `0xF4ACFB13` CRC-32.
  2. Click **`"AUTOSAR CRC-32 Bitflip"` (Fault 4)** in the Chaos Engineering panel on the dashboard.
  3. Immediately upon clicking:
     - `safepulse_bridge` flips 1 bit in the AUTOSAR E2E CRC byte (`reserved[4]`) and injects it into `/dev/safepulse`.
     - The inline inspection path (`linter_inspect_packet` -> `autosar_e2e_protect_verify()`) immediately raises **`VIOLATION_CRC_CORRUPTED (0x1004)`**, drops the safety score to `0.0`, and transitions the kernel FSM badge to red **`FSM: EMERGENCY_STOP`**.
  4. Overlay the E2E test log (`test_comprehensive_e2e.py`) showing **alive-counter skip (`VIOLATION_E2E_SEQ_LOSS = 0x1007`)** and **repeated counter (`VIOLATION_E2E_REPEATED = 0x1006`)** caught on the live path as well.
- **Narration Points**:
  > "The AUTOSAR E2E Profile 1 verifier (`autosar_e2e_protect_verify`) is bound directly into `/dev/safepulse`'s inline packet path. When we inject a bit flip from the dashboard, the microsecond-scale linter immediately traps CRC corruption (`0x1004`), rolling-counter skips (`0x1007`), and repeats (`0x1006`), latching the vehicle into `EMERGENCY_STOP`."

---

### Scene 3: 3x Faster 50 ms Starvation Watchdog (`STARVATION_LIMIT_NS`) (`1:10 ~ 1:45`)
- **Visual Direction**:
  1. Restore `FSM: NORMAL` via `Clear Fault Latch`, and display the 10-minute soak test summary (`_reports/starvation_soak_report_2026-11-11.md`) confirming **0 false positives** across ~100,000 normal frames.
  2. Pause the three virtual ECUs (Fault 11 / `SIGSTOP`) to induce bus silence.
  3. Show `safe_state_fsm_check_starvation()`—tightened 3x from `150 ms` to **`50 ms` (`STARVATION_LIMIT_NS = 50,000,000 ns`)**—logging `[SafePulse FSM] CRITICAL: Sensor packet starvation detected (Silence >= 50 ms). Forcing EMERGENCY_STOP!` on the QNX serial console while the dashboard transitions to **`FSM: EMERGENCY_STOP`**.
- **Narration Points**:
  > "We tightened the sensor starvation timeout 3x from 150 ms down to 50 ms (`STARVATION_LIMIT_NS`) with zero false positives verified across a 10-minute continuous soak under Windows/QEMU jitter. When sensor traffic stops, the kernel enters `EMERGENCY_STOP` within 50 ms."

---

### Scene 4: Self-Healing Watcher Recovery (61.4 ms Avg) & 6.0s Blackbox Replay (`1:45 ~ 2:30`)
- **Visual Direction**:
  1. Click the red **`"INDUCE KERNEL DRIVER FAULT (SIGSEGV)"`** button on the dashboard.
  2. On the left QNX console, show `/dev/safepulse` crashing with `SIGSEGV`, followed immediately by `safepulse_watcher` respawning it via `posix_spawn`, re-running 8-stage BIST, and re-attaching POSIX shared memory (`/safepulse_ringbuf`)—recovering in **62.5 ms on a single E2E run (50-crash chaos marathon: 61.4 ms mean, 62.5 ms median, 75.5 ms p95, 88.7 ms max)**.
  3. Confirm that the pre-crash `EMERGENCY_STOP` latch state persists across the restart via shared memory.
  4. Finish by scrubbing the **Blackbox Flight Recorder Scrubber** slider across the 6.0-second pre/post-crash window to inspect steering, throttle, and safety score frame by frame.
- **Narration Points**:
  > "Even when we inject a fatal `SIGSEGV` memory fault into the driver, `safepulse_watcher` respawns `/dev/safepulse` via `posix_spawn` in 61.4 ms on average. Thanks to the 2 MB POSIX shared-memory ring buffer, historical telemetry survives with zero packet loss, letting engineers scrub the last 6 seconds frame by frame."
