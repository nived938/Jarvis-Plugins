# ⚡ JARVIS Plugins 🤖

> ✅ **Compatible with JARVIS Mark 58+.**

A collection of modular, **self-contained single-file Python plugins** for the JARVIS desktop assistant. This repository currently provides **6 plugins** (electronics build guidance, disk visualization, face-recognition lock, Google Workspace, Holo Desk, and media downloading) plus **4 upcoming plugins**.

> 💡 **Single-file bundle format:** Multi-module plugins (`build_guide.py`, `disk_map.py`, `face_lock.py`, `google-workspace.py`, `holo_desk.py`) embed their supporting helper modules inside one `.py` file—just copy the `.py` file directly into `JARVIS/plugins/`.

---

## 📚 Contents

- [Installation](#-installation)
- [Available Plugins (6)](#-available-plugins)
- [Upcoming Plugins (4)](#-upcoming-plugins)
- [Setup and Dependencies](#%EF%B8%8F-setup-and-dependencies)
- [Privacy and Permissions](#%EF%B8%8F-privacy-and-permissions)
- [Troubleshooting](#-troubleshooting)

---

## 🚀 Installation

1. **Download or clone** this repository:
   ~~~bash
   git clone https://github.com/nived938/Jarvis-Plugins.git
   ~~~
2. **Copy `.py` plugin files** into your `JARVIS/plugins/` folder (do not copy `README.md` or `LICENSE`).
3. **Restart JARVIS** and configure any required settings in **Plugin Settings**.

---

## 🧰 Available Plugins

### 🛠️ Build Guide (`build_guide.py`)
Visual electronics & assembly assistant (`_build_diagram` bundled).
- **Inspect & guide (`look`):** Analyzes parts from webcam, screen, image file, or part names and generates wiring diagrams or numbered assembly/troubleshooting overlays.
- **Verify & follow up (`check`, `ask`):** Checks a new photo against the build plan (right, wrong, missing) and answers step or substitute-part follow-ups.
- **Pinouts & safety (`reference`, `show`):** Looks up official component pinouts online, withholds diagrams for dangerous builds, and keeps photos in memory unless **Keep photos** is enabled.

### 💽 Disk Map (`disk_map.py`)
Live, read-only drive and folder treemap on the JARVIS HUD (`_disk_map_core` & `_live_panels_core` bundled).
- **Scan any target (`scan`):** Scans drive letters (`C`, `D`), known folders (`downloads`, `desktop`, `appdata`, etc.), or full paths with live progressive rendering.
- **Navigate & inspect (`focus`, `up`, `close`):** Click to zoom, right-click/`Backspace` to go up, jump via breadcrumbs, hover for size/share, reveal in Explorer, and rescan (`fresh=true`). Never deletes or moves files.

### 🔒 Face Lock (`face_lock.py`)
Local webcam authentication lock (`_face_lock_core` bundled).
- **3-pose enrollment & liveness (`enroll`):** Captures front/left/right views locally and supports optional head-turn liveness checks to block static photos.
- **Lock & greet (`lock`, `forget`, `status`):** Locks mic input and covers the window at startup or on command, greets the owner by nickname, denies strangers (`Access denied`), and supports license-key fallback.

### 📧 Google Workspace (`google-workspace.py`)
Unified Gmail and Google Calendar voice plugin (`_google_core`, `_gmail_control`, `_calendar_control` bundled).
- **Shared OAuth:** Uses one Google Cloud Desktop OAuth Client ID/Secret with separate or combined browser authorization buttons.
- **Gmail (`service='gmail'`):** `check` unread mail, `read`, `search`, `draft` (default), `send`, and `mark_read`.
- **Calendar (`service='calendar'`):** View `agenda`, list `next` events, `search`, and `add` timed or all-day events.

### 🖐️ Holo Desk (`holo_desk.py`)
Hand-tracked floating HUD workspace over your webcam or desktop (`_hands`, `_holo_desk_core`, `_live_panels_core` bundled).
- **Modes & 10 panels (`mode`, `show`):** Switch between `camera` and transparent `overlay` mode; open `clock`, `system`, `weather`, `news`, `notes`, `routines`, 3D `model`, `image`, `video`, and `text` panels.
- **Hands, voice & layouts (`this`, `save`, `load`, `clear`, `restore`):** Pinch to move/scroll/tap, fling off-screen to close, pull/two-hand pinch to resize, clap to hide/restore all, point-and-speak (`close this`, `read this`), and save named desks.

### ⬇️ Media Downloader (`media_downloader.py`)
1-click background MP4 downloader powered by `yt-dlp`.
- **Download & clipboard fallback:** Saves MP4 videos from YouTube, Reels, TikTok, X, Facebook, Reddit, etc. to your `Videos` folder, auto-reading the Windows clipboard when no URL is given.
- **Quality presets:** Supports `best`, `1080p`, `720p`, and `480p` in a non-blocking background thread.

---

## 🔮 Upcoming Plugins

These plugins are in development and **not yet pushed** to this repository:

| # | Plugin | Planned File | Features |
|---:|---|---|---|
| 1 | 📞 **WhatsApp Calls & Call Guard** | `whatsapp_call.py` | Outgoing voice/video calls & hangup (Windows/macOS Desktop + WhatsApp Web), contact verification before dialing, and incoming call guard (`announce`, `auto_reply`, `auto_decline`, accept/decline/speak, VIP/block lists). |
| 2 | 📡 **Network Radar** | `network_radar.py` | Animated 360° HUD radar panel, Wi-Fi SSID/signal %, local & public IP lookup, TCP ping latency probes, listening port/process list, and ARP LAN device discovery. |
| 3 | ⚡ **PC Electricity Cost** | `pc_electricity_cost.py` | Real-time CPU/GPU/wall wattage & session kWh monitor, hourly/daily/monthly cost calculator, voice-configurable tariffs, and an Arc Reactor HUD power panel. |
| 4 | 🌍 **Planet Watch** | `planet_watch.py` | Interactive 3D Sun-lit globe & street maps (voice, mouse, or hand control) with live earthquakes & alerts, disasters, aircraft, aurora, weather, country facts, routes, ISS passes, and ~17k orbital satellites. |

---

## ⚙️ Setup and Dependencies

Install packages into the **same Python environment used to run JARVIS**:

| Plugin | Requirements & Setup |
|---|---|
| 🛠️ **Build Guide** | Configured JARVIS vision/AI provider, `opencv-python` (`cv2`), `mss`, `numpy`, and webcam (for camera mode). |
| 💽 **Disk Map** | Python standard library + JARVIS `PyQt6` UI (no API key required). |
| 🔒 **Face Lock** | Webcam, `opencv-python` (`cv2`), `numpy`, and JARVIS `models/face`. |
| 📧 **Google Workspace** | `google-api-python-client`, `google-auth-oauthlib`, `httplib2`, `requests`, plus your own Google Cloud Desktop OAuth Client ID & Secret (enable Gmail & Calendar APIs). |
| 🖐️ **Holo Desk** | Webcam, `opencv-python` (`cv2`), `numpy`, `PyQt6`, `psutil` (`pynvml` optional for NVIDIA GPU stats). |
| ⬇️ **Media Downloader** | `yt-dlp` (plus `ffmpeg` on `PATH` for merging video/audio into MP4). |

---

## 🛡️ Privacy and Permissions

- **Build Guide:** Sends frames to your configured AI model only when invoked; photos stay in memory unless **Keep photos** is enabled.
- **Disk Map:** Read-only—never deletes or moves files.
- **Face Lock:** Stores face embeddings locally on your computer only.
- **Google Workspace:** Uses your own Google Cloud OAuth credentials and local tokens.
- **Holo Desk:** Uses the webcam locally while open and auto-closes when input lock activates.
- **Media Downloader:** Only download media you have permission to save.

---

## 🧯 Troubleshooting

- **Plugin not detected:** Place the `.py` file directly inside `JARVIS/plugins/` (not a nested subfolder) and restart JARVIS.
- **Missing module error:** Install dependencies into the Python environment that launches JARVIS.
- **Camera unavailable:** Close other apps using the webcam or choose the camera in JARVIS **Audio & Camera** settings.
- **MP4 merge fails:** Ensure `yt-dlp` is updated and `ffmpeg` is available on `PATH`.

---

## 🙌 License

See [LICENSE](LICENSE) for the repository license.
