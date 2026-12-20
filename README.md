<div align="center">

<a href="https://plclogic.ru/?lang=en">
  <img src="docs/assets/social-preview.png" alt="PLCLogic LC-RTX &amp; VectorWorX32 SCADA — Community Edition v2.2.1" width="100%">
</a>

# PLCLogic LC-RTX &amp; VectorWorX32 SCADA — Community Edition (`v2.2.1`)

**Clean-Room STEP 7 v5.x (MC7) SoftPLC + Integrated HTML5 Web SCADA / HMI Studio**

[![Release v2.2.1](https://img.shields.io/badge/release-v2.2.1-00b4d8?style=flat-square&logo=github)](https://github.com/Greeds74/plclogic-community/releases/tag/v2.2.1)
[![Official Website](https://img.shields.io/badge/website-plclogic.ru-0f766e?style=flat-square)](https://plclogic.ru/?lang=en)
[![Live Showcase](https://img.shields.io/badge/showcase-GitHub%20Pages-22c55e?style=flat-square&logo=githubpages)](https://greeds74.github.io/plclogic-community/)
[![Linux .deb](https://img.shields.io/badge/Linux%20.deb-2.5%20MiB%20amd64%2Farm64-007a7a?style=flat-square&logo=debian)](https://github.com/Greeds74/plclogic-community/releases/tag/v2.2.1)
[![VirtualBox OVA](https://img.shields.io/badge/VirtualBox-.ova%20251.62%20MiB-1e64c8?style=flat-square&logo=virtualbox)](https://github.com/Greeds74/plclogic-community/releases/tag/v2.2.1)
[![Docker](https://img.shields.io/badge/Docker-linux%2Famd64%2049.19%20MiB-2496ed?style=flat-square&logo=docker)](https://github.com/Greeds74/plclogic-community/releases/tag/v2.2.1)
[![STEP 7 MC7](https://img.shields.io/badge/PLC-STEP%207%20v5.x%20(MC7)-f59e0b?style=flat-square)](#architecture)
[![Languages](https://img.shields.io/badge/UI%20Languages-7%20(EN%2FRU%2FDE%2FIT%2FZH%2FHI%2FAR)-64748b?style=flat-square)](#key-capabilities-v221)
[![License](https://img.shields.io/badge/Community-Free%20Forever-16a34a?style=flat-square)](EULA.md)

[Official Website (plclogic.ru)](https://plclogic.ru/?lang=en) · [Live Showcase](https://greeds74.github.io/plclogic-community/) · [Screenshots](#live-screenshots) · [What is LC-RTX?](LC_RTX_OVERVIEW.md) · [English](#overview) · [Русская версия](#обзор) · [Downloads (`v2.2.1`)](#downloads-v221) · [Quick Start](#quick-start)

</div>

> **Binary Release & Showcase Repository**  
> This repository hosts release distributions, documentation, deployment manifests, and checksums for **PLCLogic LC-RTX-H SoftPLC** and **VectorWorX32 Web SCADA**. Proprietary runtime source code is not published in this repository.

> [!IMPORTANT]
> **Intended Use:** Community Edition `v2.2.1` is intended **strictly for education, training, and product evaluation**. It is **not intended for field deployment or industrial production use**. The authors assume no liability for any damage or consequences resulting from improper or unintended use.

---

## Live Screenshots

All media below was captured directly from a live `v2.2.x` Community instance running the included **`Demo_TCONT_CP_PID.migpkg`** dual-loop bench (`SFB 58 + SFB 206` over local `SoftBus 127.0.0.1:102`, `0 B` external I/O) — a 15-second live recording followed by static HD screenshots.

<p align="center">
  <img src="docs/assets/demo-pid-live.gif" alt="VectorWorX32 Runtime — Live Dual-Loop SFB 58 PID + SFB 206 Step Response (15 s)" width="100%">
  <br>
  <em><b>Live Operator Runtime (15 s):</b> Real-time setpoint steps (<code>SP1: 35% → 78%</code>, <code>SP2: 60% → 28%</code>) on the <code>100 ms</code> historical trend (<code>ARC_SFB58_PID</code>) with PLC write readback confirmation over <code>SoftBus</code>.<br>HD <code>1288×768</code> MP4 plays on the <a href="https://greeds74.github.io/plclogic-community/#screenshots">Live Showcase</a> · <a href="docs/assets/01-pid-runtime-live.png">Static HD PNG</a></em>
</p>

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/assets/02-vectorworx-studio.png" alt="VectorWorX32 HTML5 HMI Studio (1080p)" width="100%">
      <br>
      <sub><b>VectorWorX32 Studio (HTML5)</b> — Browser-based HMI editor with vector symbols, toolbox, property inspector &amp; live preview.</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/assets/03-vectordriver-protocols.png" alt="VectorDriver Studio — Industrial Protocol Drivers" width="100%">
      <br>
      <sub><b>VectorDriver Studio</b> — S7comm (<code>:102</code>), PROFINET DCP/RT (L2 <code>0x8892</code>), Modbus TCP/RTU (<code>:502</code>) &amp; Zero-Invention <code>.scp</code> perimeter.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/assets/04-db21-mc7-inspector.png" alt="Live DB21 Inspector with MC7 Type Descriptors" width="100%">
      <br>
      <sub><b>Live DB Inspector &amp; 1-Click Tag Binder</b> — Direct <code>DB21</code> readout decoded from real <code>.MC7</code> type descriptors with live hex dump.</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/assets/05-community-quota.png" alt="Community Edition External I/O Quota Dialog" width="100%">
      <br>
      <sub><b>Community Quota &amp; Built-In Downloads</b> — <code>64 B</code> external I/O, unlimited <code>SoftBus</code>, Device Root CA &amp; auto-patched STEP 7 demo projects.</sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="docs/assets/06-step7-online-live.png" alt="SIMATIC STEP 7 v5.x Live Online Monitoring — WinLC RTX block list and OB35 LAD SFB 58 RUN" width="100%">
  <br>
  <em><b>Direct STEP 7 v5.x Online Session (<code>TCP :102</code>):</b> <code>SIMATIC Manager</code> online block view (<code>WinLC RTX</code>) on the left and live <code>OB35</code> LAD monitoring (<code>DB58 / SFB 58 TCONT_CP</code>, <code>RUN</code>) on the right.</em>
</p>

---

## Architecture

```mermaid
flowchart LR
    subgraph EXT["Engineering &amp; Field Layer"]
        S7M["SIMATIC STEP 7 v5.x<br/>(S7comm :102)"]
        PNIO["PROFINET RT<br/>(L2 0x8892, .deb / .ova Bridged)"]
        MB["Modbus TCP<br/>(:502)"]
    end

    subgraph CORE["PLCLogic LC-RTX SoftPLC (Linux x86_64 / arm64)"]
        VM["MC7 Virtual Machine<br/>OB1 / OB35 / OB100 / FC / FB / DB"]
        SFB["Native System Blocks<br/>SFB 58 (TCONT_CP) • SFB 206 (PROC_C)"]
        VM <--> SFB
    end

    subgraph SCADA["VectorWorX32 Web SCADA (:443)"]
        SB["SoftBus Zero-Copy<br/>(127.0.0.1:102 — ∞ Unlimited)"]
        UI["HTML5 HMI Studio &amp; Runtime<br/>100 ms Trends • Alarms • RBAC • 7 Langs"]
        SB <--> UI
    end

    S7M <--> VM
    PNIO <--> VM
    MB <--> VM
    VM <--> SB
```

---

## Overview

**PLCLogic LC-RTX & VectorWorX32 SCADA (Community Edition v2.2.1, Linux `amd64` / `arm64`)** is a self-contained industrial automation workbench combining a clean-room **STEP 7 v5.x (MC7) SoftPLC** and an integrated **HTML5 Web SCADA / HMI Studio** — delivered as native **`~2.5 MiB` Linux `.deb` packages** (`amd64` & `arm64`), a **VirtualBox `.ova`** appliance, and a **Docker** image.

> **Linux-Only Runtime:** PLCLogic runtime targets **Linux exclusively** (there is intentionally no Windows runtime port). Engineering Web Studio and operator HMI run in **any modern browser** over `HTTPS :443`, and `SIMATIC STEP 7 v5.x` connects directly over `TCP :102`.

### What Is LC-RTX?
**LC-RTX** is an independent **SoftPLC runtime** that executes native compiled **SIMATIC STEP 7 v5.x (`.MC7`)** machine code directly on Linux (`x86_64` / `arm64`) — not a browser ladder simulator, not a `PLCSIM` wrapper, and not a script transpiler. To `SIMATIC Manager`, it appears as a standard **`WinLC RTX`** station over `S7comm` (`TCP :102`) with block download/upload, `RUN/STOP` control, and live online monitoring ("glasses"). It runs deterministic `OB1 / OB35 / OB100` cycles with native **`SFB 58 (TCONT_CP)`** and **`SFB 206 (PROC_C)`**, parses hardware topology straight from STEP 7 `SDB` blocks (`PROFINET RT` in native `.deb` and `.ova` Bridged mode), and couples cleanly to `VectorWorX32` over unlimited local **`SoftBus (127.0.0.1:102)`**. For a deeper architectural breakdown (including a comparison with `PLCSIM` and hardware S7 CPUs), see [`LC_RTX_OVERVIEW.md`](LC_RTX_OVERVIEW.md).

### Key Capabilities (`v2.2.1`)
- **Native Linux `.deb` Footprint (`~2.5 MiB`, `amd64` & `arm64`)**:
  - Complete SoftPLC runtime, HTML5 Web SCADA UI, demo archives, `systemd` service (with L2 `PROFINET RT` capability), and `nginx` TLS setup in a single `2.46 MiB` (`amd64`) / `2.53 MiB` (`arm64`) package.
  - Non-destructive in-place upgrades preserve `/var/lib/scada`, projects, users, and Device Root CA.
  - `v2.2.1` visual polish: clean `VectorDriver` UI and `0` missing favicon `404` requests.
- **Clean-Room STEP 7 v5.x SoftPLC (`LC-RTX-H`)**:
  - Executes standard SIMATIC STEP 7 v5.x (`.MC7`) blocks (`OB1`, `OB35`, `OB100`, `FC`, `FB`, `DB`, `SFB`, `SFC`) over `S7comm` (`ISO-on-TCP :102`), including online monitoring and block download/upload directly from SIMATIC Manager.
  - Built-in continuous & pulse PID controller **`SFB 58` (`TCONT_CP`)** with PWM output (`QPULSE`) and auto-tuning (`TUN_ON`), plus integrated **`SFB 206` (`PROC_C`)** plant simulator.
- **Integrated `VectorWorX32` Web SCADA & HMI Studio**:
  - Browser-based HMI editor and runtime (`HTTPS :443`) with **7 UI languages** (`EN / RU / DE / IT / ZH / HI / AR`), real-time & historical trends down to **`100 ms`**, alarm journal, RBAC user management, and `.migpkg` one-click project import/export.
  - **Zero-Invention Perimeter**: new installations start completely clean without pre-seeded hidden tags or background scanning outside the active `.scp` configuration.
- **Live DB Inspector (`MC7` Type Descriptors)**:
  - Reads live PLC Data Blocks over `S7comm` and decodes `REAL / BOOL / INT / ...` offsets directly from `.MC7` block descriptors (falling back cleanly to raw hex when absent).
- **Included 1-Click PID Bench & STEP 7 Projects**:
  - Built-in **`Demo_TCONT_CP_PID.migpkg`** (dual-loop `SFB 58` + `SFB 206` SCADA bench with `100 ms` trend `ARC_SFB58_PID`).
  - Ready-to-open STEP 7 v5.x demo projects **`PLCLogic_Community_Demo_LAD.zip`** and **`PLCLogic_Community_Demo_CFC.zip`** (with automatic VM/host IP patching upon download from the web UI).

---

## Editions Overview

| Capability | Community Edition (`v2.2.1`) | Server / IPC Edition | LC-RTX-H Hardware PLC |
|---|---|---|---|
| **External I/O (`PAE + PAA`)** | Up to `64 Bytes` (`≈ 16 REAL / 32 INT`) | Scalable tiers (`128 B+`) | Full hardware I/O |
| **Internal SoftBus (`127.0.0.1:102`)** | **Unlimited (`∞`)** | Unlimited (`∞`) | Unlimited (`∞`) |
| **STEP 7 v5.x (`.MC7`) & `SFB 58` / `SFB 206`** | Included | Included | Included |
| **`VectorWorX32` Web SCADA (`HTTPS :443`)** | Included (`100 ms` trends, 7 langs) | Included | Included |
| **Networking Profile** | `posix_only` (`.deb` & `.ova` support L2 `PROFINET RT`) | Industrial Ethernet | Deterministic Hard-RT |
| **Target Platforms** | Linux `amd64` / `arm64` (`.deb`, `.ova`, Docker) | Linux `amd64` / `arm64` | Dedicated hardware |
| **Licensing & Price** | **Free, non-expiring (education & evaluation only; not for field/industrial use)** | Commercial license | Hardware appliance |

---

## Downloads (`v2.2.1`)

Download binaries and checksums from the GitHub Releases page:  
👉 **[GitHub Releases — `v2.2.1`](https://github.com/Greeds74/plclogic-community/releases/tag/v2.2.1)**

| Artifact | Size | Platform / Format | Purpose |
|---|---:|---|---|
| `plclogic-community_2.2.1_amd64.deb` | `2.46 MiB` | Debian `.deb` (`amd64`, `xz`) | Native Linux package — Debian 11/12, Ubuntu 22.04+, Linux Mint 21+ (`PROFINET RT` ready) |
| `plclogic-community_2.2.1_arm64.deb` | `2.53 MiB` | Debian `.deb` (`arm64`, `zstd`) | Native Linux package — Debian 12+, Ubuntu 22.04+, Armbian Bookworm+ (`dpkg >= 1.21.18`) |
| `PLCLogic_Community_v2.2.1_x86_64.ova` | `251.62 MiB` | VirtualBox (`x86_64`) | Full appliance (Debian + `LC-RTX` + `VectorWorX32` + `PROFINET RT` in Bridged mode) |
| `plclogic-lcrtx-community-docker-2.2.1.tar.gz` | `49.19 MiB` | Docker OCI (`linux/amd64`) | Unprivileged container (`S7comm :102`, `Modbus TCP :502`, `HTTP :80 → HTTPS :443`) |
| [`SHA256SUMS.txt`](SHA256SUMS.txt) | — | Text | SHA-256 verification checksums |
| [`QUICKSTART_COMMUNITY_v2.2.1_EN_RU.md`](QUICKSTART_COMMUNITY_v2.2.1_EN_RU.md) | — | Markdown | Step-by-step `.deb` / `.ova` / Docker & PID demo walkthrough (EN / RU) |
| [`LC_RTX_OVERVIEW.md`](LC_RTX_OVERVIEW.md) | — | Markdown | Technical overview: what LC-RTX is, MC7 VM, SDB PROFINET & SoftBus (EN / RU) |

```text
8ee6742cac4293d766b5c02ae82c9de5f3705a9a8003cc41f43e3fad25458941  plclogic-community_2.2.1_amd64.deb
79999a2ede95b374dbb64247f9f81592feb04f2fa58efb9c3047c220d8d7a1c2  plclogic-community_2.2.1_arm64.deb
d97be6a4b5865a2a9be515bd0128bf688ddb2ad4c721d3560e7d1272162e8656  PLCLogic_Community_v2.2.1_x86_64.ova
d734d9d69a44529dd09af9e59e12ed4214c4a0c4369958084b16ba9bfbc061fd  plclogic-lcrtx-community-docker-2.2.1.tar.gz
```

---

## Quick Start

### Option 1 — Native Linux `.deb` (`amd64` / `arm64`, ~`2.5 MiB`) — Recommended
*Requires Linux (`amd64`: Debian 11/12, Ubuntu 22.04+, Linux Mint 21+; `arm64`: Debian 12+, Ubuntu 22.04+, Armbian Bookworm+ due to `zstd`).*

1. Download the `.deb` for your architecture and verify its hash against [`SHA256SUMS.txt`](SHA256SUMS.txt).
2. Install via `apt` so dependencies (`nginx`, `openssl`, `python3`, etc.) are resolved automatically:
   ```bash
   # x86_64 (amd64)
   sudo apt update && sudo apt install ./plclogic-community_2.2.1_amd64.deb

   # ARM64 (arm64, e.g., Raspberry Pi / RK3588 SBC)
   sudo apt update && sudo apt install ./plclogic-community_2.2.1_arm64.deb
   ```
3. Verify services:
   ```bash
   systemctl status plclogic-rtx nginx --no-pager
   ```
4. Open `https://<HOST-IP>/` (or `https://localhost/`) in any modern browser, accept the self-signed certificate (or install `/api/tls/ca.crt`), click **Sign In** with the auto-filled first-boot password, and set your permanent admin password.
5. Click the **Community / License** badge in the top Web UI bar to download `Demo_TCONT_CP_PID.migpkg` and auto-patched STEP 7 `LAD`/`CFC` demo projects.

### Option 2 — VirtualBox Appliance (`.ova`)
*Host requirements: `2 vCPU`, `2 GB RAM`, `~1 GB` host disk (`16 GB` thin), VirtualBox `6.1 / 7.x`.*

1. Download `PLCLogic_Community_v2.2.1_x86_64.ova` and verify its hash against [`SHA256SUMS.txt`](SHA256SUMS.txt).
2. Import into VirtualBox (`File -> Import Appliance`) and set Network Adapter 1 to **Bridged Adapter**.
3. Boot the VM and note the DHCP IP address shown on the console.
4. Open `http://<VM-IP>` (auto-redirects to `https://<VM-IP>`) and accept the self-signed TLS certificate (or install the downloadable Device Root CA `.crt`). On first boot, `admin` and the generated password are **auto-filled directly in the login form** (no Linux console lookup needed); sign in and set your permanent admin password.
5. Click the **Community / License** badge in the top Web UI bar to download `Demo_TCONT_CP_PID.migpkg` (STEP 7 LAD/CFC demo archives live there too), import it via `File -> Package Manager`, switch CPU to **RUN-P**, and follow [`QUICKSTART_COMMUNITY_v2.2.1_EN_RU.md`](QUICKSTART_COMMUNITY_v2.2.1_EN_RU.md) to connect STEP 7 v5.x.

### Option 3 — Docker (`docker-compose.yml`)
1. Download `plclogic-lcrtx-community-docker-2.2.1.tar.gz` and verify its hash against [`SHA256SUMS.txt`](SHA256SUMS.txt).
2. Load the image and start the container using [`docker-compose.yml`](docker-compose.yml):
   ```bash
   docker load -i plclogic-lcrtx-community-docker-2.2.1.tar.gz
   docker compose up -d
   ```
3. Open `http://localhost` (auto-redirects to `https://localhost`), sign in with the pre-filled first-boot password, and set your permanent admin password.

*(Note: Unprivileged Docker mode runs `posix_only` L3 TCP/UDP networking — `S7comm :102`, `Modbus TCP :502`, `HTTP :80 → HTTPS :443`. Use the native `.deb` or `.ova` appliance in Bridged mode if you need raw L2 `PROFINET RT`.)*

---

## Video Walkthroughs

Short technical walkthrough videos (setup, first-boot login, `.migpkg` import, live STEP 7 v5.x online connection, and `SFB 58` PID/PWM auto-tuning) are in preparation for YouTube and RuTube. Links will be announced in [GitHub Discussions](https://github.com/Greeds74/plclogic-community/discussions).

---

## Support, Bug Reports & Feature Requests

- **Official Website (RU / EN):** **[https://plclogic.ru/?lang=en](https://plclogic.ru/?lang=en)** (editions, hardware line, commercial inquiries)
- **Bug Reports:** [GitHub Issues](https://github.com/Greeds74/plclogic-community/issues)
- **Questions, Demos & Feature Ideas:** [GitHub Discussions](https://github.com/Greeds74/plclogic-community/discussions)

---

## Licensing & Legal Notices

- **End-User License:** [`EULA.md`](EULA.md)
- **Third-Party Software & Licenses:** [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)
- **Trademark Notice:** SIMATIC®, STEP 7®, WinLC RTX®, S7-300®, S7-400®, and PROFINET® are registered trademarks of Siemens AG and/or PROFIBUS & PROFINET International (PI). This project is an independent clean-room implementation and is not affiliated with, endorsed by, or sponsored by Siemens AG.

---

## Обзор

> [!IMPORTANT]
> **Назначение релиза:** Редакция **Community Edition `v2.2.1`** предназначена **сугубо для обучения и ознакомления с продуктом** и **не предназначена для полевого и промышленного использования**. Авторы не несут ответственности за любой ущерб и последствия неправильного или нецелевого применения.

**PLCLogic LC-RTX & VectorWorX32 SCADA (Community Edition v2.2.1, Linux `amd64` / `arm64`)** — готовый программно-аппаратный стенд промышленной автоматизации, объединяющий clean-room SoftPLC уровня **STEP 7 v5.x (MC7)** (`LC-RTX-H`) и встроенную **Web SCADA / HMI-студию `VectorWorX32`**. Поставляется в виде компактных нативных **Linux `.deb` пакетов (`~2.5 МиБ`, `amd64` и `arm64`)**, образа **VirtualBox (`.ova`)** и **Docker-контейнера**.

> **Рантайм только под Linux:** Среда выполнения намеренно выпускается **строго под Linux** (порта рантайма под Windows нет). Веб-студия и клиент оператора работают в **любом современном браузере** по `HTTPS :443`, а `SIMATIC STEP 7 v5.x` подключается по `TCP :102`.

### Что такое LC-RTX?
**LC-RTX** — это независимый **SoftPLC-рантайм**, который напрямую исполняет скомпилированный машинный байткод **SIMATIC STEP 7 v5.x (`.MC7`)** на Linux (`x86_64` / `arm64`) — это не браузерный симулятор, не обёртка над `PLCSIM` и не транслятор логики в скрипты. Для `SIMATIC Manager` узел виден как стандартная станция **`WinLC RTX`** по `S7comm` (`TCP :102`) с загрузкой/выгрузкой блоков, управлением `RUN/STOP` и онлайн-мониторингом «в очках». Ядро выполняет циклы `OB1 / OB35 / OB100` с нативными **`SFB 58 (TCONT_CP)`** и **`SFB 206 (PROC_C)`**, читает топологию напрямую из системных блоков **`SDB`** (`PROFINET RT` в нативном `.deb` и в режиме Bridged `.ova`) и связано с `VectorWorX32` по безлимитной локальной шине **`SoftBus (127.0.0.1:102)`**. Подробный архитектурный разбор и сравнение с `PLCSIM` и аппаратными ПЛК S7 вынесены в [`LC_RTX_OVERVIEW.md`](LC_RTX_OVERVIEW.md#русская-версия).

### Основные возможности (`v2.2.1`)
- **Нативные `.deb` пакеты (`~2.5 МиБ`, `amd64` и `arm64`)**:
  - Весь SoftPLC, HTML5 Web SCADA, демопроекты и настройка `systemd` / `nginx` в одном пакете `2.46 МиБ` (`amd64`, `xz`) или `2.53 МиБ` (`arm64`, `zstd` для Debian 12+ / Ubuntu 22.04+ / Armbian Bookworm+).
  - Безопасное обновление поверх сохраняет `/var/lib/scada`, проекты, пользователей и Device Root CA.
  - В `v2.2.1` устранены ошибки `404` по favicon и очищена вёрстка `VectorDriver`.
- **SoftPLC стандарта STEP 7 v5.x (`LC-RTX-H`)**:
  - Нативное исполнение байткода `.MC7` (`OB1`, `OB35`, `OB100`, `FC`, `FB`, `DB`, `SFB`, `SFC`) по `S7comm` (`TCP :102`), включая загрузку/выгрузку блоков и онлайн-мониторинг из SIMATIC Manager.
  - Встроенный ПИД-регулятор **`SFB 58` (`TCONT_CP`)** с ШИМ-выходом (`QPULSE`) и автонастройкой (`TUN_ON`) + имитатор объекта **`SFB 206` (`PROC_C`)**.
- **Встроенная Web SCADA `VectorWorX32`**:
  - Редактор мнемосхем и Runtime в браузере (`HTTPS :443`), **7 языков интерфейса** (`EN / RU / DE / IT / ZH / HI / AR`), тренды с шагом до **`100 мс`**, журнал тревог, RBAC и пакетный импорт/экспорт `.migpkg`.
  - Принцип **`Zero-Invention`**: чистый старт без скрытых тегов и фонового опроса за пределами активного проекта `.scp`.
- **Квота Community Edition**:
  - До **`64 байт` внешнего ввода-вывода** (`PAE + PAA`) по `S7comm` (`:102`), `Modbus TCP` (`:502`) и `PROFINET RT` (в нативном `.deb` и в `.ova` при сетевом мосте Bridged).
  - **Безлимитная внутренняя шина SoftBus (`127.0.0.1:102`)** для обучения, отладки ПИД-регулирования и локальной визуализации.
  - Бесплатно, бессрочно, без USB-токена и активации (только обучение и ознакомление — не для полевого и промышленного использования).
- **Готовый стенд из коробки**:
  - Пакет в 1 клик **`Demo_TCONT_CP_PID.migpkg`** (2 контура `SFB 58 + SFB 206`, тренд `100 мс`).
  - Исходные проекты STEP 7 **`PLCLogic_Community_Demo_LAD.zip`** и **`PLCLogic_Community_Demo_CFC.zip`** (IP узла/ВМ автоматически подставляется при скачивании через веб-интерфейс).

### Ссылки и обратная связь
- **Официальный сайт (RU / EN):** **[https://plclogic.ru](https://plclogic.ru)** (редакции, аппаратные контроллеры, поставки)
- **Онлайн-витрина (GitHub Pages):** **[https://greeds74.github.io/plclogic-community/?lang=ru](https://greeds74.github.io/plclogic-community/?lang=ru)**
- **Инструкция по установке и запуску демо:** [`QUICKSTART_COMMUNITY_v2.2.1_EN_RU.md`](QUICKSTART_COMMUNITY_v2.2.1_EN_RU.md)
- **Технический обзор LC-RTX (EN / RU):** [`LC_RTX_OVERVIEW.md`](LC_RTX_OVERVIEW.md#русская-версия)
- **Загрузка пакетов и образов (`v2.2.1`):** **[GitHub Releases `v2.2.1`](https://github.com/Greeds74/plclogic-community/releases/tag/v2.2.1)** + [`SHA256SUMS.txt`](SHA256SUMS.txt)
- **Обратная связь:** **[GitHub Issues](https://github.com/Greeds74/plclogic-community/issues)** (ошибки) · **[GitHub Discussions](https://github.com/Greeds74/plclogic-community/discussions)** (вопросы и идеи)

---

Copyright (c) 2018-2026 PLCLogic Project
