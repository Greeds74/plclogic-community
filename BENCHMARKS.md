# Performance Benchmarks (v2.2.2)

[Русский](BENCHMARKS.ru.md) · [Overview](README.md) · [Security](SECURITY.md)

Measured performance of the `LC-RTX` / `VectorWorX32` runtime (`v2.2.2`) against real hardware PLCs over a dedicated industrial Ethernet segment.

## Testbed and Scope

- **Host:** ARM64 single-board computer (8-core Cortex-A76/A55, 16 GB RAM, NVMe SSD, Linux).
- **Field network:** Dedicated 100 Mbps Ethernet connected to two real hardware S7comm (`ISO-on-TCP :102`) PLCs:
  - `PLC #1`: 31 data blocks (`DB`), `33.5 KB` total memory.
  - `PLC #2`: 12 data blocks (`DB`), `2.9 KB` total memory.
- **Edition parity:** Community Edition runs the exact same core runtime engine as the unrestricted embedded edition. Only the external I/O evaluation quota differs (`64 bytes`).

## Test 1 — Baseline Real-World Polling (`8 000` Non-Overlapping `REAL` Tags)

All `8 000` tags are distinct 32-bit `REAL` values (`32 000 bytes` total, zero address overlap).

| Metric | Result | Notes |
| :--- | :--- | :--- |
| Full PLC polling cycle (`worst_scan_ms`) | `72.33 ms` | Simultaneous polling of both PLCs |
| `PLC #1` scan | `72.33 ms` | `~13.8` full cycles/s |
| `PLC #2` scan | `10.48 ms` | `~95` full cycles/s |
| Full `8 000`-tag REST snapshot (`40 × 200` tags) | `0.967 s` | `8 000 / 8 000 GOOD`, chunk `p50 = 20.21 ms` |
| Head-of-Line (HoL) isolation | `0.0 ms` impact | Offline unreachable PLC added; healthy PLCs stayed at `10.48 ms` / `72.47 ms` |
| Priority write under continuous polling | `5 / 5 OK` | Verified with readback; median latency `30.25 ms` |

## Test 2 — Concurrent Browser Operators (`8 000` Live Tags over HTTPS)

Each stage ran for `15 s` with simultaneous simulated browser sessions mixing live tag reads, trend history queries, and alarm status checks over HTTPS.

| Simultaneous Operators | Successful Requests | Errors / HTTP `503` | Throughput | Median Latency (`p50`) |
| :---: | :---: | :---: | :---: | :---: |
| `8` | `1 504` | `0 / 0` | `100.3 RPS` | `39.0 ms` |
| `16` | `1 839` | `0 / 0` | `122.6 RPS` | `56.4 ms` |
| `32` | `2 122` | `0 / 0` | `141.5 RPS` | `123.6 ms` |
| `64` | `1 907` | `0 / 0` | `127.1 RPS` | `388.4 ms` |

## Test 3 — Tag Scaling Ceiling (`10 000 → 250 000` Unique Tags, No Historian)

Unique `REAL`, `INT`, and `BOOL` addresses mapped across the `36 384 bytes` of live DB memory on both PLCs. At every step, `1 000` random tags were fetched via REST and checked for `GOOD` quality (`1 000 / 1 000` on all stages).

| Tags | `.scp` Size | One-Time Upload | Scan Cycle | CPU Busy | RSS RAM | REST `1 000` (`p50`) | OT Drops |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `10 000` | `0.53 MB` | `1.35 s` | `84.18 ms` | `5.26%` | `669 MB` | `134.1 ms` (`24.5 ms`) | `0` |
| `50 000` | `2.71 MB` | `3.84 s` | `84.09 ms` | `10.25%` | `771 MB` | `149.9 ms` (`21.0 ms`) | `0` |
| `100 000` | `5.52 MB` | `6.69 s` | `84.19 ms` | `13.63%` | `926 MB` | `193.1 ms` (`34.1 ms`) | `0` |
| `150 000` | `8.43 MB` | `9.96 s` | `83.80 ms` | `14.80%` | `1 069 MB` | `191.4 ms` (`33.9 ms`) | `0` |
| `200 000` | `11.33 MB` | `13.01 s` | `83.99 ms` | `15.35%` | `1 271 MB` | `146.8 ms` (`28.9 ms`) | `0` |
| `250 000` | `14.23 MB` | `15.83 s` | `84.15 ms` | `15.94%` | `1 324 MB` | `435.7 ms` (`31.3 ms`) | `0` |

### Engineering Caveats

1. **`15.83 s` is NOT the scan cycle.** It is the one-time upload and loading time for a `14.23 MB` `.scp` project file. Once loaded, all `250 000` tags are refreshed every `84.15 ms` (~`11.9` cycles/s).
2. **Flat `~84 ms` scan time from `10k` to `250k`.** All `250 000` tags were located within `36 384 bytes` of real DB memory across the two PLCs. Fieldbus polling time scales proportionally with **unique DB bytes**, not tag count: `250 000` non-overlapping `REAL` values (`1 MB` of DB memory) would take `~2.2–2.5 s` on a single PLC, or `~250 ms` distributed across 10 parallel PLCs.

## Test 4 — Embedded NVMe Historian (`1 s` Unconditional Logging)

Measured with continuous `1 s` logging enabled for every active tag alongside live polling and REST reads (`1 000` sampled tags per step).

| Archived Tags | Scan Cycle | CPU Busy | RSS RAM | REST `1 000` | OT Drops | Restarts |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `10 000` | `84.30 ms` | `7.98%` | `1 232 MB` | `158.3 ms` | `0` | `0` |
| `20 000` | `84.24 ms` | `8.71%` | `1 232 MB` | `141.9 ms` | `0` | `0` |
| `32 000` | `84.11 ms` | `8.55%` | `1 232 MB` | `188.3 ms` | `0` | `0` |
| `50 000` | `84.25 ms` | `9.61%` | `1 232 MB` | `143.8 ms` | `0` | `0` |

**Caveat:** Initial background storage initialization runs asynchronously and does not affect polling cycle time, memory stability, or REST responsiveness.

## Terminology Explained

- **Scan Cycle (`worst_scan_ms`):** Time required to complete one full refresh of all configured tags from the slowest active PLC on the segment.
- **Head-of-Line (HoL) Isolation:** Guarantee that timeouts or packet loss on one offline PLC add `0 ms` of delay to healthy controllers on the same driver.
- **Priority Write (with `readback`):** Operator setpoint commands execute immediately ahead of regular polling and return a readback verification confirming the value changed on the PLC.
- **`p50` Latency:** Median response time experienced by half of all requests under the tested load.
- **Embedded NVMe Historian:** Built-in time-series storage writing directly to local NVMe SSD without an external SQL server and with predictable disk usage.
