# PLCLogic LC-RTX и VectorWorX32

Программируется и настраивается напрямую из STEP 7 v5.x (`.MC7`) и включает встроенную браузерную Zero-Script Web SCADA на Linux — единый неделимый пакет для двух больших задач.

[English](README.md) · [Релизы](https://github.com/Greeds74/plclogic-community/releases/latest) · [YouTube: Серия 1](https://youtu.be/KYnZ9yF04qw) · [Серия 2](https://youtu.be/PASnDmoGglk) · [Серия 3](https://youtu.be/TS_P_2Bhelw) · [Rutube](https://rutube.ru/plst/1991550) · [Руководство (RU/EN)](https://greeds74.github.io/plclogic-community/manual/?lang=ru) · [Быстрый старт](QUICKSTART.md) · [Обзор архитектуры](LC_RTX_OVERVIEW.md#русская-версия) · [Тесты](BENCHMARKS.ru.md) · [Безопасность](SECURITY.ru.md)

В этом репозитории публикуются бинарные выпуски, контрольные суммы и инструкции для Community Edition `v2.3.6`. Исходный код рантайма здесь не публикуется.

<p align="center">
  <img src="docs/assets/demo-pid-live.gif" alt="VectorWorX32 Runtime PID" width="100%">
  <br>
  <sub>Два контура ПИД-регулирования (<code>SFB 58</code>) с трендом 100 мс в VectorWorX32 через локальную шину <code>SoftBus</code>.</sub>
  <br>
  <sub>Смотреть на YouTube: <a href="https://youtu.be/KYnZ9yF04qw">серия 1 — STEP 7 онлайн и ПИД SFB 58 (3:43)</a> · <a href="https://youtu.be/PASnDmoGglk">серия 2 — быстрый старт с VirtualBox OVA за 5 минут (4:55)</a> · <a href="https://youtu.be/TS_P_2Bhelw">серия 3 — STEP 7 онлайн и живой ПИД без STOP (5:28)</a> · <a href="https://rutube.ru/plst/1991550">Rutube</a> (субтитры RU/EN/DE).</sub>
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

- **SoftPLC (`LC-RTX`)** — выполняет скомпилированные блоки STEP 7 v5.x (`.MC7`): `OB`, `FB`, `FC`, `DB` на фиксированном минимальном цикле скана `1 мс` (`1 кГц`; чистое выполнение `OB1 < 5 мкс`, циклические прерывания `OB30–OB38` от `1 мс`), с онлайн-мониторингом, таблицами VAT и встроенными `SFB 58` (PID / PWM) и `SFB 206`.
- **Zero-Script Web SCADA (`VectorWorX32`)** — декларативный редактор мнемосхем и операторский режим в браузере по `HTTPS :443`: тренды с шагом 100 мс, журнал тревог, библиотека из 77 элементов (нативные электросхемы SLD, многоканальные плитки измерений, стрелочный индикатор `Gauge`, готовые блоки `SMART` с перепривязкой префикса `DB` и разборные сборки `KIT`), роли пользователей, режим Runtime/Kiosk и 7 языков интерфейса. Вся логика, расчёты и блокировки выполняются в `LC-RTX` (с онлайн-отладкой в STEP 7) — без VBS/JS-скриптов на экранах.
- **Промышленные протоколы** — `S7comm (:102)`, `PROFINET RT` (L2 в `.deb` и в `.ova` с сетевым мостом), `Modbus TCP (:502)`, `МЭК 60870-5-104 (:2404)` (сервер и клиент, SOE 1 мс, синхронизация времени) и инспектор DB с чтением структур из `.MC7`.
- **OPC UA Server (`opc.tcp://:4840`)** — шифрование (`SignAndEncrypt`), управление сертификатами X.509 в веб-интерфейсе, разграничение доступа, обмен с ПЛК через `SFB 302` и чтение архивов (HDA).
- **Примеры и документация** — встроенный демопроект ПИД-стенда (`Demo_TCONT_CP_PID.migpkg`), учебные проекты STEP 7 (`LAD` / `CFC`), встроенное руководство инженера (RU/EN) и библиотека STEP 7 v5.x [`PLCLogic_LCRTX_Lib.zip`](https://github.com/Greeds74/plclogic-community/releases/download/v2.3.6/PLCLogic_LCRTX_Lib.zip) (`File → Retrieve...`).
- **Собственный заказной номер** — отдаёт `PLG-RTX-C064-0AA0` (`PLCLogic LC-RTX Community`) для SCADA и сканеров сети при сохранении полной совместимости инженерных подключений (`PG`) из STEP 7.
- **Платформа** — серверная часть работает на Linux (`amd64` и `arm64`, включая подтверждённую работу на Astra Linux SE 1.8 «Смоленск» в максимальном уровне защищённости, МКЦ + МРД), а студия и экраны оператора открываются в любом современном браузере на Windows, Linux или macOS.

## Ограничения Community Edition

- До `64 байт` внешнего ввода-вывода (`PAE + PAA`) по полевым протоколам.
- Безлимитная внутренняя шина `SoftBus (127.0.0.1:102)` и блоки логики ПЛК.
- Бесплатно, бессрочно и без аппаратного ключа. Редакция предназначена только для обучения и ознакомления — не для промышленной эксплуатации (см. [`EULA.md`](EULA.md)).

## Системные требования и расчёт железа

**Объём системы:** единый нативный C/C++ бинарник (`~3,5 МБ` `.deb`: **3,23 МиБ** `amd64` / **3,34 МиБ** `arm64`, около **13 МиБ** на диске после установки). Без Electron, JVM, Node.js, .NET, Python и внешней СУБД.

**Поддерживаемые ОС (только Linux, `OpenSSL >= 3.0`, `systemd`):** **Debian 12+**, **Astra Linux SE 1.8 («Смоленск», максимальный уровень защищённости, МКЦ + МРД)**, **Ubuntu 22.04 LTS+**, **Linux Mint 21+**, **Armbian Bookworm+**, **Raspberry Pi OS Bookworm+ (64-bit)**. Не поддерживаются: Debian 11, Ubuntu 20.04, Linux Mint 20.x (`OpenSSL 1.1.1`). Пакет `arm64` `.deb` упакован с `zstd` (`dpkg >= 1.21.18`).

| Класс узла | Теги / архив (`1 с`) | CPU / RAM | Накопитель (`/var/lib/scada`) |
| :--- | :--- | :--- | :--- |
| **Стенд / малый SBC** | `≤ 1 000` тегов (`≤ 100` в архиве) | `1–2` ядра · `1 ГБ RAM` | `≥ 8–16 ГБ` SSD / eMMC |
| **Средний Edge-узел** | `1 000 – 10 000` тегов (`≤ 1 000` в архиве, `≤ 16` оп.) | `2–4` ядра · `2 ГБ RAM` (`558 МБ` RSS на `8k`) | `≥ 64–128 ГБ` SSD / NVMe / eMMC |
| **Концентратор цеха** | `10 000 – 50 000` тегов (все в архиве, `≤ 64` оп., `32` OPC UA) | `4–8` ядер · `4 ГБ RAM` (`1 625 МБ` RSS на `50k`) | NVMe SSD (по глубине архива) |
| **Высокая плотность** | `50 000 – 250 000` тегов (выборочный архив) | `8` ядер · `4–8 ГБ RAM` (`1 838 МБ` RSS на `250k`) | NVMe SSD |

**Расчёт архива трендов (`24 байта / точка`, без сжатия):** `1` тег @ `1 с` ≈ **`2,07 МБ/сут`** (`~62 МБ/мес`); `1` тег @ `100 мс` ≈ **`20,7 МБ/сут`** (`~622 МБ/мес`); `100` тегов @ `1 с` ≈ `207 МБ/сут`; `1 000` тегов @ `1 с` ≈ `2,07 ГБ/сут`.

> **Проводной Ethernet для L2 `PROFINET RT` (`0x8892` / DCP):** **не** прокидывайте VirtualBox / ВМ в режиме *Bridged* через **Wi-Fi** — драйверы `802.11` режут или подменяют MAC/EtherType на втором уровне, из-за чего DCP и циклический `0x8892` не видят станцию. Используйте проводной Ethernet NIC (или USB-Ethernet адаптер). Протоколы L3 (`HTTPS`, `S7comm :102`, `Modbus TCP :502`, `OPC UA :4840`) по Wi-Fi работают штатно.
>
> **Накопитель (`microSD` против `SSD / NVMe / industrial eMMC`):** дешёвые бытовые карты `microSD` быстро выходят из строя при постоянной записи трендов `100 мс` / `1 с` (`100` тегов @ `100 мс` пишут `~2,07 ГБ/сут`). Для `/var/lib/scada` используйте **NVMe / SATA SSD** или **промышленную eMMC**.

## Установка (v2.3.6)

Скачайте нужный файл со страницы [Releases](https://github.com/Greeds74/plclogic-community/releases/latest) и сверьте хеш по [`SHA256SUMS.txt`](SHA256SUMS.txt).

**Linux `.deb` (`amd64` 3,23 МиБ / `arm64` 3,34 МиБ)**

```bash
sudo apt update && sudo apt install ./plclogic-community_2.3.6_amd64.deb
# или ./plclogic-community_2.3.6_arm64.deb для ARM64
```

Откройте `https://<host-ip>/`, войдите с паролем первого запуска (на защищённых сборках Linux его можно прочитать командой `sudo cat /var/lib/scada/.initial_admin_password`) и задайте постоянный пароль администратора.

**VirtualBox (`.ova`, 252 МиБ)**

Импортируйте `PLCLogic_Community_v2.3.6_x86_64.ova`, переключите сетевой адаптер 1 в режим *Сетевой мост (Bridged)*, запустите ВМ и откройте `https://<vm-ip>/`.

**Docker (59 МиБ)**

Загрузите `plclogic-lcrtx-community-docker-2.3.6.tar.gz` и запустите через [`docker-compose.yml`](docker-compose.yml) (`docker compose up -d`). В контейнере работает только L3-сеть — для L2 `PROFINET RT` используйте `.deb` или `.ova` в режиме моста.

Подробная инструкция и подключение STEP 7: [`QUICKSTART.md`](QUICKSTART.md).

## Ссылки и лицензия

- [Релизы и загрузки](https://github.com/Greeds74/plclogic-community/releases) · [`SHA256SUMS.txt`](SHA256SUMS.txt) · [`PLCLogic_LCRTX_Lib.zip`](https://github.com/Greeds74/plclogic-community/releases/download/v2.3.6/PLCLogic_LCRTX_Lib.zip)
- [Руководство инженера (11 разделов, RU/EN, печать A4)](https://greeds74.github.io/plclogic-community/manual/?lang=ru) · [`QUICKSTART.md`](QUICKSTART.md)
- [`BENCHMARKS.ru.md`](BENCHMARKS.ru.md) · [`SECURITY.ru.md`](SECURITY.ru.md)
- [Issues](https://github.com/Greeds74/plclogic-community/issues) · [Discussions](https://github.com/Greeds74/plclogic-community/discussions)
- [YouTube (@PLCLogic_Official)](https://www.youtube.com/@PLCLogic_Official) · [Видеообзор, серия 1 (3:43)](https://youtu.be/KYnZ9yF04qw) · [Серия 2: быстрый старт с OVA (4:55)](https://youtu.be/PASnDmoGglk) · [Серия 3: STEP 7 онлайн и живой ПИД без STOP (5:28)](https://youtu.be/TS_P_2Bhelw) · [Rutube (плейлист)](https://rutube.ru/plst/1991550)
- [`EULA.md`](EULA.md) · [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)

SIMATIC, STEP 7, WinLC RTX, S7-300/400 и PROFINET — зарегистрированные товарные знаки их правообладателей. Проект является независимой реализацией и не связан с Siemens AG.
