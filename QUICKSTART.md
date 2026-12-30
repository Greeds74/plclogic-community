# PLCLogic LC-RTX & VectorWorX32 — Quick Start Guide (EN / RU)

**Copyright (c) 2018-2026 PLCLogic Project**

Community Edition `v2.3.6` runs on Linux (`amd64` / `arm64`) with no dongle or license key required. Web Studio and HMI open in any modern browser over `HTTPS :443`, `SIMATIC STEP 7 v5.x` connects over `TCP :102`, and the built-in **OPC UA Server** (`opc.tcp://:4840`, disabled by default until enabled by the administrator) exposes `SFB 302` DMZ buffers with `Basic256Sha256`, `Aes128_Sha256_RsaOaep`, and `Aes256_Sha256_RsaPss` X.509 PKI and RBAC. It includes unlimited internal `OB/FC/FB/DB/SFB/SFC` blocks, a `64 B` combined external I/O limit (across `PROFINET RT`, `Modbus TCP`, `S7 Partner`, `OPC UA SFB 302`, and external `.SCP` SCADA tags), and a built-in `SFB 58 (TCONT_CP)` closed-loop PID demo.

> **Intended Use Notice / Назначение релиза:** Community Edition `v2.3.6` is intended strictly for education and product evaluation and is **not intended for field deployment or industrial production use**. The authors assume no liability for any damage or consequences resulting from improper or unintended use. See [`EULA.md`](EULA.md). / Редакция Community Edition `v2.3.6` предназначена сугубо для обучения и ознакомления с продуктом и **не предназначена для полевого и промышленного использования**. Авторы не несут ответственности за любой ущерб и последствия неправильного или нецелевого применения. См. [`EULA.md`](EULA.md).

### Verified Release Artifacts (v2.3.6)

| Artifact | Size | Compression / Target | SHA-256 |
| --- | --- | --- | --- |
| `plclogic-community_2.3.6_amd64.deb` | `3 391 040 B` (`3.23 MiB`) | `xz` · Debian 12+, Ubuntu 22.04+, Linux Mint 21+, Astra Linux SE 1.8 | `ff5cb9a4b1ab740ee69d3426ef80582c7d871701c16db02eb7b3b59e85ede565` |
| `plclogic-community_2.3.6_arm64.deb` | `3 498 406 B` (`3.34 MiB`) | `zstd` (`dpkg >= 1.21.18`) · Debian 12+, Ubuntu 22.04+, Armbian Bookworm+ | `52df4536e68f096bf1fe916f94faae926a282cc2500f28ec77a658d6d1d9e128` |
| `PLCLogic_Community_v2.3.6_x86_64.ova` | `264 734 720 B` (`252.47 MiB`) | VirtualBox `x86_64` (`2 vCPU / 2 GB RAM`) | `517873c3c8af111638d162a4788555e3f59f2e4c70b680841b7b1177729ca115` |
| `plclogic-lcrtx-community-docker-2.3.6.tar.gz` | `62 322 417 B` (`59.44 MiB`) | Docker OCI (`linux/amd64`) | `990eb6dd4087511333239dba87937ba172ca95fa3faa94d71c7f4dfddf60e34b` |
| `PLCLogic_LCRTX_Lib.zip` | `119 727 B` (`0.11 MiB`) | STEP 7 v5.x System Library (`SFB 300/301/302`, PID) | `ed24291741e6cb09951fb2396bd8046b7001029f3b99ab111b1393a6f5f3a2b8` |

Verify all downloaded files before installation:

```bash
sha256sum -c SHA256SUMS.txt
```

---

## 1. Quick Start Guide (English — First Steps)

### 1.1 Native Linux `.deb` Package (`amd64` / `arm64`, ~`3.23 MiB`) — Recommended

The native `.deb` package installs the complete `LC-RTX` SoftPLC runtime, `VectorWorX32` HTML5 Web SCADA UI, sample archives, and `systemd` / `nginx` configuration in **`~3.23 MiB`** with no container overhead.

