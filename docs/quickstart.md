# SafePulse Developer Quickstart Guide (10-Minute Walkthrough)

SafePulse is an **ISO 26262 ASIL-D targeted real-time safety monitoring and linter SDK** built for the BlackBerry QNX microkernel and embedded Linux/POSIX environments. This guide walks external developers through building the library and running examples in under 10 minutes.

---

## 1. Prerequisites

- **QNX Environment**: BlackBerry QNX 8.0 SDP (`C:\qnx800\qnxsdp-env.bat` or `source ~/qnx800/qnxsdp-env.sh`)
- **Python**: Python 3.9+ (with optional NumPy support)
- **Make**: GNU Make

---

## 2. Building the Library (`libsafepulse.a`)

From a terminal with the QNX compiler environment loaded, navigate to `guest/` and build:

```bash
# 1. Load QNX environment variables
call C:\qnx800\qnxsdp-env.bat   # Windows
# source ~/qnx800/qnxsdp-env.sh # Linux

# 2. Build inside the guest directory
cd guest
make all
```

On success, the static library `libsafepulse.a` and public header `include/safepulse_api.h` are generated in the project root and `guest/`.

---

## 3. Running the Minimal C SDK Example (< 50 Lines)

Build and run the [`examples/minimal_c/main.c`](../examples/minimal_c/main.c) example:

```bash
cd examples/minimal_c
make
```

### Code Preview (`examples/minimal_c/main.c`)
```c
#include <stdio.h>
#include "safepulse_api.h"

int main(void) {
    safepulse_ctx_t *ctx = safepulse_init();
    if (!ctx) return 1;

    safepulse_packet_t pkt = {0};
    pkt.seq_num = 1;
    pkt.timestamp_ns = 1000000ULL;
    pkt.sensor_type = SAFEPULSE_SENSOR_STEERING;
    pkt.val_primary = 25.0; /* 25 degrees (Normal) */
    safepulse_seal_packet(&pkt, 0);

    safepulse_verdict_t verdict;
    safepulse_inspect(ctx, &pkt, &verdict);

    printf("Safety Verdict: %s (Score: %.1f)\n",
           verdict.passed ? "PASS" : "FAIL", verdict.safety_score);

    safepulse_destroy(ctx);
    return verdict.passed ? 0 : 1;
}
```

---

## 4. Applying Custom Vehicle Rules (Configuration-Driven)

Validate commercial vehicle, UAM, or EV signal specifications without modifying source code by editing [`rules.yaml`](../rules.yaml) or [`examples/custom_rules/truck_rules.yaml`](../examples/custom_rules/truck_rules.yaml):

```bash
cd examples/custom_rules
make
```

---

## 5. Using the Host CLI Tool (`safepulse-cli`)

Host developers can run static trace checks, live kernel replays, and Markdown report generation directly from the command line without booting a kernel.

### 5-1. Inspect a Driving Trace (`check`)
```bash
python host/tools/safepulse_cli.py check _work/datasets/openxc_sample_trace.json --rules rules.yaml
```

### 5-2. Replay to the QNX Microkernel (`replay`)
```bash
python host/tools/safepulse_cli.py replay _work/datasets/openxc_sample_trace.json --target 127.0.0.1:9876 --speed 2.0
```

### 5-3. Generate a Markdown Report (`report`)
```bash
python host/tools/safepulse_cli.py report --out _reports/safepulse_cli_report.md
```
Generated report: `_reports/safepulse_cli_report.md`
