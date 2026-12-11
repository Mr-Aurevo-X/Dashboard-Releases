Dashboard - Mr-Aurevo-X
=======================

Windows 10 or 11, 64-bit. Easiest: Dashboard-Setup-<version>.exe (installer,
handles WebView2 and PawnIO). Zip version: extract this zip, install the
prerequisites below, run Dashboard.exe and accept the admin prompt (UAC).

Prerequisites (PowerShell)
--------------------------

WebView2 (usually already on Windows 11):

    winget install -e --id Microsoft.EdgeWebView2Runtime

PawnIO (temperatures, fans, voltages):

    winget install -e --id namazso.PawnIO

Npcap (per-connection rates on the Connections tab). Not on winget.
Download, run, tick "WinPcap API-compatible Mode":

    curl.exe -L -o "$env:TEMP\npcap-1.90.exe" https://npcap.com/dist/npcap-1.90.exe
    Start-Process "$env:TEMP\npcap-1.90.exe"

Without PawnIO: "sensors unavailable" (fans, CPU / motherboard temperatures).
Without Npcap: the connection list works, the rates stay empty.
Without UAC: no SATA temperatures, no SMART health, no motherboard fans.
To start without the prompt: Dashboard.exe --standard (STANDARD badge).
NVIDIA: NVML gauges. AMD / Intel: LibreHardwareMonitor (PawnIO). A missing
counter is greyed out. Several GPUs: selector under the title.
The Battery tab appears only on laptops.

Not needed: K-9, HWiNFO, Afterburner.

Online help: https://github.com/Mr-Aurevo-X/Dashboard-Releases

License: PolyForm Noncommercial 1.0.0 (LICENSE). Third-party credits: NOTICE.

This product includes GeoLite2 data created by MaxMind, available from https://www.maxmind.com.
