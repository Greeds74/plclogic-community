<div align="center">

# PLCLogic LC-RTX — Technical Overview

**Clean-Room STEP 7 v5.x (`.MC7`) SoftPLC Runtime Architecture (`v2.2.1`)**

[English](#english) · [Русская версия](#русская-версия) · [Back to README](README.md) · [Live Website](https://greeds74.github.io/plclogic-community/)

</div>

---

## English

> [!IMPORTANT]
> **Intended Use:** PLCLogic Community Edition `v2.2.1` is intended **strictly for education, training, and product evaluation**. It is **not intended for field deployment or industrial production use**. The authors assume no liability for any damage or consequences resulting from improper or unintended use.

### 1. What Is LC-RTX?

**LC-RTX** is an independent, clean-room **SoftPLC runtime** that executes native compiled **SIMATIC STEP 7 v5.x (`.MC7`)** machine code directly on Linux (`x86_64` / `arm64`; there is intentionally no Windows runtime port).

It is **not** a browser-based ladder simulator, **not** a wrapper around `PLCSIM`, and **not** a script transpiler that converts PLC logic to Python or JavaScript. To `SIMATIC Manager`, a running LC-RTX node appears as a standard **`WinLC RTX`** station over **`S7comm` (`ISO-on-TCP :102`)**, accepting blocks compiled from `LAD`, `FBD`, `STL`, `SCL`, or `CFC`, handling `RUN / STOP` transitions, and serving live online monitoring ("glasses") directly inside the STEP 7 block editor.

In the **Community Edition `v2.2.1`** distribution (native `.deb` for `amd64`/`arm64`, `.ova`, or Docker), LC-RTX runs side by side with **`VectorWorX32` Web SCADA** in a single self-contained node.

---

### 2. Engineering Comparison

| Criterion | S7-PLCSIM (Windows) | LC-RTX Community (`v2.2.1`) | Hardware `S7-300/400` / `WinAC RTX` |
|---|---|---|---|
| **Code Execution** | Simulated inside STEP 7 GUI host | Native `.MC7` VM on Linux (`amd64` / `arm64`) | Dedicated CPU / Real-Time OS |
| **Engineering Tool** | STEP 7 v5.x (local IPC) | STEP 7 v5.x over `TCP :102` (`WinLC RTX`) | STEP 7 v5.x over MPI / Profibus / TCP |
| **Online Monitoring** | Yes (local simulator) | Yes — live Block Status, `RUN/STOP`, upload/download | Yes |
| **Fieldbus Protocols** | None (isolated simulation) | `S7comm :102`, `Modbus TCP/RTU :502`, L2 `PROFINET RT` (`.deb` / `.ova` Bridged) | Full industrial Ethernet / Profibus / backplane |
| **Built-In Web SCADA** | No | Yes (`VectorWorX32` `HTTPS :443`, `100 ms` trends, 7 languages) | Separate WinCC / HMI runtime |
| **External I/O Boundary** | N/A | `64 Bytes` (`PAE + PAA`, `≈ 16 REAL / 32 INT`); internal `SoftBus` unlimited | Model-dependent hardware capacity |
| **Intended Scope** | Offline logic testing | **Education, training & evaluation only** (non-industrial) | Industrial production automation |

---

### 3. Inside the MC7 Virtual Machine

LC-RTX executes standard S7 binary blocks with strict memory semantics so existing STEP 7 projects behave predictably:

- **Execution Cycle:**
  - **`OB100`** — Warm restart / initialization block executed on transition to `RUN`.
  - **`OB1`** — Free cyclic scan (typically tens of microseconds on `x86_64` for bench-sized projects).
  - **`OB35`** — Cyclic interrupt (`100 ms` default) for closed-loop PID and deterministic sampling.
- **S7 Memory Model (Big-Endian):**
  - Process image inputs and outputs (`I` / `PAE`, `Q` / `PAA`), markers (`M`), shared and instance data blocks (`DB` / `DI`), local temporary stack (`L`), S5 timers (`T`), and counters (`C`).
- **Native System Blocks (`SFB` / `SFC`):**
  - **`SFB 58` (`TCONT_CP`)** — Continuous and pulse-width-modulated (`PWM` / `QPULSE`) PID controller with built-in auto-tuning (`TUN_ON`).
  - **`SFB 206` (`PROC_C`)** — Integrated PT2 / integrating plant simulator enabling closed-loop tuning without physical hardware.
  - Core system functions including **`SFC 1`**, **`SFC 20` (`BLKMOV`)**, and **`SFC 51` (`RDSYSST` / `SZL`)** for authentic controller diagnostics.
- **Live Online Monitoring (`Block Status`):**
  - Implements the S7comm Block Status protocol over `TCP :102`, synchronizing cyclic blocks (`OB35` and nested calls) with real execution freshness so live contacts, accumulators, and `STW` flags display cleanly inside `SIMATIC Manager`.

---

### 4. Fieldbus, Direct `SDB` Parsing & Zero-Invention Perimeter

- **Supported Protocols:**
  - **`S7comm` (`ISO-on-TCP :102`)** — Engineering access (`SIMATIC Manager`), SCADA polling, and partner PLC communication.
  - **`Modbus TCP / RTU` (`:502`)** — Field device and meter integration.
  - **`PROFINET IO Controller` (`DCP` + L2 `RT 0x8892`)** — Available in the native `.deb` packages and in the VirtualBox `.ova` image using a **Bridged** network adapter (unprivileged Docker runs L3 `posix_only` networking).
- **Direct `SDB` Configuration:**
  - Network and IO topology are derived directly from STEP 7 **System Data Blocks (`SDB`)** downloaded with the hardware configuration rather than duplicating manual IP tables inside the runtime.
- **Zero-Invention `.scp` Perimeter:**
  - Fresh nodes start empty without hidden demo tags, pre-seeded archives, or unsolicited background traffic. `VectorDriver` polls strictly the stations defined in the active `.scp` project (`0` background `TCP :102` packets when no external controller is configured), and one-shot diagnostic sessions close immediately after inspection.
- **Community Quota Boundary (`v2.2.1`):**
  - External field I/O (`PAE + PAA`) is capped transparently at **`64 Bytes`** (`≈ 16 REAL` or `32 INT`). Internal coupling between LC-RTX and `VectorWorX32` over `SoftBus (127.0.0.1:102)` has **no byte limit**.

---

### 5. Unified Node with `VectorWorX32 SCADA`

- **Local `SoftBus` (`127.0.0.1:102`):** Zero-license internal coupling between the MC7 engine and the HTML5 SCADA runtime, keeping the demo bench self-contained inside one VM or container.
- **`.MC7`-Driven Live DB Inspector:** Reads Data Blocks directly over `S7comm` and decodes member names, types, and byte offsets (`REAL`, `BOOL`, `INT`, etc.) straight from `.MC7` interface descriptors. When a block carries no interface descriptor (`seg_len == 0`), the inspector falls back transparently to raw Big-Endian hex view instead of guessing types.
- **Built-In Commissioning Tools:** Real-time and historical trends down to **`100 ms`**, alarm journal, role-based access control (`RBAC`), `HTTPS :443` with downloadable per-device Root CA (`.crt`), 7 UI languages (`EN / RU / DE / IT / ZH / HI / AR`), and single-file `.migpkg` project import/export.

---

### 6. Intended Use & Platform Scope

**Community Edition `v2.2.1`** is distributed free of charge with no expiration timer and no hardware dongle, strictly for **education, lab training, protocol exploration, and product evaluation**. It is **not certified and not intended for field deployment or industrial production use**. See [`EULA.md`](EULA.md) for complete terms and limitation of liability.

Architecturally, the same `LC-RTX` execution engine scales across three product tiers:
1. **Community Edition (`v2.2.1`)** — Free learning & evaluation node (`64 B` external I/O, unlimited local `SoftBus`).
2. **Server / IPC Edition** — Commercial x86_64 Linux runtime with expandable external I/O tiers (`128 B+`).
3. **LC-RTX-H Hardware PLC** — Dedicated industrial controller platform with deterministic hard real-time execution and physical I/O.

---

## Русская версия

> [!IMPORTANT]
> **Назначение релиза:** Редакция **PLCLogic Community Edition `v2.2.1`** предназначена **сугубо для обучения, стендовой отладки и ознакомления с продуктом** и **не предназначена для полевого и промышленного использования**. Авторы не несут ответственности за любой ущерб и последствия неправильного или нецелевого применения.

### 1. Что такое LC-RTX?

**LC-RTX** — это независимый, созданный с нуля (clean-room) **программный ПЛК (SoftPLC)**, который напрямую исполняет скомпилированный машинный байткод **SIMATIC STEP 7 v5.x (`.MC7`)** на Linux (`x86_64` / `arm64`; порта рантайма под Windows намеренно нет).

Это **не** браузерный тренажёр релейной логики, **не** обёртка вокруг `PLCSIM` и **не** транслятор программ ПЛК в Python или JavaScript. Для `SIMATIC Manager` запущенный узел LC-RTX выглядит как стандартная станция **`WinLC RTX`** по протоколу **`S7comm` (`ISO-on-TCP :102`)**: он принимает блоки, скомпилированные из `LAD`, `FBD`, `STL`, `SCL` и `CFC`, отрабатывает переключения `RUN / STOP` и обеспечивает живой онлайн-мониторинг («в очках») прямо в редакторе STEP 7.

В дистрибутивах **Community Edition `v2.2.1`** (нативные `.deb` под `amd64`/`arm64`, `.ova` или Docker) LC-RTX работает в одном узле рядом с **`VectorWorX32` Web SCADA**.

---

### 2. Инженерное сравнение

| Критерий | S7-PLCSIM (Windows) | LC-RTX Community (`v2.2.1`) | Аппаратный `S7-300/400` / `WinAC RTX` |
|---|---|---|---|
| **Исполнение кода** | Симуляция внутри процесса STEP 7 | Нативная ВМ `.MC7` на Linux (`amd64` / `arm64`) | Выделенный ЦПУ / ОСРВ |
| **Инструмент разработки** | STEP 7 v5.x (локально) | STEP 7 v5.x по `TCP :102` (`WinLC RTX`) | STEP 7 v5.x по MPI / Profibus / TCP |
| **Онлайн-мониторинг** | Да (локальный симулятор) | Да — живой Block Status, `RUN/STOP`, загрузка/выгрузка | Да |
| **Полевые протоколы** | Нет (изолированная симуляция) | `S7comm :102`, `Modbus TCP/RTU :502`, L2 `PROFINET RT` (`.deb` / `.ova` Bridged) | Полный Industrial Ethernet / Profibus / корзина |
| **Встроенная Web SCADA** | Нет | Да (`VectorWorX32` `HTTPS :443`, тренды `100 мс`, 7 языков) | Отдельная WinCC / HMI |
| **Внешний ввод-вывод** | — | `64 байта` (`PAE + PAA`, `≈ 16 REAL / 32 INT`); внутренний `SoftBus` без лимита | Зависит от модели ПЛК |
| **Назначение** | Автономная отладка логики | **Только обучение и ознакомление** (не для пром. эксплуатации) | Промышленная автоматизация |

---

### 3. Внутреннее устройство виртуальной машины MC7

LC-RTX исполняет стандартные бинарные блоки S7 со строгим соблюдением семантики памяти, чтобы существующие проекты STEP 7 работали предсказуемо:

- **Цикл исполнения:**
  - **`OB100`** — стартовый блок инициализации при переходе в `RUN`.
  - **`OB1`** — основной циклический скан (единицы–десятки микросекунд на `x86_64` для стендовых проектов).
  - **`OB35`** — циклическое прерывание (`100 мс` по умолчанию) для контуров регулирования и точной дискретизации.
- **Модель памяти S7 (Big-Endian):**
  - Образы входов и выходов процесса (`I` / `PAE`, `Q` / `PAA`), меркеры (`M`), общие и экземплярные блоки данных (`DB` / `DI`), локальный стек (`L`), таймеры S5 (`T`) и счётчики (`C`).
- **Нативные системные блоки (`SFB` / `SFC`):**
  - **`SFB 58` (`TCONT_CP`)** — непрерывный и импульсный (`PWM` / `QPULSE`) ПИД-регулятор со встроенной автонастройкой (`TUN_ON`).
  - **`SFB 206` (`PROC_C`)** — встроенный имитатор объекта (звено PT2 / интегрирующее звено) для отладки регулирования без физического стенда.
  - Базовые системные функции **`SFC 1`**, **`SFC 20` (`BLKMOV`)** и **`SFC 51` (`RDSYSST` / `SZL`)** для честной системной диагностики контроллера.
- **Живой онлайн-мониторинг (`Block Status`):**
  - Реализован обмен `Block Status` по `TCP :102` с привязкой к фактическому выполнению циклических блоков (`OB35` и вложенных вызовов), поэтому контакты, аккумуляторы и биты `STW` отображаются в `SIMATIC Manager` без рассинхронизации.

---

### 4. Полевые протоколы, прямой разбор `SDB` и периметр `Zero-Invention`

- **Поддерживаемые протоколы:**
  - **`S7comm` (`ISO-on-TCP :102`)** — подключение `SIMATIC Manager`, опрос SCADA и связь с партнёрскими ПЛК.
  - **`Modbus TCP / RTU` (`:502`)** — подключение полевых модулей и измерительных приборов.
  - **`PROFINET IO Controller` (`DCP` + L2 `RT 0x8892`)** — доступен в нативных пакетах `.deb` и в образе VirtualBox `.ova` при сетевом адаптере в режиме **Bridged** (непривилегированный Docker работает только в L3-профиле `posix_only`).
- **Прямой разбор системных блоков `SDB`:**
  - Топология сети и обмена вводом-выводом читается напрямую из блоков **`SDB`** конфигурации HW Config в STEP 7 — без ручного дублирования таблиц устройств внутри рантайма.
- **Периметр `Zero-Invention` (`.scp`):**
  - Чистая установка не содержит скрытых тегов, зашитых архивов или несанкционированного фонового опроса. `VectorDriver` опрашивает строго периметр активного `.scp` (`0` фоновых пакетов `TCP :102` при пустом списке контроллеров), а разовые диагностические сессии закрываются сразу после завершения запроса.
- **Квота Community Edition (`v2.2.1`):**
  - Внешний ввод-вывод (`PAE + PAA`) прозрачно ограничен **`64 байтами`** (`≈ 16 REAL` или `32 INT`). Внутренний обмен между LC-RTX и `VectorWorX32` по **`SoftBus (127.0.0.1:102)`** не ограничен.

---

### 5. Единый узел с `VectorWorX32 SCADA`

- **Локальная шина `SoftBus` (`127.0.0.1:102`):** безлимитная внутренняя связь между движком MC7 и HTML5 SCADA внутри одной ВМ или контейнера.
- **Инспектор DB по дескрипторам `.MC7`:** читает блоки данных напрямую по `S7comm` и декодирует имена, типы и смещения (`REAL`, `BOOL`, `INT` и др.) из бинарных дескрипторов `.MC7`. Если дескриптор отсутствует (`seg_len == 0`), инспектор честно переключается в режим сырого Big-Endian HEX без угадывания типов.
- **Встроенные инструменты ввода в работу:** тренды с шагом до **`100 мс`**, журнал тревог, ролевой доступ (`RBAC`), `HTTPS :443` со скачиваемым корневым сертификатом Device Root CA (`.crt`), 7 языков интерфейса (`EN / RU / DE / IT / ZH / HI / AR`) и перенос проектов в одном файле `.migpkg`.

---

### 6. Назначение и линейка редакций

**Community Edition `v2.2.1`** распространяется бесплатно, без ограничения срока действия и без USB-ключа, **строго для обучения, лабораторных стендов, изучения протоколов и ознакомления с продуктом**. Она **не сертифицирована и не предназначена для полевого или промышленного применения**. Полные условия и ограничение ответственности приведены в [`EULA.md`](EULA.md).

Архитектурно одно и то же ядро `LC-RTX` масштабируется на три редакции:
1. **Community Edition (`v2.2.1`)** — бесплатный учебно-ознакомительный узел (`64 Б` внешнего I/O, безлимитный `SoftBus`).
2. **Server / IPC Edition** — коммерческий рантайм для промышленных ПК (`x86_64` Linux) с расширяемыми квотами внешнего I/O (`от 128 Б`).
3. **LC-RTX-H Hardware PLC** — выделенный аппаратный контроллер с детерминированным жёстким реальным временем и физическими модулями ввода-вывода.

---

**Trademark Notice:** SIMATIC®, STEP 7®, WinLC RTX®, S7-300®, S7-400®, and PROFINET® are registered trademarks of Siemens AG and/or PROFIBUS & PROFINET International (PI). This project is an independent clean-room implementation and is not affiliated with, endorsed by, or sponsored by Siemens AG.

Copyright (c) 2018-2026 PLCLogic Project
