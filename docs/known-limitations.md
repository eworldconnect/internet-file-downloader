# Known Limitations, Optimization Areas & Engineering Honesty

During technical due diligence for **Internet File Downloader (IFD)**, engineering clarity matters more than promotional claims. This document accurately categorizes verified product behavior across five states based on source inspection and current tests.

---

## 1. Features That Work (Verified in Source & Regression Checks)

- **Segmented HTTP/HTTPS Transfers**: Multi-connection `Range` downloading (`SegmentDownloader`), `2 MB` dynamic range re-slicing (`_on_segment_completed`), NTFS sparse file allocation (`mark_file_sparse`), and atomic range/task persistence.
- **Pause & Resume Integrity**: Deterministic run-generation fencing (`_next_generation`), non-destructive fallback when servers return `HTTP 200` on partial resume requests (`RangeNotSupportedError`), and transparent storage migration (`_migrate_seg0_to_direct`). Covered by 9 passing unit tests (`tests/test_pause_resume_audit.py`) using a local mock server.
- **Unencrypted & AES-128 Adaptive Streaming**: Master/variant `.m3u8` parsing, `AES-128-CBC` decryption, MPEG-DASH `.mpd` video/audio parallel fetching, and lossless FFmpeg stream remuxing (`-c copy`).
- **DRM Protection Rejection**: Clear detection (`DRMProtectedError`) and user explanation UI (`DrmInfoModal`) for Widevine, PlayReady, FairPlay, and `SAMPLE-AES` encrypted streams.
- **FTP, FTPS & SFTP Retrieval**: Plain FTP, explicit/implicit FTPS (`AUTH TLS` / port `990`), SSH SFTP (`paramiko`), `REST`/offset resume, and recursive directory probing.
- **Per-Host Limits, Site Logins & Failover**: Pattern-scored per-host connection limits (`HostThrottleCoordinator`), automatic `429` cooldown backoff, matched HTTP Basic/Digest/Bearer authentication, silent URL re-probe (`reprobe_download`), and dynamic mirror switching (`_try_switch_mirror_on_failure`).
- **Chromium Browser Extension & Floating Windows**: Pre-queue confirmation dialogs (`DownloadFileInfoModal`), floating live connection monitor (`DownloadStatusDialog`), SSE instant mode switching, Native Messaging wake (`com.pyidm.downloader`), Alt/Ctrl click rules, and 5-language React UI (`en`, `es`, `fr`, `de`, `ar`).

---

## 2. Features That Work With Limitations

| Capability | Current Scope & Constraint |
| :--- | :--- |
| **Adaptive Live Streams & Exotic Manifests** | HLS live playlists without `#EXT-X-ENDLIST` and non-standard DASH timelines (`SegmentBase`/complex multi-period manifests) depend on server manifest structure and lack broad cross-CDN test coverage compared to standard VOD playlists. |
| **Site Grabber Crawler (`GrabberManager`)** | Uses Python's static `html.parser` to traverse `<a>`, `<img>`, `<video>`, `<audio>`, `<source>`, `<track>`, and inline CSS `url()`. It does **not** execute JavaScript, so client-rendered React/SPA media galleries are not discovered by the static crawler. |
| **FTP Concurrency** | Resumable FTP/FTPS downloads `>= 512 KB` intentionally cap at **2 connections** (`min(max_workers, 2)`) to avoid server rejection; non-resumable or small files fall back to single-connection streaming. |
| **SFTP Transport Model** | Shares one `paramiko.Transport` per host pool and falls back to single-channel transfer if server `OpenSSH` `MaxSessions` limits extra SFTP channels; uses `paramiko.AutoAddPolicy()` for unknown SSH host keys rather than prompt-based fingerprint confirmation. |
| **Chromium Browser Extension Scope** | Designed specifically for Chromium Manifest V3 (`Chrome`, `Edge`, `Brave`, `Opera`, `Vivaldi`). Unpacked Chrome policy persistence targets a pinned extension ID (`fpaljleobdeoklabjoackogbklbodakd`). |
| **Bundled Desktop Packaging** | `requirements.txt` currently declares `Flask`, `Flask-CORS`, `requests`, and `paramiko`, while `pywebview`, `cryptography`, and `pyinstaller` are installed separately in the build environment rather than consolidated in a single lockfile. |