- **Linux-Only Runtime:** PLCLogic runtime runs strictly on Linux (`amd64` or `arm64`). There is no Windows runtime port — open Web Studio / HMI from any desktop browser over `HTTPS :443` and connect `SIMATIC STEP 7 v5.x` over `TCP :102`.
- **Dependencies (auto-resolved by `apt`):** `openssl (>= 3.0)`, `nginx`, `systemd`, `iproute2`, `libusb-1.0-0`, `libssl3t64 | libssl3`, `libstdc++6`, `python3`.
- **OS & OpenSSL 3.0 Floor (Footprint: `13.0 MiB` installed):** Requires **`OpenSSL >= 3.0`** — Debian 12+, Ubuntu 22.04 LTS+, Linux Mint 21+, Astra Linux SE 1.8 ("Smolensk", maximum security mode, MIC + MAC), Armbian Bookworm+, Raspberry Pi OS Bookworm+ (64-bit). **Not supported:** Debian 11, Ubuntu 20.04, Linux Mint 20.x (`OpenSSL 1.1.1`). `amd64` `.deb` uses `xz`; `arm64` `.deb` uses **`zstd`** (`dpkg >= 1.21.18`). `plclogic-community_2.3.6_arm64.deb` uses **`zstd`** (`dpkg >= 1.21.18`: **Debian 12+ / Ubuntu 22.04+ / Armbian Bookworm+**).

#### Step 1 — Install the Package
On `x86_64` (`amd64`):
```bash
sudo apt update && sudo apt install ./plclogic-community_2.3.6_amd64.deb
```
On `ARM64` (`arm64`, e.g., Raspberry Pi / RK3588 SBC running Debian 12+ / Armbian Bookworm+):
```bash
sudo apt update && sudo apt install ./plclogic-community_2.3.6_arm64.deb
```

> **Upgrading an existing `.deb` installation:** Running the same `apt install` command (or `sudo dpkg -i`) performs a **non-destructive in-place upgrade** — `/var/lib/scada`, your projects, HMI screens, user accounts, and Device Root CA certificate are preserved.

#### Step 2 — Verify Services
```bash
systemctl status plclogic-rtx nginx --no-pager
```
- The `plclogic-rtx.service` unit runs with `CAP_NET_RAW`, `CAP_NET_ADMIN`, `CAP_SYS_NICE`, `CAP_IPC_LOCK`, `CAP_NET_BIND_SERVICE`, and `AF_PACKET` — enabling **native Layer-2 `PROFINET RT (0x8892)`** directly on the host NIC.
- Network sandbox restricts access to local RFC1918 / link-local ranges (`IPAddressDeny=any`, `IPAddressAllow=localhost 10.0.0.0/8 172.16.0.0/12 192.168.0.0/16 169.254.0.0/16`).

#### Step 3 — First-Boot Web Studio Login
1. Open **`https://<HOST-IP>/`** (or `https://localhost/` on the same machine) in any modern browser. Accept the self-signed certificate once, or download & trust `https://<HOST-IP>/api/tls/ca.crt`.
2. On the **First-Boot Login** dialog, username `admin` and the unique auto-generated temporary password are **prefilled automatically** — click **Sign In** and set your permanent password.
3. Immediately after saving, `/var/lib/scada/.initial_admin_password` is permanently deleted from disk.
4. Click the **Community / License** badge in the top bar to download `Demo_TCONT_CP_PID.migpkg` and STEP 7 `LAD` / `CFC` demo archives (automatically configured with your host IP).

#### Step 4 — Uninstall (Optional)
```bash
sudo apt remove plclogic-community      # Keeps /var/lib/scada data
# or remove package only after backing up your projects:
sudo apt purge plclogic-community
```

---

### 1.2 Virtual Machine (`.ova` — VirtualBox / VMware / Proxmox)

#### Step 1 — Import the Appliance
1. Open **Oracle VM VirtualBox** and choose **File → Import Appliance…**.
2. Select `PLCLogic_Community_v2.3.6_x86_64.ova`.
3. Confirm the imported hardware profile:
   - **Guest OS:** `Debian (64-bit)`
   - **CPU / RAM:** `2 vCPU` / `2048 MB RAM`
   - **Storage:** `SATA AHCI` (`16 GiB` thin virtual disk)
   - **Network Adapter:** `Intel PRO/1000 MT Desktop (82540EM)`
4. **MAC Address Policy:** For a single VM, the default is fine. If you import multiple copies on the same LAN, select **"Generate new MAC addresses for all network adapters"**.
5. Click **Import**.

#### Step 2 — Network Configuration (Before First Boot)

> **Wired Ethernet NIC required for L2 `PROFINET RT` (`0x8892` / DCP):** Do **not** select a Wi-Fi adapter for *Bridged* networking — `802.11` drivers strip or rewrite Layer-2 MAC/EtherType frames, preventing DCP discovery and cyclic `0x8892`. Use a wired Ethernet NIC (or USB-to-Ethernet adapter). L3 protocols (`HTTPS`, `S7comm :102`, `Modbus TCP :502`, `OPC UA :4840`) work over Wi-Fi normally.
>
> **Storage media warning:** Avoid consumer `microSD` cards for continuous `100 ms` / `1 s` trend historian logging (`24 B/sample`: `100` tags @ `100 ms` ≈ `2.07 GB/day`). Use **NVMe / SATA SSD** or **industrial eMMC** for `/var/lib/scada`.

