# PLCLogic LC-RTX & VectorWorX32

Programmed and configured directly from STEP 7 v5.x (`.MC7`) with built-in browser-based Zero-Script Web SCADA on Linux — one indivisible package for two core plant tasks.

[Русский](README.ru.md) · [Releases](https://github.com/Greeds74/plclogic-community/releases/latest) · [YouTube: Ep. 1](https://youtu.be/KYnZ9yF04qw) · [Ep. 2](https://youtu.be/PASnDmoGglk) · [Ep. 3](https://youtu.be/TS_P_2Bhelw) · [Rutube](https://rutube.ru/plst/1991550) · [Manual (RU/EN)](https://greeds74.github.io/plclogic-community/manual/?lang=en) · [Quick Start](QUICKSTART.md) · [Overview](LC_RTX_OVERVIEW.md) · [Benchmarks](BENCHMARKS.md) · [Security](SECURITY.md)

This repository hosts binary releases, checksums, and setup guides for Community Edition `v2.3.6`. Runtime source code is not published here.

<p align="center">
  <img src="docs/assets/demo-pid-live.gif" alt="VectorWorX32 Runtime PID trend" width="100%">
  <br>
  <sub>Two PID loops (<code>SFB 58</code>) with 100 ms trending in VectorWorX32 over local <code>SoftBus</code>.</sub>
  <br>
  <sub>Watch on YouTube: <a href="https://youtu.be/KYnZ9yF04qw">Episode 1 — STEP 7 Online &amp; SFB 58 PID (3:43)</a> · <a href="https://youtu.be/PASnDmoGglk">Episode 2 — 5-Min VirtualBox OVA Quick Start (4:55)</a> · <a href="https://youtu.be/TS_P_2Bhelw">Episode 3 — STEP 7 Online &amp; Live PID Without STOP (5:28)</a> · <a href="https://rutube.ru/plst/1991550">Rutube</a> (EN/DE/RU subtitles).</sub>
</p>

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/assets/02-vectorworx-studio.png" alt="VectorWorX32 Studio" width="100%">
      <br>
      <sub>VectorWorX32 Studio (<code>HTTPS :443</code>)</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/assets/06-step7-online-live.png" alt="STEP 7 v5.x online monitoring" width="100%">
      <br>
      <sub>Online monitoring from SIMATIC STEP 7 v5.x (<code>TCP :102</code>)</sub>
    </td>
  </tr>
</table>

## What's included

- **SoftPLC (`LC-RTX`)** — runs compiled STEP 7 v5.x (`.MC7`) blocks (`OB`, `FB`, `FC`, `DB`) on a fixed `1 ms` (`1 kHz`) minimum scan tick (typical `OB1` execution `< 5 µs`, cyclic interrupts `OB30–OB38` from `1 ms`), with online monitoring, VAT tables, and built-in `SFB 58` (PID / PWM) and `SFB 206`.
- **Zero-Script Web SCADA (`VectorWorX32`)** — declarative browser-based HMI editor and operator runtime over `HTTPS :443` with 100 ms historical trends, alarm journal, 77-component element library (native single-line switchgear symbols, multi-channel measurement tiles, `Gauge` instruments, pre-wired `SMART` blocks with `DB`-prefix rebinding, and editable `KIT` assemblies), user roles, Runtime/Kiosk mode, and 7 UI languages. All control logic, math, and interlocks execute in `LC-RTX` (debugged online in STEP 7) — no VBS/JS screen scripts.
- **Field & telemetry protocols** — `S7comm (:102)`, `PROFINET RT` (L2 in `.deb` and bridged `.ova`), `Modbus TCP (:502)`, `IEC 60870-5-104 (:2404)` server and client with 1 ms SOE and time sync, plus a live DB inspector reading `.MC7` block structures.
- **OPC UA Server (`opc.tcp://:4840`)** — encrypted access (`SignAndEncrypt`), X.509 certificate management in the Web UI, role-based access control, PLC data exchange via `SFB 302`, and read-only historical access (HDA) over local archives.
- **Ready-to-run examples** — built-in PID demo project (`Demo_TCONT_CP_PID.migpkg`), sample STEP 7 `LAD` / `CFC` projects in the web UI, offline bilingual Engineer's Manual, and the STEP 7 v5.x system library [`PLCLogic_LCRTX_Lib.zip`](https://github.com/Greeds74/plclogic-community/releases/download/v2.3.6/PLCLogic_LCRTX_Lib.zip) (`File → Retrieve...`).
- **Native identity** — reports `PLG-RTX-C064-0AA0` (`PLCLogic LC-RTX Community`) to SCADA and network scanners while keeping full STEP 7 engineering (`PG`) compatibility.
- **Platform** — runs on Linux (`amd64` and `arm64`, including verified operation on Astra Linux SE 1.8 "Smolensk" in maximum security mode, MIC + MAC); studio and operator screens work in any modern browser on Windows, Linux, or macOS.

## Community Edition limits

- Up to `64 bytes` of external I/O (`PAE + PAA`) across field protocols.
- Unlimited internal `SoftBus (127.0.0.1:102)` and PLC logic blocks.
- Free, non-expiring, no hardware key required. Intended for education and evaluation only — not for industrial production use (see [`EULA.md`](EULA.md)).

## System requirements & hardware sizing

**Software footprint:** single native C/C++ binary (`~3.5 MB` `.deb`: **3.23 MiB** `amd64` / **3.34 MiB** `arm64`, about **13 MiB** installed). Zero Electron, JVM, Node.js, .NET, Python runtime, or external SQL server required.

**Supported OS (Linux only, `OpenSSL >= 3.0`, `systemd`):** **Debian 12+**, **Astra Linux SE 1.8 ("Smolensk", maximum security mode, MIC + MAC)**, **Ubuntu 22.04 LTS+**, **Linux Mint 21+**, **Armbian Bookworm+**, **Raspberry Pi OS Bookworm+ (64-bit)**. Not supported: Debian 11, Ubuntu 20.04, Linux Mint 20.x (`OpenSSL 1.1.1`). `arm64` `.deb` uses `zstd` (`dpkg >= 1.21.18`).

| Tier | Tags / Historian (`1 s`) | CPU / RAM | Storage (`/var/lib/scada`) |
| :--- | :--- | :--- | :--- |
| **Lab / Small SBC** | `≤ 1 000` tags (`≤ 100` archived) | `1–2` cores · `1 GB RAM` | `≥ 8–16 GB` SSD / eMMC |
| **Medium Edge / Bench** | `1 000 – 10 000` tags (`≤ 1 000` archived, `≤ 16` ops) | `2–4` cores · `2 GB RAM` (`558 MB` RSS @ `8k`) | `≥ 64–128 GB` SSD / NVMe / eMMC |
| **Plant Concentrator** | `10 000 – 50 000` tags (all archived, `≤ 64` ops, `32` OPC UA) | `4–8` cores · `4 GB RAM` (`1 625 MB` RSS @ `50k`) | NVMe SSD (size by retention) |
| **High-Density Tags** | `50 000 – 250 000` tags (selective historian) | `8` cores · `4–8 GB RAM` (`1 838 MB` RSS @ `250k`) | NVMe SSD |

**Trend historian storage math (`24 bytes / sample`, uncompressed):** `1` tag @ `1 s` ≈ **`2.07 MB/day`** (`~62 MB/month`); `1` tag @ `100 ms` ≈ **`20.7 MB/day`** (`~622 MB/month`); `100` tags @ `1 s` ≈ `207 MB/day`; `1 000` tags @ `1 s` ≈ `2.07 GB/day`.

> **Wired Ethernet NIC for L2 `PROFINET RT` (`0x8892` / DCP):** Do **not** bridge VirtualBox / VM over Wi-Fi — `802.11` drivers strip or rewrite Layer-2 MAC/EtherType frames, breaking DCP discovery and cyclic `0x8892` I/O. Use a wired Ethernet NIC (or USB-to-Ethernet adapter) in *Bridged* mode. L3 protocols (`HTTPS`, `S7comm :102`, `Modbus TCP :502`, `OPC UA :4840`) work normally over Wi-Fi.
>
> **Storage media (`microSD` vs `SSD / NVMe / industrial eMMC`):** Consumer `microSD` cards wear out quickly under continuous `100 ms` / `1 s` trend historian logging (e.g., `100` tags @ `100 ms` writes `~2.07 GB/day`). Use **NVMe / SATA SSD** or **industrial eMMC** for `/var/lib/scada`.

## Install (v2.3.6)

Download binaries from [Releases](https://github.com/Greeds74/plclogic-community/releases/latest) and verify hashes against [`SHA256SUMS.txt`](SHA256SUMS.txt).

**Linux `.deb` (`amd64` 3.23 MiB / `arm64` 3.34 MiB)**

```bash
sudo apt update && sudo apt install ./plclogic-community_2.3.6_amd64.deb
# or ./plclogic-community_2.3.6_arm64.deb on ARM64
```

Open `https://<host-ip>/`, sign in with the first-boot password (or read it with `sudo cat /var/lib/scada/.initial_admin_password` on hardened Linux installs), and set your admin password.

**VirtualBox (`.ova`, 252 MiB)**

Import `PLCLogic_Community_v2.3.6_x86_64.ova`, set adapter 1 to *Bridged*, start the VM, and open `https://<vm-ip>/`.

**Docker (59 MiB)**

Load `plclogic-lcrtx-community-docker-2.3.6.tar.gz` and start with [`docker-compose.yml`](docker-compose.yml) (`docker compose up -d`). Container mode supports L3 networking only — use `.deb` or bridged `.ova` if you need L2 `PROFINET RT`.

Detailed walkthrough and STEP 7 connection steps: [`QUICKSTART.md`](QUICKSTART.md).

## Links & license

- [Releases & downloads](https://github.com/Greeds74/plclogic-community/releases) · [`SHA256SUMS.txt`](SHA256SUMS.txt) · [`PLCLogic_LCRTX_Lib.zip`](https://github.com/Greeds74/plclogic-community/releases/download/v2.3.6/PLCLogic_LCRTX_Lib.zip)
- [Engineer's Manual (11 sections, RU/EN, A4 print)](https://greeds74.github.io/plclogic-community/manual/?lang=en) · [`QUICKSTART.md`](QUICKSTART.md)
- [`BENCHMARKS.md`](BENCHMARKS.md) · [`SECURITY.md`](SECURITY.md)
- [Issues](https://github.com/Greeds74/plclogic-community/issues) · [Discussions](https://github.com/Greeds74/plclogic-community/discussions)
- [YouTube (@PLCLogic_Official)](https://www.youtube.com/@PLCLogic_Official) · [Episode 1 Walkthrough (3:43)](https://youtu.be/KYnZ9yF04qw) · [Episode 2: 5-Min OVA Quick Start (4:55)](https://youtu.be/PASnDmoGglk) · [Episode 3: STEP 7 Online & Live PID Without STOP (5:28)](https://youtu.be/TS_P_2Bhelw) · [Rutube (Playlist)](https://rutube.ru/plst/1991550)
- [`EULA.md`](EULA.md) · [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)

SIMATIC, STEP 7, WinLC RTX, S7-300/400, and PROFINET are registered trademarks of their respective owners. This project is an independent implementation and is not affiliated with Siemens AG.
