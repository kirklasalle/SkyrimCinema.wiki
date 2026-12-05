# Controls, Hotkeys & `scc` Console Library

Skyrim Cinema divides inputs cleanly into **Scope A** (Global In-Game Hotkeys audited against Skyrim's `RE::ControlMap`) and **Scope B** (In-Panel NLE Shortcuts active *only* while the studio overlay is open — **zero gameplay conflict**), backed by **28 non-destructive `scc` Skyrim console commands**.

---

## 1. Scope A — Global In-Game Hotkeys

Configurable via **Settings → Hotkeys** (`Function-Key Safe` / `Numpad` presets or custom binds saved to `SkyrimCinema.ini`):

| Action | Default Binding | Behavior & Safety Notes |
|---|---|---|
| **Open / Close Director NLE** | `Shift+F8` | Opens/closes Director NLE (`Esc` works identically). While Blocking Mode is ON, hides/shows panel for unobstructed flying; when OFF, returns full control to Skyrim. |
| **Director's Blocking Mode** | `Shift+F11` | Master toggle for **Live 3D Cam** (intentionally avoids Skyrim's hardcoded `F9` Quickload!). Suspends `ControlMap` inputs while blocking; `Shift+F11` exits cleanly. |
| **Start Recording Take** | `Shift+F6` | Runs preflight + storage budget check, then starts clean pre-ImGui DX11 + `48 kHz` WASAPI capture. |
| **Pause / Resume Recording** | `Shift+F7` | Pauses active capture clock and mutes audio callback without closing the MP4 take. |
| **Stop & Save Recording** | `Shift+F10` | Finalizes `H.264 + 48 kHz AAC` `.mp4`, `.sctake.json`, and `.screplay` v2, and extracts `A1` waveform peaks. |
| **Emergency Panic Reset** | **`Ctrl+Shift+F12`** | **Unconditional hard escape:** closes overlay & Blocking Mode, exits `FreeCameraState`, clears `ControlMap::ignoreKeyboardMouse`, and restores all saved gameplay controls. |

### Blocking Mode & Live 35mm Lens Pull Shortcuts
| Action | Binding | Notes |
|---|---|---|
| **Fly & Aim** | `WASD` + `Space`/`C`, `RMB Drag` / `Arrows` | Hold **`Ctrl`** for slow micro-precision; hold **`Alt`** for fast crane sweeps. |
| **1st-P / 3rd-P Set Observer** | `F` | Toggle Viewfinder 1st-P vs. 3rd-P wireframe cinema camera props + frustums. |
| **Camera Slot & Lock-Off** | `1`–`4` · `L` | Switch camera slot `[1]–[4]` or **Lock Off (`L`)** (Tripod vs Follow). |
| **35mm Focal Length (`8–200mm`)** | **`Shift+Ctrl+Z` + `Scroll`** | Works during Blocking Mode **and live mid-take while recording**! |
| **Focus Pull** | **`Shift+Ctrl+F` + `Scroll`** | Pulls thin-lens DoF focal plane live (`15u–4000u`). |
| **Aperture / T-Stop (`f/1.4–f/16`)** | **`Shift+Ctrl+V` + `Scroll`** | Pulls iris T-stop live without interrupting capture. |

---

## 2. Scope B — Active NLE Panel Shortcuts (Zero Gameplay Conflict)

<p align="center">
  <img src="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/screenshots/SkyrimCinema_Settings_ScopeB_Filmmaker_Shortcuts.jpg" alt="For Filmmakers — Scope B In-Panel NLE Shortcuts Cheat Sheet" width="85%" />
</p>