The `.ova` ships with `NAT` for maximum portability across hosts. To access Web Studio from your host browser, connect SIMATIC STEP 7 over the LAN, or use PROFINET RT (`L2 0x8892`):
1. Open **Settings → Network → Adapter 1** on the imported VM.
2. Change **Attached to** from `NAT` to **Bridged Adapter** and select your active LAN/Wi-Fi NIC.
3. Click **OK**.

> **Already booted with NAT (`10.0.2.15`)?**  
> In the running VM window, open **Devices → Network → Network Settings…**, switch **Adapter 1** to **Bridged Adapter**, log into the local console (`plclogic` / `plclogic`), and run:
> ```bash
> sudo reboot
> ```
> On reboot, `firstboot` automatically acquires the LAN DHCP address, reissues the TLS server certificate with the new IP in its Subject Alternative Name (SAN), and updates the TTY1 banner.

#### Step 3 — Start the VM (`< 60 s` Boot)
Start the virtual machine. Within 60 seconds, the **TTY1 console banner** prints the exact endpoints for your VM:
- **`https://<VM_IP>/`** — VectorWorX32 Web Studio (SCADA & HMI)
- **`https://<VM_IP>/lcrtx.html`** — LC-RTX SoftPLC Panel (Diagnostics, Cycle, Blocks, I/O Quota)
- **`https://<VM_IP>/api/tls/ca.crt`** — Unique per-VM Device Root CA certificate
- **`<VM_IP>:102`** — STEP 7 S7comm TCP endpoint (`Rack 0, Slot 2`)

#### Step 4 — First-Boot Web Studio Login
1. On your host browser, navigate to `https://<VM_IP>/` (accept the self-signed/Device CA prompt once, or install `https://<VM_IP>/api/tls/ca.crt` into **Trusted Root Certification Authorities**).
2. On the **First-Boot Login** dialog, username `admin` and the unique auto-generated temporary password are **prefilled automatically** — simply click **Sign In**.
3. On the **Mandatory Password Change** dialog, the **Current Password** field is also **prefilled automatically** — enter your own new password twice and save.
4. Immediately after saving, `/var/lib/scada/.initial_admin_password` is permanently deleted from disk and first-boot autofill is disabled forever.
   > **Security Note:** Do not expose a freshly booted Community VM directly to the public internet before completing this first password change.
   > *(Optional CLI check on TTY1 with `plclogic` / `plclogic`: `sudo cat /var/lib/scada/.initial_admin_password` while still active.)*

#### Step 5 — Connect SIMATIC STEP 7 & Explore the Live `SFB 58 (TCONT_CP)` Demo
- **Built-In Live SoftPLC Program:** `LC-RTX` runs `SFB 58 (TCONT_CP)` closed-loop PID logic (`DB21` + `DB58`) in `OB35` out of the box at **`0/64 B` external I/O**.
- **Clean `VectorWorX32` Workspace + One-Click PID Demo:** Web Studio starts with an empty `.SCP` workspace (`0` pre-created tags). For an instant dual-loop PID visualization, download `https://<VM_IP>/samples/Demo_TCONT_CP_PID.migpkg` and import it via **File → Package Manager → Import** (loads `40` tags across `DB21` + `DB58`/`DB59`, the `100 ms` trend archive `ARC_SFB58_PID`, the `PID_DualLoop_Demo.gdf` screen, and `30` SoftPLC blocks in one step), or import only `https://<VM_IP>/samples/Demo_TCONT_CP_PID.scp` / click **`+ Добавить LC-RTX (SoftBus)`** in **VectorDriver** (`0 B` external quota).
- **Official STEP 7 Sample Projects:** Download clean archives directly from the running instance — they are automatically configured with your host/VM IP (or an optional `?ip=A.B.C.D` query parameter):
  - LAD (`Demo_v2_LAD`): `https://<VM_IP>/samples/PLCLogic_Community_Demo_LAD.zip`
  - CFC (`Demo_v2_CFC`): `https://<VM_IP>/samples/PLCLogic_Community_Demo_CFC.zip`
- **Connect SIMATIC STEP 7:** Extract via **File → Retrieve** into a clean STEP 7 workspace, verify **HW Config → IE General** already shows `<VM_IP>`, then go Online / **Compare Blocks (`0` diffs)** / **Download** over **`<VM_IP>:102`** (`Slot 1 = IE General`, `Slot 2 = WinLC RTX`, `Slot 125 = Stationmanager`).

---

