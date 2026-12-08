# Product Overview

## What is Internet File Downloader (IFD)?

**Internet File Downloader (IFD)** (branded internally and in desktop window headers as **PyIFD — Internet File Downloader**) is a Windows desktop download manager engineered to combine high-concurrency segmented file transfers, streaming media extraction, multi-protocol support, and tight Chromium browser integration inside a dark-themed modern desktop interface.

Rather than relying on legacy native GUI toolkits, IFD renders a Figma-designed **React 19 + Tailwind CSS v4** interface inside **Microsoft Edge WebView2**, backed by a Python orchestration engine (`DownloadManager`) and a bundled **FFmpeg** binary for stream assembly.

---

## Core User Workflows

### 1. Zero-Friction Browser Capture
When browsing in Chrome, Edge, Brave, Opera, or Vivaldi with the **IFD Manifest V3 Extension**:
- Clickable file links matching configurable extension lists (`3GP`, `7Z`, `MP4`, `ISO`, `ZIP`, `MSI`, `PDF`, etc.) are intercepted seamlessly—with **Alt+Click** bypassing IFD and **Ctrl+Click** forcing capture.
- Embedded HTML5 video players display an adaptive floating grabber:
  - **Single Stream Detected**: Compact horizontal capsule (`Download This Video`) with quality/subtitle dropdown and dismiss controls.
  - **Multiple Streams/Qualities Detected**: Circular glass icon with detected count badge, keeping media thumbnails uncluttered while expanding into a multi-stream selection menu.
- Selecting any download sends a **pre-registration preview (`prompt: true`)** rather than prematurely queuing the file, immediately raising the compact floating **Download File Info** window (`640×360`) over the browser.

### 2. Live Segmented Transfer Control
- Clicking **Start Download** launches the transfer and transitions cleanly to the floating **Download Status** dialog (`580×600`, always on top while in floating mode).
- Users monitor real-time aggregate transfer speed, estimated time remaining, resumability state, and individual segment byte-range progress bars—with inline tabs for **Speed Limiter** throttling and **Options on Completion** (dialog alerts, exit app, shutdown/sleep/hibernate).
- Clicking **Download Later** inserts the item cleanly into the queue without initiating network sockets.

### 3. Unified Desktop Management & Queues
- Opening the full workspace reveals the **Main Manager Dashboard**:
  - **Category Library Sidebar**: Instant filtering across `All Downloads`, `Compressed`, `Documents`, `Music`, `Programs`, `Video`, `Unfinished`, `Finished`, plus storage capacity tracking.
  - **Batch Queue Scheduler**: Two independent queues (`Main download queue` and `Synchronization queue`) with start/stop clock schedules, weekday/one-time recurrence, automatic retry budgets, and finish actions.
  - **Site Grabber**: Built-in static HTML crawler allowing users to scan a website URL by crawl depth and domain scope, filter assets by media category/size, and batch-queue matching files.
  - **Options Configuration**: Dedicated settings tabs covering **General** preferences (paths, language across 5 locales, fonts, monitored file extensions), **Connections** (segment count, concurrent transfers, per-host connection caps), **Site Logins**, and **Silent & Mirrors** failover toggles.

---

## Intended Market & Positioning

IFD is designed for power users, media archivists, researchers, and engineering teams seeking an accelerated, extensible alternative to traditional proprietary Windows download managers—built on clean web-UI and Python foundations that modern engineering teams can easily extend, localize, and scale.
