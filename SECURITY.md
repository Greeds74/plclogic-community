# Security Policy & Audit Summary

[Русский](SECURITY.ru.md) · [Overview](README.md) · [Benchmarks](BENCHMARKS.md)

## Supported Versions

| Version | Security Support |
| :--- | :--- |
| `v2.3.x` | Active |
| `v2.2.x` | Maintenance / Previous |
| `< v2.2` | Unsupported |

## Reporting a Vulnerability

Please report suspected vulnerabilities privately through GitHub Security Advisories in this repository (or open an issue without exploit details requesting a private contact channel). Do not disclose unpatched vulnerabilities publicly.

## Release Security Audit Summary (`v2.3.6`, Linux `amd64` / `arm64`)

Baseline audit verified across `v2.3.1` `amd64` and `arm64` packages (unchanged `libopen62541.so.1.5.11` and hardening flags through `v2.3.6`), Community Docker image (`Debian 12.15`), and live runtime including **Astra Linux SE 1.8.3 ("Smolensk", `MODE=2`, MIC + MAC)** before release publication (`6/6` ELF hardening checks PASS: `PIE`, `Full RELRO`, `NX`, Stack Canary, `FORTIFY_SOURCE=2`, no `RPATH`/`RUNPATH`).

### Binary Hardening

| Control | Status | Details |
| :--- | :--- | :--- |
| `PIE` (ASLR support) | Enabled | Position-independent executable |
| `RELRO` | `Full RELRO` | Internal address tables read-only after startup |
| `NX` (Non-Executable stack) | Enabled | Prevents code execution in data/stack pages |
| Stack Canary | Enabled | Detects stack buffer overflows before return |
| `FORTIFY_SOURCE` | Enabled | Bounds-checked standard library wrappers enabled |
| `RPATH` / `RUNPATH` | Absent | No custom library search paths |
| Minimal system dependencies | OS libraries + `open62541` (`MPL-2.0`) | Zero Java, Node.js, Python, or external SQL engines; unmodified `libopen62541.so.1.5` (`v1.5.11`, OpenSSL 3.x backend) dynamically linked |

### OS Isolation and Network Perimeter

- `systemd` isolation: `Seccomp` filtering, `NoNewPrivs`, read-only system filesystem protection, and minimal runtime privileges.
- External service ports limited to `HTTPS :443` (`HTTP :80` redirects with `301` to HTTPS) and `S7comm :102`. Optional `OPC UA :4840` and `IEC 60870-5-104 :2404` are **closed by default** until explicitly enabled by the administrator (`enabled=false`, `0` background traffic).
- **Astra Linux SE 1.8.3 ("Smolensk", `MODE=2`, MIC + MAC) & `nginx 1.26.3` (`v2.3.4`):** Verified with `0` PARSEC denials, `CAP_SYS_TIME=0`, clean `nginx -t` (`0` warnings via `http2 on;` snippet for `nginx >= 1.25.1`), Unix LF `SHA256SUMS.txt`, and `0` background API requests while held on the mandatory first-login password-change modal.
- **OPC UA security (`v2.3.3+`):** `Basic256Sha256`, `Aes128_Sha256_RsaOaep`, and `Aes256_Sha256_RsaPss` (`SignAndEncrypt`), X.509 PKI trust-list management, role-based access control (RBAC), per-IP brute-force rate limiting, and `SFB 302` DMZ isolation (`MODE=1` RO telemetry / `MODE=2` RW mailbox). **HDA (`HistoryRead`)** is strictly read-only (`HistoryUpdate`/`HistoryDelete` disabled), disabled by default (`hda_enabled=false`), gated by `hda_min_role` RBAC, and logged with the `[OPCUA-HDA]` audit tag.
- **IEC 60870-5-104 & time-sync isolation (`v2.3.3+`):** Clock adjustments from `C_CS_NA_1` are executed solely by the isolated `plclogic-sysconfigd` daemon (`SO_PEERCRED` check, `NTP_CONFLICT_ACTIVE` guard, **`0 CAP_SYS_TIME`** on the runtime binary), with honest `IV` flag reporting.
- **Per-user Runtime/Kiosk policy (`v2.3.3+`):** Independent `Start in Runtime` / `Show Editor` flags, `token_ver` session revocation on policy changes, `409 ADMIN_EDITOR_REQUIRED` anti-lockout for `Admin L3`, and clean in-place Sign Out.
- **Community zero-DRM posture (`v2.3.4`):** Displays read-only `HWID` with **Copy HWID** in `Help → EXO Licenses`; zero DRM, PKCS#11, or Ed25519 `.plclic` code runs, and `/var/lib/scada/licenses/` is never created.

