# End-User License Agreement (EULA) — PLCLogic LC-RTX & VectorWorX32 Community Edition

**Copyright (c) 2018-2026 PLCLogic Project. All rights reserved.**

[English](#english) | [Русский](#русский)

---

## English

### 1. Scope & Covered Materials
This End-User License Agreement ("Agreement") governs your use of the binary distributions of **PLCLogic LC-RTX SoftPLC** and **VectorWorX32 SCADA — Community Edition (`v2.2.1`)**, including native Debian packages (`.deb` for `amd64` and `arm64`), VirtualBox appliance images (`.ova`), Docker container archives (`.tar.gz`), compiled runtime executables, web UI assets, and sample projects ("Software"), distributed by the PLCLogic Project ("Licensor").

### 2. Grant of License (Community Edition)
Subject to compliance with this Agreement, the Licensor grants you a **free, non-exclusive, non-transferable, non-expiring, worldwide license** to install and run the Software in binary form **strictly for**:
- Education, academic courses, and laboratory training;
- Technical product evaluation and non-commercial bench familiarization (strictly within the built-in **`64 Bytes` total `PAE + PAA`** external I/O limit).

This Community Edition is **not licensed for field deployment or industrial production use**.

### 3. Restrictions
The proprietary runtime components of the Software are licensed, not sold. You may **NOT**:
1. Decompile, disassemble, reverse engineer, or otherwise attempt to derive source code from compiled binaries (`plclogic_rtx_runtime` or `.deb` / `.ova` / Docker binary payloads), except to the extent explicitly permitted by applicable mandatory law;
2. Bypass, patch, disable, or circumvent edition limits, external I/O quota enforcement (`64 Bytes`), or licensing mechanisms;
3. Sell, rent, lease, sublicense, or redistribute modified copies of the Software, or distribute the Software under a different brand without prior written permission from the Licensor;
4. Deploy or operate the Community Edition in field installations, live machinery, or industrial production environments.

### 4. Unmodified Redistribution
You may share unmodified copies of the official Community Edition release packages (`.deb` / `.ova` / `.tar.gz`), provided that:
- All checksums match the official release;
- This `EULA.md` and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) are included intact.

### 5. Third-Party Components
The Software bundles third-party open-source components governed by their respective licenses as listed in [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md). Nothing in this Agreement restricts rights granted to you under those open-source licenses.

### 6. Disclaimer of Warranty & Safety Notice
THE SOFTWARE IS PROVIDED **"AS IS"**, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, OR NON-INFRINGEMENT.

**CRITICAL SAFETY & INTENDED USE NOTICE:** Community Edition (Linux `amd64` / `arm64` non-real-time `.deb` / VirtualBox / Docker environment) is provided **strictly for education and product evaluation** and is **NOT intended for field deployment or industrial production use**. It is **NOT certified for Functional Safety (`SIL` / `PL`)** and MUST NOT be used as a safety-critical controller where failure could result in death, personal injury, environmental harm, or severe property damage.

### 7. Limitation of Liability
IN NO EVENT SHALL THE LICENSOR OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, OR CONSEQUENTIAL DAMAGES (INCLUDING EQUIPMENT DAMAGE, DOWNTIME, PRODUCTION LOSS, DATA LOSS, PERSONAL INJURY, OR PROPERTY DAMAGE) ARISING OUT OF THE USE, INABILITY TO USE, OR IMPROPER / UNINTENDED USE OF THE SOFTWARE. THE USER ASSUMES FULL RESPONSIBILITY FOR SYSTEM DESIGN, RISK ASSESSMENT, AND COMPLIANCE WITH APPLICABLE SAFETY STANDARDS.

