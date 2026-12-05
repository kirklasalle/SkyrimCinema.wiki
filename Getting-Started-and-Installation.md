# Getting Started & Installation

Skyrim Cinema (`v0.4.0`) installs cleanly as a single native SKSE64 plugin (`SkyrimCinema.dll`) plus its built-in camera and shot presets — with **zero external FFmpeg binaries**, **zero VC++ runtime redistributables** (static `/MT`), and **zero `.esp`/`.esm` plugin slots** consumed in your load order.

---

## 1. Prerequisites

| Requirement | Exact Version / Spec | Notes |
|---|---|---|
| **Game** | **The Elder Scrolls V: Skyrim Special Edition / Anniversary Edition (`1.7.104.0`)** | Steam PC release (`SkyrimSE.exe`, DirectX 11). |
| **SKSE64** | **SKSE64 `2.3.1`** (`skse64_loader.exe`, `skse64_1_7_104.dll`) | Always launch Skyrim through `skse64_loader.exe`. |
| **Address Library** | **Address Library for SKSE Plugins — Format V5** | Must provide `Data\SKSE\Plugins\versionlib-1-7-104-0.bin` (`2,263,132` bytes). |
| **Operating System** | **Windows 10 (2004+) or Windows 11 (64-bit)** | Required for inbox Windows Media Foundation (H.264/AAC), WIC PNG, and **WASAPI Process Loopback**. |

> [!IMPORTANT]
> **Distribution Policy:** Skyrim Cinema is distributed strictly for **Direct Steam Installation** and **Local Mod Organizer 2 (MO2) Manual Archives** via [GitHub Releases](https://github.com/kirklasalle/SkyrimCinema/releases). Every official release zip ships with a `SHA256SUMS.txt` manifest and **zero `.pdb` debug symbols**.

---

## 2. Installation Options

### Option A — Direct Steam Installation

1. Download the latest release archive (e.g., `SkyrimCinema-v0.4.0-ae1.7.104.zip`) from [GitHub Releases](https://github.com/kirklasalle/SkyrimCinema/releases).
2. Extract the archive's `Data\` folder directly into your `<Skyrim Special Edition>` root directory so the files land here:
   ```text
   <Skyrim Special Edition>\
   └── Data\
       └── SKSE\
           └── Plugins\
               ├── SkyrimCinema.dll
               └── SkyrimCinema\
                   └── profiles\
                       ├── action.json
                       ├── dialogue.json
                       ├── exploration.json
                       ├── interior.json
                       ├── landscape.json
                       ├── my-dialogue.json
                       ├── showcase.json
                       └── shots\
                           ├── lens_01_vertigo_dolly_zoom.json
                           ├── ... (all 31 built-in shot presets)
                           └── special_09_panorama_360_center.json
   ```
3. Make sure Steam is running, then launch **`skse64_loader.exe`**.

### Option B — Local Mod Organizer 2 (MO2) Manual Archive

1. Open **Mod Organizer 2** and click **Install a new mod from an archive...** (Ctrl+M).
2. Select `SkyrimCinema-v0.4.0-ae1.7.104.zip` — MO2 automatically detects the clean `Data\SKSE\Plugins\` layout (no installer script required).
3. Enable **Skyrim Cinema** in the left mod list alongside **Address Library for SKSE Plugins (V5)**.
4. Select **SKSE** in the top-right executable dropdown and click **Run**.

<details>
<summary><strong>Drill-Down: Verify Binary Integrity with PowerShell SHA-256</strong></summary>

Every release archive includes `SHA256SUMS.txt` covering both the `.zip` and `Data\SKSE\Plugins\SkyrimCinema.dll`:

```powershell
Get-FileHash .\SkyrimCinema-v0.4.0-ae1.7.104.zip -Algorithm SHA256
Get-FileHash .\Data\SKSE\Plugins\SkyrimCinema.dll -Algorithm SHA256
Get-Content .\SHA256SUMS.txt
```

You can also verify zero-dependency hygiene from a Visual Studio Developer Prompt:

```bat
dumpbin /exports Data\SKSE\Plugins\SkyrimCinema.dll
dumpbin /dependents Data\SKSE\Plugins\SkyrimCinema.dll
```

Official builds export strictly 3 SKSE symbols (`SKSEPlugin_Load`, `SKSEPlugin_Query`, `SKSEPlugin_Version`) and import only Windows inbox system DLLs (no `MSVCP140.dll`, no `VCRUNTIME140.dll`, no FFmpeg DLLs).

</details>

---

## 3. First Launch & Verification

When Skyrim finishes loading to the Main Menu (or into a save), look at the top-left corner of your screen for the confirmation badge:

<p align="center">
  <a href="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/screenshots/SkyrimCinema_Loaded_Ready_Badge.png">
    <img src="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/screenshots/SkyrimCinema_Loaded_Ready_Badge.png" alt="Skyrim Cinema Ready Badge — Confirms SkyrimCinema.dll Loaded on Launch" width="75%" />
  </a>
</p>

`Skyrim Cinema Ready | Panel: Shift+F8 | Blocking: Shift+F11 | Rec: Shift+F6`

### First-Launch Checklist

1. **Open the Studio (`Shift+F8`):** Press **`Shift+F8`** to summon the **Cinema Dark Studio** Director Panel.
2. **Audit Hotkeys (`Settings → Hotkeys`):** Confirm all 4 **Scope A** global transport keys (`Shift+F8` Panel, `Shift+F6` Rec Start, `Shift+F7` Pause, `Shift+F10` Stop) report **`CLEAN`** against your live `RE::ControlMap` (or click **`Auto-Fix`** / choose **`Numpad`** preset if another mod uses those F-keys). Note that **`Shift+F11`** is reserved for **Director's Blocking Mode** (specifically avoiding Skyrim's hardcoded `F9` Quickload!).
3. **Check Storage & Project Paths (`Settings → Project`):** By default, media is saved cleanly under:
   ```text
   Documents\My Games\Skyrim Special Edition\SkyrimCinema\
   ├── Takes\         (Recorded .mp4, .sctake.json, .screplay v2)
   ├── Screenshots\   (HUD-free WIC .png stills)
   ├── Exports\       (Final rendered .mp4 / PNG sequences)
   ├── Projects\      (Saved .scproj.json & New Project folder trees)
   └── SkyrimCinema.ini
   ```
4. **Bookmark the Emergency Exit (`Ctrl+Shift+F12`):** If you ever feel stuck in FreeCam or with suspended controls, **`Ctrl+Shift+F12`** unconditionally closes the overlay, exits Blocking Mode, and restores all Skyrim controls.

---

## 4. Developer Preflight Gate (`--check-only`)

If you build from source or maintain a custom modlist, run the bundled verification script in read-only mode before launching:

```bat
launch_and_test_skyrim_cinema.bat --check-only
```

To launch Skyrim directly with automatic SHA-256 sync of `SkyrimCinema.dll` and `profiles\*.json`, run `launch_and_test_skyrim_cinema.bat` (auto-discovers Steam's Skyrim SE path or honors `SKYRIM_DIR`).

**Next Stop:** Ready to shoot your first scene? Head to [[Your First Short Film (Tutorial)|First-Short-Film-Tutorial]]!
