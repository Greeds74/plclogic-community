# PLCLogic LC-RTX & VectorWorX32

STEP 7 v5.x (`.MC7`) SoftPLC and browser-based Web SCADA for Linux.

[Русский](README.ru.md) · [Releases](https://github.com/Greeds74/plclogic-community/releases/latest) · [Manual (RU/EN)](https://greeds74.github.io/plclogic-community/manual/?lang=en) · [Quick Start](QUICKSTART.md) · [Overview](LC_RTX_OVERVIEW.md) · [Benchmarks](BENCHMARKS.md) · [Security](SECURITY.md)

This repository hosts binary releases, checksums, and setup guides for Community Edition `v2.3.3`. Runtime source code is not published here.

<p align="center">
  <img src="docs/assets/demo-pid-live.gif" alt="VectorWorX32 Runtime PID trend" width="100%">
  <br>
  <sub>Two PID loops (<code>SFB 58</code>) with 100 ms trending in VectorWorX32 over local <code>SoftBus</code>.</sub>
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

- `LC-RTX` SoftPLC running compiled STEP 7 v5.x (`.MC7`) blocks (`OB`, `FB`, `FC`, `DB`) with online monitoring, VAT tables, and built-in `SFB 58` (PID / PWM) and `SFB 206`.
- `VectorWorX32` HTML5 HMI editor and operator runtime over `HTTPS :443` with 100 ms historical trends, alarm journal, user roles, and 7 UI languages.
- `S7comm (:102)`, `PROFINET RT` (L2 `0x8892` in `.deb` and bridged `.ova`), and `Modbus TCP (:502)` drivers, plus a live DB inspector reading `.MC7` type descriptors.
- Built-in **OPC UA Server (`opc.tcp://:4840`)** powered by `open62541` (`MPL-2.0`): `Basic256Sha256`, `Aes128_Sha256_RsaOaep`, and `Aes256_Sha256_RsaPss` (`SignAndEncrypt`), X.509 PKI trust list in the Web UI, RBAC, `Description` / `EngineeringUnits` (UNECE) / `EURange` metadata, 2D array IDs (`ARR[i,j]`), `SFB 302` DMZ coupling (`64` slots, `MODE=1` RO / `MODE=2` RW), live hot-reload without PLC restart, and **OPC UA HDA (`HistoryRead` over `TRB2`)** with `ReadRaw`, `ReadAtTime`, and all 10 `ReadProcessed` aggregates (strictly read-only, disabled by default via `hda_enabled=false`, runs off `Core 6`).
- Clean-room **IEC 60870-5-104** Server (`TCP :2404`, lock-free `1 ms` `SOE` ring `4096`) and Master (`iec104-core`, up to `128` RTUs, disabled by default) with precision **`C_CS_NA_1`** time sync (`SO_TIMESTAMPNS` + `RTT/2`, `0 CAP_SYS_TIME` on runtime via isolated `plclogic-sysconfigd`).
- Large-project Studio UI (`9 000+` tags) with unified `VxTagIndex` (`< 20 ms` Data Browser), paginated Alarm/Archive/IOA registries, bulk tag actions, and per-user **Runtime/Kiosk** policy (`Start in Runtime` / `Show Editor`, anti-lockout `Admin L3`, `token_ver` revocation).
- Scaled external channels to `128` nodes per channel (S7 client/server, passive peers, Modbus TCP, IEC 104; `SFB 302` fixed at `64`), `20` built-in **ISA-101 2.5D/3D** presets + compact Sparkline, and updated offline bilingual manual (`/help.html`, §5.1 IEC 104).
- Read-only node `HWID` with **Copy HWID** button in `Help → EXO Licenses` (Community stays free with zero DRM, zero license files, and a fixed `64 B` quota), plus `.vxlib` symbol export in `Object Library`.
- Built-in PID demo package (`Demo_TCONT_CP_PID.migpkg`), sample STEP 7 `LAD` / `CFC` projects downloadable from the web UI, and standalone STEP 7 v5.x system library [`PLCLogic_LCRTX_Lib.zip`](https://github.com/Greeds74/plclogic-community/releases/download/v2.3.3/PLCLogic_LCRTX_Lib.zip) (`SFB 300/301/302` & `PID Control`, `File → Retrieve...`).
- Runs on Linux (`amd64` and `arm64`); studio and operator screens work in any modern browser on Windows, Linux, or macOS.

## Community Edition limits

- Up to `64 bytes` of external I/O (`PAE + PAA`) across field protocols.
- Unlimited internal `SoftBus (127.0.0.1:102)` and PLC logic blocks.
- Free, non-expiring, no hardware key required. Intended for education and evaluation only — not for industrial production use (see [`EULA.md`](EULA.md)).

## System requirements & hardware sizing

**Software footprint:** native `.deb` is **`3.20 MiB`** (`amd64`) / **`3.31 MiB`** (`arm64`), **`13.0 MiB` installed** (`Installed-Size: 13 340 KiB`). Zero JVM, Node.js, .NET, or external SQL engine required.

**Supported OS (Linux only, `OpenSSL >= 3.0`, `systemd`):** **Debian 12+**, **Ubuntu 22.04 LTS+**, **Linux Mint 21+**, **Armbian Bookworm+**, **Raspberry Pi OS Bookworm+ (64-bit)**. Not supported: Debian 11, Ubuntu 20.04, Linux Mint 20.x (`OpenSSL 1.1.1`). `arm64` `.deb` uses `zstd` (`dpkg >= 1.21.18`).

| Tier | Tags / Historian (`1 s`) | CPU / RAM | Storage (`/var/lib/scada`) |
| :--- | :--- | :--- | :--- |
| **Lab / Small SBC** | `≤ 1 000` tags (`≤ 100` archived) | `1–2` cores · `1 GB RAM` | `≥ 8–16 GB` SSD / eMMC |
| **Medium Edge / Bench** | `1 000 – 10 000` tags (`≤ 1 000` archived, `≤ 16` ops) | `2–4` cores · `2 GB RAM` (`558 MB` RSS @ `8k`) | `≥ 64–128 GB` SSD / NVMe / eMMC |
| **Plant Concentrator** | `10 000 – 50 000` tags (all archived, `≤ 64` ops, `32` OPC UA) | `4–8` cores · `4 GB RAM` (`1 625 MB` RSS @ `50k`) | NVMe SSD (size by retention) |
| **High-Density Tags** | `50 000 – 250 000` tags (selective historian) | `8` cores · `4–8 GB RAM` (`1 838 MB` RSS @ `250k`) | NVMe SSD |

**`TRB2` historian storage math (`24 bytes / sample`, uncompressed):** `1` tag @ `1 s` ≈ **`2.07 MB/day`** (`~62 MB/month`); `1` tag @ `100 ms` ≈ **`20.7 MB/day`** (`~622 MB/month`); `100` tags @ `1 s` ≈ `207 MB/day`; `1 000` tags @ `1 s` ≈ `2.07 GB/day`.

> **Wired Ethernet NIC for L2 `PROFINET RT` (`0x8892` / DCP):** Do **not** bridge VirtualBox / VM over Wi-Fi — `802.11` drivers strip or rewrite Layer-2 MAC/EtherType frames, breaking DCP discovery and cyclic `0x8892` I/O. Use a wired Ethernet NIC (or USB-to-Ethernet adapter) in *Bridged* mode. L3 protocols (`HTTPS`, `S7comm :102`, `Modbus TCP :502`, `OPC UA :4840`) work normally over Wi-Fi.
>
> **Storage media (`microSD` vs `SSD / NVMe / industrial eMMC`):** Consumer `microSD` cards wear out quickly under continuous `100 ms` / `1 s` `TRB2` historian logging (e.g., `100` tags @ `100 ms` writes `~2.07 GB/day`). Use **NVMe / SATA SSD** or **industrial eMMC** for `/var/lib/scada`.

## Install (v2.3.3)

Download binaries from [Releases](https://github.com/Greeds74/plclogic-community/releases/latest) and verify hashes against [`SHA256SUMS.txt`](SHA256SUMS.txt).

**Linux `.deb` (`amd64` 3.20 MiB / `arm64` 3.31 MiB)**

```bash
sudo apt update && sudo apt install ./plclogic-community_2.3.3_amd64.deb
# or ./plclogic-community_2.3.3_arm64.deb on ARM64
```

Open `https://<host-ip>/`, sign in with the first-boot password pre-filled on the login page, and set your admin password.

**VirtualBox (`.ova`, 252 MiB)**

Import `PLCLogic_Community_v2.3.3_x86_64.ova`, set adapter 1 to *Bridged*, start the VM, and open `https://<vm-ip>/`.

**Docker (59 MiB)**

Load `plclogic-lcrtx-community-docker-2.3.3.tar.gz` and start with [`docker-compose.yml`](docker-compose.yml) (`docker compose up -d`). Container mode supports L3 networking only — use `.deb` or bridged `.ova` if you need L2 `PROFINET RT`.

Detailed walkthrough and STEP 7 connection steps: [`QUICKSTART.md`](QUICKSTART.md).

## Links & license

- [Releases & downloads](https://github.com/Greeds74/plclogic-community/releases) · [`SHA256SUMS.txt`](SHA256SUMS.txt) · [`PLCLogic_LCRTX_Lib.zip`](https://github.com/Greeds74/plclogic-community/releases/download/v2.3.3/PLCLogic_LCRTX_Lib.zip)
- [Engineer's Manual (11 sections, RU/EN, A4 print)](https://greeds74.github.io/plclogic-community/manual/?lang=en) · [`QUICKSTART.md`](QUICKSTART.md)
- [`BENCHMARKS.md`](BENCHMARKS.md) · [`SECURITY.md`](SECURITY.md)
- [Issues](https://github.com/Greeds74/plclogic-community/issues) · [Discussions](https://github.com/Greeds74/plclogic-community/discussions)
- [`EULA.md`](EULA.md) · [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)

SIMATIC, STEP 7, WinLC RTX, S7-300/400, and PROFINET are registered trademarks of their respective owners. This project is an independent implementation and is not affiliated with Siemens AG.
