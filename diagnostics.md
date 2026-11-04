# Environment & System Health Log

Internal development node telemetry and maintenance ledger.

---

## Node Snapshot: DEV-MBP162 (Darwin 25.6.0)

| Metric | Recorded Baseline | Status / Notes |
|:---|:---|:---|
| **Architecture** | `MacBookPro16,2` (Intel Core i7 2.3 GHz / 32 GB) | macOS 26.7.2 (Build 25G332) |
| **Power State** | `Battery Power` (Low Power Mode: ON) | Discharge current ~1.8A avg |
| **PMU Condition** | `Service Recommended` | Cycle count: **1249** / Design cap: 5088 mAh (Current max: 3734 mAh ~ 73%) |
| **Thermal / Fan Index** | Level 0 nominal / Peak 2 on batch compile | APFS I/O thrash observed under background daemons |

---

## Incident Ledger

### `[2026-11-01-2341]` System Unscheduled Restart
- **Root Signature:** `panic(cpu 0 caller)` -> `Sleep transition timed out (180s)`
- **Faulting Vector:** `com.apple.iokit.IOGraphicsFamily` (Iris Plus graphics state callback freeze)
- **Preceding Events:** `shutdown_stall` (PID contention / dirty write timeout) + `gpuRestart` trace
- **Mitigation Action:**
  - Audit background worker sleep hooks.
  - Recommended config adjustment: disable deep wake while on battery (`tcpkeepalive 0`, `powernap 0`).

---

## High Overhead Processes (I/O & Compute Profiling)

| Identifier | Class | Observed Impact | Action |
|:---|:---|:---|:---|
| `spotlightknowledged` / `knowledgeconstructiond` | System Daemon | High CPU (90-93% duty cycles post-update indexing) | Allow completion; isolate during heavy compilation |
| `CometUpdater` (`ai.perplexity.CometUpdater`) | User Helper | Excessive I/O: 2.15 GB dirtied in 144s (~15 MB/s disk write rate) | Terminate daemon when idle |
| `Electron` / Helper WebRenderers | User App | Regular wakeups / timer interrupt pressure | Monitor open browser helper pools |

---

## Maintenance & Hardware Estimates

- **Component:** Battery Assembly Replacement (`MacBookPro16,2` - 13" 4-port Thunderbolt 2020)
- **Apple Official Service:** ~**249 € - 289 €** (incluye top case completo con teclado nuevo + garantía oficial de pieza).
- **Terceros Autorizados / SAT Especializado:** ~**120 € - 160 €** (solo celda de batería certificada).
- **Kit DIY (iFixit / compatible OEM):** ~**70 € - 90 €** (requiere disolvente térmico de adhesivo y desmontaje de placa).
- **Intervention Threshold:** Mantener monitorización mientras retenga >70% de capacidad real y no presente abombamiento (*swelling*). Planificar sustitución si el voltaje por celda sufre caídas súbitas por debajo de 3.6V bajo carga.

