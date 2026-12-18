# Jarvis-Plugins for Fatih's JARVIS (Mark 58 / Mark-LVIII)

A collection of modular, self-contained, single-file Python plugins designed for **Fatih's JARVIS Mark 58+ ([FatihMakes/Mark-LVIII](https://github.com))** AI desktop assistant. Each plugin is built as an easy drop-in extension to expand your voice assistant with system control, automation, productivity tools, and HUD utilities.

---

## ✨ Features

* **Single-File Architecture:** Every plugin is self-contained in a single `.py` file—no complex folder structures required.
* **Plug-and-Play Compatibility:** Built specifically for the **JARVIS Mark 58+ (Mark-LVIII)** plugin architecture.
* **Wide Utility Coverage:** Includes tools for system monitoring, security, media, 3D printing, Google Workspace integration, and remote control.

---

## 📦 Included Plugins

| Plugin File | Name | Description |
| :--- | :--- | :--- |
| `build_guide.py` | **Build Guide** | Step-by-step interactive building and assembly assistant. |
| `disk_map.py` | **Disk Map** | Visualizes storage usage and analyzes disk space across drives. |
| `excel_writer.py` | **Excel Writer** | Generates, edits, and automates spreadsheets via voice commands. |
| `face_lock.py` | **Face Lock** | Biometric facial recognition security lock for your desktop. |
| `google-workspace.py` | **Google Workspace** | Integrates Gmail, Google Drive, Calendar, and Docs into JARVIS. |
| `holo_desk.py` | **Holo Desk** | Interactive holographic-style workspace and HUD utility. |
| `media_downloader.py` | **Media Downloader** | Downloads audio and video media directly from supported URLs. |
| `network_radar.py` | **Network Radar** | Scans local networks, monitors connected devices, and checks connectivity. |
| `pc_electricity_cost.py` | **PC Electricity Cost** | Calculates real-time power draw and estimated electricity expenses. |
| `planet_watch.py` | **Planet Watch** | Tracks astronomical events, planetary positions, and space telemetry. |
| `printer_control.py` | **3D Printer Control** | Monitors status and sends commands to connected 3D printers. |
| `radio.py` | **Radio** | Streams live internet radio stations via voice control. |
| `stream.py` | **Stream** | Handles live media and audio/video streaming tasks. |
| `task_killer.py` | **Task Killer** | Quickly terminates unresponsive processes and frees system resources. |
| `telegram_remote.py` | **Telegram Remote** | Control your PC and send commands to JARVIS remotely via Telegram. |
| `video_summarizer.py` | **Video Summarizer** | Summarizes long videos into concise key takeaways. |

*(Note: Ensure filenames in the table match your exact repository filenames if any were recently renamed.)*

---

## 🚀 Installation & Setup

### 1. Clone the Repository
Clone this repository to your local machine using Git:

```bash
git clone https://github.com
cd Jarvis-Plugins
```

### 2. Copy Plugins to JARVIS Mark-LVIII
Move the `.py` plugin files you want to use into the `plugins` directory of your **FatihMakes/Mark-LVIII** installation:

```bash
# Example: Copy all plugins into your JARVIS plugins folder
cp *.py /path/to/Mark-LVIII/plugins/
```

### 3. Install Dependencies
Depending on the specific plugins you choose to run, install any required Python packages (such as `opencv-python`, `openpyxl`, `psutil`, or `requests`):

```bash
pip install -r requirements.txt
```
*(Or inspect the top of each individual `.py` file for its specific `import` requirements.)*

### 4. Restart JARVIS
Launch or restart **JARVIS Mark 58+**, and the new plugins will automatically load.

---

## 🤝 Contributing

Contributions, bug reports, and new plugin ideas for **Fatih's JARVIS** are welcome!
1. Fork the repository (`https://github.com/nived938/Jarvis-Plugins.git`)
2. Create a feature branch (`git checkout -b feat/new-plugin`)
3. Commit your changes (`git commit -m "feat: add new plugin"`)
4. Push to the branch (`git push origin feat/new-plugin`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 🔗 Related Projects

* **[FatihMakes/Mark-LVIII](https://github.com)** — Core JARVIS Mark 58 AI Assistant repository.
* **[nived938 on GitHub](https://github.com/nived938)** — More projects and tools by the author.
