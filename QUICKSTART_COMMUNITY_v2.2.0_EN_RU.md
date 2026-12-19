# PLCLogic LC-RTX + VectorWorX32 — Community Edition v2.2.0 (x86_64) | Quick Start Manual (EN / RU)

**Copyright (c) 2018-2026 PLCLogic Project**

**Edition Summary:** Free **Community Edition** (`x86_64`, Non-RT `posix_only`) — zero dongle or license key required. Includes unlimited internal `OB/FC/FB/DB/SFB/SFC` blocks, a **`64 B` combined external I/O ceiling** (across `PROFINET RT`, `Modbus TCP SFB 300/301`, `S7 Partner SFB 14/15`, and external `.SCP` SCADA tags), a live built-in **`SFB 58 (TCONT_CP)`** closed-loop PID program running inside `LC-RTX` (`0/64 B` external I/O), authentic SIMATIC PC Station slot identity (`Slot 1 = IE General`, `Slot 2 = WinLC RTX`, `Slot 125 = Stationmanager`), dynamic in-memory IP patching for downloadable STEP 7 archives, zero-friction TOFU first-boot Web Studio login, and a clean Zero-Invention `VectorWorX32` SCADA workspace.

> **Intended Use Notice / Назначение релиза:** Community Edition `v2.2.0` is intended strictly for education and product evaluation and is **not intended for field deployment or industrial production use**. The authors assume no liability for any damage or consequences resulting from improper or unintended use. / Редакция Community Edition `v2.2.0` предназначена сугубо для обучения и ознакомления с продуктом и **не предназначена для полевого и промышленного использования**. Авторы не несут ответственности за любой ущерб и последствия неправильного или нецелевого применения.

### Verified Release Artifacts (v2.2.0)

| Artifact | Size | SHA-256 |
| --- | --- | --- |
| `PLCLogic_Community_v2.2.0_x86_64.ova` | `263 342 080 B` (`251.14 MiB`) | `eade8282736000b52689fc689850078b7de3c6ca00c23b0f7d7166cfa9ab145f` |
| `plclogic-lcrtx-community-docker-2.2.0.tar.gz` | `51 573 338 B` (`49.18 MiB`) | `a40b8f1ed968431fee5c062e76570eb96b9357904b034a25ca0e1f82f0e74136` |

---

## 1. Quick Start Guide (English — First Steps)

### 1.1 Virtual Machine (`.ova` — VirtualBox / VMware / Proxmox)

#### Step 1 — Import the Appliance
1. Open **Oracle VM VirtualBox** and choose **File → Import Appliance…**.
2. Select `PLCLogic_Community_v2.2.0_x86_64.ova`.
3. Confirm the imported hardware profile:
   - **Guest OS:** `Debian (64-bit)`
   - **CPU / RAM:** `2 vCPU` / `2048 MB RAM`
   - **Storage:** `SATA AHCI` (`16 GiB` virtual disk)
   - **Network Adapter:** `Intel PRO/1000 MT Desktop (82540EM)`
4. **MAC Address Policy:** For a single VM, the default is fine. If you import multiple copies on the same LAN, select **"Generate new MAC addresses for all network adapters"**.
5. Click **Import**.

#### Step 2 — Network Configuration (Before First Boot)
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

#### Step 4 — First-Boot Web Studio Login (Zero-Friction TOFU)
1. On your host browser, navigate to `https://<VM_IP>/` (accept the self-signed/Device CA prompt once, or install `https://<VM_IP>/api/tls/ca.crt` into **Trusted Root Certification Authorities**).
2. On the **First-Boot Login** dialog, username `admin` and the unique auto-generated temporary password are **prefilled automatically** — simply click **Sign In**.
3. On the **Mandatory Password Change** dialog, the **Current Password** field is also **prefilled automatically** — enter your own new password twice and save.
4. Immediately after saving, `/var/lib/scada/.initial_admin_password` is permanently deleted from disk and first-boot autofill is disabled forever.
   > **Security Note:** Do not expose a freshly booted Community VM directly to the public internet before completing this first password change.
   > *(Optional CLI check on TTY1 with `plclogic` / `plclogic`: `sudo cat /var/lib/scada/.initial_admin_password` while still active.)*