### 1.3 Docker Quick Start (Non-Privileged, `linux/amd64`)

1. Load the released Docker image archive:
   ```bash
   docker load -i plclogic-lcrtx-community-docker-2.3.6.tar.gz
   ```
2. Run the non-privileged container with a persistent volume for `/var/lib/scada` (projects, MC7 blocks, users, and Device Root CA):
   ```bash
   docker run -d \
     --name plclogic-community \
     --restart unless-stopped \
     -p 80:80 \
     -p 443:443 \
     -p 102:102 \
     -p 502:502 \
     -e LCRTX_NETX_MODE=posix_only \
     -e LCRTX_HTTP_BIND=0.0.0.0 \
     -e LCRTX_S7_BIND=0.0.0.0 \
     -v scada_data:/var/lib/scada \
     ghcr.io/plclogic/lcrtx-community:2.3.6
   ```
   *(Alternatively, deploy via `docker compose up -d` using `docker-compose.yml` from the repository root.)*
3. Open **`https://localhost/`** (Web Studio) or **`https://localhost/lcrtx.html`** (LC-RTX Panel): `admin` and the generated temporary password are **prefilled automatically** on first boot; click **Sign In** and set your own password.
   *(CLI fallback while uninitialized: `docker exec plclogic-community cat /var/lib/scada/.initial_admin_password`.)*

---

### 1.4 Ports & Supported Protocols (v2.3.6)

| Feature / Protocol | Specification in Community v2.3.6 |
| --- | --- |
| **Web Studio / LC-RTX Panel** | `443/tcp` (HTTPS reverse proxy to gateway; `/api/tls/ca.crt` for Device Root CA) |
| **S7comm / SIMATIC STEP 7** | `102/tcp` (ISO-on-TCP: `Slot 1` IE General, `Slot 2` WinLC RTX, `Slot 125` Stationmanager; `SFB 14/15` S7 Partner GET/PUT) |
| **Modbus TCP** | `502/tcp` (`SFB 300/301` in SoftPLC + SCADA Modbus TCP driver) |
| **PROFINET RT (IO Controller)** | `L2 0x8892 / DCP` — supported in **native `.deb`** and **`.ova` Bridged Adapter** mode (not available in unprivileged Docker) |
| **IEC 60870-5-104 (Server / Master)** | `2404/tcp` (clean-room C++17, lock-free `1 ms` `SOE` ring `4096`, `C_CS_NA_1` precision sync, up to `128` clients/RTUs). **Disabled by default** (`enabled=false`, `0` background traffic). |
| **OPC UA Server (`SFB 302` DMZ)** | `4840/tcp` (`opc.tcp://`, powered by `open62541 v1.5.11` `MPL-2.0`): `Basic256Sha256` (`Sign` / `SignAndEncrypt`), X.509 PKI trust list in Web UI, RBAC, `SFB 302` DMZ (`MODE=1` RO telemetry / `MODE=2` RW mailbox), live hot-reload, plus **OPC UA HDA (`HistoryRead` over the trend historian, read-only, `hda_enabled=false` by default)**. **Disabled by default** until enabled by the administrator. |
| **Internal Logic Quota** | **Unlimited** (`OB`, `FC`, `FB`, `DB`, `SFB`, `SFC`) |
| **External I/O Quota** | **`64 B` combined** (`PROFINET RT`, `Modbus TCP SFB 300/301`, `S7 Partner SFB 14/15`, `OPC UA SFB 302`, external `.SCP` tags) |
| **Execution Mode & Licensing** | Linux `amd64` / `arm64`, Free — **no dongle or license key required**; read-only `HWID` visible in `Help → EXO Licenses` (Copy button; Docker container `HWID` may change on recreate) |

---

### 1.5 Quick Troubleshooting

| Symptom | Cause & Resolution |
| --- | --- |
| **`.deb` install fails with `unknown compression for member 'control.tar.zst'`** | The `arm64.deb` package uses `zstd` compression. Install on **Debian 12+ / Ubuntu 22.04+ / Armbian Bookworm+** (`dpkg >= 1.21.18`), or upgrade `dpkg`. |
| **`dpkg -i` reports missing dependencies (`nginx`, `python3`, etc.)** | Use `sudo apt install ./plclogic-community_2.3.6_<arch>.deb` (preferred) or run `sudo apt -f install` after `dpkg -i`. |
| **`Login incorrect` on TTY1 with `admin`** | `admin` is only for HTTPS Web Studio. Local `.ova` Linux TTY1 credentials are **`plclogic` / `plclogic`**. |
| **`.ova` banner shows `10.0.2.15`** | VirtualBox Adapter 1 is still in `NAT` mode. Switch **Adapter 1 → Bridged Adapter** and run `sudo reboot` in the console. |
| **First-boot autofill no longer appears** | Expected after changing the temporary password once (`/var/lib/scada/.initial_admin_password` is permanently deleted). Sign in with your new password. |
| **Browser HTTPS certificate warning** | Expected until the unique per-instance CA is trusted. Download `https://<HOST-IP>/api/tls/ca.crt` and add it to Trusted Root Certification Authorities (or proceed once). |
| **Cloning an existing Community VM** | On boot, `firstboot` detects a changed DMI `product_uuid` and automatically regenerates `/etc/machine-id`, SSH host keys, and the Device Root CA. Ensure VirtualBox assigns a **unique MAC address** to each clone. |

