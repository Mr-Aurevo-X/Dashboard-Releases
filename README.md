# Dashboard — Mr-Aurevo-X

[![License: PolyForm Noncommercial 1.0.0](https://img.shields.io/badge/license-PolyForm%20Noncommercial%201.0.0-blue)](LICENSE)

System dashboard for Windows: CPU, GPU, RAM, fans, storage, battery, network and connections, Void Glow theme. 100 % local, no telemetry, no account.

**Windows 10 / 11 · 64-bit** · **unsigned** binaries (Windows SmartScreen may warn: "More info" → "Run anyway").

Download: [Latest release](https://github.com/Mr-Aurevo-X/Dashboard-Releases/releases/latest) → `Dashboard-Setup-<version>.exe` (installer, recommended) or `Dashboard.zip` (portable).
This repository is the public release channel. The source code is developed in a private repository.

---

![Dashboard](docs/screenshots/ui.png)

## Install

**Recommended: the installer** (from v0.8.4)

1. Download `Dashboard-Setup-<version>.exe` from the [latest release](https://github.com/Mr-Aurevo-X/Dashboard-Releases/releases/latest) and run it (**UAC** prompt).
2. It installs to `Program Files`, adds a Start menu shortcut and an uninstaller (Settings → Apps).
3. Prerequisites:
   - **WebView2**: installed automatically if missing (Microsoft download).
   - **PawnIO**: if missing, a ticked checkbox installs it with winget (`namazso.PawnIO`). Without winget, a message links to <https://pawnio.eu>. Never installed in silent mode.
   - **Npcap**: cannot be bundled (license). Only detected; if missing, a message explains what depends on it and offers to open <https://npcap.com>.
4. Update: run the newer setup. A running Dashboard is closed automatically.

**Portable (zip)**

1. Download `Dashboard.zip` from the [latest release](https://github.com/Mr-Aurevo-X/Dashboard-Releases/releases/latest).
2. Extract it and install the prerequisites below (PowerShell).
3. Run `Dashboard.exe` and **accept the UAC** prompt.

## Prerequisites (portable zip)

**WebView2** (usually already on Windows 11). Without it, no window:

```powershell
winget install -e --id Microsoft.EdgeWebView2Runtime
```

**PawnIO**: CPU / motherboard temperatures, fans, voltages. Without it, those sections show "sensors unavailable":

```powershell
winget install -e --id namazso.PawnIO
```

**Npcap** (not on winget): per-connection rates on the Connections tab. Download, run, and tick **WinPcap API-compatible Mode**:

```powershell
curl.exe -L -o "$env:TEMP\npcap-1.90.exe" https://npcap.com/dist/npcap-1.90.exe
Start-Process "$env:TEMP\npcap-1.90.exe"
```

Without Npcap, the connection list still works; the rates stay empty.

## Notes

- **Admin (UAC)**: without elevation there are no SATA disk temperatures, no SMART health and no motherboard fans. To start without the prompt: `Dashboard.exe --standard` (STANDARD badge).
- **GPU**: NVIDIA via NVML (driver `nvml.dll`), completed by LibreHardwareMonitor. AMD and Intel via LibreHardwareMonitor (PawnIO). Missing counters are greyed out. Several GPUs: selector under the title.
- **Battery** tab: shown only on laptops (a battery must be present).
- **Updates**: if "Check for updates" is ticked, Dashboard reads the latest release page of this repository at startup and shows a banner. Nothing is downloaded.
- Only the optional reverse DNS lookups of the Connections tab query the system resolver.
- K-9, HWiNFO and Afterburner are not required.

## Contents of the zip

- `Dashboard.exe`: the application (PyInstaller)
- `README.txt`: the same commands, offline
- `LICENSE`, `NOTICE`: license and third-party credits

This product includes GeoLite2 data created by MaxMind, available from <https://www.maxmind.com>.

## License

Dashboard is licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE): free for personal and other noncommercial use.
See [LICENSE](LICENSE), [NOTICE](NOTICE) (required notice and third-party credits) and [TRADEMARK.md](TRADEMARK.md).
A French translation for information only is in [LICENSE.fr.md](LICENSE.fr.md).
