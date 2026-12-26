# PLCLogic LC-RTX и VectorWorX32

SoftPLC с поддержкой STEP 7 v5.x (`.MC7`) и браузерная Web SCADA для Linux.

[English](README.md) · [Релизы](https://github.com/Greeds74/plclogic-community/releases/latest) · [Руководство (RU/EN)](https://greeds74.github.io/plclogic-community/manual/?lang=ru) · [Быстрый старт](QUICKSTART.md) · [Обзор архитектуры](LC_RTX_OVERVIEW.md#русская-версия) · [Тесты](BENCHMARKS.ru.md) · [Безопасность](SECURITY.ru.md)

В этом репозитории публикуются бинарные выпуски, контрольные суммы и инструкции для Community Edition `v2.3.3`. Исходный код рантайма здесь не публикуется.

<p align="center">
  <img src="docs/assets/demo-pid-live.gif" alt="VectorWorX32 Runtime PID" width="100%">
  <br>
  <sub>Два контура ПИД-регулирования (<code>SFB 58</code>) с трендом 100 мс в VectorWorX32 через локальную шину <code>SoftBus</code>.</sub>
</p>

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/assets/02-vectorworx-studio.png" alt="VectorWorX32 Studio" width="100%">
      <br>
      <sub>Студия VectorWorX32 (<code>HTTPS :443</code>)</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/assets/06-step7-online-live.png" alt="Онлайн-мониторинг STEP 7 v5.x" width="100%">
      <br>
      <sub>Онлайн-мониторинг из SIMATIC STEP 7 v5.x (<code>TCP :102</code>)</sub>
    </td>
  </tr>
</table>

## Что внутри

- Ядро `LC-RTX` выполняет скомпилированные блоки STEP 7 v5.x (`.MC7`): `OB`, `FB`, `FC`, `DB`, с онлайн-мониторингом, таблицами VAT и встроенными `SFB 58` (PID / PWM) и `SFB 206`.
- Редактор мнемосхем и операторский режим `VectorWorX32` в браузере по `HTTPS :443`: тренды с шагом 100 мс, журнал тревог, роли доступа и 7 языков интерфейса.
- Драйверы `S7comm (:102)`, `PROFINET RT` (L2 `0x8892` в `.deb` и в `.ova` с сетевым мостом) и `Modbus TCP (:502)`, а также инспектор DB, читающий дескрипторы типов из `.MC7`.
- Встроенный **OPC UA Server (`opc.tcp://:4840`)** на базе `open62541` (`MPL-2.0`): `Basic256Sha256`, `Aes128_Sha256_RsaOaep` и `Aes256_Sha256_RsaPss` (`SignAndEncrypt`), список доверенных X.509-сертификатов (PKI) в веб-интерфейсе, RBAC, метаданные `Description` / `EngineeringUnits` (UNECE) / `EURange`, 2D-массивы (`ARR[i,j]`), DMZ-буферы `SFB 302` (`64` слота, `MODE=1` RO / `MODE=2` RW), горячее обновление тегов без остановки ПЛК и **исторический доступ OPC UA HDA (`HistoryRead` поверх `TRB2`)**: `ReadRaw`, `ReadAtTime` и все 10 агрегатов `ReadProcessed` (строго read-only, выключен по умолчанию через `hda_enabled=false`, работает вне `Core 6`).
- Собственная реализация **МЭК 60870-5-104** (clean-room C++17): сервер (`TCP :2404`, lock-free кольцо `SOE` на `4096` событий с меткой `1 мс`) и мастер (`iec104-core`, до `128` КП, выключен по умолчанию) с точной синхронизацией времени **`C_CS_NA_1`** (`SO_TIMESTAMPNS` + `RTT/2`, `0 CAP_SYS_TIME` у рантайма через изолированный `plclogic-sysconfigd`).
- Производительность студии на крупных проектах (`9 000+` тегов): единый индекс `VxTagIndex` (открытие Data Browser `< 20 мс`), пагинация реестров тревог/архивов/IOA, массовые операции над тегами и политика **Runtime/Kiosk** на пользователя (`Start in Runtime` / `Show Editor`, защита от блокировки `Admin L3`, отзыв сессий по `token_ver`).
- Потолок внешних каналов до `128` узлов на канал (S7 клиент/сервер, пассивные узлы, Modbus TCP, IEC 104; `SFB 302` — `64`), `20` встроенных пресетов **ISA-101 2.5D/3D** + компактный спарклайн и обновлённая офлайн-справка (`/help.html`, §5.1 IEC 104).
- Просмотр и копирование `HWID` узла (read-only, кнопка **Copy HWID**) в окне `Help → EXO Licenses` (Community остаётся полностью бесплатной: без DRM, без файлов лицензий и с фиксированной квотой `64 Б`), а также экспорт архивов `.vxlib` в `Object Library`.
- Встроенный демопакет ПИД-стенда (`Demo_TCONT_CP_PID.migpkg`), учебные проекты STEP 7 (`LAD` / `CFC`) прямо из веб-интерфейса и готовая системная библиотека STEP 7 v5.x [`PLCLogic_LCRTX_Lib.zip`](https://github.com/Greeds74/plclogic-community/releases/download/v2.3.3/PLCLogic_LCRTX_Lib.zip) (`SFB 300/301/302` и `PID Control`, `File → Retrieve...`).
- Служба работает на Linux (`amd64` и `arm64`), а студия и операторские экраны открываются в любом современном браузере на Windows, Linux или macOS.

## Ограничения Community Edition

- До `64 байт` внешнего ввода-вывода (`PAE + PAA`) по полевым протоколам.
- Безлимитная внутренняя шина `SoftBus (127.0.0.1:102)` и блоки логики ПЛК.
- Бесплатно, бессрочно и без аппаратного ключа. Редакция предназначена только для обучения и ознакомления — не для промышленной эксплуатации (см. [`EULA.md`](EULA.md)).

## Системные требования и расчёт железа

**Объём системы:** нативный пакет `.deb` — **`3,20 МиБ`** (`amd64`) / **`3,31 МиБ`** (`arm64`), **`13,0 МиБ` на диске** после установки (`Installed-Size: 13 340 KiB`). Без JVM, Node.js, .NET и внешней СУБД.

**Поддерживаемые ОС (только Linux, `OpenSSL >= 3.0`, `systemd`):** **Debian 12+**, **Ubuntu 22.04 LTS+**, **Linux Mint 21+**, **Armbian Bookworm+**, **Raspberry Pi OS Bookworm+ (64-bit)**. Не поддерживаются: Debian 11, Ubuntu 20.04, Linux Mint 20.x (`OpenSSL 1.1.1`). Пакет `arm64` `.deb` упакован с `zstd` (`dpkg >= 1.21.18`).

| Класс узла | Теги / архив (`1 с`) | CPU / RAM | Накопитель (`/var/lib/scada`) |
| :--- | :--- | :--- | :--- |
| **Стенд / малый SBC** | `≤ 1 000` тегов (`≤ 100` в архиве) | `1–2` ядра · `1 ГБ RAM` | `≥ 8–16 ГБ` SSD / eMMC |
| **Средний Edge-узел** | `1 000 – 10 000` тегов (`≤ 1 000` в архиве, `≤ 16` оп.) | `2–4` ядра · `2 ГБ RAM` (`558 МБ` RSS на `8k`) | `≥ 64–128 ГБ` SSD / NVMe / eMMC |
| **Концентратор цеха** | `10 000 – 50 000` тегов (все в архиве, `≤ 64` оп., `32` OPC UA) | `4–8` ядер · `4 ГБ RAM` (`1 625 МБ` RSS на `50k`) | NVMe SSD (по глубине архива) |
| **Высокая плотность** | `50 000 – 250 000` тегов (выборочный архив) | `8` ядер · `4–8 ГБ RAM` (`1 838 МБ` RSS на `250k`) | NVMe SSD |

**Расчёт архива `TRB2` (`24 байта / точка`, без сжатия):** `1` тег @ `1 с` ≈ **`2,07 МБ/сут`** (`~62 МБ/мес`); `1` тег @ `100 мс` ≈ **`20,7 МБ/сут`** (`~622 МБ/мес`); `100` тегов @ `1 с` ≈ `207 МБ/сут`; `1 000` тегов @ `1 с` ≈ `2,07 ГБ/сут`.

> **Проводной Ethernet для L2 `PROFINET RT` (`0x8892` / DCP):** **не** прокидывайте VirtualBox / ВМ в режиме *Bridged* через **Wi-Fi** — драйверы `802.11` режут или подменяют MAC/EtherType на втором уровне, из-за чего DCP и циклический `0x8892` не видят станцию. Используйте проводной Ethernet NIC (или USB-Ethernet адаптер). Протоколы L3 (`HTTPS`, `S7comm :102`, `Modbus TCP :502`, `OPC UA :4840`) по Wi-Fi работают штатно.
>
> **Накопитель (`microSD` против `SSD / NVMe / industrial eMMC`):** дешёвые бытовые карты `microSD` быстро выходят из строя при постоянной записи трендов `100 мс` / `1 с` (`100` тегов @ `100 мс` пишут `~2,07 ГБ/сут`). Для `/var/lib/scada` используйте **NVMe / SATA SSD** или **промышленную eMMC**.

## Установка (v2.3.3)

Скачайте нужный файл со страницы [Releases](https://github.com/Greeds74/plclogic-community/releases/latest) и сверьте хеш по [`SHA256SUMS.txt`](SHA256SUMS.txt).

**Linux `.deb` (`amd64` 3,20 МиБ / `arm64` 3,31 МиБ)**

```bash
sudo apt update && sudo apt install ./plclogic-community_2.3.3_amd64.deb
# или ./plclogic-community_2.3.3_arm64.deb для ARM64
```

Откройте `https://<host-ip>/`, войдите с паролем первого запуска (он подставляется прямо в форму входа) и задайте постоянный пароль администратора.

**VirtualBox (`.ova`, 252 МиБ)**

Импортируйте `PLCLogic_Community_v2.3.3_x86_64.ova`, переключите сетевой адаптер 1 в режим *Сетевой мост (Bridged)*, запустите ВМ и откройте `https://<vm-ip>/`.

**Docker (59 МиБ)**

Загрузите `plclogic-lcrtx-community-docker-2.3.3.tar.gz` и запустите через [`docker-compose.yml`](docker-compose.yml) (`docker compose up -d`). В контейнере работает только L3-сеть — для L2 `PROFINET RT` используйте `.deb` или `.ova` в режиме моста.

Подробная инструкция и подключение STEP 7: [`QUICKSTART.md`](QUICKSTART.md).

## Ссылки и лицензия

- [Релизы и загрузки](https://github.com/Greeds74/plclogic-community/releases) · [`SHA256SUMS.txt`](SHA256SUMS.txt) · [`PLCLogic_LCRTX_Lib.zip`](https://github.com/Greeds74/plclogic-community/releases/download/v2.3.3/PLCLogic_LCRTX_Lib.zip)
- [Руководство инженера (11 разделов, RU/EN, печать A4)](https://greeds74.github.io/plclogic-community/manual/?lang=ru) · [`QUICKSTART.md`](QUICKSTART.md)
- [`BENCHMARKS.ru.md`](BENCHMARKS.ru.md) · [`SECURITY.ru.md`](SECURITY.ru.md)
- [Issues](https://github.com/Greeds74/plclogic-community/issues) · [Discussions](https://github.com/Greeds74/plclogic-community/discussions)
- [`EULA.md`](EULA.md) · [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)

SIMATIC, STEP 7, WinLC RTX, S7-300/400 и PROFINET — зарегистрированные товарные знаки их правообладателей. Проект является независимой реализацией и не связан с Siemens AG.