---
---

## 2. Руководство «Быстрый старт» (Русский — Первые шаги)

### 2.1 Нативный пакет Linux `.deb` (`amd64` / `arm64`, ~`2.5 МиБ`) — Рекомендуемый способ

Нативный пакет `.deb` устанавливает полный рантайм SoftPLC `LC-RTX`, веб-интерфейс `VectorWorX32` HTML5 SCADA, демопроекты и конфигурацию `systemd` / `nginx` объёмом **`~3.22 МиБ`** без накладных расходов виртуализации или контейнеров.

- **Рантайм только под Linux:** среда выполнения `PLCLogic` выпускается **строго под Linux (`amd64` и `arm64`)** — порта рантайма под Windows нет. Веб-студия и HMI работают из любого современного браузера по `HTTPS :443`, а `SIMATIC STEP 7 v5.x` подключается по `TCP :102`.
- **Зависимости (автоматически разрешаются через `apt`):** `openssl (>= 3.0)`, `nginx`, `systemd`, `iproute2`, `libusb-1.0-0`, `libssl3t64 | libssl3`, `libstdc++6`, `python3`.
- **Требования ОС и OpenSSL 3.0 (объём: `13,0 МиБ` после установки):** нужен **`OpenSSL >= 3.0`** — Debian 12+, Ubuntu 22.04 LTS+, Linux Mint 21+, Astra Linux SE 1.8 («Смоленск», максимальный уровень защищённости, МКЦ + МРД), Armbian Bookworm+, Raspberry Pi OS Bookworm+ (64-bit). **Не поддерживаются:** Debian 11, Ubuntu 20.04, Linux Mint 20.x (`OpenSSL 1.1.1`). `amd64` `.deb` использует `xz`; `arm64` `.deb` использует **`zstd`** (`dpkg >= 1.21.18`). `plclogic-community_2.3.6_arm64.deb` использует **`zstd`** (`dpkg >= 1.21.18`: **Debian 12+ / Ubuntu 22.04+ / Armbian Bookworm+**).

#### Шаг 1 — Установка пакета
Для `x86_64` (`amd64`):
```bash
sudo apt update && sudo apt install ./plclogic-community_2.3.6_amd64.deb
```
Для `ARM64` (`arm64`, например Raspberry Pi / RK3588 с Debian 12+ / Armbian Bookworm+):
```bash
sudo apt update && sudo apt install ./plclogic-community_2.3.6_arm64.deb
```

> **Обновление существующей установки `.deb`:** повторный запуск `apt install` (или `sudo dpkg -i`) выполняет **безопасное обновление поверх** — каталог `/var/lib/scada`, проекты, мнемосхемы, учётные записи и корневой сертификат Device Root CA сохраняются.

#### Шаг 2 — Проверка служб
```bash
systemctl status plclogic-rtx nginx --no-pager
```
- Юнит `plclogic-rtx.service` запускается с правами `CAP_NET_RAW`, `CAP_NET_ADMIN`, `CAP_SYS_NICE`, `CAP_IPC_LOCK`, `CAP_NET_BIND_SERVICE` и `AF_PACKET` — это обеспечивает **нативный L2 `PROFINET RT (0x8892)`** прямо на сетевом интерфейсе хоста.
- Песочница `systemd` ограничивает сетевой обмен локальными сетями RFC1918 / link-local (`IPAddressDeny=any`, `IPAddressAllow=localhost 10.0.0.0/8 172.16.0.0/12 192.168.0.0/16 169.254.0.0/16`).

#### Шаг 3 — Первый вход в Web Studio
1. Откройте **`https://<HOST-IP>/`** (или `https://localhost/` на той же машине) в любом современном браузере. Примите сертификат один раз или установите `https://<HOST-IP>/api/tls/ca.crt` в доверенные корневые центры сертификации.
2. На экране **первого входа** логин `admin` и одноразовый пароль **подставляются автоматически** — нажмите **«Войти»** и задайте постоянный пароль.
3. Сразу после сохранения файл `/var/lib/scada/.initial_admin_password` безвозвратно удаляется с диска.
4. Нажмите бейдж **Community / License** в верхней панели, чтобы скачать `Demo_TCONT_CP_PID.migpkg` и демопроекты STEP 7 `LAD` / `CFC` (IP вашего узла подставляется автоматически).

