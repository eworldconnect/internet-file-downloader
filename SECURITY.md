# Security Policy

## Scope & Transparency

**Internet File Downloader (IFD)** is currently distributed as an independently developed desktop software product preparing for commercial hardening and acquisition due diligence. This document outlines how to report security concerns responsibly and transparently summarizes the current security posture verified in the application source code.

---

## Current Security Posture (Verified Audit Notes)

Because IFD prioritizes full technical transparency during evaluation, the following security items are documented openly as pre-commercial hardening requirements:

| Area | Current Implementation | Planned Commercial Hardening |
| :--- | :--- | :--- |
| **Local HTTP API (`127.0.0.1:8621`)** | Binds to localhost only (`127.0.0.1`), reducing external network exposure, but sets wildcard `CORS(self.app)` (`*`) and lacks an authentication token between browser extension / UI and API endpoints. | Restrict CORS strictly to the WebView origin and pinned Chrome Extension ID (`chrome-extension://fpaljleobdeoklabjoackogbklbodakd`), and enforce a per-session local API secret/token. |
| **Saved Site Credentials (`~/.pyidm/config.json`)** | `site_logins` and per-task HTTP/FTP/SFTP credentials currently serialize to plaintext JSON via `Config.save()`. | Migrate stored secrets to Windows DPAPI (`CryptProtectData`) / Windows Credential Manager (`keyring`) and redact secrets in export payloads. |
| **SFTP Host Key Verification** | `SftpDownloader` (`app/engine/sftp.py`) loads system host keys when available but uses `paramiko.AutoAddPolicy()` to avoid blocking desktop GUI prompts on first connection. | Implement interactive fingerprint verification UI with persistent `known_hosts` storage and strict-checking option. |
| **Scheduler Power Actions** | Windows finish actions execute local shell commands (`shutdown /s`, `rundll32.exe`) using fixed strings without user input interpolation, triggered only when explicitly enabled per queue or task. | Replace shell string invocations (`shell=True`) with strict argument-array `subprocess.Popen` calls. |
| **Input & Path Safety** | Filename sanitization strips invalid/traversal filesystem characters (`sanitize_filename`), and URL validation limits download additions to safe schemes. | Add automated unit tests specifically fuzzing `Content-Disposition` edge cases and API JSON schemas. |

---

## Reporting a Vulnerability

If you discover a security issue in documentation, extension manifests, or evaluation builds:

- **Contact**: [ewrldconnect@gmail.com](mailto:ewrldconnect@gmail.com)
- **Please Include**:
  - Component involved (desktop shell, Flask API, download engine, or browser extension)
  - Clear reproduction steps or proof-of-concept scenario
  - Potential security impact

Please do not publicly disclose unpatched local privilege, credential exposure, or extension bypass vulnerabilities prior to coordinating with the maintainer at **[ewrldconnect@gmail.com](mailto:ewrldconnect@gmail.com)**.
