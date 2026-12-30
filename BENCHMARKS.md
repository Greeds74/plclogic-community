# Performance Benchmarks (v2.3.6)

[Русский](BENCHMARKS.ru.md) · [Overview](README.md) · [Security](SECURITY.md)

Measured performance of the `LC-RTX` / `VectorWorX32` runtime (`v2.3.6`, with baseline measurements from `v2.3.1`–`v2.3.5` testbeds) over a dedicated industrial Ethernet segment.

## Testbed and Scope

- **Host:** ARM64 single-board computer (8-core Cortex-A76/A55, 16 GB RAM, NVMe SSD, Linux).
- **Field network:** Dedicated 100 Mbps Ethernet connected to two real hardware S7comm (`ISO-on-TCP :102`) PLCs:
  - `PLC #1`: 31 data blocks (`DB`), `33.5 KB` total memory.
  - `PLC #2`: 12 data blocks (`DB`), `2.9 KB` total memory.
- **Edition parity:** Community Edition runs the exact same core runtime engine as the unrestricted embedded edition. Only the external I/O evaluation quota differs (`64 bytes`).
- **PLC scan scheduler:** Fixed minimum scan tick **`1 ms` (`1 kHz`)** (`OB1` typical execution `< 5 µs` on x86_64 and `~6–12 µs` under load on ARM64; cyclic interrupts `OB30–OB38` / `OB61` / `OB62` from `1 ms`).

## Test 1 — Baseline Real-World Polling (`8 000` Non-Overlapping `REAL` Tags)

All `8 000` tags are distinct 32-bit `REAL` values (`32 000 bytes` total, zero address overlap).

| Metric | Result | Notes |
| :--- | :--- | :--- |
| Full PLC polling cycle (`worst_scan_ms`) | `72.13 ms` | Simultaneous polling of both PLCs (`79` batches, `PDU 480/480`) |
| `PLC #1` scan | `72.13 ms` | `~13.9` full cycles/s |
| `PLC #2` scan | `10.50 ms` | `~95` full cycles/s |
| Full `8 000`-tag REST snapshot (`40 × 200` tags) | `0.977 s` | `8 000 / 8 000 GOOD`, chunk `p50 = 21.29 ms` |
| Head-of-Line (HoL) isolation | `0.0 ms` impact | Offline unreachable PLC added; healthy PLCs stayed at `10.47–10.50 ms` / `72.03–72.55 ms` |
| Priority write under continuous polling | `5 / 5 OK` | Verified with readback; median latency `27.72 ms` (`max = 28.93 ms`) |

## Test 2 — Concurrent Browser Operators (`8 000` Live Tags over HTTPS)

Each stage ran for `15 s` with simultaneous simulated browser sessions mixing live tag reads, trend history queries, and alarm status checks over HTTPS. OT drops were `0 / 0` across all stages.

| Simultaneous Operators | Successful Requests | Errors / HTTP `503` | Throughput | Median Latency (`p50`) |
| :---: | :---: | :---: | :---: | :---: |
| `8` | `1 585` | `0 / 0` | `105.67 RPS` | `37.86 ms` |
| `16` | `1 803` | `0 / 0` | `120.20 RPS` | `53.30 ms` |
| `32` | `1 957` | `0 / 0` | `130.46 RPS` | `106.18 ms` |
| `64` | `1 749` | `0 / 0` | `116.60 RPS` | `359.23 ms` |

## Test 3 — Tag Scaling Ceiling (`10 000 → 250 000` Unique Tags, No Historian)

Unique `REAL`, `INT`, and `BOOL` addresses mapped across the `36 384 bytes` of live DB memory on both PLCs. At every step, `1 000` random tags were fetched via REST and checked for `GOOD` quality (`1 000 / 1 000` on all stages).

| Tags | `.scp` Size | One-Time Upload | Scan Cycle | CPU Busy | RSS RAM | REST `1 000` (`p50`) | OT Drops |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `10 000` | `0.53 MB` | `1.38 s` | `84.17 ms` | `5.48%` | `1 100 MB` | `104.3 ms` (`19.9 ms`) | `0` |
| `50 000` | `2.71 MB` | `3.98 s` | `85.32 ms` | `9.97%` | `1 185 MB` | `151.7 ms` (`30.3 ms`) | `0` |
| `100 000` | `5.52 MB` | `6.82 s` | `85.10 ms` | `13.44%` | `1 352 MB` | `262.8 ms` (`31.1 ms`) | `0` |
| `150 000` | `8.43 MB` | `10.23 s` | `84.12 ms` | `14.70%` | `1 485 MB` | `224.1 ms` (`22.5 ms`) | `0` |
| `200 000` | `11.33 MB` | `13.06 s` | `83.85 ms` | `14.95%` | `1 551 MB` | `225.7 ms` (`29.6 ms`) | `0` |
| `250 000` | `14.23 MB` | `15.77 s` | `83.92 ms` | `15.54%` | `1 838 MB` | `139.9 ms` (`27.7 ms`) | `0` |