#### Step 5 — Connect SIMATIC STEP 7 & Explore the Live `SFB 58 (TCONT_CP)` Demo
- **Built-In Live SoftPLC Program:** `LC-RTX` runs `SFB 58 (TCONT_CP)` closed-loop PID logic (`DB21` + `DB58`) in `OB35` out of the box at **`0/64 B` external I/O**.
- **Clean `VectorWorX32` Workspace (Zero-Invention) + One-Click PID Demo:** Web Studio starts with an empty `.SCP` workspace (`0` pre-created tags). For an instant dual-loop PID visualization, download `https://<VM_IP>/samples/Demo_TCONT_CP_PID.migpkg` and import it via **File → Package Manager → Import** (loads `40` tags across `DB21` + `DB58`/`DB59`, the `100 ms` trend archive `ARC_SFB58_PID`, the SIMATIC PCS 7-style `PID_DualLoop_Demo.gdf` screen, and `30` SoftPLC blocks in one step), or import only `https://<VM_IP>/samples/Demo_TCONT_CP_PID.scp` / click **`+ Добавить LC-RTX (SoftBus)`** in **VectorDriver** (`0 B` external quota).
- **Official STEP 7 Sample Projects (Auto-Patched to Your VM IP):** Download clean archives directly from the running VM (`S7NONFGX.tab`, `.PG`, `.xdb`, and `hrs/S7RESONL.DBF` are automatically patched in memory from `Host:` / NIC IP or `?ip=A.B.C.D`):
  - LAD (`Demo_v2_LAD`): `https://<VM_IP>/samples/PLCLogic_Community_Demo_LAD.zip`
  - CFC (`Demo_v2_CFC`): `https://<VM_IP>/samples/PLCLogic_Community_Demo_CFC.zip`
- **Connect SIMATIC STEP 7:** Extract via **File → Retrieve** into a clean STEP 7 workspace, verify **HW Config → IE General** already shows `<VM_IP>`, then go Online / **Compare Blocks (`0` diffs)** / **Download** over **`<VM_IP>:102`** (`Slot 1 = IE General`, `Slot 2 = WinLC RTX`, `Slot 125 = Stationmanager`).

---

### 1.2 Docker Quick Start (Non-Privileged)

1. Load the released Docker image archive:
   ```bash
   docker load -i plclogic-lcrtx-community-docker-2.2.0.tar.gz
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
     ghcr.io/plclogic/lcrtx-community:2.2.0
   ```
   *(Alternatively, deploy via `docker compose up -d` using `ThreadX_SCADA/deploy/docker/docker-compose.yml`.)*
3. Open **`https://localhost/`** (Web Studio) or **`https://localhost/lcrtx.html`** (LC-RTX Panel): `admin` and the generated temporary password are **prefilled automatically** on first boot; click **Sign In** and set your own password.
   *(CLI fallback while uninitialized: `docker exec plclogic-community cat /var/lib/scada/.initial_admin_password`.)*

---

### 1.3 Ports & Supported Protocols (Hardware-Truth v2.2.0)

| Feature / Protocol | Specification in Community v2.2.0 |
| --- | --- |
| **Web Studio / LC-RTX Panel** | `443/tcp` (HTTPS reverse proxy to gateway; `/api/tls/ca.crt` for Device Root CA) |
| **S7comm / SIMATIC STEP 7** | `102/tcp` (ISO-on-TCP: `Slot 1` IE General, `Slot 2` WinLC RTX, `Slot 125` Stationmanager; `SFB 14/15` S7 Partner GET/PUT) |
| **Modbus TCP** | `502/tcp` (`SFB 300/301` in SoftPLC + SCADA Modbus TCP driver) |
| **PROFINET RT (IO Controller)** | `L2 0x8892 / DCP` — supported in **`.ova` Bridged Adapter** mode (not available in unprivileged Docker) |
| **Internal Coupling DMZ (`SFB 302`)** | Internal `OPC_MAP` DB staging area (`127.0.0.1` SoftBus only; no native `opc.tcp:4840` server in `v2.2.0`) |
| **Internal Logic Quota** | **Unlimited** (`OB`, `FC`, `FB`, `DB`, `SFB`, `SFC`) |
| **External I/O Quota** | **`64 B` combined** (`PROFINET RT`, `Modbus TCP SFB 300/301`, `S7 Partner SFB 14/15`, external `.SCP` tags) |
| **Execution Mode & Licensing** | `x86_64` Non-RT (`LCRTX_NETX_MODE=posix_only`), Free — **no dongle or license key required** |

---

### 1.4 Quick Troubleshooting