| Group | Shortcut | Action |
|---|---|---|
| **Transport** | `J` / `K` / `L` | Reverse shuttle (`1x/2x/4x`) / Pause + instant audio silence / Forward shuttle (`1x/2x/4x`) |
| **Frame Jog** | `Left` / `Right` or `K+J` / `K+L` | Step `-1F` / `+1F` frame-by-frame |
| **Play & Jump** | `Space` · `Home` / `End` | Play/Stop `1x` toggle · Jump to start / end |
| **Timeline Zoom** | `[` / `]` · `Ctrl+=` / `Ctrl+-` · `Ctrl+Wheel` | Zoom timeline horizontal time scale (`px/s`) |
| **Marking & Multi-Cam** | `I` / `O` · `1`–`4` · `A` | Mark Source In/Out · Switch camera rig `[1]–[4]` · **`A: Cut & Continue`** |
| **Timeline Editing** | `C` · `Ctrl+D` · `Delete` | Razor split at playhead · Duplicate clip · Remove clip |
| **History & Project** | `Ctrl+Z` / `Ctrl+Y` · `Ctrl+S` · `Esc` | Undo / Redo · Save `.scproj.json` · Close panel |

> [!TIP]
> You can type freely inside every search box, clip label, project title, and Lower-Third input — the Win32 `ToUnicode` hook routes full keyboard characters to Dear ImGui while keeping Skyrim shortcuts blocked.

---

## 3. Complete 28-Command `scc` Skyrim Console Library

Open Skyrim's native console (`~`) and type **`scchelp [category]`** (`panel`, `record`, `storage`, `camera`, `nle`, `export`, `diag`) to list commands right in-game:

| Category | Command Syntax | Purpose |
|---|---|---|
| **Panel & Keys** | `scchelp [category]` | Show SCC commands by category (`panel\|record\|storage\|camera\|nle\|export\|diag`) |
| **Panel & Keys** | `sccstatus` | Show panel, capture clock, storage, profile, rig, and NLE state |
| **Panel & Keys** | `sccopen` / `sccclose` | Open or close the Director overlay panel |
| **Panel & Keys** | `scchotkey <toggle\|recstart\|recstop\|recpause> <combo>` | Rebind a Scope A hotkey (e.g. `Shift+F8`) and save INI |
| **Panel & Keys** | `scckeys [check <combo> \| preset <fkeys\|numpad> \| diag \| reset]` | Audit hotkeys, inspect `ControlMap` diagnostics, or force-reset controls (alias: **`sccreset`**) |
| **Record** | `sccpreflight [ack]` | Run capture preflight check (pass `ack` to acknowledge scope) |
| **Record** | `sccrec [timed\|rolling] [label]` | Start recording a new take (respects storage budget cap) |
| **Record** | `sccstop` | Stop active take and save take manifest |
| **Record** | `sccpause` | Pause or resume active take recording |
| **Storage** | `sccstorage [cap <gb>] [reserve <gb>]` | Inspect or configure recording cap & minimum disk reserve |
| **Storage** | `scctakes` | List recorded takes and disk footprint |
| **Camera** | `sccprofiles` | List all loaded camera profiles |
| **Camera** | `sccprofile <name>` | Select camera profile by exact name |
| **Camera** | `sccrig <id\|index>` | Select camera rig in active profile (`1`-based index or ID) |
| **Camera** | `sccfov <deg>` | Override active rig horizontal FOV (`20..120` deg) |
| **NLE** | `sccplay [rate]` | Play/shuttle NLE timeline (`-8..-1` or `1..8`, default `1`) |
| **NLE** | `sccpauseedit` | Pause NLE timeline transport (`K`) |
| **NLE** | `sccseek <seconds>` | Seek NLE playhead to timestamp in seconds |
| **NLE** | `sccstep <frames>` | Step NLE playhead by `+/-` frame delta |
| **NLE** | `sccmark <in\|out\|clear>` | Set or clear NLE In/Out mark points |
| **NLE** | `scccut` | Append clip from marked range (or `+5s`) to sequence |
| **NLE** | `sccundo` / `sccredo` | Undo or redo last NLE timeline edit |
| **Export** | `sccexportcfg <format\|preset\|res\|fps\|audio> <val>` | Update export preset, format, resolution, fps, or audio |
| **Export** | `sccexport` | Inspect or trigger sequence export status |
| **Diagnostics** | `scctrace <on\|off\|status>` | Toggle verbose trace diagnostics and persist INI |
| **Diagnostics** | `sccreload` | Reload INI settings, camera profiles, and take library |
