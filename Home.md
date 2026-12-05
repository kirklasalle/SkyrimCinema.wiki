<p align="center">
  <img src="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/assets/hero-banner.jpg" alt="Skyrim Cinema — In-Game Director Studio &amp; Micro NLE for Skyrim SE/AE" width="100%" />
</p>

<h1 align="center">Welcome to the Soundstage in Tamriel</h1>

<p align="center">
  <strong>An in-game DirectX 11 filmmaking studio, game-isolated 48 kHz WASAPI recorder, and non-destructive micro video NLE living inside <code>SkyrimCinema.dll</code>.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Release-v0.4.0-0e8a16?style=flat-square" alt="Release v0.4.0" />
  <img src="https://img.shields.io/badge/Skyrim_AE-1.7.104.0-gold?style=flat-square" alt="Skyrim AE 1.7.104.0" />
  <img src="https://img.shields.io/badge/SKSE64-2.3.1-blue?style=flat-square" alt="SKSE64 2.3.1" />
  <img src="https://img.shields.io/badge/C%2B%2B-20_(%2FW4_%2FWX)-00599C?style=flat-square" alt="C++20" />
  <img src="https://img.shields.io/badge/Verified_On-i5--4460_%2B_GTX_1050_Ti_(4GB)-8a4baf?style=flat-square" alt="Verified on i5-4460 + GTX 1050 Ti 4GB" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="MIT License" />
</p>

---

Imagine walking across the stone bridge in Riverwood at dusk, spotting the exact golden-hour shaft of light hitting the pine canopy, and wishing you could **drop two cinema cameras on tripods**, pull an **`85mm f/2.0` portrait focus**, roll clean **`1080p` video + game-only `48 kHz` audio**, cut between angles on a **real V1/A1 timeline**, and export a **finished `.mp4` short film** — *without ever hitting Alt-Tab, launching OBS, or opening an external video editor*.

That is **Skyrim Cinema (`v0.4.0`)**.

Press **`Shift+F8`** anywhere in **Skyrim Special Edition / Anniversary Edition (`1.7.104.0`)** and the **Cinema Dark Studio** slides cleanly over your viewport — ready for quick, punchy `15s–120s` takes, live mid-take lens pulling, 31 built-in cinematic shots, non-destructive editing, broadcast lower-thirds, and zero-dependency Windows Media Foundation MP4 delivery.