### TLS, HTTP Headers, and Access Control

- **TLS:** `TLSv1.0` and `TLSv1.1` disabled. Only `TLSv1.2` and `TLSv1.3` (ECDSA P-256) are accepted.
- **Security headers:** `Strict-Transport-Security`, `X-Frame-Options: SAMEORIGIN`, `X-Content-Type-Options: nosniff`, `Content-Security-Policy`, `Permissions-Policy`, `Referrer-Policy: no-referrer`, and `Cache-Control: no-store` on API endpoints.
- **Session cookies:** `HttpOnly`, `SameSite=Strict`, `Secure`.
- **Access control & anti-abuse:** Unauthenticated API calls return `401`; malformed/oversized HTTP requests return strict `400`/`413`; repeated invalid PIN attempts trigger `429` cooldown throttling; unsafe HTTP methods are blocked.
- **Negative input probes:** Path traversal, reflected XSS query strings, and SQL injection payloads were rejected harmlessly.

### Automated Security Scanners

| Scanner | Result | Notes |
| :--- | :--- | :--- |
| **OWASP ZAP Baseline** (`https://127.0.0.1/`) | `0 High`, `0` new critical/high, `62 PASS` | Baseline verified on `v2.3.x`; `4 Medium` findings relate to inline SVG HMI bindings required by the operator canvas. |
| **Trivy** (standalone packages & config) | `0 CVE`, `0 secrets`, `0` web server misconfigs | Shipped packages contain no bundled JS frameworks or third-party package manifests; system libraries follow standard Debian/Ubuntu OS updates. |
| **Trivy `v0.77.0`** (Community Docker, `Debian 12.15`) | `0` fixable `CRITICAL/HIGH` CVEs, `0` secrets | Baseline verified against the `v2.3.1` Docker OCI archive (`Debian 12.15`). |

### Release Integrity

- Every release includes [`SHA256SUMS.txt`](SHA256SUMS.txt) so operators can verify downloaded artifacts locally before installation.
- Community Edition release packages can be checked on VirusTotal by their SHA-256 hashes from `SHA256SUMS.txt`.

## Security Terms Explained

- **`PIE` / `ASLR`:** Loads the executable at a random memory address on every start, making memory-corruption exploits harder.
- **`Full RELRO`:** Locks internal function address tables as read-only after launch, preventing redirection attacks.
- **`NX` (Non-Executable memory):** Marks stack and data memory so injected bytes cannot execute as instructions.
- **Stack Canary:** Guard word placed before return addresses to halt safely on buffer overflow attempts.
- **`FORTIFY_SOURCE`:** Compiler hardening adding bounds checks to standard memory and string operations.
- **`Seccomp` & `NoNewPrivs`:** Kernel-level syscall restriction and privilege lock limiting the service's blast radius.
- **`TLS 1.2/1.3` & `HSTS`:** Modern encrypted HTTPS transport with legacy weak protocols disabled; `HSTS` prevents downgrade to plain HTTP.
- **`HttpOnly` / `SameSite=Strict` / `Secure` Cookie:** Protects session identifiers from scripts, cross-site requests, and unencrypted channels.
- **HTTP `429` Cooldown:** Temporary delay enforced after failed PIN logins to stop automated guessing.
- **OWASP ZAP / Trivy:** Automated dynamic and static scanners verifying web security posture, known vulnerabilities, and accidental secret exposure.