#### Шаг 4 — Удаление (при необходимости)
```bash
sudo apt remove plclogic-community      # Сохраняет данные /var/lib/scada
# или полное удаление после резервного копирования проектов:
sudo apt purge plclogic-community
```

---

### 2.2 Виртуальная машина (`.ova` — VirtualBox / VMware / Proxmox)

#### Шаг 1 — Импорт образа виртуальной машины
1. Откройте **Oracle VM VirtualBox** и выберите **Файл → Импорт конфигураций…** (*File → Import Appliance…*).
2. Укажите файл `PLCLogic_Community_v2.3.6_x86_64.ova`.
3. Проверьте параметры импортируемой ВМ:
   - **Гостевая ОС:** `Debian (64-bit)`
   - **CPU / ОЗУ:** `2 vCPU` / `2048 MB RAM`
   - **Контроллер хранения:** `SATA AHCI` (тонкий виртуальный диск `16 GiB`)
   - **Сетевой адаптер:** `Intel PRO/1000 MT Desktop (82540EM)`
4. **Политика MAC-адресов:** Для одной ВМ подходит значение по умолчанию. Если вы импортируете несколько копий в одну локальную сеть, выберите **«Сгенерировать новые MAC-адреса для всех сетевых адаптеров»**.
5. Нажмите **Импорт**.

#### Шаг 2 — Настройка сети (до первого запуска)

> **Проводной Ethernet обязателен для L2 `PROFINET RT` (`0x8892` / DCP):** **не** выбирайте Wi-Fi-адаптер в режиме *Сетевой мост (Bridged)* — драйверы `802.11` режут или подменяют MAC/EtherType на втором уровне, из-за чего DCP и `0x8892` не видят станцию. Используйте проводной Ethernet NIC (или USB-Ethernet адаптер). Протоколы L3 (`HTTPS`, `S7comm :102`, `Modbus TCP :502`, `OPC UA :4840`) работают по Wi-Fi штатно.
>
> **Предупреждение о `microSD`:** не используйте бытовые карты `microSD` для плотной записи архивов трендов с шагом `100 мс` / `1 с` (`24 Б/точка`: `100` тегов @ `100 мс` ≈ `2,07 ГБ/сут`). Для `/var/lib/scada` используйте **NVMe / SATA SSD** или **промышленную eMMC**.

Образ `.ova` поставляется в режиме `NAT` для совместимости с любым хостом. Для прямого доступа из браузера хоста, подключения SIMATIC STEP 7 по локальной сети и работы PROFINET RT (`L2 0x8892`):
1. Откройте **Настройки → Сеть → Адаптер 1** импортированной ВМ.
2. Переключите **Тип подключения** с `NAT` на **Сетевой мост** (*Bridged Adapter*) и выберите ваш активный LAN/Wi-Fi интерфейс.
3. Нажмите **ОК**.

> **Уже запустили ВМ в режиме NAT (`10.0.2.15`)?**  
> В окне запущенной ВМ откройте **Устройства → Сеть → Настроить сеть…**, переключите **Адаптер 1** на **Сетевой мост** (*Bridged Adapter*), войдите в локальную консоль (`plclogic` / `plclogic`) и выполните:
> ```bash
> sudo reboot
> ```
> При перезагрузке служба `firstboot` автоматически получит адрес вашей локальной сети по DHCP, перевыпустит серверный TLS-сертификат с новым IP в поле SAN и обновит информационный баннер TTY1.

#### Шаг 3 — Запуск ВМ (загрузка `< 60 с`)
Запустите виртуальную машину. Менее чем через 60 секунд на экране консоли **TTY1** отобразятся актуальные адреса вашей ВМ:
- **`https://<VM_IP>/`** — VectorWorX32 Web Studio (SCADA / HMI)
- **`https://<VM_IP>/lcrtx.html`** — Панель SoftPLC LC-RTX (диагностика, цикл, блоки, квота ввода-вывода)
- **`https://<VM_IP>/api/tls/ca.crt`** — Уникальный корневой сертификат устройства (Device Root CA)
- **`<VM_IP>:102`** — Точка подключения STEP 7 S7comm TCP (`Rack 0, Slot 2`)