### Engineering Caveats

1. **`15.77 s` is NOT the scan cycle.** It is the one-time upload and loading time for a `14.23 MB` `.scp` project file. Once loaded, all `250 000` tags are refreshed every `83.92 ms` (~`11.9` cycles/s).
2. **Flat `~84–85 ms` scan time from `10k` to `250k`.** All `250 000` tags were located within `36 384 bytes` of real DB memory across the two PLCs. Fieldbus polling time scales proportionally with **unique DB bytes**, not tag count: `250 000` non-overlapping `REAL` values (`1 MB` of DB memory) would take `~2.2–2.5 s` on a single PLC, or `~250 ms` distributed across 10 parallel PLCs.
3. **RSS values in Tests 3 and 4:** both suites executed back-to-back in the same process immediately after Test 2 (`64` concurrent HTTPS sessions) without restarting the service, so the starting RSS reflects the retained allocator pool (`1 073 MB` post-64-operator peak; clean startup at `8 000` tags is `558 MB`).

## Test 4 — Embedded NVMe Historian (`1 s` Unconditional Logging)

Measured with continuous `1 s` logging enabled for every active tag alongside live polling and REST reads (`1 000` sampled tags per step).

| Archived Tags | Scan Cycle | CPU Busy | RSS RAM | REST `1 000` (`p50`) | OT Drops | Restarts |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `10 000` | `84.17 ms` | `7.62%` | `1 625 MB` | `92.7 ms` (`18.3 ms`) | `0` | `0` |
| `20 000` | `85.49 ms` | `8.67%` | `1 625 MB` | `128.6 ms` (`21.6 ms`) | `0` | `0` |
| `32 000` | `85.27 ms` | `9.46%` | `1 625 MB` | `138.6 ms` (`29.1 ms`) | `0` | `0` |
| `50 000` | `85.53 ms` | `9.76%` | `1 625 MB` | `190.3 ms` (`37.2 ms`) | `0` | `0` |

**Caveat:** Initial background storage initialization runs asynchronously and does not affect polling cycle time, memory stability (`1 625 MB` flat across all steps), or REST responsiveness.

## Test 5 — Built-in OPC UA Server (`DA` & `HDA`, `Basic256Sha256` / `Aes128_Sha256_RsaOaep` / `Aes256_Sha256_RsaPss`, `SFB 302`)

Baseline verified on the same testbed during `v2.3.1` QA acceptance; `v2.3.2` adds `Aes128_Sha256_RsaOaep` / `Aes256_Sha256_RsaPss` policies, `Description` / `EngineeringUnits` (UNECE) / `EURange` metadata, 2D array IDs, `128`-node channel scaling, and `VectorDriver` pagination (`8 000+` tags) without rebuilding `libopen62541.so.1.5.11` (`open62541 v1.5.11`, OpenSSL 3.x, access strictly restricted to `DB` blocks explicitly mounted via `SFB 302`).

| Metric | Result | Notes |
| :--- | :--- | :--- |
| Concurrent encrypted sessions | `32 / 32 OK` | `Basic256Sha256 SignAndEncrypt` with active subscriptions; 33rd rejected (`BadTooManySessions`) |
| OPC UA HDA (`HistoryRead` over trend historian) | `10 / 10` aggregates | `ReadRaw` (`isReadModified=false`), `ReadAtTime`, `ReadProcessed`; read-only, off `Core 6`, `<= 4 MB` buffer, `<= 250 ms` step budget, `8/64` ContinuationPoints (`60 s` TTL) |
| Sampling rate clamp | `≥ 50 ms` | Requesting `1.0 ms` is clamped to `RevisedSamplingInterval = 50.0 ms` |
| Maximum DMZ block size | `16 384 B` | `4 096 × REAL` (`0x0000`); `16 388 B` cleanly rejected with `0x80A5` |
| Schema hot reload | `OK`, zero resubscribe | Added `DB` fields appear live in active client subscriptions |
| Real-time jitter (`max_jitter_us`) | `335×` reduction | Cut from `45.3 ms` to `134.92 µs` (RK3588) / `335.58 µs` (x86_64 test bench) |
| Core stability under storm | `0` restarts | `OB1 = 0.58–1.17 µs`, `Jitter(1s) = 6.29–15.62 µs` under 32 sessions + HDA + 3× `STOP/RUN` + hot-reload; port `:4840` closed when disabled |

## Test 6 — IEC 60870-5-104, Precision `C_CS_NA_1` Time Sync & Large-Project Studio UI (`v2.3.3`)

Verified on the `v2.3.3` acceptance testbed (RK3588 `EMBEDDED_RT` + x86_64 `SERVER_IPC`) with live `9 000+`-tag projects and clean-room IEC 60870-5-104 Server/Master traffic (`0` GPL libraries).