| Symptom | Cause & Resolution |
| --- | --- |
| **`Login incorrect` on TTY1 with `admin`** | `admin` is only for HTTPS Web Studio. Local Linux TTY1 credentials are **`plclogic` / `plclogic`**. |
| **Banner shows `10.0.2.15`** | VirtualBox Adapter 1 is still in `NAT` mode. Switch **Adapter 1 → Bridged Adapter** and run `sudo reboot` in the console. |
| **First-boot autofill no longer appears** | Expected after changing the temporary password once (`/var/lib/scada/.initial_admin_password` is permanently deleted). Sign in with your new password. |
| **Browser HTTPS certificate warning** | Expected until the unique per-VM CA is trusted. Download `https://<VM_IP>/api/tls/ca.crt` and add it to Trusted Root Certification Authorities (or proceed once). |
| **Cloning an existing Community VM** | On boot, `firstboot` detects a changed DMI `product_uuid` and automatically regenerates `/etc/machine-id`, SSH host keys, and the Device Root CA. Ensure VirtualBox assigns a **unique MAC address** to each clone. |

---
---

## 2. Руководство «Быстрый старт» (Русский — Первые шаги)

### 2.1 Виртуальная машина (`.ova` — VirtualBox / VMware / Proxmox)

#### Шаг 1 — Импорт образа виртуальной машины
1. Откройте **Oracle VM VirtualBox** и выберите **Файл → Импорт конфигураций…** (*File → Import Appliance…*).
2. Укажите файл `PLCLogic_Community_v2.2.0_x86_64.ova`.
3. Проверьте параметры импортируемой ВМ:
   - **Гостевая ОС:** `Debian (64-bit)`
   - **CPU / ОЗУ:** `2 vCPU` / `2048 MB RAM`
   - **Контроллер хранения:** `SATA AHCI` (виртуальный диск `16 GiB`)
   - **Сетевой адаптер:** `Intel PRO/1000 MT Desktop (82540EM)`
4. **Политика MAC-адресов:** Для одной ВМ подходит значение по умолчанию. Если вы импортируете несколько копий в одну локальную сеть, выберите **«Сгенерировать новые MAC-адреса для всех сетевых адаптеров»**.
5. Нажмите **Импорт**.

#### Шаг 2 — Настройка сети (до первого запуска)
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

#### Шаг 4 — Первый вход в Web Studio (без консоли, TOFU)
1. Откройте в браузере на хосте `https://<VM_IP>/` (примите сертификат один раз или установите `https://<VM_IP>/api/tls/ca.crt` в **Доверенные корневые центры сертификации**).
2. На экране **первого входа** логин `admin` и сгенерированный одноразовый пароль **подставляются автоматически** — просто нажмите **«Войти»**.
3. На экране **обязательной смены пароля** поле **«Текущий пароль»** также **подставлено автоматически** — дважды введите свой постоянный пароль и сохраните.
4. Сразу после сохранения файл `/var/lib/scada/.initial_admin_password` безвозвратно удаляется с диска, и автоподстановка отключается навсегда.
   > **Предупреждение безопасности:** Не выставляйте свежеразвёрнутую Community ВМ напрямую в публичный интернет до завершения первой смены пароля.
   > *(При необходимости CLI-справка на TTY1 под `plclogic` / `plclogic` до смены пароля: `sudo cat /var/lib/scada/.initial_admin_password`.)*

#### Шаг 5 — Подключение SIMATIC STEP 7 и живое демо `SFB 58 (TCONT_CP)`
- **Встроенная программа SoftPLC:** Контроллер `LC-RTX` сразу из коробки выполняет замкнутый ПИД-контур `SFB 58 (TCONT_CP)` (`DB21` + `DB58`) в цикле `OB35` с расходом внешней квоты **`0/64 Б`**.
- **Чистый старт `VectorWorX32` (Zero-Invention) + демо-экран ПИД в 1 клик:** Web Studio открывается с пустым проектом `.SCP` (`0` предзаданных тегов). Для мгновенного запуска готовой визуализации двух контуров ПИД скачайте `https://<VM_IP>/samples/Demo_TCONT_CP_PID.migpkg` и загрузите через **Файл → Package Manager → Импорт** (в один шаг поднимутся `40` тегов `DB21` + `DB58`/`DB59`, архив трендов `ARC_SFB58_PID` (`100 мс`), мнемосхема `PID_DualLoop_Demo.gdf` в стиле SIMATIC PCS 7 и `30` блоков SoftPLC), либо импортируйте только `https://<VM_IP>/samples/Demo_TCONT_CP_PID.scp` / нажмите **`+ Добавить LC-RTX (SoftBus)`** в **VectorDriver** (`0 Б` внешней квоты).
- **Официальные проекты для STEP 7 (с авто-патчем IP вашей ВМ):** Скачиваются прямо с работающей ВМ (`S7NONFGX.tab`, `.PG`, `.xdb` и `hrs/S7RESONL.DBF` автоматически патчатся в памяти под `Host:` / IP интерфейса или `?ip=A.B.C.D`):
  - Версия LAD (`Demo_v2_LAD`): `https://<VM_IP>/samples/PLCLogic_Community_Demo_LAD.zip`
  - Версия CFC (`Demo_v2_CFC`): `https://<VM_IP>/samples/PLCLogic_Community_Demo_CFC.zip`