#### Шаг 4 — Первый вход в Web Studio
1. Откройте в браузере на хосте `https://<VM_IP>/` (примите сертификат один раз или установите `https://<VM_IP>/api/tls/ca.crt` в **Доверенные корневые центры сертификации**).
2. На экране **первого входа** логин `admin` и сгенерированный одноразовый пароль **подставляются автоматически** — просто нажмите **«Войти»**.
3. На экране **обязательной смены пароля** поле **«Текущий пароль»** также **подставлено автоматически** — дважды введите свой постоянный пароль и сохраните.
4. Сразу после сохранения файл `/var/lib/scada/.initial_admin_password` безвозвратно удаляется с диска, и автоподстановка отключается навсегда.
   > **Предупреждение безопасности:** Не выставляйте свежеразвёрнутую Community ВМ напрямую в публичный интернет до завершения первой смены пароля.
   > *(При необходимости CLI-справка на TTY1 под `plclogic` / `plclogic` до смены пароля: `sudo cat /var/lib/scada/.initial_admin_password`.)*

#### Шаг 5 — Подключение SIMATIC STEP 7 и живое демо `SFB 58 (TCONT_CP)`
- **Встроенная программа SoftPLC:** Контроллер `LC-RTX` сразу из коробки выполняет замкнутый ПИД-контур `SFB 58 (TCONT_CP)` (`DB21` + `DB58`) в цикле `OB35` с расходом внешней квоты **`0/64 Б`**.
- **Чистый старт `VectorWorX32` + демо-экран ПИД в 1 клик:** Web Studio открывается с пустым проектом `.SCP` (`0` предзаданных тегов). Для мгновенного запуска готовой визуализации двух контуров ПИД скачайте `https://<VM_IP>/samples/Demo_TCONT_CP_PID.migpkg` и загрузите через **Файл → Package Manager → Импорт** (в один шаг поднимутся `40` тегов `DB21` + `DB58`/`DB59`, архив трендов `ARC_SFB58_PID` (`100 мс`), мнемосхема `PID_DualLoop_Demo.gdf` и `30` блоков SoftPLC), либо импортируйте только `https://<VM_IP>/samples/Demo_TCONT_CP_PID.scp` / нажмите **`+ Добавить LC-RTX (SoftBus)`** в **VectorDriver** (`0 Б` внешней квоты).
- **Официальные проекты для STEP 7:** Скачиваются прямо с работающего узла; IP-адрес вашего узла/ВМ подставляется автоматически (либо задаётся параметром `?ip=A.B.C.D`):
  - Версия LAD (`Demo_v2_LAD`): `https://<VM_IP>/samples/PLCLogic_Community_Demo_LAD.zip`
  - Версия CFC (`Demo_v2_CFC`): `https://<VM_IP>/samples/PLCLogic_Community_Demo_CFC.zip`
- **Подключение SIMATIC STEP 7:** Разархивируйте проект через **File → Retrieve** в чистую папку, проверьте в **HW Config → IE General**, что IP уже равен `<VM_IP>`, затем выполняйте **Compare Blocks (`0` отличий)**, **Download** и онлайн-мониторинг на **`<VM_IP>:102`** (`Slot 1 = IE General`, `Slot 2 = WinLC RTX`, `Slot 125 = Stationmanager`).

---

### 2.3 Быстрый старт в Docker (без привилегий `root`/`privileged`, `linux/amd64`)

1. Загрузите релизный архив Docker-образа:
   ```bash
   docker load -i plclogic-lcrtx-community-docker-2.3.6.tar.gz
   ```
2. Запустите непривилегированный контейнер с постоянным томом для `/var/lib/scada` (проекты, блоки MC7, пользователи и Device Root CA):
   ```bash
   docker run -d \
     --name plclogic-community \
     --restart unless-stopped \
     -p 80:80 \
     -p 443:443 \
     -p 102:102 \
     -p 502:502 \
     -e LCRTX_NETX_MODE=posix_only \
     -e LCRTX_HTTP_BIND=0.0.0.0 \
     -e LCRTX_S7_BIND=0.0.0.0 \
     -v scada_data:/var/lib/scada \
     ghcr.io/plclogic/lcrtx-community:2.3.6
   ```
   *(Либо используйте `docker compose up -d` с файлом `docker-compose.yml` из корня репозитория.)*
3. Откройте **`https://localhost/`** (Web Studio) или **`https://localhost/lcrtx.html`** (панель LC-RTX): логин `admin` и одноразовый пароль **подставятся автоматически** — нажмите **«Войти»** и задайте свой постоянный пароль.
   *(CLI-резерв до первой смены пароля: `docker exec plclogic-community cat /var/lib/scada/.initial_admin_password`.)*

---