| Metric | Result | Notes |
| :--- | :--- | :--- |
| `Core 6` scan under IEC 104 load | `OB1 = 5.54–6.12 µs` | `Jitter(1s) = 9.2–21.2 µs`, lock-free `1 ms` `SOE` ring (`4096`), `0` restarts |
| `C_CS_NA_1` step time sync residual | `0.078 ms` | On `2 500 ms` step (`SO_TIMESTAMPNS` + `RTT/2`), isolated `plclogic-sysconfigd` (`0 CAP_SYS_TIME` on runtime) |
| `VxTagIndex` rebuild (`9 000+` tags) | `~45 ms` | Unified O(1) lookup index across editor, alarms, and tag picker |
| Tag search & filter (`9 000+` tags) | `~3 ms` | Replaces heavy `<select>` lists with paginated tag picker |
| `Unified Data Browser` open | `15.6–19.0 ms` | Measured live at `1280×800` and `1920×1080` |
| `New Alarm` dialog open | `2.6–2.7 ms` | Paginated registries (`50/100/200`) with `WS 31 FPS` live telemetry |

## Test 7 — `v2.3.4` Regression & Astra Linux SE 1.8.3 Verification

Verified during `v2.3.4` acceptance (`PLG-RTX-E100-0AA0` on ARM64 RK3588, `PLG-RTX-S200-0AA0` on x86_64, `PLG-RTX-C064-0AA0` on **Astra Linux SE 1.8.3 "Smolensk"**, maximum security mode `MODE=2`, MIC + MAC):

| Metric | Result | Notes |
| :--- | :--- | :--- |
| Loaded RT jitter (ARM64 RK3588) | `7.42–15.88 µs` | Parity with `v2.3.3` (`8.62–15.92 µs`), `0` restarts |
| Active S7 tag reactor (`~8k` tags) | `7 996` tags, `0` timeouts | Clean `TSAP 0x0202` OP client polling with native `PLG-RTX-...` reporting |
| Astra Linux SE 1.8.3 (`MODE=2`, MIC + MAC) | `0` PARSEC denials | `nginx 1.26.3` `nginx -t rc=0` (`0` warnings), `CAP_SYS_TIME=0`, `4/4` packages verified |
| Mandatory password-change modal lock | `0` background calls | Held `11.52 s` on password-change modal: `0` `HTTP 403`, unlocked in place without reload |

## Test 8 — `v2.3.5` Regression & UI Acceptance

Verified during `v2.3.5` acceptance (ARM64 RK3588, x86_64, `1280×800` and `1920×1080` live browser checks):

| Metric | Result | Notes |
| :--- | :--- | :--- |
| Loaded RT cycle & jitter (ARM64 RK3588) | `OB1 = 11.96 µs`, `Jitter(1s) = 10.33 µs` | Fixed `1 ms` (`1 kHz`) minimum scan tick, `0` restarts |
| Live WebSocket operator telemetry | `68.5 FPS` | `0` `console.error`, `0` `pageerror`, `0` `HTTP >= 400` |
| Analog `Gauge` (`Instruments` library) & `Network Scanner` | `PASS` (`1280×800` & `1920×1080`) | No column truncation, clean EN/RU localization, `Good`/`Bad`/`Stale` quality states verified |

## Test 9 — `v2.3.6` Element Library & UI Acceptance

Verified during `v2.3.6` acceptance (ARM64 RK3588, x86_64, `1280×800` and `1920×1080` live browser checks):

| Metric | Result | Notes |
| :--- | :--- | :--- |
| Loaded RT cycle (ARM64 RK3588) | `OB1 = 0.58 µs` | Fixed `1 ms` (`1 kHz`) minimum scan tick, `0` restarts |
| Live WebSocket operator telemetry | `31.0–32.3 FPS` (`RTT 2–6 ms`) | `0` `console.error`, `0` `pageerror`, `0` `HTTP >= 400` |
| 77-item library (`SLD`, `Tile`, `SMART`, `KIT`) | `PASS` (`1280×800` & `1920×1080`) | Multi-channel inspector, upright rotated labels, `—` / `UNINIT` states verified |

## Terminology Explained

- **Scan Cycle (`worst_scan_ms`):** Time required to complete one full refresh of all configured tags from the slowest active PLC on the segment.
- **Head-of-Line (HoL) Isolation:** Guarantee that timeouts or packet loss on one offline PLC add `0 ms` of delay to healthy controllers on the same driver.
- **Priority Write (with `readback`):** Operator setpoint commands execute immediately ahead of regular polling and return a readback verification confirming the value changed on the PLC.
- **`p50` Latency:** Median response time experienced by half of all requests under the tested load.
- **Embedded NVMe Historian:** Built-in time-series storage writing directly to local NVMe SSD without an external SQL server and with predictable disk usage.
