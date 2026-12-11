# Dashboard — Mr-Aurevo-X

Tableau de bord système (CPU, GPU, RAM, ventilateurs, stockage, réseau, connexions), thème Void Glow.  
System dashboard (CPU, GPU, RAM, fans, storage, network, connections), Void Glow theme.

**Windows 10 / 11 · 64 bits** · PolyForm Noncommercial 1.0.0 · binaire **non signé** (SmartScreen possible).

Release : [Latest](https://github.com/Mr-Aurevo-X/Dashboard-Releases/releases/latest) → `Dashboard-Setup-<version>.exe` (installeur / installer, recommandé) ou / or `Dashboard.zip` (portable)  
Sources : dépôt privé (développement uniquement).

---

## FR — Installation

**Recommandé : l’installeur** (à partir de v0.8.4)

1. Télécharge `Dashboard-Setup-<version>.exe` depuis [Releases](https://github.com/Mr-Aurevo-X/Dashboard-Releases/releases/latest) et lance-le (**UAC**).
2. Il installe dans `Program Files`, crée le raccourci du menu Démarrer et un désinstalleur (Paramètres → Applications).
3. Prérequis gérés : **WebView2** installé s’il manque · **PawnIO** proposé via winget (case cochée) · **Npcap** seulement détecté (licence : lien vers npcap.com).
4. Mise à jour : relance le nouveau setup (Dashboard ouvert est fermé automatiquement).

**Portable (zip)**

1. Télécharge `Dashboard.zip` depuis [Releases](https://github.com/Mr-Aurevo-X/Dashboard-Releases/releases/latest).
2. Extrais le dossier, installe les prérequis ci-dessous (PowerShell).
3. Lance `Dashboard.exe` et **accepte l’UAC**.

### Prérequis obligatoires / recommandés

**WebView2** (souvent déjà présent sur Windows 11) — sans lui, pas de fenêtre :

```powershell
winget install -e --id Microsoft.EdgeWebView2Runtime
```

**PawnIO** — températures CPU / carte mère, ventilateurs, tensions. Sans lui : « capteurs indisponibles » :

```powershell
winget install -e --id namazso.PawnIO
```

**Npcap** (pas dans winget) — débits de l’onglet Connexions. Télécharge, lance, coche **WinPcap API-compatible Mode** :

```powershell
curl.exe -L -o "$env:TEMP\npcap-1.90.exe" https://npcap.com/dist/npcap-1.90.exe
Start-Process "$env:TEMP\npcap-1.90.exe"
```

Sans Npcap : la liste des connexions s’affiche, les débits restent vides.  
L’installeur Npcap **n’est pas** dans le zip (licence).

**Admin (UAC)** — sans élévation : pas de température SATA, pas de santé SMART, pas de ventilateurs carte mère. Pour démarrer sans invite : `Dashboard.exe --standard` (badge STANDARD).

**GPU** — NVIDIA via NVML (`nvml.dll` du pilote), complété par LibreHardwareMonitor. AMD et Intel via LibreHardwareMonitor (PawnIO). Un compteur absent est grisé. Plusieurs GPU : sélecteur sous le titre.

Inutile d’installer K-9, HWiNFO ou Afterburner.

---

## EN — Setup

**Recommended: the installer** (from v0.8.4)

1. Download `Dashboard-Setup-<version>.exe` from [Releases](https://github.com/Mr-Aurevo-X/Dashboard-Releases/releases/latest) and run it (**UAC**).
2. It installs to `Program Files`, adds a Start menu shortcut and an uninstaller (Settings → Apps).
3. Prerequisites handled: **WebView2** installed if missing · **PawnIO** offered via winget (checkbox) · **Npcap** detected only (licence: link to npcap.com).
4. Update: run the newer setup (a running Dashboard is closed automatically).

**Portable (zip)**

1. Download `Dashboard.zip` from [Releases](https://github.com/Mr-Aurevo-X/Dashboard-Releases/releases/latest).
2. Extract, install the prerequisites below (PowerShell).
3. Run `Dashboard.exe` and **accept the UAC** prompt.

### Required / recommended dependencies

**WebView2** (usually already on Windows 11) — without it, no window:

```powershell
winget install -e --id Microsoft.EdgeWebView2Runtime
```

**PawnIO** — CPU / motherboard temps, fans, voltages. Without it: “sensors unavailable”:

```powershell
winget install -e --id namazso.PawnIO
```

**Npcap** (not on winget) — per-connection rates on the Connections tab. Download, run, enable **WinPcap API-compatible Mode**:

```powershell
curl.exe -L -o "$env:TEMP\npcap-1.90.exe" https://npcap.com/dist/npcap-1.90.exe
Start-Process "$env:TEMP\npcap-1.90.exe"
```

Without Npcap: connection list works, rates stay empty.  
The Npcap installer is **not** bundled (license).

**Admin (UAC)** — without elevation: no SATA disk temps, no SMART health, no motherboard fans. To skip the prompt: `Dashboard.exe --standard` (STANDARD badge).

**GPU** — NVIDIA via NVML (driver `nvml.dll`), complemented by LibreHardwareMonitor. AMD and Intel via LibreHardwareMonitor (PawnIO). Missing counters are greyed out. Several GPUs: selector under the title.

K-9, HWiNFO, and Afterburner are not required.

---

## Contenu / Contents

- `Dashboard.exe` — application (PyInstaller)
- `LISEZMOI.txt` — mêmes commandes hors ligne

100 % local (pas de télémétrie). Seul le DNS inverse (optionnel) interroge le résolveur système.

This product includes GeoLite2 data created by MaxMind, available from <https://www.maxmind.com>.