### 2.4 Порты и поддерживаемые протоколы (v2.3.6)

| Параметр / Протокол | Характеристика в Community v2.3.6 |
| --- | --- |
| **Web Studio / Панель LC-RTX** | `443/tcp` (HTTPS-прокси на шлюз; `/api/tls/ca.crt` для загрузки Device Root CA) |
| **S7comm / SIMATIC STEP 7** | `102/tcp` (ISO-on-TCP: `Slot 1` IE General, `Slot 2` WinLC RTX, `Slot 125` Stationmanager; `SFB 14/15` S7 Partner GET/PUT) |
| **Modbus TCP** | `502/tcp` (`SFB 300/301` в SoftPLC + драйвер Modbus TCP в SCADA) |
| **PROFINET RT (IO Controller)** | `L2 0x8892 / DCP` — поддерживается в **нативном `.deb`** и **`.ova` (Сетевой мост / Bridged)**; в непривилегированном Docker недоступен |
| **МЭК 60870-5-104 (Сервер / Мастер)** | `2404/tcp` (clean-room C++17, lock-free кольцо `SOE` `4096` × `1 мс`, точная синхронизация `C_CS_NA_1`, до `128` клиентов/КП). **Выключен по умолчанию** (`enabled=false`, `0` фонового трафика). |
| **OPC UA Server (`SFB 302` DMZ)** | `4840/tcp` (`opc.tcp://`, на базе `open62541 v1.5.11` `MPL-2.0`): `Basic256Sha256` (`Sign` / `SignAndEncrypt`), список доверенных X.509-сертификатов (PKI) в веб-интерфейсе, RBAC, DMZ-буферы `SFB 302` (`MODE=1` RO / `MODE=2` RW), горячее обновление тегов, а также **OPC UA HDA (`HistoryRead` поверх архива трендов, read-only, `hda_enabled=false` по умолчанию)**. **Выключен по умолчанию** до включения администратором. |
| **Лимит внутренней логики** | **Без ограничений** (`OB`, `FC`, `FB`, `DB`, `SFB`, `SFC`) |
| **Лимит внешнего ввода-вывода** | **`64 Б` суммарно** (`PROFINET RT`, `Modbus TCP SFB 300/301`, `S7 Partner SFB 14/15`, `OPC UA SFB 302`, внешние теги `.SCP`) |
| **Исполнение и лицензирование** | Linux `amd64` / `arm64`, бесплатно — **ключ или токен не требуются**; в `Help → EXO Licenses` доступен просмотр и копирование `HWID` (read-only; в Docker при пересоздании контейнера `HWID` может меняться) |

---

### 2.5 Типовые ситуации и устранение неполадок

| Симптом | Причина и решение |
| --- | --- |
| **Ошибка установки `.deb`: `unknown compression for member 'control.tar.zst'`** | Пакет `arm64.deb` сжат алгоритмом `zstd`. Устанавливайте на **Debian 12+ / Ubuntu 22.04+ / Armbian Bookworm+** (`dpkg >= 1.21.18`) или обновите `dpkg`. |
| **`dpkg -i` сообщает о недостающих зависимостях (`nginx`, `python3` и т. д.)** | Используйте `sudo apt install ./plclogic-community_2.3.6_<arch>.deb` (рекомендуется) либо выполните `sudo apt -f install` после `dpkg -i`. |
| **`Login incorrect` в консоли TTY1 при вводе `admin`** | Учётная запись `admin` предназначена только для HTTPS Web Studio. Логин и пароль локальной консоли Linux TTY1 в `.ova`: **`plclogic` / `plclogic`**. |
| **На баннере `.ova` указан IP `10.0.2.15`** | Адаптер 1 в VirtualBox работает в режиме `NAT`. Переключите **Адаптер 1 → Сетевой мост** (*Bridged Adapter*) и выполните в консоли `sudo reboot`. |
| **Автоподстановка пароля больше не появляется** | Штатное поведение после первой смены временного пароля (файл `/var/lib/scada/.initial_admin_password` безвозвратно удалён). Входите со своим новым паролем. |
| **Предупреждение браузера о сертификате HTTPS** | Нормальное поведение до добавления уникального корневого сертификата узла. Скачайте `https://<HOST-IP>/api/tls/ca.crt` и добавьте в Доверенные корневые центры сертификации (либо примите исключение в браузере). |
| **Клонирование настроенной Community ВМ** | При загрузке служба `firstboot` фиксирует изменение DMI `product_uuid` и автоматически перегенерирует `/etc/machine-id`, ключи хоста SSH и Device Root CA. Убедитесь, что VirtualBox выдал клону **уникальный MAC-адрес**. |
