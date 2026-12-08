# Technology Stack

All technologies listed below were verified directly in the IFD source tree, manifests (`frontend/package.json`, `requirements.txt`, `extension/manifest.json`), and build scripts (`build_package.py`).

---

## Desktop Frontend (`frontend/`)

| Technology | Version / Spec | Purpose |
| :--- | :--- | :--- |
| **React** | `^19.0.0` | Component architecture powering both the main desktop manager (`1200×660` default) and standalone floating dialogs (`DownloadFileInfo`, `DownloadStatus`, `DownloadComplete`). |
| **Tailwind CSS** | `^4.0.0` (`@tailwindcss/vite`) | Dark-mode UI styling, responsive tables, glassmorphic modals, and segmented progress layouts. |
| **Vite** | `^6.0.0` (`@vitejs/plugin-react ^4.3.4`) | Frontend dev server and production asset bundler (`frontend/dist/`, `1,973` modules compiled). |
| **Lucide React** | `^1.16.0` | Sharp vector UI controls paired with custom Figma-exported SVG/PNG toolbar and category assets. |
| **Custom i18n Layer** | `frontend/src/utils/i18n.js` | Built-in translations for English (`en`), Spanish (`es`), French (`fr`), German (`de`), and Arabic (`ar`). |

---

## Desktop Shell & Windows Native Integration (`app/`)

| Component | Module / Library | Purpose |
| :--- | :--- | :--- |
| **WebView Host** | `pywebview` (Microsoft Edge WebView2 + WinForms `BrowserView`) | Renders compiled React UI natively without bundling Chromium (~100 MB+ savings over Electron). |
| **Win32 Interop** | Python `ctypes` (`user32`, `kernel32`, `msvcrt`) | Single-instance named mutex (`Local\PyIDM_SingleInstance_App_Mutex`), topmost floating dialog Z-order control, custom frameless window drag/resize (`SetWindowPos`, `GetWindowRect`), screen work-area centering, and NTFS `FSCTL_SET_SPARSE` preallocation. |
| **Registry & System Tray** | `winreg`, `app/utils/native_tray.py`, `app/utils/autostart.py` | Windows System Tray menu/icon lifecycle, HKCU auto-start persistence, and Chromium Native Messaging registration. |

---

## Local Backend API & Transfer Engines (`app/server/`, `app/engine/`)

| Dependency | Spec / Source | Purpose |
| :--- | :--- | :--- |
| **Flask & Flask-CORS** | `Flask>=3.0.0`, `Flask-CORS>=4.0.0` (`requirements.txt`) | Threaded local HTTP API server (`127.0.0.1:8621`), static UI hosting, and Server-Sent Events (`/api/events`). |
| **Requests & urllib3** | `requests>=2.31.0` (`requirements.txt`) | Pooled HTTP/HTTPS connections, IPv4 preference (`AF_INET`) to avoid dual-stack Windows DNS errors, Basic/Digest/Bearer authentication, and exponential backoff retries. |
| **Cryptography** | `cryptography` (`app/engine/hls.py`) | Hardware-accelerated `AES-128-CBC` segment decryption with PKCS#7 unpadding for encrypted HLS playlists. |
| **Paramiko** | `paramiko>=3.4.0` (`requirements.txt`) | Pure-Python SSHv2 / SFTP client (`app/engine/sftp.py`) supporting password and private-key auth and pooled SSH transport channels. |
| **Python Standard Library** | `ftplib`, `ssl`, `html.parser`, `xml.etree.ElementTree`, `threading`, `concurrent.futures`, `json` | Explicit/Implicit FTPS, static HTML crawler parsing, MPEG-DASH `.mpd` XML parsing, concurrency primitives, and atomic JSON state flushing. |
| **FFmpeg** | Bundled `app/bin/ffmpeg.exe` (`app/utils/ffmpeg.py`) | Lossless stream copying (`-c copy`, `+faststart`) and audio/video remuxing for adaptive HLS and MPEG-DASH downloads. |

---

## Browser Extension & Release Packaging

| Area | Stack | Notes |
| :--- | :--- | :--- |
| **Browser Extension** | Chromium Manifest V3 (`extension/`) | Uses `webRequest`, `downloads`, `storage`, `tabs`, `contextMenus`, `cookies`, and `nativeMessaging`. |
| **Desktop Packaging** | `PyInstaller` (`build_package.py`) | Builds `frontend/dist`, packages frozen Python runtime (`PyIDM.exe`) alongside bundled `ffmpeg.exe` and UI assets, attaches extension files and user guide, and compresses a distributable ZIP archive. |

> [!NOTE]
> `pywebview`, `cryptography`, and `pyinstaller` are required at desktop runtime/packaging time and should be added explicitly to `requirements.txt` during commercial dependency consolidation (see [docs/known-limitations.md](known-limitations.md)).
