# Security Policy & Audit Summary

[Русский](SECURITY.ru.md) · [Overview](README.md) · [Benchmarks](BENCHMARKS.md)

## Supported Versions

| Version | Security Support |
| :--- | :--- |
| `v2.2.x` | Active |
| `< v2.2` | Unsupported |

## Reporting a Vulnerability

Please report suspected vulnerabilities privately through GitHub Security Advisories in this repository (or open an issue without exploit details requesting a private contact channel). Do not disclose unpatched vulnerabilities publicly.

## Release Security Audit Summary (`v2.2.2`, Linux `amd64` / `arm64`)

Verified across the final `v2.2.2` `amd64` and `arm64` packages and live runtime before release publication.

### Binary Hardening (`~4.0–4.3 MB` stripped C++17 ELF)

| Control | Status | Details |
| :--- | :--- | :--- |
| `PIE` (ASLR support) | Enabled | Position-independent executable |
| `RELRO` | `Full RELRO` | GOT read-only after startup |
| `NX` (Non-Executable stack) | Enabled | Prevents code execution in data/stack pages |
| Stack Canary | Enabled | Detects stack buffer overflows before return |
| `FORTIFY_SOURCE` | Enabled | `6–7` bounds-checked `*_chk` libc wrappers in Community `amd64`/`arm64` binaries (`7–8` in full server/embedded builds) |
| `RPATH` / `RUNPATH` | Absent | No custom library search paths |
| Minimal dynamic linking (`ldd`) | `6` OS libs | Dynamic loader (`ld-linux-*`) plus `libcrypto.so.3`, `libstdc++.so.6`, `libm.so.6`, `libgcc_s.so.1`, `libc.so.6` (zero Java, Node.js, Python, or SQL engine) |

### OS Sandbox and Network Perimeter

- `systemd` isolation: `Seccomp` mode `2` (`2` active syscall filters), `NoNewPrivs=yes`, `ProtectSystem=strict`, `ProtectHome=yes`, `PrivateTmp=yes`, tightly scoped Linux capabilities.
- Filesystem write access restricted strictly to runtime data and socket directories (`/var/lib/scada`, `/run/plclogic`).
- Internal HTTP API listens strictly on loopback (`127.0.0.1:8080`).
- External service ports limited to `HTTPS :443` (`HTTP :80` redirects with `301` to HTTPS) and `S7comm :102`.

### TLS, HTTP Headers, and Authentication

- **TLS:** `TLSv1.0` and `TLSv1.1` disabled. Only `TLSv1.2` (`ECDHE-ECDSA-AES256-GCM-SHA384`) and `TLSv1.3` (`TLS_AES_256_GCM_SHA384`) with an ECDSA P-256 certificate are accepted.
- **Security headers** (single, non-duplicated): `Strict-Transport-Security (max-age=31536000; includeSubDomains)`, `X-Frame-Options: SAMEORIGIN`, `X-Content-Type-Options: nosniff`, `Content-Security-Policy`, `Permissions-Policy`, `Referrer-Policy: no-referrer`, and `Cache-Control: no-store` on API endpoints.
- **Session cookie:** `__Host-plclogic_sid` with `Path=/; HttpOnly; SameSite=Strict; Secure`.
- **Access control & anti-abuse:** Unauthenticated API calls return `401`; repeated invalid PIN attempts trigger `429` cooldown throttling; `TRACE` returns `405`.
- **Negative input probes:** Path traversal, reflected XSS query strings, and SQL injection payloads were rejected harmlessly (no SQL database is present in the runtime).

### Automated Security Scanners

| Scanner | Result | Notes |
| :--- | :--- | :--- |
| **OWASP ZAP Baseline** (`https://127.0.0.1/`) | `0 High`, `FAIL-NEW: 0`, `62 PASS` | `4 Medium` (CSP strictness rule `10055`: `unsafe-inline` retained for inline SVG HMI bindings); `4 Low` (`COEP`/`COOP`/`CORP` headers and private IP literals in UI scripts); `5 Informational`. |
| **Trivy** (`fs`/`config` + CycloneDX `1.7` SBOM) | `0 CVE`, `0 secrets`, `0 nginx misconfig` | The standalone stripped ELF ships `0` bundled package manifests or JS frameworks. The `6` linked system libraries are maintained via standard Debian/Ubuntu OS security updates. |
| **Trivy** (Community Docker image, `debian 12.15`) | `0 secrets`, `0 Crit/High` in `openssl`/`nginx`/runtime | Upstream Debian `12.15` base OS packages report `2 Critical` (`CVE-2025-7458` `libsqlite3-0`, `CVE-2023-45853` `zlib1g`, both upstream no-fix in Debian 12) and `18` fixable `High` advisories (`libc6`, `util-linux`, `libpam*`, `libzstd1`, `login`/`passwd`, `zlib1g`) scheduled for base-image update in `v2.2.3`. |

### Release Integrity

- Every release includes [`SHA256SUMS.txt`](SHA256SUMS.txt) so operators can verify downloaded artifacts locally before installation.
- For Community Edition releases starting with `v2.2.2`, VirusTotal reports can be checked by each package's SHA-256 hash in `SHA256SUMS.txt` (direct links are attached to the release once scanned).

## Security Terms Explained

- **`PIE` / `ASLR`:** Loads the executable at a random memory address on every start, making memory-corruption exploits significantly harder.
- **`Full RELRO`:** Locks the program's internal function address table as read-only after launch, preventing redirection attacks.
- **`NX` (Non-Executable memory):** Marks stack and data memory so the CPU refuses to execute injected bytes as instructions.
- **Stack Canary:** A secret guard word placed before function return addresses; if a buffer overflow overwrites it, the process halts safely instead of running attacker code.
- **`FORTIFY_SOURCE`:** Compiler hardening that replaces risky C functions (`memcpy`, `snprintf`, `strcpy`) with bounds-checked variants (`*_chk`).
- **Minimal Supply Chain (`ldd`):** Relying on only `6` standard OS libraries eliminates entire classes of third-party dependency vulnerabilities common in Java, Node.js, or bundled web stacks.
- **`Seccomp` & `NoNewPrivs`:** Kernel-level syscall filter and privilege lock ensuring the service cannot gain extra permissions or invoke unexpected OS calls even if compromised.
- **`TLS 1.2/1.3` & `HSTS`:** Modern encrypted HTTPS transport with legacy weak protocols disabled; `HSTS` tells browsers to refuse unencrypted HTTP connections.
- **`__Host-` Cookie (`HttpOnly` / `SameSite=Strict` / `Secure`):** Session identifier bound strictly to the exact HTTPS host, invisible to page scripts (`HttpOnly`), and never sent on cross-site requests (`SameSite=Strict`).
- **HTTP `429` Cooldown:** Temporary delay enforced after failed PIN logins to stop automated password guessing.
- **`CSP` (Content Security Policy):** Browser rule restricting which scripts, styles, frames, and connections a page may load.
- **OWASP ZAP (DAST):** Dynamic scanner that probes the live HTTPS service like an external client to catch insecure headers, leaks, and common web flaws.
- **Trivy & CycloneDX SBOM:** Automated vulnerability/secret scanner and machine-readable bill of materials documenting shipped components.
