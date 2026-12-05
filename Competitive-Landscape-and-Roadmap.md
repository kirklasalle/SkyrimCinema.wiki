# Competitive Landscape, Ecosystem Co-Existence & Roadmap

<p align="center">
  <img src="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/assets/market-landscape-banner.jpg" alt="Skyrim Cinema Market Landscape &amp; Competitive Strategy Banner" width="100%" />
</p>

Inside the **Skyrim SE/AE (`1.7.104.0`)** ecosystem, there is **only one other SKSE mod that records MP4 video natively (`PrintScreen` v4.0+)** — and there are **zero** other Skyrim mods offering a **full shoot → block → cut → mix → render `.mp4` studio** inside one DLL with process-isolated `48 kHz` WASAPI audio, `A1` waveforms, 35mm optical primes, and `.screplay v2` 4-actor reshoots.

Even better: **Skyrim Cinema** is intentionally engineered to **co-exist peacefully** with dedicated staging, posing, and lighting tools so you can stage scenes in your favorite photography mod and shoot/cut them inside Skyrim Cinema!

---

## 1. Strategic Positioning & 6-Segment Ecosystem Map

<p align="center">
  <img src="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/assets/market-quadrant-positioning.png" alt="Strategic Positioning Matrix comparing Skyrim Cinema against peers across Pipeline Scope vs Native Integration" width="100%" />
</p>

| Segment | Key Peers | How They Relate to Skyrim Cinema (`v0.4.0`) |
|---|---|---|
| **1. Direct In-Game MP4 Capture** | **PrintScreen (`v4.0+`)** | PrintScreen grabs composited desktop-duplication clips & stills cleanly; Skyrim Cinema adds pre-ImGui DX11 clean hooks, game-only `48 kHz` WASAPI audio, 35mm blocking, `.screplay v2`, and the full Micro NLE. |
| **2. Camera Paths & Sequencers** | **LightForge** (*highlandspring*), **Absolute Cinema**, **Auto Camera - SKSE** (*kuroishitam*), **Camera Studio** (*Ckw25*) | Brilliant scene sequencers and gameplay camera frameworks (`v0.3.0`/`v0.4.0` brought our own **31-Shot Library** + **Keyframe Choreography Studio** directly inside Record). None export MP4 + WASAPI audio or edit rendered timelines in-game. |
| **3. Virtual Photography & Staging** | **Photo Mode** (*powerofthree*), **Screen Archer Menu / SAM** (*Maxie*), **Director's Tools SE** | **Complementary upstream partners:** Pose actors with SAM/LightForge or set weather/lighting, dismiss their HUD, and roll **`Shift+F6`** in Skyrim Cinema! |
| **4. Gameplay Camera Overhauls** | **SmoothCam** (*mwilsnd*), **CINEMACAM**, **FreeFlyCamSE** | SmoothCam shines for everyday combat/exploration play; Skyrim Cinema focuses cleanly on controlled shot blocking (`Shift+F11`) and editorial delivery. |
| **5. External Desktop Capture & Post** | **OBS Studio / ShadowPlay + DaVinci Resolve / Premiere / CapCut** | External suites rule 45-minute documentaries; for **`15s–120s` shorts, dialogue cuts, and showcases**, Skyrim Cinema eliminates Alt-Tab friction, audio bleed, and dual-process overhead. |
| **6. Cross-Game Benchmarks** | **Minecraft Replay Mod**, **GTA V Rockstar Editor**, **Otis_Inf IGCS**, **Cyberpunk 2077 Photo Mode** | Inspirations behind our `.screplay v2` trajectory ring, easing curves, live DoF telemetry, and lean 3-point lighting R&D. |

---

## 2. Capability & Architecture Comparison

<p align="center">
  <img src="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/assets/market-capability-heatmap.png" alt="14-Capability Engineering Feature Matrix Heatmap" width="100%" />
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/assets/market-capture-pipeline-comparison.png" alt="Architecture Comparison: OBS vs PrintScreen Desktop Duplication vs Skyrim Cinema Pre-ImGui Ring" width="100%" />
</p>

> [!NOTE]
> **Why We Protect Our `~26 MiB` Footprint:** Rebuilding 200-bone finger FK editors or clutter libraries inside `SkyrimCinema.dll` would bloat a clean 4-core / 4 GB VRAM studio. Keeping our scope razor-sharp lets *SAM* and *LightForge* handle skeletal posing while *Skyrim Cinema* owns camera craft, sound, cutting, and MP4 delivery.

---

## 3. Release Journey (`v0.1.0` → `v0.4.0`) & Future Horizons

<p align="center">
  <img src="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/assets/market-evolution-banner.jpg" alt="Skyrim Cinema Evolution Banner" width="100%" />
</p>

### Shipped Milestones
- **`v0.1.0` – `v0.1.1` (Tracks A–E):** Pre-ImGui DX11 + `48 kHz` WASAPI Process Loopback capture, 3-pane Micro NLE (`J/K/L`, `A1` waveforms, 7 transitions), live `AudioPlaybackEngine` + stereo L/R meter, `.screplay v2` multi-cam switcher, Master Fades + lower-thirds, and Direct Steam / Local MO2 packaging.
- **`v0.2.0` (Director's Blocking & Optics):** **`Shift+F11` Blocking Mode** with icy-blue glow, 35mm prime lenses (`8mm–200mm`), Focus & T-stop pulls, 3rd-Person Set Observer (`F`) wireframe props, Lock-Off (`L`), Record/NLE WIC `.png` stills, `Thirds` + rotatable `Golden` guides, and `ControlMap` suspension.
- **`v0.3.0` (31-Shot Library & Resource Governor):** 31 categorized presets (`profiles/shots/`), **Player POV (`1st/3rd Free`)**, real-time mid-take lens pulling, **Lower-Third Broadcast Studio**, **Precision Resource Governor** + `--stress-telemetry`, **`Ctrl+Shift+F12` Panic Reset**, and DEV Scenario Runner.
- **`v0.4.0` (Studio Edition):** **Cinema Dark Studio** + **6 Live Themes**, **5-Sub-Tab Pro Settings Hub** (`New Project` folder scaffolder, 6 Recent Projects, 3 Named Workspace Slots), **Keyframe Choreography Studio** (`custom_*.json`), Auto-Fill Media Bin, **Mute Music / Mute Voice** (`RE::BGSSoundCategory`), **Master Audio Gain & `-1 dBFS` Peak Normalization**, and pure C++20 **Phase 6 VR SimulCam** math (`vr_simulcam.h`).

### What's Next (Phases 5 & 6 R&D)

<p align="center">
  <img src="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/assets/market-roadmap-impact-matrix.png" alt="R&amp;D Opportunity Matrix mapping Filmmaker Value vs Hardware Complexity" width="100%" />
</p>

1. **Phase 5 Polish:** Reversible Time-of-Day & Weather dial (restores vanilla state cleanly on exit), lightweight **3-Point Cinema Light Rig** (Key / Fill / Rim), Catmull-Rom cubic splines + `0.25x / 0.5x` slow-mo time ramping, `2.39:1` anamorphic matte option, and 1-click diagnostic support bundle.
2. **Phase 6 VR Delivery (`VR-M1`–`VR-M4`):** Wiring our tested `VrSimulCamEngine` to `SkyrimVR 1.4.15.0` (`SKSEVR 2.0.12`) + OpenVR `IVROverlay` wrist slate for stabilized 6-DOF virtual cinema prints.
