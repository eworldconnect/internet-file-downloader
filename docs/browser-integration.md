# Browser Integration

**Internet File Downloader (IFD)** pairs its desktop transfer engine with a **Chromium Manifest V3 extension** (`extension/`) compatible with Google Chrome, Microsoft Edge, Brave, Opera, and Vivaldi.

---

## Extension Architecture

| File | Role |
| :--- | :--- |
| `extension/manifest.json` | Manifest V3 config declaring permissions (`downloads`, `webRequest`, `storage`, `tabs`, `activeTab`, `contextMenus`, `notifications`, `cookies`, `webNavigation`, `nativeMessaging`), localhost API permissions (`127.0.0.1:8621` / `localhost:8621`), and a deterministic public `"key"` for stable unpacked extension ID pinning. |
| `extension/background.js` | Service worker that monitors network media/stream traffic (`webRequest`), captures authentication context (`Cookie`, `Referer`, `User-Agent`, `Authorization`), syncs file-type filters from `/api/options`, builds right-click context menus (`Download with PyIFD`), and routes downloads to IFD via HTTP or Chrome Native Messaging wake. |
| `extension/content.js` & `extension/content.css` | Injected across frames (`all_frames: true`) to detect `<video>` elements, display the adaptive in-page video grabber overlay, present clean left-aligned quality/subtitle selection menus, and implement **Alt+Click bypass** and **Ctrl+Click force capture** rules. |
| `extension/popup/` & `extension/options/` | Toolbar popup showing quick connection status/integration controls and an options page for configuring custom local API port settings (`8621` default). |

---

## Browser-to-Desktop Capture & Auto-Wake Flow

```mermaid
sequenceDiagram
    participant Page as Active Web Page
    participant Content as content.js (Video Grabber)
    participant BG as background.js (Service Worker)
    participant Native as Native Messaging Host
    participant IFD as IFD Desktop App (127.0.0.1:8621)

    Page->>Content: Video / downloadable link detected
    Note over Content: 1 stream -> horizontal capsule<br/>>1 streams -> circular glass icon + badge
    Page->>Content: User selects quality / link
    Content->>BG: SEND_TO_PYIDM (URL, cookies, headers, metadata)
    BG->>IFD: GET /api/status (1s timeout)
    alt Desktop App Not Running
        IFD--xBG: Connection Refused
        BG->>Native: sendNativeMessage("com.pyidm.downloader", {action: "wake"})
        Native->>IFD: Launch PyIFD process & bind 127.0.0.1:8621
        Native-->>BG: {running: true}
        BG->>IFD: Poll /api/status (every 200ms up to 3.6s)
    end
    BG->>IFD: POST /api/download (prompt: true, headers, cookies)
    IFD-->>BG: {status: "pending_confirmation"}
    Note over IFD: Raises floating Download File Info dialog (no premature queue entry)
```

---

## Native Messaging & Extension Persistence (`app/utils/native_host.py`)

When running `install_extension_permanent.bat` (or invoking `register_native_host()`), IFD writes:
1. Native Messaging host manifest JSON (`com.pyidm.downloader.json`) under `%LOCALAPPDATA%\PyIDM\` pointing Chrome and Edge registries (`HKCU\Software\Google\Chrome\NativeMessagingHosts\com.pyidm.downloader` and Edge equivalent) to `PyIDM.exe` (or `pyidm_host.bat` -> `run.py --native-host` in dev mode).
2. Unpacked extension policy keys under `HKCU` for Chrome, Edge, Brave, and Chromium for extension ID `fpaljleobdeoklabjoackogbklbodakd`.

---

## Design Decisions & Scope Boundaries

- **Pre-Queue Intercept (`prompt: true`)**: Selecting a stream in the browser does not add a `Queued` row to the desktop download list until the user confirms **Start Download** or **Download Later** in the floating **Download File Info** window.
- **Keyboard Modifiers**: Holding `Alt` bypasses IFD so native browser handling proceeds; holding `Ctrl` forces link interception through IFD.
- **Browser Matrix**: Currently supports **Chromium-based browsers only** (Manifest V3). Mozilla Firefox and Apple Safari extensions are not yet implemented.
- **Store / Unpacked IDs**: `native_host.py` restricts `allowed_origins` to three explicit extension IDs (no wildcards are allowed by Chromium's Native Messaging spec), matching the pinned `"key"` inside `extension/manifest.json`.
