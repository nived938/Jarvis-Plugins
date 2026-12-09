# ⚡ JARVIS Plugins 🤖

A collection of modular, **self-contained single-file Python plugins** for the JARVIS desktop assistant. This repository currently provides **6 ready-to-install plugins** covering electronics build guidance, disk space visualization, local face-recognition security, Google Workspace (Gmail & Calendar), a hand-controlled holographic HUD workspace, and media downloading—plus **4 upcoming plugins** in development.

> 💡 **Single-file bundle format:** Multi-module plugins (`build_guide.py`, `disk_map.py`, `face_lock.py`, `google-workspace.py`, `holo_desk.py`) now embed their supporting helper modules directly inside one `.py` file. There are no separate folders or `_helper.py` files to copy manually—just drop the `.py` file you want into your JARVIS `plugins/` directory.

## 🚀 Get the Full JARVIS Application

Want the complete assistant instead of only the standalone plugin collection?

The **fully updated JARVIS MARK LIX (59)** application is maintained in its own repository:

<p align="center">
  <a href="https://github.com/nived938/Jarvis-Mark-LIX">
    <img src="https://img.shields.io/badge/Download-JARVIS%20MARK%20LIX%20(59)-blue?style=for-the-badge&logo=github" alt="JARVIS MARK LIX 59 on GitHub">
  </a>
</p>