---

## 3. Features Requiring Optimization

- **Local Storage Format & Database Scaling**: Download task history persists as a single JSON array flushed atomically on background wakeups rather than an indexed **SQLite** database. Performance under several thousand historical rows should be profiled and migrated to SQLite for large libraries.
- **Security Hardening (High Priority for Commercial Release)**:
  - **Local API Auth**: `APIServer` runs unauthenticated on `127.0.0.1:8621` with wildcard `CORS(self.app)`—requiring session-scoped bearer tokens and origin whitelisting.
  - **Credential Encryption**: `site_logins` and task passwords currently save to plaintext `~/.pyidm/config.json` instead of Windows DPAPI / OS Keyring storage.
  - **Shell Execution Cleanup**: Post-completion power commands (`shutdown /s`, `rundll32.exe`) use `subprocess.Popen(..., shell=True)` and should move to non-shell argument lists.
- **Python XML Deprecation Cleanup**: `app/engine/dash.py:530` currently emits an `ElementTree` truthiness `DeprecationWarning` (`seg_list = rep.find(...) or adapt_set.find(...)`) that should use explicit `is not None` checks.
- **Legacy Internal Identifiers**: User-facing strings were updated to **PyIFD — Internet File Downloader**, while internal storage/registry/binary identifiers (`~/.pyidm`, `Local\PyIDM_SingleInstance_App_Mutex`, `com.pyidm.downloader`, `PyIDM.exe`, and some backend comments/API status strings like `/api/status` returning `'Internet File Downloader'`) remain intact to preserve compatibility.
- **React UI Production Bundle Size**: Vite reports a `516.38 kB` primary JS chunk (`> 500 kB` threshold), leaving clear headroom for modal code-splitting (`React.lazy`).

---

## 4. Features Not Yet Implemented

- **macOS and Linux Desktop Support**: Desktop shell, tray integration, Win32 window geometry management, startup registry, and sparse preallocation are Windows-only.
- **Firefox / Safari Browser Extensions**: Non-Chromium browser WebExtensions are not built.
- **Cloud Storage / BitTorrent Protocols**: No BitTorrent/Magnet engine or built-in cloud-drive OAuth APIs exist; IFD focuses strictly on direct HTTP(S), HLS, DASH, FTP/FTPS, and SFTP.
- **Signed Windows Installer & Auto-Updater**: Packaging currently generates a standalone folder and ZIP via PyInstaller (`build_package.py`) rather than an Authenticode-signed MSI/NSIS installer or differential auto-update server.

---

## 5. Features Requiring Further Live Testing

- **Cross-CDN Throughput & Jitter Benchmarks**: No formal multi-region throughput benchmarks (real speeds depend heavily on upstream CDN rate-limiting, TLS handshake overhead, and disk hardware) have been conducted or claimed.
- **Long-Duration Stress & Concurrency Soak Tests**: Simultaneous multi-GB segmented transfers paired with repeated pause/resume, network adapter disconnects, and scheduled overnight queues require automated CI soak testing.
- **Interactive UI End-to-End Automation**: Current automated verification checks UI localization/action keys statically (`test_action2_and_status_i18n.py`) and engine pause/resume state (`tests/test_pause_resume_audit.py`), leaving WebView2 + browser extension integration verified manually rather than via headless Playwright E2E pipelines.
- **Live Third-Party Extension Regression Matrix**: Third-party streaming players frequently alter manifest obfuscation and header rules, requiring ongoing extension signature maintenance.
