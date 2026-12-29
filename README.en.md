# PowerMonitor (功耗监测台)

**[简体中文](README.md)** | **English**

> A native desktop power monitoring tool for Windows: real-time system / CPU / GPU power draw and today's energy consumption, with long-term daily and monthly usage trends. **Runs 100% locally with no network access required and no browser engine dependency (no WebView2).**

| English UI · Midnight | Chinese UI · Sky Blue (晴空蓝) |
| --- | --- |
| ![English Main Window](screenshots/main-window-en.png) | ![中文主界面](screenshots/main-window.png) |

<p align="center">
  <img src="screenshots/settings-themes.png" alt="Six themes and language switcher in Settings" width="460"><br>
  <sub>Settings panel: six liquid-glass themes and the Language switcher</sub>
</p>

## ✨ Features

- **Bilingual UI (English / Chinese)**: switch anytime via the `EN / 中` pill on the top bar (left of Settings) or **Settings → Language**. Dashboard, settings, theme names, trend popups, and the tray menu are all translated. Your language choice is saved automatically.
- **6 Liquid-Glass Themes**: Sky Blue, Mint Emerald, Amethyst, Amber Sunset, Sakura, and Midnight. Card glass colors are derived directly from each theme's background palette, and your theme choice is remembered.
- **Real-time power overview**: large system wattage readout, CPU / GPU power and utilization, today's peak and average power, plus a share-of-peak bar.
- **Today's energy tracking**: live cumulative energy consumption (Wh / kWh) split into CPU / GPU / platform channels with per-channel percentages, alongside today's uptime.
- **Power curves**: stacked 60-second CPU, GPU, and platform power curves with total power trend.
- **Energy calendar**: monthly heatmap of daily energy consumption. Click any date to see that day's energy, daily average, and peak day; supports switching historical months and viewing trend charts.
- **Survives restarts without data loss**: daily summaries and historical samples are persisted in a local SQLite database—no resets or gaps when restarting the app or crossing midnight.
- **Native, lightweight UI**: custom-painted liquid-glass interface built with PySide6 + QPainter. Native window rendering that works fully offline.
- **System tray & auto-start**: minimize to the system tray for background logging. The settings panel includes a "Start on boot" toggle (runs with standard user privileges, no administrator rights required).

## 💻 Hardware Support & Measurement Channels

| Hardware | Primary Channel | Fallback / Secondary Channel |
| --- | --- | --- |
| Intel CPU | RAPL energy counters (OS hardware interface) | Windows 11 EMI (Energy Meter Interface, `\Energy Meter(*)\Power`) |
| AMD CPU | Windows 11 EMI (prefers PKG / PACKAGE instances) | Bundled LibreHardwareMonitor background sampling |
| NVIDIA GPU | NVML / `nvidia-smi` (bundled with GPU driver, offline) | Estimation from GPU utilization and rated board power |
| AMD GPU | Bundled LibreHardwareMonitor (no third-party install needed) | Automatically tries the ADLX channel if the official `amd-adlx` Python package is installed |

> **Automatic hardware detection**: the embedded LibreHardwareMonitor library is loaded in the background **only** when an AMD CPU or GPU is detected. Intel + NVIDIA systems never load it, keeping overhead at zero.

## 📥 Download & Usage

Download the latest `PowerMonitor-vX.Y.Z-win64.zip` from the [Releases](../../releases) page (currently [v1.1.0](https://github.com/114514daoge/PowerMonitor/releases/tag/v1.1.0), or [download the v1.1.0 ZIP directly](https://github.com/114514daoge/PowerMonitor/releases/download/v1.1.0/PowerMonitor-v1.1.0-win64.zip)).

1. **Extract the entire archive first** to any folder (for example, `D:\PowerMonitor`). Do not run the exe from inside the ZIP preview window, and keep `icon.ico` in the same folder as the exe.
2. Double-click `功耗监测台.exe` to run it ("功耗监测台" is Chinese for *PowerMonitor*—the Chinese filename is expected). It is **fully portable** and runs with standard user privileges (no installation or admin rights needed).
   - **Switch to English immediately:** click the **`EN`** pill on the top-right header bar (or open `设置` → `Language` → `English`).
3. **About Windows SmartScreen**: the executable is not signed with a commercial code-signing certificate. On first launch, Windows SmartScreen may show "Windows protected your PC"—click **More info** → **Run anyway** to proceed.
4. If antivirus software flags the app heuristically, note that this is a common false positive for PyInstaller single-file executables. You can add an exclusion or verify the SHA-256 checksum provided on the release page.

## ⚙️ System Requirements

- 64-bit Windows 10 or Windows 11.
- **Windows 11 recommended**: Windows 11 provides the EMI (Energy Meter Interface) performance counters, which improve direct CPU power reading compatibility on platforms without RAPL access.
- Intel and NVIDIA systems require no additional runtimes (NVIDIA drivers must be installed). Components for AMD hardware reading are embedded directly inside the executable.

## 📁 Data Storage & Privacy

- All monitoring data is **stored locally on your machine only**. Nothing is uploaded or synced over the network.
- Data directory: `%LOCALAPPDATA%\PowerMonitor\`
  - `data\history.db`: historical samples and daily summaries (SQLite)
  - `config.json`: UI and power calibration settings (platform power baseline, auto-calibration toggle, etc.)
- **How to completely uninstall**:
  1. Right-click the system tray icon and exit the app. Disable **Start on boot** in Settings first (if enabled, you can also disable/delete `PowerMonitor` under **Startup apps** in Task Manager).
  2. Delete the extracted program folder.
  3. To erase historical energy records as well, delete the `%LOCALAPPDATA%\PowerMonitor` folder.

## ⚠️ Accuracy Notes & Disclaimer

- "System power" is calculated as **CPU power + GPU power + platform power baseline**. CPU and GPU readings come directly from hardware interfaces on most systems; **platform power** (motherboard, RAM, storage, fans, and other components without exposed power sensors) is estimated from a configurable baseline that you can adjust in Settings.
- Readings depend on how much hardware vendors expose via their interfaces, driver status, and sensor accuracy. The app is intended for everyday power trend observation and energy estimation, and **is not a substitute for a wall-plug power meter**.
- This software is provided "as is". The author assumes no liability for any direct or indirect damages arising from its use (including decisions based on measurement inaccuracies).

## 📄 License

- Documentation in this repository is released under the [MIT License](LICENSE).
- Third-party open-source components bundled in the release executable (LibreHardwareMonitorLib, Qt 6 / PySide6, Python, etc.) remain under their respective original licenses. See [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt) and the [LICENSES/](LICENSES/) directory for details.
