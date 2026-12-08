# Development Roadmap

This roadmap outlines high-impact engineering priorities identified directly from auditing **Internet File Downloader (IFD)**—highlighting realistic post-acquisition or technical partnership milestones.

---

## Phase 1: Commercial Hardening & Developer Hygiene (Immediate Priority)
1. **Local API Authentication & Origin Whitelisting**:
   - Replace wildcard CORS with explicit `pywebview` and pinned extension origin rules.
   - Introduce per-install / per-session local auth headers between the Chromium extension, React UI, and `APIServer`.
2. **Encrypted Credential Storage**:
   - Encrypt `site_logins` and saved transfer credentials using **Windows DPAPI (`CryptProtectData`)** via OS keyring integration rather than plaintext JSON.
3. **SSH Host-Key Verification UI**:
   - Replace `paramiko.AutoAddPolicy()` with strict `known_hosts` matching and an interactive fingerprint trust dialog for new SFTP hosts.
4. **Unified Dependency & Clean Warning Baseline**:
   - Consolidate `pywebview`, `cryptography`, and `pyinstaller` into reproducible locked dependency manifests (`requirements.txt` / `pyproject.toml`).
   - Resolve the `ElementTree` truthiness deprecation in `dash.py` and replace `shell=True` power invocations with argument arrays.

---

## Phase 2: Engine Scaling, Testing & Packaging
1. **SQLite Migration for Large Queues**:
   - Transition persistent task metadata (`~/.pyidm` JSON store) to **SQLite WAL mode** for instant search, sorting, and crash-safe writes across 10,000+ records.
2. **Automated E2E & Network Chaos CI**:
   - Add headless Playwright UI tests and live mock chaos tests (dropped TCP sockets, TLS timeouts, throttled CDNs, HLS live playlists, multi-audio DASH variants).
   - Establish reproducible throughput & CPU/memory benchmark suites across NVMe and HDD drives.
3. **Frontend Bundle Optimization**:
   - Lazy-load heavyweight modals (`SchedulerModal`, `OptionsModal`, `DownloadStatusDialog`) using `React.lazy` to reduce startup bundle size below Vite's chunk warning threshold.
4. **Signed Windows Installer & Auto-Updater**:
   - Wrap PyInstaller outputs inside a signed **Inno Setup / MSIX** installer with delta/background update verification.

---

## Phase 3: Cross-Browser & Platform Expansion
1. **Mozilla Firefox WebExtension Port**: Adapt `extension/` background messaging and `webRequest` listeners to Firefox Manifest V3/V2 compatibility.
2. **SPA-Aware Crawler Mode**: Optional headless DOM evaluation for crawling dynamically hydrated JavaScript media pages inside `GrabberManager`.
3. **Cross-Platform Desktop Shell**: Abstract Win32 `ctypes`, `winreg`, and `FSCTL_SET_SPARSE` hooks behind OS adapters to enable macOS (Cocoa WebKit + `ftruncate`) and Linux (GTK/Qt WebKitGTK + `fallocate`) builds.
4. **Unified Brand Migration**: Complete clean migration of internal configuration directories, mutex identifiers, Native Messaging namespace, and executable metadata to `IFD` with automatic import from legacy `PyIDM` profiles.
