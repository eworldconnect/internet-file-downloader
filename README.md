<div align="center">

<img src="assets/logo/ifd-logo.png" alt="Internet File Downloader (IFD) Logo" width="96" height="96" />

# Internet File Downloader (IFD)

**A multi-threaded Windows desktop download manager pairing a React and Edge WebView2 interface with a modular Python transfer engine and Chromium browser integration.**

[![Platform](https://img.shields.io/badge/Platform-Windows%20Desktop-0078D6?style=flat-square)](#technology-stack)
[![UI](https://img.shields.io/badge/UI-React%2019%20%2B%20Edge%20WebView2-1E293B?style=flat-square)](#technology-stack)
[![Engine](https://img.shields.io/badge/Engine-Python%203%20%2B%20Flask%20%2B%20FFmpeg-2563EB?style=flat-square)](#technology-stack)
[![Extension](https://img.shields.io/badge/Extension-Chromium%20Manifest%20V3-0F172A?style=flat-square)](#how-the-application-works)
[![Status](https://img.shields.io/badge/Status-Functional%20%E2%80%A2%20Open%20to%20Acquisition%20%26%20Partnership-10B981?style=flat-square)](#software-acquisition)

[Product Overview](docs/product-overview.md) · [Architecture](docs/system-architecture.md) · [Download Engine](docs/download-engine.md) · [Known Limitations](docs/known-limitations.md) · [Acquisition & Partnership](docs/partnership-and-acquisition.md)

</div>

---

Internet File Downloader (**IFD**, branded in-app as **PyIFD — Internet File Downloader**) is an independently engineered Windows desktop download manager designed to handle segmented HTTP/HTTPS downloads, adaptive streaming media (HLS and MPEG-DASH), encrypted file transfers (FTPS and SFTP), and browser-initiated captures through a unified native shell. Unlike prototype wrappers or CLI scripts, IFD integrates a custom Figma-designed React 19 UI running inside Microsoft Edge WebView2 with a multi-threaded Python backend, local SSE event streaming, persistent crash-safe transfer state, and a Manifest V3 Chromium extension.

> [!NOTE]
> **Documentation Repository Notice:** This repository contains public product documentation, architecture specifications, visual assets, and technical evaluation materials for **Internet File Downloader (IFD)**. Application source code remains proprietary and is available for inspection under confidentiality during acquisition or partnership discussions.

<div align="center">
  <img src="assets/screenshots/main-dashboard.png" alt="Internet File Downloader (IFD) Main Dashboard" width="92%" />
  <br />
  <sub><em>Main desktop dashboard displaying active segmented transfer telemetry, category filtering, storage gauge, and queue status.</em></sub>
</div>

---

## Product Demonstration

Watch the complete walkthrough covering real-world download behavior, full desktop/engine technical architecture, and the original Figma interface design process:

| Part | Coverage | Duration | Preview / Watch |
| :--- | :--- | :---: | :--- |
| **Part 1 — Engine & Live Testing** | Downloading demonstration, physical testing, and engine capabilities | `4m 57s` | [![Watch Demo](https://img.shields.io/badge/%E2%96%B6%20Watch%20Demo-Google%20Drive-1D4ED8?style=flat-square)](https://drive.google.com/file/d/1suBBAfR42eF6_c9Ykj_xQ4G9NOUEcyrt/view?usp=drive_link) |
| **Part 2 — Architecture Walkthrough** | Full application walkthrough and technical development discussion | `4m 49s` | [![Watch Walkthrough](https://img.shields.io/badge/%E2%96%B6%20Watch%20Walkthrough-YouTube-DC2626?style=flat-square)](https://youtu.be/sdGpB9UMPAI) |
| **Part 3 — UI/UX Design Process** | Figma design system and interface creation workflow | `4m 10s` | [![Watch UI/UX Process](https://img.shields.io/badge/%E2%96%B6%20Watch%20Design-YouTube-DC2626?style=flat-square)](https://youtu.be/tLGiWXQK0os) |

---

## Key Features

- **Multi-Segment HTTP/HTTPS Engine**: Splits supported byte-range transfers into up to 8 concurrent connections (`max_segments: 8` default, configurable up to `16` per host), with dynamic range re-slicing (above a `2 MB` minimum threshold) and `RangeNotSupportedError` / HTTP `200` guards that preserve already-downloaded chunks during pause/resume.
- **NTFS Sparse Preallocation**: Pre-allocates resumable files using Windows `FSCTL_SET_SPARSE` (`direct_download.part`) for zero-copy final move assembly alongside a sequential merge fallback.
- **HLS & MPEG-DASH Stream Handling**: Parses master and media `.m3u8` / `.mpd` manifests, decrypts `AES-128-CBC` HLS segments (`cryptography`), muxes separate audio and video tracks via bundled `FFmpeg`, and explicitly rejects hardware DRM streams (Widevine, FairPlay, PlayReady, `SAMPLE-AES`).
- **FTP, FTPS & SFTP Protocol Support**: Supports plain FTP, explicit FTPS (`AUTH TLS` + `PROT P`), implicit FTPS (port `990`), and SSH SFTP (`paramiko`) with password or private-key authentication and byte-offset resume.
- **Per-Host Throttling, Credentials & Failover**: Enforces per-domain and wildcard concurrent connection caps (`HostThrottleCoordinator`) with automatic `429` cooldown backoff, matched HTTP authentication rules (`Basic`, `Digest`, `Bearer`), silent link re-probing (`reprobe_download`), and automated fallback mirror switching.
- **Floating Browser-Integrated Dialogs**: Browser captures raise compact, always-on-top Win32 dialogs (`Download File Info` and real-time `Download Status`) directly over the active browser without forcing the main workspace into focus.
- **Chromium Manifest V3 Extension & Crawler**: Sniffs direct and streaming URLs in Chromium browsers, injects an in-page floating video grabber (single-video capsule and multi-stream glass dropdown), wakes a closed desktop app via Chrome Native Messaging, and includes a built-in static HTML BFS **Site Grabber**.
- **Scheduled Queues & Multi-Language UI**: Supports two configurable wall-clock queues (`Main download queue` and `Synchronization queue`) with post-completion power/exit actions and built-in translations across English, Spanish, French, German, and Arabic.

---

## Technology Stack

| Layer | Verified Implementation |
| :--- | :--- |
| **Desktop Interface** | React 19, Vite 6, Tailwind CSS v4, Lucide React, Custom Figma SVG/PNG Iconography |
| **Native Desktop Shell** | Python 3, `pywebview` (Microsoft Edge WebView2 + WinForms), Win32 `ctypes`, Windows System Tray & Startup Registry |
| **Local IPC & API Server** | Flask (`>=3.0.0`), Flask-CORS (`>=4.0.0`), `window.pywebview.api` bridge, Server-Sent Events (`/api/events`) |
| **Transfer Engines** | `requests` (`>=2.31.0`), `urllib3`, `cryptography` (AES-128 HLS), Python `ftplib`/`ssl`, `paramiko` (`>=3.4.0`), `html.parser`, FFmpeg |
| **Browser Extension** | Chromium Manifest V3 (`webRequest`, `chrome.storage`, `contextMenus`, `nativeMessaging`) |
| **Packaging** | PyInstaller standalone Windows distribution builder |

Detailed inventory: [docs/technology-stack.md](docs/technology-stack.md)

---

## System Architecture Overview

IFD separates interactive presentation, local control routing, multi-threaded transfer execution, and browser capture into decoupled layers synchronized over in-process IPC, HTTP REST, and SSE:

```mermaid
flowchart LR
    Browser["Chromium Browser Tab"] -->|"Video / Link Detection"| Ext["Manifest V3 Extension\n(background.js + content.js)"]
    Ext -->|"Native Messaging Wake\n(if app closed)"| Host["Native Host Launcher"]
    Host --> Shell
    Ext -->|"POST /api/download\n127.0.0.1:8621"| API["Local Flask API & SSE Server\n(APIServer)"]
    Shell["Windows Desktop Shell\n(pywebview + Edge WebView2 + Win32)"] <-->|"window.pywebview.api\n+ HTTP REST + SSE /api/events"| ReactUI["React 19 Desktop UI\n(Manager & Floating Dialogs)"]
    ReactUI <-->|"HTTP REST + SSE"| API
    API <--> Engine["Python Download Manager\n(HTTP/Segments, HLS, DASH, FTP/FTPS, SFTP, Crawler)"]
    Engine -->|"Temp Buffers (%TEMP%)\n& JSON State (~/.pyidm)"| Storage["Local NTFS File System"]
    Engine -->|"Remuxing"| FFmpeg["Bundled FFmpeg"]
```

Deep dive: [docs/system-architecture.md](docs/system-architecture.md) · [docs/download-engine.md](docs/download-engine.md) · [docs/browser-integration.md](docs/browser-integration.md)

---

## Screenshots Gallery

All captures below are rendered directly from IFD's compiled React 19 production interface using sanitized open-source sample transfers.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="assets/screenshots/main-dashboard.png"><img src="assets/screenshots/main-dashboard.png" alt="IFD Main Dashboard" /></a>
      <br />
      <strong>Main Dashboard</strong> — Category sidebar, live download queue table, disk space gauge, speed telemetry, and toolbar controls.
    </td>
    <td width="50%" valign="top">
      <a href="assets/screenshots/download-management.png"><img src="assets/screenshots/download-management.png" alt="Download Management Selection State" /></a>
      <br />
      <strong>Download Management</strong> — Row selection activating toolbar controls (Resume, Pause, Pause All, Trash) and batch state tracking.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="assets/screenshots/active-download-progress.png"><img src="assets/screenshots/active-download-progress.png" alt="Active 8-Connection Download Status Dialog" /></a>
      <br />
      <strong>Active Download Progress (8 Segments)</strong> — Compact floating status window showing real-time speed, resume verification, and per-connection byte ranges.
    </td>
    <td width="50%" valign="top">
      <a href="assets/screenshots/application-settings.png"><img src="assets/screenshots/application-settings.png" alt="Options and Per-Host Connection Exceptions" /></a>
      <br />
      <strong>Application Settings</strong> — Segment defaults, global concurrency, speed limiter toggle, and per-domain connection exception rules.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="assets/screenshots/download-file-info.png"><img src="assets/screenshots/download-file-info.png" alt="Floating Download File Info Intercept Dialog" /></a>
      <br />
      <strong>Browser Capture Confirmation</strong> — Pre-queue <em>Download File Info</em> dialog for selecting destination path, category, and immediate vs. queued download.
    </td>
    <td width="50%" valign="top">
      <a href="assets/screenshots/scheduler-queues.png"><img src="assets/screenshots/scheduler-queues.png" alt="Download Scheduler and Batch Queues" /></a>
      <br />
      <strong>Scheduler &amp; Batch Queues</strong> — Time-window start/stop scheduling, retry counts, recurrence options, and completion power actions.
    </td>
  </tr>
</table>

---

## How the Application Works

1. **Browser Capture or Manual Entry**: Clicking a downloadable link or detected media stream in the Chromium extension sends metadata (`prompt: true`) to `http://127.0.0.1:8621/api/download` (waking IFD via Chrome Native Messaging if not running).
2. **Pre-Queue Confirmation**: The backend validates the URL via `prepare_download_preview` without prematurely queuing a record and instructs `WindowBridge` over SSE to raise the floating `Download File Info` dialog (`640×360`).
3. **Engine Dispatch**: Upon clicking **Start Download**, `DownloadManager` checks per-host limits, matching credentials, and protocol type—dispatching to `SegmentDownloader` (HTTP/HTTPS), `HlsDownloader`, `DashDownloader`, `FtpDownloader`, or `SftpDownloader`.
4. **Resilient Assembly**: Progress and segment boundaries flush atomically to disk; paused tasks resume cleanly from persisted byte/segment offsets, and final assembly promotes the sparse temp file or remuxes audio/video streams via `FFmpeg`.

---

## Current Development Status

IFD is a working Windows desktop application with built frontend assets (`1,973` Vite-bundled modules), local pause/resume regression verification (`9/9` audit tests passing against a mock range/HLS/DASH media server), UI action/i18n checks passing, and functional Chromium extension integration. Comprehensive documentation, security review notes, and engineering maturity details are published openly across `docs/`.

---

## Known Limitations

We believe technical buyers and collaborators deserve an accurate engineering baseline:

- **Windows-Only Runtime**: Window management, NTFS sparse allocation, tray menus, and registry persistence rely on Windows APIs; macOS and Linux ports are future roadmap items.
- **Security Hardening Required Prior to Mass Retail**: Currently, the local Flask API (`127.0.0.1:8621`) lacks token authentication alongside wildcard CORS, saved site logins serialize to plaintext JSON (`~/.pyidm/config.json`), and SFTP uses `AutoAddPolicy` for host keys. See [docs/known-limitations.md](docs/known-limitations.md) and [SECURITY.md](SECURITY.md).
- **Functional & Testing Scope**: Hardware DRM streams are rejected intentionally (`DRMProtectedError`), Site Grabber targets static HTML rather than JS-rendered SPAs, Chromium extension support has not been ported to Firefox/Safari, and automated throughput benchmarks across live CDN conditions are not yet established.

Full verification matrix: [docs/known-limitations.md](docs/known-limitations.md)

---

## Future Development Opportunities

Key engineering milestones mapped for post-acquisition scaling or technical collaboration:

- **Commercial Security & Signing**: Windows DPAPI credential storage, session-authenticated local API endpoints, interactive SSH host-key verification, and Authenticode-signed MSIX/Inno Setup installers.
- **Database & Performance Profiling**: Migrating task metadata to SQLite WAL mode for 10,000+ record queues, React modal lazy-loading, and formalized cross-CDN throughput soak testing.
- **Ecosystem Expansion**: Mozilla Firefox WebExtension port, headless SPA crawling option, and cross-platform macOS/Linux OS wrappers.

Detailed roadmap: [docs/development-roadmap.md](docs/development-roadmap.md)

---

## Technical Partnership

Experienced engineers, desktop infrastructure teams, and software companies interested in **collaborating to harden security, optimize engine throughput, expand cross-platform support, or co-commercialize IFD** are welcome to open technical discussions. Review the current engineering state in [docs/known-limitations.md](docs/known-limitations.md) and [docs/development-roadmap.md](docs/development-roadmap.md).

## Software Acquisition

**Internet File Downloader (IFD)**—including its complete application source code, multi-protocol Python download engine, React + WebView2 UI, Chromium Manifest V3 extension, PyInstaller build scripts, and Figma UI assets—is available for **full software acquisition** under mutually agreed private terms. See [docs/partnership-and-acquisition.md](docs/partnership-and-acquisition.md) for what is included in due diligence.

---

## Contact Information

- **Acquisition & Partnership Inquiries**: [ewrldconnect@gmail.com](mailto:ewrldconnect@gmail.com)
- **Security & Technical Reports**: [ewrldconnect@gmail.com](mailto:ewrldconnect@gmail.com)

---

<div align="center">
  <sub><strong>Copyright © 2026 Internet File Downloader (IFD). All Rights Reserved.</strong><br />
  Proprietary software product documentation. No open-source license is granted by the contents of this repository.</sub>
</div>
