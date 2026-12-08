# Download Engine Technical Specification

The **Internet File Downloader (IFD)** engine lives under `app/engine/` and coordinates multi-protocol retrieval, byte-range segmentation, NTFS sparse preallocation, pause/resume recovery, bandwidth rate-limiting, per-host throttling, and automated mirror recovery through `DownloadManager`.

---

## Protocol & Worker Matrix

| Engine Module | Class / Entry | Protocols & Formats | Resume & Concurrency Design |
| :--- | :--- | :--- | :--- |
| `app/engine/downloader.py` | `DownloadManager` | Central orchestrator | Manages `DownloadTask` lifecycle, generation tokens (`_run_generations`), queue scheduler, mirror switching, and silent re-probes. |
| `app/engine/segment.py` | `SegmentDownloader` | HTTP / HTTPS byte ranges | `65,536`-byte reads; dynamically splittable byte ranges; raises `RangeNotSupportedError` or `ExpiredLinkError` to safeguard partial chunks. |
| `app/engine/hls.py` | `HlsDownloader` | HLS (`.m3u8`, TS, fMP4, `AES-128-CBC`) | Multi-worker segment pool (`1..16`, capped by per-host limits); decodes keys via `cryptography`; preserves playlist query tokens; merges/muxes with FFmpeg. |
| `app/engine/dash.py` | `DashDownloader` | MPEG-DASH (`.mpd`, `.m4s`) | Parses XML representations (`parse_mpd_variants`), downloads separate video & audio adaptation sets concurrently, remuxes to MP4 via FFmpeg. |
| `app/engine/ftp.py` | `FtpDownloader` | FTP, Explicit FTPS (`AUTH TLS`), Implicit FTPS (`990`) | Uses stdlib `ftplib` + `ssl`; `REST` byte-offset resume; capped at 2 connections when resumable and `>= 512 KB`; directory probing (`probe_ftp_target`). |
| `app/engine/sftp.py` | `SftpDownloader` | SSH File Transfer Protocol (`sftp://`) | Uses `paramiko` with password or key-file auth; byte-offset resume; multi-channel pooled transfers over SSH `Transport` with single-channel fallback. |
| `app/engine/crawler.py` | `GrabberManager` | Static HTTP/HTTPS HTML & CSS | Bounded BFS traversal via stdlib `html.parser` + `urllib.parse`; category/size filtering and concurrent `HEAD` size probing. |

---

## Segmented HTTP Transfer Lifecycle & Direct Offset Assembly

```mermaid
flowchart TD
    Start["DownloadManager._start_download()"] --> Probe["Probe Target & Resolve Site Logins / Host Max Cap"]
    Probe --> Proto{Protocol / Stream Type}
    Proto -->|"FTP / FTPS"| FTP["FtpDownloader"]
    Proto -->|"SFTP"| SFTP["SftpDownloader"]
    Proto -->|"HLS (.m3u8)"| HLS["HlsDownloader (+ AES-128 / FFmpeg)"]
    Proto -->|"DASH (.mpd)"| DASH["DashDownloader (+ FFmpeg)"]
    Proto -->|"Dual Audio+Video"| Dual["Dual-Stream Workers -> remux_audio_video()"]
    Proto -->|"HTTP/HTTPS File"| RangeCheck{"Known size & resumable?"}

    RangeCheck -->|"Yes"| Direct["Pre-allocate direct_download.part\n(Windows FSCTL_SET_SPARSE)"]
    RangeCheck -->|"No / Single Stream"| TempSeg["Write segment_0.tmp\n(migrate if server later reports Range support)"]

    Direct --> Workers["Spawn 1..N SegmentDownloader Threads\n(Capped by HostThrottleCoordinator)"]
    Workers --> Split{"Worker finishes & another has\n>= 2 MB remaining?"}
    Split -->|"Yes & < host cap"| Reslice["try_split_range(): Halve slow worker's range\n& spawn new SegmentDownloader"]
    Reslice --> Workers
    Split -->|"All segments complete"| Assemble["Zero-time move to final path\n+ cleanup %TEMP%\\PyIDM_Temp\\"]
```

### Key Reliability Mechanisms (Verified in Source)
1. **Run-Generation Fencing (`_next_generation`)**: Every start/pause transition increments a monotonic integer generation per task ID. Stale callbacks from unwinding sockets are discarded cleanly so pause followed by rapid resume never triggers double completion or error overwrites.
2. **HTTP `200 OK` Protection on Resume (`RangeNotSupportedError`)**: If a resumable worker requests a non-zero `Range: bytes=X-` offset and the server ignores it with `HTTP 200 OK`, `SegmentDownloader` refuses to overwrite already-saved offsets and raises `RangeNotSupportedError` rather than silently wiping progress back to `0%`.
3. **Storage Upgrade Migration (`_migrate_seg0_to_direct`)**: Downloads that start without known length (`segment_0.tmp`) and subsequently discover valid byte-range headers migrate existing bytes cleanly into `direct_download.part` rather than restarting from scratch.
4. **HTML Error Page Safeguard**: Before finalizing (`_merge_segments`), IFD inspects the first 512 bytes of non-HTML targets and aborts with a descriptive error if an expired server returned an HTML login/error document (`<!doctype html`, `<html`, `<head`).

---

## Bandwidth Control, Per-Host Throttling & Failover

- **`TokenBucketRateLimiter` (`app/utils/net_utils.py`)**: Thread-safe shared token bucket shared across HTTP segments, HLS, DASH, dual-stream, FTP, and SFTP workers to enforce configured speed limits (`speed_limit` KB/s).
- **`HostThrottleCoordinator` (`app/utils/net_utils.py`)**: Enforces domain and wildcard pattern concurrency limits (`host_connection_limits`, e.g., `mega.nz: 1`, `*.rapidgator.net: 2`). On `HTTP 429 Too Many Requests`, respects numeric `Retry-After` headers or applies exponential cooldown (`2s` stepping up to `30s`) while halving dynamic host concurrency until requests succeed again.
- **Credentials Resolution (`Config.get_credentials_for_url`)**: Scores saved `site_logins` by host specificity (`exact host` > `*.wildcard` > `domain suffix`) and attaches HTTP Basic, Digest, or Bearer Authorization headers automatically.
- **Silent Re-Probe & Mirror Failover**:
  - `reprobe_download` updates expiring URLs/cookies/headers while strictly keeping the local filename, destination directory, and byte offsets—blocking updates if the remote size conflicts with partial progress unless `force_size_mismatch=True`.
  - `_try_switch_mirror_on_failure` probes backup URLs in `task.mirrors` when recoverable drops (`404`, `410`, timeouts, resets, `403`, `5xx`, HTML pages) happen and promotes compatible mirrors only if file sizes and resumability guarantees match.

---

## Automated Engine Verification

IFD includes a deterministic local test suite (`tests/test_pause_resume_audit.py` in the application codebase) using an in-process HTTP Range, HLS, and DASH mock media server verifying:
- Single-click resume while slow segment sockets unwind
- Persistent re-sliced range metadata across manager restarts
- Storage migration from `segment_0.tmp` to `direct_download.part`
- Preservation of partial chunks when resuming against `HTTP 200` and pre-allocation checks
- HLS pause host-slot release and chunk tracking
- DASH continuous queue pause/resume without batch barriers
- FTP pause/resume retry-budget isolation
