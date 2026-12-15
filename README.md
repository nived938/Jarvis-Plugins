# ⚡ JARVIS Plugins 🤖

> ✅ **Compatible with JARVIS Mark 58+.**
>
> 🤖 **Built for:** [FatihMakes/Mark-LVIII](https://github.com/FatihMakes/Mark-LVIII)

A collection of modular, **self-contained single-file Python plugins** made for the [JARVIS Mark LVIII](https://github.com/FatihMakes/Mark-LVIII) desktop assistant. This repository currently provides **16 plugins** plus **4 upcoming plugins**.

> 💡 **Single-file bundle format:** Multi-module plugins (`build_guide.py`, `disk_map.py`, `face_lock.py`, `google-workspace.py`, `holo_desk.py`, `network_radar.py`, `pc_electricity_cost.py`, `planet_watch.py`, `printer_control.py`, `telegram_remote.py`, `video_summarizer.py`) embed their supporting helper modules inside one `.py` file—just copy the `.py` file directly into `JARVIS/plugins/`.

---

## 📚 Contents

- [Installation](#-installation)
- [Available Plugins (16)](#-available-plugins)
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
- **Inspect & guide (`look`):** Analyzes parts from webcam, screen, image file, or part names and draws wiring diagrams or numbered assembly/troubleshooting overlays.
- **Verify & follow up (`check`, `ask`, `reference`, `show`):** Checks a new photo against the build plan, answers step follow-ups, fetches official pinouts, and blocks dangerous builds.

### 💽 Disk Map (`disk_map.py`)
Live, read-only drive and folder treemap on the JARVIS HUD (`_disk_map_core`, `_live_panels_core` bundled).
- **Scan & navigate (`scan`, `focus`, `up`, `close`):** Scans drives or known folders with live rendering; click to zoom, right-click/`Backspace` to go up, jump via breadcrumbs, and reveal in Explorer. Never deletes or moves files.

### 📊 Excel Writer (`excel_writer.py`)
Voice-to-`.xlsx` spreadsheet generator saved to your Desktop.
- **Build real workbooks:** Turns plain speech into styled Excel tables with bold headers, typed cells, optional `SUM` total rows, and bar/line/pie charts via `openpyxl`.

### 🔒 Face Lock (`face_lock.py`)
Local webcam authentication lock (`_face_lock_core` bundled).
- **3-pose enrollment & liveness (`enroll`):** Captures front/left/right embeddings locally with optional head-turn liveness checks.
- **Lock & greet (`lock`, `forget`, `status`):** Locks mic input and covers the window until it sees you, greets by nickname, denies strangers (`Access denied`), and supports license-key fallback.

### 📧 Google Workspace (`google-workspace.py`)
Unified Gmail and Google Calendar voice plugin (`_google_core`, `_gmail_control`, `_calendar_control` bundled).
- **Shared OAuth:** Uses one Google Cloud Desktop OAuth Client ID/Secret with browser authorization for Gmail and Calendar.
- **Actions:** Gmail (`check`, `read`, `search`, `draft`, `send`, `mark_read`) and Calendar (`agenda`, `next`, `search`, `add`).

### 🖐️ Holo Desk (`holo_desk.py`)
Hand-tracked floating HUD workspace over your webcam or desktop (`_hands`, `_holo_desk_core`, `_live_panels_core` bundled).
- **Modes & 10 panels (`mode`, `show`):** `camera` or transparent `overlay` mode with `clock`, `system`, `weather`, `news`, `notes`, `routines`, 3D `model`, `image`, `video`, and `text` panels.
- **Gestures & voice (`this`, `save`, `load`, `clear`, `restore`):** Pinch to move/scroll/tap, fling off-screen to close, pull/two-hand pinch to resize, clap to hide/restore all, point-and-speak (`close this`, `read this`), and save named desks.

### ⬇️ Media Downloader (`media_downloader.py`)
1-click background MP4 downloader powered by `yt-dlp`.
- **Download & clipboard fallback:** Saves MP4 videos from YouTube, Reels, TikTok, X, Facebook, Reddit, etc. to your `Videos` folder, auto-reading the Windows clipboard when no URL is given (`best`, `1080p`, `720p`, `480p`).

### 📡 Network Radar (`network_radar.py`)
Real-time network diagnostics & animated 360° HUD radar panel (`_live_panels_core`, `_network_radar_core`, `_network_radar_panel` bundled).
- **HUD & diagnostics (`radar`, `ping`, `ports`, `lan_scan`, `public_ip`):** Shows live Wi-Fi SSID/signal %, local & public IP, multi-probe TCP ping latency, active listening ports with process names, and ARP LAN device discovery.

### ⚡ PC Electricity Cost (`pc_electricity_cost.py`)
Live PC wattage tracker, electricity bill estimator & Arc Reactor HUD panel (`_electricity_cost_panel`, `_live_panels_core` bundled).
- **Power & cost tracking (`cost`, `panel`, `hardware`, `set_rate`):** Reads CPU/GPU load (with NVIDIA NVML milliwatt sensors when available) to estimate wall draw, hourly/daily/monthly running costs, session kWh units, and configurable tariff rates.

### 🌍 Planet Watch (`planet_watch.py`)
Interactive 3D Sun-lit globe & street-level map steered by voice, mouse, or hand gestures (`_hands`, `_planet_hands`, `_planet_live`, `_planet_view` bundled).
- **Globe, maps & spatial layers (`globe`, `map`, `navigate`, `hands`, `route`, `country`):** Zooms seamlessly from a 3D globe with night-side city lights into dark, satellite, or offline street maps, with country facts, great-circle routes, and optional webcam hand control.
- **Live Earth & orbit feeds (`earthquakes`, `disasters`, `aurora`, `iss`, `iss_passes`, `satellites`):** Tracks EMSC/USGS quakes with background watch alerts (`quake_watch`), GDACS/NASA disasters, local aircraft (`adsb.lol`), NOAA aurora, ISS pass reminders, and ~17,000 orbital satellites.

### 🖨️ 3D Printer Control (`printer_control.py`)
Local-network voice control for Bambu Lab (and Creality) 3D printers (`_printer_core` bundled).
- **Print & hardware control:** Check `status`/ETA, `pause`/`resume`/`stop` (with confirmation), set nozzle/bed temps or `cooldown`, change `set_speed`, toggle fan & chamber light, `home`, view live `camera_on`/`camera_off`, and enable `monitor_on` milestone alerts.

### 📻 JARVIS Radio HUD (`radio.py`)
Circular holographic tuner HUD for global live FM & internet radio stations.
- **Browse, favorite & play (`open`, `play`, `search`, `favorite`):** Searches 1,500+ global stations via Radio-Browser by name, country, or genre with persistent favorites, rotating tuner dial, waveform display, and auto-mic mute while playing.

### 📺 IPTV & Media Stream (`stream.py`)
Live IPTV, movies, FM radio & custom M3U stream player inside the HUD.
- **Stream & manage (`open`, `play`, `browse`, `add_custom`):** Tunes 11,000+ `iptv-org` channels by country/category, movies, FM radio, and custom `.m3u`/stream URLs with virtualized search, playback/volume controls, and auto-mic mute.

### 🛑 Task Killer (`task_killer.py`)
Freeze & zombie task force-killer using `psutil` and Windows hung-window detection.
- **Kill & inspect (`kill`, `kill_frozen`, `list_heavy`):** Force-closes apps by name, auto-detects and terminates `"Not Responding"` Windows apps while protecting core system processes, and lists top RAM consumers.

### ✈️ Telegram Remote (`telegram_remote.py`)
Outbound long-polling Telegram bridge to drive JARVIS remotely from your phone (`_telegram_ops` bundled).
- **Remote control & security:** Sends text or voice commands to your desktop JARVIS with pairing-code allowlist and rate limiting; optionally sends screenshots (`/screen`), webcam shots (`/cam`), system status, file transfers, and away alerts.

### 🎬 Video Summarizer (`video_summarizer.py`)
Transcript and AI summary/Q&A plugin for links and local media files (`_video_core` bundled).
- **Summarize & ask (`summarize`, `ask`, `transcript`):** Extracts subtitles or audio transcripts from video URLs (YouTube, Instagram, TikTok, X, etc.), open browser tabs, or dropped/local files and answers follow-up questions.

---

## 🔮 Upcoming Plugins

These plugins are in development and **not yet pushed** to this repository:

| # | Plugin | Planned File | Features |
|---:|---|---|---|
| 1 | 📞 **WhatsApp Calls & Call Guard** | `whatsapp_call.py` | Outgoing voice/video calls & hangup (Windows/macOS Desktop + WhatsApp Web), contact verification before dialing, and incoming call guard (`announce`, `auto_reply`, `auto_decline`, accept/decline/speak, VIP/block lists). |
| 2 | ✈️ **Air Traffic Radar** | `air_traffic.py` | Animated 360° tactical ADS-B airspace HUD radar (`radar`, `scan`, `flight_info`) tracking overhead aircraft vectors, barometric altitude, ground speed, heading, and closest target telemetry. |
| 3 | 📈 **Financial & Crypto Ticker** | `market_ticker.py` | Orbital HUD market ticker (`ticker`, `price`, `sentiment`) with live BTC, ETH, SOL, and Gold prices, 24h change curves, Fear & Greed index, and Bitcoin dominance. |
| 4 | 🛡️ **Threat Sentinel** | `threat_sentinel.py` | Hexagonal cyber defense perimeter HUD (`shield`, `scan`, `ports`) monitoring active network sockets, established foreign endpoints, listening ports, and system security integrity. |

---

## ⚙️ Setup and Dependencies

Install packages into the **same Python environment used to run JARVIS**:

| Plugin | Requirements & Setup |
|---|---|
| 🛠️ **Build Guide** | Configured JARVIS vision/AI provider, `opencv-python` (`cv2`), `mss`, `numpy`, webcam (for camera mode). |
| 💽 **Disk Map** | Python standard library + JARVIS `PyQt6` UI (no API key required). |
| 📊 **Excel Writer** | `openpyxl` + configured Gemini API key. |
| 🔒 **Face Lock** | Webcam, `opencv-python` (`cv2`), `numpy`, and JARVIS `models/face`. |
| 📧 **Google Workspace** | `google-api-python-client`, `google-auth-oauthlib`, `httplib2`, `requests`, plus your own Google Cloud Desktop OAuth Client ID & Secret (Gmail & Calendar APIs). |
| 🖐️ **Holo Desk** | Webcam, `opencv-python` (`cv2`), `numpy`, `PyQt6`, `psutil` (`pynvml` optional for NVIDIA GPU stats). |
| ⬇️ **Media Downloader** | `yt-dlp` (plus `ffmpeg` on `PATH` for merging video/audio into MP4). |
| 📡 **Network Radar** | `PyQt6`, `psutil` (`pynvml` optional for panel core; uses `netsh`/`arp`; no API key required). |
| ⚡ **PC Electricity Cost** | `PyQt6`, `psutil` (`pynvml` optional for NVIDIA GPU milliwatt telemetry). |
| 🌍 **Planet Watch** | `numpy`, `babel`, `opencv-python` (`cv2`, for hand control), and `sgp4` (`pip install sgp4` for ISS pass predictions; globe & live tracking work without it). |
| 🖨️ **3D Printer Control** | `paho-mqtt`, `requests`, `Pillow`, `opencv-python` (`cv2`), plus printer IP, serial, and LAN access code in Plugin Settings. |
| 📻 **JARVIS Radio HUD** | `PyQt6` (`PyQt6.QtMultimedia`), `certifi` (no API key required; uses Radio-Browser). |
| 📺 **IPTV & Media Stream** | `PyQt6` (`PyQt6.QtMultimedia`, `QGraphicsVideoItem`), `certifi` (no API key required; uses `iptv-org` & Radio-Browser). |
| 🛑 **Task Killer** | `psutil` (Windows `"Not Responding"` detection uses `ctypes` `user32`). |
| ✈️ **Telegram Remote** | `requests`, `Pillow`, `mss`, `av` (plus your Telegram bot token from `@BotFather` and a pairing code). |
| 🎬 **Video Summarizer** | `yt-dlp`, `av`, `numpy`, and configured JARVIS AI provider (`ffmpeg` recommended for audio fallback). |

---

## 🛡️ Privacy and Permissions

- **Build Guide & Video Summarizer:** Send frames/transcripts to your configured AI model only when invoked; Build Guide keeps photos in memory unless **Keep photos** is enabled.
- **Disk Map:** Read-only—never deletes or moves files.
- **Face Lock:** Stores face embeddings locally on your computer only.
- **Google Workspace & Telegram Remote:** Use your own OAuth/bot credentials; Telegram screenshot, camera, file-sharing, and startup-listening switches are **off by default**.
- **Holo Desk & Planet Watch:** Use the webcam locally only while active/hand-control is enabled; Holo Desk auto-closes when input lock activates, and Planet Watch queries public geospatial/satellite feeds.
- **Network Radar & PC Electricity Cost:** Inspect local network interfaces, ARP cache, listening ports, and hardware load/power locally.
- **Task Killer:** Protects core OS processes from termination, but force-closing apps can discard unsaved work.
- **Media Downloader / Excel Writer / Printer Control:** Operate locally or on your LAN; only download media you have permission to save.

---

## 🧯 Troubleshooting

- **Plugin not detected:** Place the `.py` file directly inside `JARVIS/plugins/` (not a nested subfolder) and restart JARVIS.
- **Missing module error:** Install dependencies into the Python environment that launches JARVIS.
- **Camera unavailable:** Close other apps using the webcam or choose the camera in JARVIS **Audio & Camera** settings.
- **MP4 merge fails:** Ensure `yt-dlp` is updated and `ffmpeg` is available on `PATH`.

---

## 🙌 License

See [LICENSE](LICENSE) for the repository license.
