# PLCLogic LC-RTX & VectorWorX32

STEP 7 v5.x (`.MC7`) SoftPLC and browser-based Web SCADA for Linux.

[Русский](README.ru.md) · [Releases](https://github.com/Greeds74/plclogic-community/releases/latest) · [Manual (RU/EN)](https://greeds74.github.io/plclogic-community/manual/?lang=en) · [Quick Start](QUICKSTART.md) · [Overview](LC_RTX_OVERVIEW.md) · [Benchmarks](BENCHMARKS.md) · [Security](SECURITY.md)

This repository hosts binary releases, checksums, and setup guides for Community Edition `v2.3.2`. Runtime source code is not published here.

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
- Scaled external channels to `128` nodes per channel (S7 client/server, passive peers, Modbus TCP peers/jobs; `SFB 302` fixed at `64`), paginated `VectorDriver` tables (`50/100/200`) for `8 000+` tags, `20` built-in **ISA-101 2.5D/3D** presets + compact Sparkline, and embedded offline bilingual manual (`/help.html`).
- Read-only node `HWID` with **Copy HWID** button in `Help → EXO Licenses` (Community stays free with zero DRM, zero license files, and a fixed `64 B` quota), plus `.vxlib` symbol export in `Object Library`.
- Built-in PID demo package (`Demo_TCONT_CP_PID.migpkg`), sample STEP 7 `LAD` / `CFC` projects downloadable from the web UI, and standalone STEP 7 v5.x system library [`PLCLogic_LCRTX_Lib.zip`](https://github.com/Greeds74/plclogic-community/releases/download/v2.3.2/PLCLogic_LCRTX_Lib.zip) (`SFB 300/301/302` & `PID Control`, `File → Retrieve...`).
- Runs on Linux (`amd64` and `arm64`); studio and operator screens work in any modern browser on Windows, Linux, or macOS.

## Community Edition limits

- Up to `64 bytes` of external I/O (`PAE + PAA`) across field protocols.
- Unlimited internal `SoftBus (127.0.0.1:102)` and PLC logic blocks.
- Free, non-expiring, no hardware key required. Intended for education and evaluation only — not for industrial production use (see [`EULA.md`](EULA.md)).

## Install (v2.3.2)

Download binaries from [Releases](https://github.com/Greeds74/plclogic-community/releases/latest) and verify hashes against [`SHA256SUMS.txt`](SHA256SUMS.txt).

**Linux `.deb` (`amd64` 3.09 MiB / `arm64` 3.20 MiB)**

```bash
sudo apt update && sudo apt install ./plclogic-community_2.3.2_amd64.deb
# or ./plclogic-community_2.3.2_arm64.deb on ARM64
```

Open `https://<host-ip>/`, sign in with the first-boot password pre-filled on the login page, and set your admin password.

**VirtualBox (`.ova`, 252 MiB)**

Import `PLCLogic_Community_v2.3.2_x86_64.ova`, set adapter 1 to *Bridged*, start the VM, and open `https://<vm-ip>/`.

**Docker (59 MiB)**

Load `plclogic-lcrtx-community-docker-2.3.2.tar.gz` and start with [`docker-compose.yml`](docker-compose.yml) (`docker compose up -d`). Container mode supports L3 networking only — use `.deb` or bridged `.ova` if you need L2 `PROFINET RT`.

Detailed walkthrough and STEP 7 connection steps: [`QUICKSTART.md`](QUICKSTART.md).

## Links & license

- [Releases & downloads](https://github.com/Greeds74/plclogic-community/releases) · [`SHA256SUMS.txt`](SHA256SUMS.txt) · [`PLCLogic_LCRTX_Lib.zip`](https://github.com/Greeds74/plclogic-community/releases/download/v2.3.2/PLCLogic_LCRTX_Lib.zip)
- [Engineer's Manual (11 sections, RU/EN, A4 print)](https://greeds74.github.io/plclogic-community/manual/?lang=en) · [`QUICKSTART.md`](QUICKSTART.md)
- [`BENCHMARKS.md`](BENCHMARKS.md) · [`SECURITY.md`](SECURITY.md)
- [Issues](https://github.com/Greeds74/plclogic-community/issues) · [Discussions](https://github.com/Greeds74/plclogic-community/discussions)
- [`EULA.md`](EULA.md) · [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)

SIMATIC, STEP 7, WinLC RTX, S7-300/400, and PROFINET are registered trademarks of their respective owners. This project is an independent implementation and is not affiliated with Siemens AG.