- 🤖 **Complete JARVIS application:** [nived938/Jarvis-Mark-LIX](https://github.com/nived938/Jarvis-Mark-LIX)
- 🧩 **Integrated plugins directory:** [Browse the plugins included in Mark LIX](https://github.com/nived938/Jarvis-Mark-LIX/tree/main/plugins)
- 📖 **Full application documentation:** [Read the Mark LIX README](https://github.com/nived938/Jarvis-Mark-LIX/blob/main/readme.md)

---

## 📚 Contents

- [Installation](#-installation)
- [Available Plugins (6)](#-available-plugins)
- [Plugin Features](#-plugin-features)
- [Upcoming Plugins (4)](#-upcoming-plugins)
- [Setup and Dependencies](#%EF%B8%8F-setup-and-dependencies)
- [Privacy and Permissions](#%EF%B8%8F-privacy-and-permissions)
- [Troubleshooting](#-troubleshooting)

---

## 🚀 Installation

### 📥 Step 1: Download the repository

Download this repository using **Code → Download ZIP** and extract it, or clone it with Git:

~~~bash
git clone https://github.com/nived938/Jarvis-Plugins.git
~~~

### 📂 Step 2: Copy plugins into your JARVIS `plugins/` folder

Open the `plugins/` directory inside your JARVIS installation:

~~~text
JARVIS/
└── plugins/
~~~

Copy any `.py` plugin files you want from the root of this repository (`build_guide.py`, `disk_map.py`, `face_lock.py`, `google-workspace.py`, `holo_desk.py`, `media_downloader.py`) directly into `JARVIS/plugins/`.

> 📌 Do not copy `README.md` or `LICENSE` into `JARVIS/plugins/`.

### 🔄 Step 3: Restart JARVIS

Restart JARVIS so its plugin loader discovers the new files. Open **Plugin Settings** to configure any optional or required settings (such as Google OAuth credentials, webcam selection, or your Face Lock greeting name).

---

## 🧰 Available Plugins

| # | Plugin | File | Embedded Modules | Overview |
|---:|---|---|---|---|
| 1 | 🛠️ **Build Guide** | `build_guide.py` | `_build_diagram` | Visual electronics & assembly guide that inspects parts via camera/screen/file, draws wiring diagrams or annotated photos, verifies builds, and finds pinouts. |
| 2 | 💽 **Disk Map** | `disk_map.py` | `_disk_map_core`, `_live_panels_core` | Scans drives or folders and displays a live, clickable treemap of disk usage on the HUD. Strictly read-only. |
| 3 | 🔒 **Face Lock** | `face_lock.py` | `_face_lock_core` | Local webcam face-recognition lock with 3-pose enrollment, head-turn liveness detection, custom greeting, and `Access denied` protection. |
| 4 | 📧 **Google Workspace** | `google-workspace.py` | `_google_core`, `_gmail_control`, `_calendar_control` | Unified Gmail and Google Calendar voice control using shared Google OAuth credentials. |
| 5 | 🖐️ **Holo Desk** | `holo_desk.py` | `_hands`, `_holo_desk_core`, `_live_panels_core` | Full-screen camera or transparent desktop overlay with floating glass panels controlled by hand gestures, mouse, and voice. |
| 6 | ⬇️ **Media Downloader** | `media_downloader.py` | — | 1-click MP4 video downloader (`yt-dlp`) supporting YouTube, Reels, TikTok, X, Facebook, Reddit, and automatic clipboard URL detection. |

---

## ✨ Plugin Features

### 🛠️ Build Guide (`build_guide.py`)
Hands-on electronics and physical assembly helper powered by vision-capable AI models:
- **Multi-source inspection (`look`)**: Analyzes physical parts from your **webcam** (`camera`, with configurable hold preview), **screen** (`screen`), **image file** (`file`), or **part names alone** (`none`).
- **Adaptive visual output**: Automatically chooses between a numbered **connection/wiring diagram**, **numbered assembly steps** marked on your photo, **part identification**, or **troubleshooting** with problem spots highlighted.
- **Work verification (`check`)**: Takes a fresh photo and compares every connection against the current plan, flagging wires as right, wrong, missing, or unclear and circling problem spots.
- **Interactive follow-ups (`ask`)**: Answers follow-up questions ("which one is the resistor?", "next step", "I only have 330 ohms") using the last in-memory photo, highlights the target component, and can revise the build plan.
- **Reference pinouts (`reference`) & recall (`show`)**: Fetches official pinouts or manual diagrams from the web (toggleable) and lets you reopen the last diagram or marked photo.
- **Built-in speed & safety guards**: Immediately detects dark or covered lenses before calling a model, withholds diagrams/steps for builds flagged as dangerous, marks uncertain parts with dashed `?` outlines, shows a fast bounding-box glance preview while the thinking model finishes, and keeps photos in memory unless **Keep photos** is enabled.
- **Settings**: Preview countdown (`2`/`3`/`5`/`8`s), answer mode (`careful`/`quick`), max wait timeout (`30`/`45`/`60`/`90`s), optional preferred model, online reference lookup toggle, and keep-photos toggle.

### 💽 Disk Map (`disk_map.py`)
Live, read-only storage analyzer and interactive treemap on the JARVIS HUD:
- **Flexible targets (`scan`)**: Scan any drive letter (`C`, `D`), common shortcut folder (`downloads`, `desktop`, `documents`, `pictures`, `videos`, `music`, `home`, `appdata`, `temp`, `program files`), or full path (defaults to the system drive).
- **Live progressive treemap**: Draws blocks while scanning so you see space usage in real time, color-coded by file type (video, images, programs, etc.) and sized proportionally.
- **Interactive & voice navigation (`focus`, `up`, `close`)**: Click a folder to zoom in, right-click or press `Backspace` to go back up, click breadcrumb segments in the path bar to jump, hover for exact size and percentage share, open the selected item in Windows Explorer, or rescan on demand (`fresh=true`).
- **Read-only by design**: Never deletes or moves files—reports what uses space so you stay in control.

### 🔒 Face Lock (`face_lock.py`)
Local webcam authentication gate that restricts desktop assistant access to its owner:
- **3-pose face enrollment (`enroll`)**: Captures front, slightly left, and slightly right views through your webcam and saves numerical face embeddings strictly on your local computer.
- **Head-turn liveness check**: Optionally asks you to turn your head left or right during unlock so a static photo cannot bypass the lock.
- **Input & window protection (`lock`)**: Locks desktop microphone listening and covers the assistant window via `core/inputlock` at startup (when enabled and a license-key fallback exists) or immediately on voice command ("Lock yourself").
- **Custom greeting & stranger denial**: Greets the owner by a configured nickname (e.g., *"Welcome, Strongest Avenger"*) and displays/announces *"Access denied"* to unrecognized faces.
- **Camera health & fallback**: Detects busy webcams (naming the app using it), replaces frozen cameras, supports license-key unlock (*"Unlock another way"*), keeps phone-linked requests working, and lets you delete stored face data anytime (`forget`) or check status (`status`).
- **Settings**: Greeting nickname, lock-on-start toggle, head-turn liveness toggle, match strictness (`Normal`, `Strict`, `Relaxed`), and a **SCAN MY FACE** button.

### 📧 Google Workspace (`google-workspace.py`)
Unified voice plugin combining Gmail and Google Calendar behind one OAuth setup:
- **Shared OAuth configuration**: Enter your Google Cloud Desktop App `Client ID` and `Client Secret` once, then authorize Gmail, Calendar, or both via your browser. Also syncs legacy Gmail/Calendar settings automatically.
- **Gmail (`service='gmail'`)**:
  - `check`: Summarize unread emails.
  - `read`: Read a specific email.
  - `search`: Search mail using Gmail queries (e.g., `from:ali`).
  - `draft`: Save email drafts (preferred by default so you can review before sending).
  - `send`: Send emails with recipient, subject, and body (with user confirmation).
  - `mark_read`: Mark messages as read.
- **Google Calendar (`service='calendar'`)**:
  - `agenda`: List events for today or any ISO date.
  - `next`: Show upcoming events.
  - `search`: Search upcoming calendar events.
  - `add`: Create timed or all-day events using ISO-8601 start times and optional duration.
- **Smart service routing**: Automatically infers `gmail` vs `calendar` from the requested action or parameters even when `service` is omitted.

### 🖐️ Holo Desk (`holo_desk.py`)
Full-screen augmented camera workspace (or transparent desktop overlay) with hand-tracked floating glass panels:
- **Two display modes (`mode`)**: **Camera mode** (live webcam feed filling the screen behind floating panels) and **Overlay mode** (panels float directly over your own desktop applications while keeping your mouse free).
- **10 panel types (`show`)**: `clock`, `system`, `weather` (any city), `news` (by topic), `notes` (connects with Obsidian notes), `routines` (*Coming up*), `model` (3D `.obj` files or JARVIS's head, rotatable by hand), `image`, `video` (local files or links), and `text` (any custom title/text, recipe, list, or assistant response).
- **Natural hand gestures & mouse support**:
  - **Pinch** a panel's title bar to drag it; **fling** while moving to throw it (throwing off-screen closes it).
  - **Pinch inside a list** and move up/down to scroll.
  - **Pull a held panel toward you** (depth scaling) or **pinch with two hands** and spread/pinch to resize.
  - **Clap both open hands together** to hide every panel (`clear`); pull them apart to bring them back (`restore`).
  - **Pinch and hold** on empty space to open a radial ring of panels around your hand; **quick pinch** to tap buttons, headlines, and close (`✕`).
- **Point-and-speak (`this`)**: Point at or hold any panel and say *"close this"*, *"make this bigger/smaller"*, *"center this"*, or *"read/summarize this"*.
- **Workspace presets & lock awareness**: Save and reload named desk layouts (`save`, `load`, `desks`), view the interactive gesture guide (`help`), and auto-close if the system input lock activates.
- **Settings**: Gesture sound effects toggle, depth-to-resize toggle, and default overlay-mode toggle.

### ⬇️ Media Downloader (`media_downloader.py`)
Fast, background MP4 downloader for desktop use:
- **Multi-platform support**: Downloads MP4 video from YouTube, Instagram Reels, TikTok, Twitter/X, Facebook, Reddit, and other `yt-dlp`-supported sites directly into your `Videos` folder.
- **Automatic clipboard detection**: If no URL is spoken or passed, checks your Windows clipboard for an `http://` or `https://` link.
- **Quality selection**: Supports `best` (default), `1080p`, `720p`, and `480p`.
- **Non-blocking execution**: Runs downloads in a background daemon thread so JARVIS stays responsive and announces/logs completion.

---

## 🔮 Upcoming Plugins

These plugins are currently in development and are **not yet pushed** to this repository:

| # | Plugin | Planned File | Planned Features |
|---:|---|---|---|
| 1 | 📞 **WhatsApp Calls & Call Guard** | `whatsapp_call.py` | **Outgoing & incoming WhatsApp voice/video call control.** Places voice and video calls (`call`, `hangup`), optionally speaks/conveys a message, verifies the opened chat title against the requested contact before dialing so it never calls the wrong person, and works across Windows Desktop (UI Automation), macOS Desktop (Accessibility API, beta), and WhatsApp Web (Playwright). Includes **Incoming Call Guard** (`on`, `off`, `status`, `accept`, `decline`, `decline_message`, `accept_message`, `accept_speak`) with `announce`, `auto_reply`, and `auto_decline` modes, always-announce/always-decline contact lists, unknown-caller auto-decline, custom busy auto-reply text, and Windows call-mic routing. |
| 2 | 📡 **Network Radar** | `network_radar.py` | **Real-time network diagnostics & animated 360° HUD radar panel.** Displays live Wi-Fi SSID, signal strength %, and connection state; local IPv4 and public IP lookup (`public_ip`); multi-probe TCP socket latency checks (`ping` with min/avg/max ms); active listening ports and owning process inspection (`ports`); and local subnet ARP device discovery (`lan_scan`), alongside a visual 360-degree radar HUD (`radar`/`open`, `close`). |
| 3 | ⚡ **PC Electricity Cost** | `pc_electricity_cost.py` | **Live PC wattage tracker, electricity bill estimator & Arc Reactor HUD panel.** Identifies your CPU and GPU (using NVIDIA NVML direct milliwatt sensors when available, or load-based TDP curves + PSU efficiency modeling) for a component breakdown (`hardware`), calculates real-time wall draw in watts, cost per hour/day/month, and cumulative session kWh units (`cost`/`status`), displays an Arc Reactor power gauge on the HUD (`panel`/`open`, `close`), and lets you update tariff rates, currency symbols, and daily active hours by voice (`set_rate`) or settings. |
| 4 | 🌍 **Planet Watch** | `planet_watch.py` | **Interactive 3D globe & street-level map steered by voice, mouse, or hand gestures.** Renders a Sun-lit 3D globe with night-side city lights (NASA VIIRS Black Marble) zooming seamlessly into dark, satellite, or offline street maps (`globe`, `map`, `navigate`) with optional webcam hand control (`hands`). Layers live **earthquakes** (EMSC + USGS) with background alert watches (`quake_watch`), **disasters** (GDACS + NASA EONET), **live aircraft** (`adsb.lol`), **NOAA aurora & Kp forecast** (`aurora`), **weather & sun times**, **country selection with flags & facts** (`country`), **great-circle routes & flight times** (`route`), **ISS tracking & `sgp4` visible pass predictions/reminders** (`iss`, `iss_passes`, `iss_remind`), and **~17,000 live orbital satellites** (`satellites`). |

---

## ⚙️ Setup and Dependencies

💡 Install Python dependencies into the **exact Python environment used to run JARVIS**.

| Plugin | Requirements & Setup |
|---|---|
| 🛠️ **Build Guide** | Uses your configured JARVIS AI/vision provider (`google-genai` / configured model) plus `opencv-python` (`cv2`), `mss` (screen capture), and `numpy`. Requires a webcam for camera mode. |
| 💽 **Disk Map** | Uses Python's standard library for scanning and JARVIS's `PyQt6` desktop UI for rendering. No API key or account needed. |
| 🔒 **Face Lock** | Requires a webcam, `opencv-python` (`cv2`), `numpy`, and JARVIS's bundled face models (`models/face`). |
| 📧 **Google Workspace** | Install `google-api-python-client`, `google-auth-oauthlib`, `httplib2`, and `requests`. Requires your own Google Cloud Desktop OAuth credentials (see below). |
| 🖐️ **Holo Desk** | Requires a webcam, `opencv-python` (`cv2`), `numpy`, `PyQt6`, and `psutil` (`pynvml` optional for NVIDIA GPU telemetry). |
| ⬇️ **Media Downloader** | Install `yt-dlp` in the JARVIS Python environment. Merging high-resolution video + audio streams into MP4 also requires **FFmpeg** on your system `PATH`. |

### 🔐 Google OAuth Setup (for `google-workspace.py`)

🔑 Google Workspace uses **your own Google account**—this repository does not include shared OAuth credentials.

1. Open [Google Cloud Console](https://console.cloud.google.com/) and create or select a project.
2. Go to **APIs & Services → Library** and enable both the **Gmail API** and **Google Calendar API**.
3. Configure the **OAuth consent screen** (if set to *Testing*, add your own Google email under **Test users**).
4. Create an **OAuth Client ID** with application type **Desktop app**.
5. Open **Google Workspace** in JARVIS Plugin Settings, paste your **Client ID** and **Client Secret**, and save.
6. Click **Authorize Gmail**, **Authorize Calendar**, or **Authorize Gmail & Calendar** and finish sign-in in your browser.

---

## 🛡️ Privacy and Permissions

- **Build Guide**: Sends captured camera/screen/file frames to your configured AI model only when you invoke it. Photos stay in memory only unless **Keep photos** is enabled.
- **Disk Map**: Strictly read-only; reads file/folder names and sizes without moving or deleting anything.
- **Face Lock**: Stores face embeddings strictly on your local computer; never uploads face data externally.
- **Google Workspace**: Uses your own OAuth Client ID/Secret and local authorization tokens—keep your credentials private.
- **Holo Desk**: Uses the local webcam for live background/hand tracking while open and automatically closes if the computer's input lock activates.
- **Media Downloader**: Only download content you have permission to save.

---

## 🧯 Troubleshooting

- **Plugin not detected in JARVIS**: Confirm the `.py` file is directly inside `JARVIS/plugins/` (not nested in a subfolder) and restart JARVIS.
- **Missing package error**: Make sure you ran `pip install ...` using the same Python interpreter that launches JARVIS.
- **Webcam plugin says camera unavailable / in use**: Close any other app holding the webcam (Face Lock names the blocking app when detectable) or select your preferred camera in JARVIS **Audio & Camera** settings.
- **Media Downloader fails to merge MP4**: Ensure `yt-dlp` is up to date and `ffmpeg` is installed and accessible on your `PATH`.

---

## 🙌 License

See [LICENSE](LICENSE) for the repository license.
