# System Architecture

## Architectural Overview

**Internet File Downloader (IFD)** uses a multi-process, decoupled desktop architecture where Chromium browser tabs communicate over HTTP/Native Messaging with a Windows desktop host running **Edge WebView2** (`pywebview`), a threaded **Flask + Server-Sent Events (SSE)** backend (`APIServer`), and a multi-protocol **Python download engine** (`DownloadManager`).

```mermaid
flowchart TB
    subgraph BrowserEnv["Chromium Browser Environment"]
        Tab["Web Page & HTML5 Video DOM"]
        Content["content.js + content.css\n(In-Page Video Grabber UI)"]
        Background["background.js\n(Manifest V3 Service Worker)"]
        Tab <-->|"DOM Events / Media URLs"| Content
        Content <-->|"chrome.runtime.sendMessage"| Background
    end

    subgraph WindowsOS["Windows Host & IPC"]
        NativeHost["Native Messaging Host\n(com.pyidm.downloader / pyidm_host.bat)"]
        Mutex["Win32 Named Mutex\n(Local\\PyIDM_SingleInstance_App_Mutex)"]
        Tray["NativeSystemTray\n(Windows Tray Menu)"]
    end

    subgraph DesktopApp["IFD Desktop Runtime"]
        Shell["WindowBridge\n(pywebview Edge WebView2 + Win32 ctypes)"]
        API["APIServer\n(Flask REST + SSE on 127.0.0.1:8621)"]
        UI["React 19 UI\n(compiled frontend/dist)"]
        Engine["DownloadManager & Protocol Workers\n(HTTP Segments, HLS, DASH, FTP/SFTP, Crawler)"]
        FFmpeg["Bundled FFmpeg\n(app/bin/ffmpeg.exe)"]
    end

    subgraph Storage["Local Persistence & Temp Storage"]
        ConfigStore["~/.pyidm/\n(config.json & download DB + backup)"]
        TempStore["%TEMP%\\PyIDM_Temp\\task_id\\\n(direct_download.part, segments_state.json, segment_*.tmp)"]
        OutputDir["User Category Folders\n(Downloads\\Video, Archives, Programs, etc.)"]
    end

    Background -->|"Auto-wake if offline"| NativeHost
    NativeHost --> Mutex
    Mutex --> Shell
    Background -->|"HTTP POST /api/download\nGET /api/options"| API
    Shell <-->|"window.pywebview.api\n& Win32 SetWindowPos"| UI
    UI <-->|"HTTP REST + SSE /api/events"| API
    API <--> Engine
    Shell --- Tray
    Engine <--> ConfigStore
    Engine <--> TempStore
    Engine -->|"Remux Video + Audio"| FFmpeg
    FFmpeg --> OutputDir
    Engine -->|"Zero-time move / sequential merge"| OutputDir
```

---

## Core Components & Responsibilities

| Component | Entry / Key Symbol | Primary Responsibility |
| :--- | :--- | :--- |
| **Desktop Host Shell** | `app/webview_main.py` (`WindowBridge`) | Enforces Win32 single-instance mutex locking; hosts frameless Edge WebView2 UI; handles native drag/resize (`ctypes.windll.user32`); transitions window geometry across `manager`, `floating_info` (`640×360`), `floating_status` (`580×600`), and `floating_complete` (`510×300`) modes; attaches Windows system tray icon (`NativeSystemTray`). |
| **Local API & Event Bus** | `app/server/api_server.py` (`APIServer`) | Runs threaded Flask on `127.0.0.1:8621`; serves compiled `frontend/dist/` with injected `window.__INITIAL_DOWNLOADS__`; exposes REST routes for tasks, stream parsing, site grabber, availability checks, scheduler, options, and window mode actions; pushes live mode transitions over `GET /api/events` (SSE). |
| **React Desktop Frontend** | `frontend/src/App.jsx`, `frontend/src/api.js` | Renders main workspace and standalone floating dialogs using one shared React bundle. Communicates through `window.pywebview.api` when available and transparently falls back to HTTP `fetch` (`127.0.0.1:8621/api`). |
| **Download Engine Coordinator** | `app/engine/downloader.py` (`DownloadManager`) | Owns task state (`DownloadTask`), run-generation counters (preventing stale callback races after pause/restart), concurrency gates, host throttling, mirror failover, wall-clock queue scheduling, and atomic JSON/state flushing. |
| **Browser Extension** | `extension/background.js`, `extension/content.js` | Intercepts downloads matching configured extensions, caches page request headers (`Referer`, `Cookie`, `Authorization`, `User-Agent`), sniffs video manifests, and renders the in-page floating video grabber. |

---

## Single-Instance Lifecycle & Floating Window State Machine

To avoid spawning separate sluggish WebView processes on each browser capture, IFD maintains **one WebView2 host (`WindowBridge`)** guarded by `Local\PyIDM_SingleInstance_App_Mutex`. When another instance starts (including from a tray double-click or Chrome Native Messaging wake), it locates the running window via `FindWindowW` and signals it to surface cleanly.

```mermaid
sequenceDiagram
    participant Shell as WindowBridge (Python)
    participant API as APIServer (SSE /api/events)
    participant React as React UI (WebView2)
    participant User as User / Browser Event

    User->>API: Click stream link (POST /api/download?prompt=true)
    API->>API: prepare_download_preview(data) (no DB queue yet)
    API->>Shell: on_open_info_dialog(preview)
    Shell->>API: broadcast_event({type: "view-mode", mode: "floating_info"})
    Shell->>Shell: Win32 SetWindowPos(HWND_TOPMOST, 640x360)
    API-->>React: SSE event -> viewMode = "floating_info"
    User->>React: Click "Start Download"
    React->>API: POST /api/download (auto_start=true)
    React->>API: POST /api/window/mode ("floating_status")
    Shell->>Shell: Win32 SetWindowPos(HWND_TOPMOST, 580x600)
    API-->>React: SSE event -> viewMode = "floating_status"
```

---

## Local HTTP API Surface (`APIServer`)

Verified routes exposed on `127.0.0.1:8621`:

- **Real-Time & Health**: `GET /api/events` (SSE), `GET /api/status`, `POST /api/parse_stream`, `GET /api/disk_info`
- **Downloads & Recovery**: `GET /api/downloads`, `POST /api/download`, `GET /api/download/<id>`, `POST /api/download/<id>/pause`, `POST /api/download/<id>/resume`, `DELETE /api/download/<id>`, `POST /api/download/<id>/reprobe`, `POST /api/download/<id>/check_availability`, `POST /api/download/<id>/update_url`, `POST /api/download/<id>/settings`, `POST /api/download/<id>/destination`, `POST /api/download/<id>/completion_options`
- **Batch & Queues**: `POST /api/pause_all`, `POST /api/resume_all`, `POST /api/remove_all`, `POST /api/delete_completed`, `POST /api/downloads/check_availability`, `GET|POST /api/scheduler`, `POST /api/queue/<action>`
- **Site Grabber**: `POST /api/grabber/scan`, `GET /api/grabber/<project_id>`, `POST /api/grabber/<project_id>/cancel`, `POST /api/grabber/<project_id>/queue`
- **Settings, Export & Window Control**: `GET|POST /api/options`, `GET /api/export`, `POST /api/import`, `POST /api/window/<action>`, `GET /api/window/current_mode`

*(See [SECURITY.md](../SECURITY.md) regarding current local API authentication and CORS hardening status.)*
