# PowerMonitor

**English** | [Chinese](README.zh-CN.md)

> A native Windows desktop power monitor: real-time system / CPU / GPU power draw and today's energy consumption, with long-term daily and monthly usage trends. **Bilingual English & Chinese UI, six liquid-glass themes. Runs 100% locally offline—no network access needed and no browser engine dependency (no WebView2).**

| English UI · Midnight Theme | Chinese UI · Sky Blue Theme |
| --- | --- |
| ![Main Window — English](screenshots/main-window-en.png) | ![Main Window — Chinese](screenshots/main-window.png) |

<p align="center">
  <img src="screenshots/settings-themes-en.png" alt="Settings panel with six themes and language switcher" width="460"><br>
  <sub>Settings panel: six liquid-glass themes and the English / Chinese switcher</sub>
</p>

## ✨ Features

- **Bilingual UI (English / Chinese)**: v1.2.0+ opens in English by default on first launch. Switch anytime with the language pill on the top bar (left of Settings) or via **Settings → Language**. Dashboard, settings, theme names, trend popups, and the system tray menu are all bilingual. Your language choice is saved and remembered across restarts.
- **6 Liquid-Glass Themes**: Sky Blue, Mint Emerald, Amethyst, Amber Sunset, Sakura, and Midnight. Card glass colors are derived directly from each theme's background palette, and your theme choice is saved automatically.
- **Real-time power overview**: large system wattage readout, CPU / GPU power and utilization, today's peak and average power, plus a share-of-peak bar.
- **Today's energy tracking**: live cumulative energy consumption (Wh / kWh) split into CPU / GPU / platform channels with per-channel percentages, alongside today's uptime.
- **Power curves**: stacked 60-second CPU, GPU, and platform power curves with total power trend.
- **Energy calendar**: monthly heatmap of daily energy consumption. Click any date to see that day's energy, daily average, and peak day; supports switching historical months and viewing trend charts.
- **Survives restarts without data loss**: daily summaries and historical samples are persisted in a local SQLite database—no resets or gaps when restarting the app or crossing midnight.
- **Native, lightweight UI**: custom-painted liquid-glass interface built with PySide6 + QPainter, 14 px rounded borderless window on a 16 px grid. Background memory trim (~7 MB working set after ~10 seconds hidden in the tray) keeps logging overhead minimal without affecting sampling accuracy.
- **System tray & auto-start**: minimize or close to the system tray for background logging. The settings panel includes a "Start on boot" toggle (runs with standard user privileges, no administrator rights required).

## 💻 Hardware Support & Measurement Channels

| Hardware | Primary Channel | Fallback / Secondary Channel |
| --- | --- | --- |
| Intel CPU | RAPL energy counters (OS hardware interface) | Windows 11 EMI (Energy Meter Interface, `\Energy Meter(*)\Power`) |
| AMD CPU | Windows 11 EMI (prefers PKG / PACKAGE instances) | Bundled LibreHardwareMonitor background sampling |
| NVIDIA GPU | NVML / `nvidia-smi` (bundled with GPU driver, offline) | Estimation from GPU utilization and rated board power |
| AMD GPU | Bundled LibreHardwareMonitor (no third-party install needed) | Automatically tries the ADLX channel if the official `amd-adlx` Python package is installed |

> **Automatic hardware detection**: the embedded LibreHardwareMonitor library is loaded in the background **only** when an AMD CPU or GPU is detected. Intel + NVIDIA systems never load it, keeping overhead at zero.

## 📥 Download & Usage

Get the latest release from the [Releases](../../releases) page (currently **[v1.2.0](https://github.com/114514daoge/PowerMonitor/releases/tag/v1.2.0)**, or **[download PowerMonitor-v1.2.0-win64.zip directly](https://github.com/114514daoge/PowerMonitor/releases/download/v1.2.0/PowerMonitor-v1.2.0-win64.zip)**).

1. **Extract the entire archive first** to any folder (for example, `D:\PowerMonitor`). Do not run the executable from inside the ZIP preview window, and keep `icon.ico` in the same folder as `PowerMonitor.exe`.
2. Double-click `PowerMonitor.exe` to run it. It is **fully portable** and runs with standard user privileges (no installation or administrator rights needed).
   - The interface opens in **English** on first launch. Use the language button on the top bar (left of Settings) or open **Settings → Language** and select Chinese—your choice is remembered.
   - *Archives prior to v1.2.0 used a localized Chinese executable filename; see the release notes on each tag for details.*
3. **About Windows SmartScreen**: the executable is not signed with a commercial code-signing certificate. On first launch, Windows SmartScreen may show "Windows protected your PC"—click **More info** → **Run anyway** to proceed.
4. **Checksum verification**: compare the SHA-256 checksum on the release page (or `SHA256SUMS.txt`) against the downloaded ZIP in PowerShell:
   ```powershell
   Get-FileHash .\PowerMonitor-v1.2.0-win64.zip -Algorithm SHA256
   ```

## ⚙️ System Requirements

- 64-bit Windows 10 or Windows 11.
- **Windows 11 recommended**: Windows 11 provides the EMI (Energy Meter Interface) performance counters, which improve direct CPU power reading compatibility on platforms without RAPL access.
- Intel and NVIDIA systems require no additional runtimes (NVIDIA drivers must be installed). Components for AMD hardware reading are embedded directly inside the executable.

## 📁 Data Storage, Privacy & Uninstall

- All monitoring data is **stored locally on your machine only**. Nothing is uploaded or synced over the network.
- Data directory: `%LOCALAPPDATA%\PowerMonitor\`
  - `data\history.db`: historical samples and daily summaries (SQLite)
  - `config.json`: UI preferences (language, theme, platform power baseline, auto-calibration toggle, etc.)
- **How to completely uninstall**:
  1. Disable **Start on boot** in Settings if enabled, then right-click the system tray icon and select **Exit** . (You can also disable `PowerMonitor` under **Startup apps** in Task Manager.)
  2. Delete the extracted program folder.
  3. To erase historical energy records as well, delete the `%LOCALAPPDATA%\PowerMonitor` folder.

## ⚠️ Accuracy Notes & Disclaimer

- "System power" is calculated as **CPU power + GPU power + platform power baseline**. CPU and GPU readings come directly from hardware interfaces on most systems; **platform power** (motherboard, RAM, storage, fans, and other components without exposed power sensors) is estimated from a configurable baseline (default 30 W) that you can adjust in Settings.
- Readings depend on how much hardware vendors expose via their interfaces, driver status, and sensor accuracy. The app is intended for everyday power trend observation and energy estimation, and **is not a substitute for a wall-plug power meter**.
- This software is provided "as is". The author assumes no liability for any direct or indirect damages arising from its use (including decisions based on measurement inaccuracies).

## 📄 License

- Documentation in this repository is released under the [MIT License](LICENSE).
- Third-party open-source components bundled in the release executable (LibreHardwareMonitorLib, Qt 6 / PySide6, Python, etc.) remain under their respective original licenses. See [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt) and the [LICENSES/](LICENSES/) directory for details.