- **Подключение SIMATIC STEP 7:** Разархивируйте проект через **File → Retrieve** в чистую папку, проверьте в **HW Config → IE General**, что IP уже равен `<VM_IP>`, затем выполняйте **Compare Blocks (`0` отличий)**, **Download** и онлайн-мониторинг на **`<VM_IP>:102`** (`Slot 1 = IE General`, `Slot 2 = WinLC RTX`, `Slot 125 = Stationmanager`).

---

### 2.2 Быстрый старт в Docker (без привилегий `root`/`privileged`)

1. Загрузите релизный архив Docker-образа:
   ```bash
   docker load -i plclogic-lcrtx-community-docker-2.2.0.tar.gz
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
     ghcr.io/plclogic/lcrtx-community:2.2.0
   ```
   *(Либо используйте `docker compose up -d` с файлом `ThreadX_SCADA/deploy/docker/docker-compose.yml`.)*
3. Откройте **`https://localhost/`** (Web Studio) или **`https://localhost/lcrtx.html`** (панель LC-RTX): логин `admin` и одноразовый пароль **подставятся автоматически** — нажмите **«Войти»** и задайте свой постоянный пароль.
   *(CLI-резерв до первой смены пароля: `docker exec plclogic-community cat /var/lib/scada/.initial_admin_password`.)*

---

### 2.3 Порты и поддерживаемые протоколы (Hardware-Truth v2.2.0)

| Параметр / Протокол | Характеристика в Community v2.2.0 |
| --- | --- |
| **Web Studio / Панель LC-RTX** | `443/tcp` (HTTPS-прокси на шлюз; `/api/tls/ca.crt` для загрузки Device Root CA) |
| **S7comm / SIMATIC STEP 7** | `102/tcp` (ISO-on-TCP: `Slot 1` IE General, `Slot 2` WinLC RTX, `Slot 125` Stationmanager; `SFB 14/15` S7 Partner GET/PUT) |
| **Modbus TCP** | `502/tcp` (`SFB 300/301` в SoftPLC + драйвер Modbus TCP в SCADA) |
| **PROFINET RT (IO Controller)** | `L2 0x8892 / DCP` — поддерживается в **`.ova` (Сетевой мост / Bridged)**; в непривилегированном Docker недоступен |
| **Внутренний шлюз DMZ (`SFB 302`)** | Внутренняя таблица `OPC_MAP` в DB контроллера (шина `127.0.0.1` SoftBus; нативного `opc.tcp:4840` сервера в `v2.2.0` нет) |
| **Лимит внутренней логики** | **Без ограничений** (`OB`, `FC`, `FB`, `DB`, `SFB`, `SFC`) |
| **Лимит внешнего ввода-вывода** | **`64 Б` суммарно** (`PROFINET RT`, `Modbus TCP SFB 300/301`, `S7 Partner SFB 14/15`, внешние теги `.SCP`) |
| **Исполнение и лицензирование** | `x86_64` Non-RT (`LCRTX_NETX_MODE=posix_only`), бесплатно — **ключ или токен не требуются** |

---

### 2.4 Типовые ситуации и устранение неполадок

| Симптом | Причина и решение |
| --- | --- |
| **`Login incorrect` в консоли TTY1 при вводе `admin`** | Учётная запись `admin` предназначена только для HTTPS Web Studio. Логин и пароль локальной консоли Linux TTY1: **`plclogic` / `plclogic`**. |
| **На баннере указан IP `10.0.2.15`** | Адаптер 1 в VirtualBox работает в режиме `NAT`. Переключите **Адаптер 1 → Сетевой мост** (*Bridged Adapter*) и выполните в консоли `sudo reboot`. |
| **Автоподстановка пароля больше не появляется** | Штатное поведение после первой смены временного пароля (файл `/var/lib/scada/.initial_admin_password` безвозвратно удалён). Входите со своим новым паролем. |
| **Предупреждение браузера о сертификате HTTPS** | Нормальное поведение до добавления уникального корневого сертификата ВМ. Скачайте `https://<VM_IP>/api/tls/ca.crt` и добавьте в Доверенные корневые центры сертификации (либо примите исключение в браузере). |
| **Клонирование настроенной Community ВМ** | При загрузке служба `firstboot` фиксирует изменение DMI `product_uuid` и автоматически перегенерирует `/etc/machine-id`, ключи хоста SSH и Device Root CA. Убедитесь, что VirtualBox выдал клону **уникальный MAC-адрес**. |