### 8. Commercial Editions
For industrial production deployments requiring >`64 Bytes` external I/O (`EXO-128` through `EXO-16K`), hardware USB token binding, or deterministic embedded RT hardware (`SERVER_IPC` / `EMBEDDED_RT`), a commercial license is required. Inquiries can be raised via [GitHub Discussions](https://github.com/Greeds74/plclogic-community/discussions).

---

## Русский

### 1. Предмет соглашения
Настоящее Лицензионное соглашение («Соглашение») регулирует использование бинарных дистрибутивов **PLCLogic LC-RTX SoftPLC** и **VectorWorX32 SCADA — Community Edition (`v2.2.1`)**, включая нативные пакеты Debian (`.deb` для `amd64` и `arm64`), образы VirtualBox (`.ova`), Docker-архивы (`.tar.gz`), скомпилированные исполняемые файлы, веб-интерфейс и демо-проекты («ПО»), распространяемых проектом PLCLogic («Лицензиар»).

### 2. Предоставляемые права (Community Edition)
При условии соблюдения настоящего Соглашения Лицензиар предоставляет Пользователю **бесплатную, неисключительную, бессрочную лицензию** на установку и запуск ПО в бинарном виде **исключительно для**:
- Обучения, учебных курсов и лабораторных стендов;
- Ознакомления с продуктом на стенде (строго в пределах встроенного лимита **`64 байта`** суммарного внешнего ввода-вывода `PAE + PAA`).

Редакция Community Edition **не предназначена для полевого и промышленного использования**.

### 3. Ограничения
Проприетарные бинарные компоненты ПО предоставляются на условиях лицензии, а не продажи. Пользователю **ЗАПРЕЩАЕТСЯ**:
1. Декомпилировать, дизассемблировать, осуществлять обратную разработку (reverse engineering) или пытаться восстановить исходный код скомпилированных бинарных файлов, за исключением случаев, прямо разрешённых применимым законом;
2. Обходить, изменять или отключать квоты редакции (`64 байта` внешнего I/O) и механизмы контроля лицензий;
3. Продавать, сдавать в аренду, сублицензировать или распространять изменённые сборки ПО, а также распространять ПО под другим брендом без письменного согласия Лицензиара;
4. Использовать редакцию Community Edition на реальных полевых объектах, действующем оборудовании или в промышленной эксплуатации.

### 4. Распространение без изменений
Допускается передача и публикация **неизменённых** официальных релизных пакетов Community Edition при условии сохранения контрольных сумм, текста настоящего `EULA.md` и файла [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

### 5. Сторонние компоненты
ПО включает компоненты с открытым исходным кодом, перечень и лицензии которых приведены в [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md). Настоящее Соглашение не ограничивает права Пользователя по лицензиям данных компонентов.

### 6. Отказ от гарантий и предупреждение по безопасности
ПО ПРЕДОСТАВЛЯЕТСЯ **«КАК ЕСТЬ» («AS IS»)**, БЕЗ КАКИХ-ЛИБО ГАРАНТИЙ, ЯВНЫХ ИЛИ ПОДРАЗУМЕВАЕМЫХ.

**ВАЖНОЕ ПРЕДУПРЕЖДЕНИЕ:** Редакция Community Edition (недетерминированная среда Linux `amd64` / `arm64` `.deb` / VirtualBox / Docker) предназначена **сугубо для обучения и ознакомления с продуктом** и **НЕ предназначена для полевого и промышленного использования**. Она **НЕ сертифицирована для систем функциональной безопасности (`SIL` / `PL`)** и не подлежит применению в критически важных контурах безопасности, отказ которых может привести к угрозе жизни и здоровью людей или крупному материальному ущербу.

### 7. Ограничение ответственности
НИ ПРИ КАКИХ ОБСТОЯТЕЛЬСТВАХ ЛИЦЕНЗИАР И АВТОРЫ ПРОЕКТА НЕ НЕСУТ ОТВЕТСТВЕННОСТИ ЗА ЛЮБОЙ ПРЯМОЙ, КОСВЕННЫЙ, СЛУЧАЙНЫЙ ИЛИ ПОСЛЕДУЮЩИЙ УЩЕРБ (ВКЛЮЧАЯ ПОВРЕЖДЕНИЕ ОБОРУДОВАНИЯ, ПРОСТОИ, ПОТЕРЮ ПРОИЗВОДСТВА ИЛИ ДАННЫХ, ВРЕД ЗДОРОВЬЮ ИЛИ ИМУЩЕСТВУ), ВОЗНИКШИЙ В РЕЗУЛЬТАТЕ ИСПОЛЬЗОВАНИЯ, НЕВОЗМОЖНОСТИ ИСПОЛЬЗОВАНИЯ ЛИБО НЕПРАВИЛЬНОГО / НЕЦЕЛЕВОГО ПРИМЕНЕНИЯ ПО. ПОЛНУЮ ОТВЕТСТВЕННОСТЬ ЗА ПРОЕКТИРОВАНИЕ СИСТЕМЫ, ОЦЕНКУ РИСКОВ И СОБЛЮДЕНИЕ НОРМ БЕЗОПАСНОСТИ НЕСЁТ ПОЛЬЗОВАТЕЛЬ.

### 8. Коммерческие редакции
Для промышленного внедрения с объёмом внешнего ввода-вывода свыше `64 байт` (`EXO-128` .. `EXO-16K`), аппаратной привязкой к USB-токену или на детерминированных платформах (`SERVER_IPC` / `EMBEDDED_RT`) требуется коммерческая лицензия. Вопросы по коммерческим редакциям можно задавать в [GitHub Discussions](https://github.com/Greeds74/plclogic-community/discussions).