> [!NOTE]
> **Distribution Policy:** **Skyrim Cinema** is distributed strictly for **Direct Steam Installation** and **Local Mod Organizer 2 (MO2) Manual Archives** via [GitHub Releases](https://github.com/kirklasalle/SkyrimCinema/releases) (zero `.pdb`, zero FFmpeg redistributables, zero external codec packs).

---

## Choose Your Role on Set

Whether you are shooting your very first 20-second Skyrim clip or auditing thread synchronization in C++20, jump straight to the wings tailored for you:

| Your Hat on Set | Start Here | What You'll Master |
|---|---|---|
| 🎬 **First-Time Director** | [[Getting Started & Installation|Getting-Started-and-Installation]] → [[Your First Short Film|First-Short-Film-Tutorial]] | Install in 2 minutes, verify `Skyrim Cinema Ready`, and shoot, cut, and export *Riverwood Evening Patrol* start to finish. |
| 🎥 **Cinematographer & DP** | [[The World of Cinema & Visual Grammar|World-of-Cinema-and-Visual-Grammar]] → [[Blocking & 35mm Optics|Directors-Blocking-and-35mm-Optics]] | Real-world film grammar (`180°` rule, Coverage Pyramid, Dolly Zoom), `8mm–200mm` primes, `f/1.4–f/16` T-stops, and **31 Shots**. |
| ✂️ **Editor & Finisher** | [[Embedded Micro NLE & Editing Craft|Embedded-Micro-NLE-and-Editing-Craft]] → [[Audio Mixing & Export Studio|Audio-Mixing-and-Broadcast-Finishing]] | 3-Pane NLE (`J/K/L`, `A: Cut & Continue`, `C` Razor), `Mute Music`/`Mute Voice`, `-1.0 dBFS` Peak Normalize, and Lower-Third Studio. |
| 🛡️ **Heavy Modlist Architect** | [[Resource Governor, Modlists & VR|Resource-Governor-Modlists-and-VR-SimulCam]] → [[Controls, Hotkeys & scc Console|Controls-Hotkeys-and-SCC-Commands]] | Idle-Zero VRAM governance, 5-Tier stress plan (`+30` to `+5,000` mods), `KeyConflictEngine`, and **`Ctrl+Shift+F12` Panic Reset**. |
| ⚙️ **C++20 Systems Engineer** | [[Architecture & Legacy Rig Proof|Architecture-and-Legacy-Hardware-Proof]] → [[Competitive Landscape & Roadmap|Competitive-Landscape-and-Roadmap]] | 4-Layer architecture, `SpscQueue` + `.screplay v2`, `ADR-01`–`ADR-08`, `/W4 /WX` presets, and Phase 6 **VR SimulCam**. |

---

## The 2-Minute Studio Workflow

```mermaid
flowchart LR
    A["1. Open Studio<br/>Shift+F8"] --> B["2. Block & Optics<br/>Shift+F11 · 8-200mm · L Lock"]
    B --> C["3. Roll Clean Take<br/>Shift+F6 / F7 / F10"]
    C --> D["4. Cut V1/A1 Timeline<br/>J/K/L · A · C Razor"]
    D --> E["5. Finish & Export MP4<br/>-1 dBFS · Lower-Third · Play"]
```

1. **Open Studio (`Shift+F8`):** Confirm **`Skyrim Cinema Ready`** top-left after launching via `skse64_loader.exe`, then press **`Shift+F8`** for **Record**.
2. **Block Your Angles (`Shift+F11`):** Pick a 2-camera profile (`Dialogue coverage` / `Exploration`), toggle **`DIRECTOR'S BLOCKING MODE (Live 3D Cam)`**, press **`Esc`** to fly (`WASD + Space/C + RMB`), **`F`** to see 3D wireframe camera props, dial focal length/focus (`Shift+Ctrl+Z/F/V + Scroll`), and press **`L`** to **Lock Off**. Toggle Blocking OFF + **`Esc`** to return to gameplay.
3. **Roll & Finalize (`Shift+F6` → `Shift+F10`):** Act your scene for `15s–120s` (optional **`Shift+F7`** pause), pulling lenses live mid-take if desired, then press **`Shift+F10`** to write `H.264 + 48 kHz AAC` MP4 + `.screplay` v2 straight into your Media Bin.
4. **Cut on V1/A1 (`Edit (NLE)`):** Click **`+`** on your take or `[IMG]` screenshot still, audition with **`Space`** / **`J/K/L`**, switch `[1]–[4]` with **`A: Cut & Continue`**, razor-split with **`C`**, and add a **`Cross Dissolve`**.
5. **Finish & Play (`Export`):** Keep **`Include Game Audio (AAC 48 kHz)`**, optionally enable **`Peak Normalize (-1 dBFS)`**, **`Master Fade In/Out`**, and a **Lower-Third Broadcast Slate**, click **`Render Final MP4 / PNG Video`**, and watch immediately via **Rendered Exports → `Play`**.

---

## Inside `v0.4.0` Cinema Dark Studio (Live In-Game Captures)

All four studio tabs below were captured live inside `SkyrimSE.exe 1.7.104.0` running `SkyrimCinema.dll`:

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/screenshots/SkyrimCinema_Director-NLE_UI-UX_Updated_04.png">
        <img src="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/screenshots/SkyrimCinema_Director-NLE_UI-UX_Updated_04.png" alt="v0.4.0 Record Studio in Cinema Dark Studio Theme" width="100%" />
      </a>
      <p><strong>Record Studio (<code>Cinema Dark Studio</code>)</strong> — Project/slate header, top <strong>DIRECTOR'S BLOCKING MODE</strong> card, <code>Camera Blocking (2 / 4)</code> + 35mm optics, <strong>31-Shot Library</strong>, <strong>Keyframe Studio</strong>, Live Camera Monitor, and collapsible Takes drawer (<code>680px</code> snap-resize).</p>
    </td>
    <td width="50%" valign="top">
      <a href="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/screenshots/SkyrimCinema_Director-NLE_UI-UX_Updated_Edit_05.png">
        <img src="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/screenshots/SkyrimCinema_Director-NLE_UI-UX_Updated_Edit_05.png" alt="v0.4.0 Edit NLE Tab" width="100%" />
      </a>
      <p><strong>Edit (NLE) 3-Pane Workspace</strong> — Full-width <strong>MEDIA BIN</strong> with drag-and-drop onto <code>V1</code>, 2-row GPU Video Monitor (Transport/Audio/Pop-Out + Framing Guides), and dual-track <code>V1 VID / A1 AUD</code> timeline with real 48 kHz waveforms.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/screenshots/SkyrimCinema_Director-NLE_UI-UX_Updated_Export_06.png">
        <img src="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/screenshots/SkyrimCinema_Director-NLE_UI-UX_Updated_Export_06.png" alt="v0.4.0 Export Tab" width="100%" />
      </a>
      <p><strong>Export Studio</strong> — <strong>Active Project</strong> auto-sync banner (<code>&lt;ProjectName&gt;_&lt;SceneSlate&gt;.mp4</code>), <strong>Master Audio Gain (0–200%)</strong>, <strong>Peak Normalize (-1 dBFS)</strong>, 3×3 Lower-Third Studio, and <code>Rendered Exports</code> manager.</p>
    </td>
    <td width="50%" valign="top">
      <a href="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/screenshots/SkyrimCinema_Director-NLE_UI-UX_Updated_Settings-Project_07.png">
        <img src="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/screenshots/SkyrimCinema_Director-NLE_UI-UX_Updated_Settings-Project_07.png" alt="v0.4.0 Settings Project Sub-Tab" width="100%" />
      </a>
      <p><strong>5-Sub-Tab Pro Settings Hub</strong> — <code>Project</code> folder scaffolder &amp; 6-slot Recent Projects, <code>Workspace &amp; Theme</code> (6 live themes + 3 named slots), <code>Workflow</code> automation, <code>Hotkeys</code> ControlMap audit, and <code>System &amp; Diagnostics</code>.</p>
    </td>
  </tr>
</table>

---

## Engineering Point of Pride: Proven on Legacy 2014 Hardware

You do **not** need a flagship GPU or 16-core workstation to make Skyrim movies. **Skyrim Cinema** is engineered, tuned, and verified live on **Kirk LaSalle's 2014-era desktop** (**Intel Core i5-4460 @ 3.20 GHz, 4C/4T** · **NVIDIA GeForce GTX 1050 Ti, 4,095 MB VRAM** · **HP Z24x `1920×1200`** · **Windows 10 Pro 64-bit**):

- **Zero Dropped Frames (`1080p @ 30fps` + `48 kHz` AAC):** `1,938` video frames encoded with **`0` dropped frames** and **`3,815,520` WASAPI game-audio frames** muxed cleanly inside `SkyrimSE.exe 1.7.104.0` (and **`2,057` frames / `4,175,520` audio frames / `0` dropped** on live mid-take lens pulling in Shot `#15`).
- **4-Way Concurrent Stress Proof:** Simultaneously ran live DX11 gameplay, background `03:10.87` (`5,726`-frame, `~367.9 MiB`) `1080p30+AAC` export, detached resizable **Pop-Out Monitor** playing `take-0001`, and live `48 kHz` WASAPI audio monitoring — all inside `4 GB` VRAM (`1416 / 3483 MiB` live telemetry under Resource Governor).
- **Zero External Codec Baggage:** Pure inbox DX11 staging (`~24 MiB`), `960×540` coalesced preview (`~2 MiB`), `7.14 MiB` `.screplay v2` ring, Windows Media Foundation, WIC PNGs, and WASAPI Process Loopback — **13 Windows system DLLs only**.

Dive deeper in [[Showcase Gallery & Proof Vault|Showcase-Gallery-and-Proof-Vault]] and [[Architecture & Legacy Rig Proof|Architecture-and-Legacy-Hardware-Proof]].
