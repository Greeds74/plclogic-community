# Third-Party Notices & Open-Source Attributions

**PLCLogic LC-RTX SoftPLC & VectorWorX32 SCADA — Community Edition (`v2.3.4`)**

The binary distributions of PLCLogic Community Edition include or dynamically link against the following third-party open-source components, whose respective licenses and copyrights remain in full force:

---

## 1. Linked Runtime Libraries

| Component | Purpose | License |
|---|---|---|
| **Eclipse ThreadX Quartet (`v6.4.1`)**<br>(`threadx`, `filex`, `netxduo`, `usbx`) | Embedded RTOS kernel, transactional storage layer (`FileX`), TCP/IP & crypto stack (`NetX Duo`), and USB stack (`USBX`) | **MIT License**<br>Copyright (c) Microsoft Corporation / Eclipse Foundation |
| **`miniz`** | Single-file deflate/ZIP compression library for `.plcpkg` / `.migpkg` / STEP 7 archive handling | **MIT License**<br>Copyright (c) 2013-2014 RAD Game Tools and Valve Software<br>Copyright (c) 2010-2014 Rich Geldreich and Tenacious Software LLC |
| **OpenSSL (`libcrypto`)** | Cryptographic primitives, TLS & hashing (`PBKDF2`, `SHA-256`, `ECDSA` / `RSA`) | **Apache License 2.0**<br>Copyright (c) The OpenSSL Project Authors |
| **`libusb-1.0`** | Userspace USB device access library (dynamically linked shared library) | **GNU Lesser General Public License v2.1 (`LGPL-2.1`)** |
| **`open62541` (`v1.5.11`, `libopen62541.so.1.5`)** | Embedded OPC UA Server library (unmodified upstream dynamically linked shared library, OpenSSL 3.x crypto backend; PubSub/Events/mDNS disabled).<br>Upstream tag: `https://github.com/open62541/open62541/releases/tag/v1.5.11`<br>Commit: `0efcedd79fde32de822acac48d1fc38007cea9ea` | **Mozilla Public License 2.0 (`MPL-2.0`)**<br>Copyright (c) the open62541 authors<br>Full license text bundled as `MPL-2.0.txt` |

---

## 2. Container & Virtual Appliance Infrastructure

| Component | Purpose | License |
|---|---|---|
| **`nginx`** | HTTPS reverse proxy & static web UI delivery (used by `.deb`, `.ova`, and Docker container) | **2-Clause BSD License**<br>Copyright (c) Igor Sysoev / Nginx, Inc. |
| **Debian GNU/Linux (`Bookworm`) & Linux Kernel** | Base OS userland, `systemd`, `systemd-networkd`, `openssh-server`, and kernel in `.ova` / Docker image | **Upstream Open-Source Licenses (`GPL-2.0`, `LGPL`, `MIT`, `BSD`, `Apache-2.0`)**<br>Official Debian binary packages |

Complete license texts and copyright notices for Debian packages included in the appliance/container are preserved inside `/usr/share/common-licenses/` in the installed environment (and available from upstream Debian Bookworm repositories).

---

## 3. Clean-Room Implementation & Trademarks

- The `LC-RTX-H` MC7 Virtual Machine, `S7comm` protocol server/client, `IEC 60870-5-104` Server/Client (`0` GPL / no `lib60870`), `SFB`/`SFC` implementations, and `VectorWorX32` HMI/SCADA engine are **100% original clean-room implementations**.
- **SIMATIC®**, **STEP 7®**, **WinLC RTX®**, **S7-300®**, and **S7-400®** are registered trademarks of **Siemens AG**.
- **PROFINET®** is a registered trademark of **PROFIBUS & PROFINET International (PI)**.
- Mention of these trademarks is strictly for compatibility and educational reference; PLCLogic Community Edition is an independent product and is neither affiliated with nor endorsed by Siemens AG or PI.

---

Copyright (c) 2018-2026 PLCLogic Project
