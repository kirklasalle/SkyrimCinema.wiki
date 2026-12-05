# Precision Resource Governor, Heavy Modlists & Phase 6 VR SimulCam

<p align="center">
  <img src="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/assets/resource-governor-banner.jpg" alt="Skyrim Cinema Precision Resource Governor &amp; VR SimulCam Observatory Banner" width="100%" />
</p>

Running real-time DX11 capture, 48 kHz WASAPI loopback, GPU preview playback, and background H.264 encoding **inside `SkyrimSE.exe`** means sharing VRAM, CPU threads, and disk queues with heavily modded Skyrim. **Skyrim Cinema (`v0.3.0+`)** protects gameplay stability across **`+30` to `+5,000` mod** lists using a closed-loop **Precision Resource Governor** — and lays the foundation for **90 Hz Skyrim VR Handheld SimulCam (`Phase 6`)**.

---

## 1. Precision Resource Governor (`ResourceGovernor`)

<p align="center">
  <img src="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/assets/resource-governor-architecture.png" alt="Precision Resource Governor Topology, OS Priorities, and 5-Tier Modlist Stress Envelope" width="100%" />
</p>

```mermaid
flowchart TB
    DX["IDXGIAdapter3::QueryVideoMemoryInfo<br/>(1 Hz Off-Thread Poll)"] --> EVAL["ResourceGovernor::evaluate()"]
    PRES["DX11 Present Frame Timer<br/>(EMA &amp; p99 Frame Time ms)"] --> EVAL
    EVAL -->|"&lt; 85% VRAM &amp; Frame &lt;= 20 ms"| P0["Pressure::normal<br/>3-Slot Staging · 960x540 Preview · 0 ms Yield"]
    EVAL -->|"85%–92% VRAM or 20–28 ms"| P1["Pressure::elevated<br/>3-Slot Staging · 640x360 Preview · 2 ms Export Yield"]
    EVAL -->|"&gt;= 92% VRAM or &gt; 28 ms"| P2["Pressure::critical<br/>2-Slot Staging · Skip Idle GPU Alloc · 4 ms Yield + Badge"]
```

### Key Safeguards Built In
- **Idle-Zero VRAM Reclaim:** Releases DX11 staging and preview buffers cleanly when idle/closed so modded texture streaming keeps full VRAM headroom.
- **3% Downward Hysteresis:** Enters `critical` at `>= 92%` VRAM and exits back down only below `89%`, preventing tier oscillation thrash.
- **Gameplay-First Thread & Disk Priorities:** `VideoExporter` runs at `THREAD_PRIORITY_BELOW_NORMAL` + background disk I/O priority while `AudioPlaybackEngine` registers `AvSetMmThreadCharacteristicsW(L"Pro Audio")` so cell loads never stutter monitoring.
- **Hardware ASIC Telemetry (`Settings → System & Diagnostics`):** Live telemetry displays `VRAM Usage / Budget` (observed live: `1416 / 3483 MiB (40.6%)`), `Present p50` (`16.96 ms`), `Task` (`29 us`), and **`MFT: HW ASIC`** (NVENC/AMF/QSV) vs **`CPU Fallback`**.

---

## 2. 5-Tier Modlist Stress-Testing Protocol (`+30` to `+5,000` Mods)

Use **`--stress-telemetry <tier_tag>`** with `scripts\run_dev_scenario.bat` to record `1 Hz` CSV telemetry into `out\stress-reports\`, then generate an automated scorecard with `scripts\analyze_stress_telemetry.ps1`:

| Stress Tier | Mod Count | Load Profile | Pass / Fail Gate |
|---|---:|---|---|
| **Tier 0 — Reference Baseline** | `0` mods | Stock `1.7.104.0` + SKSE `2.3.1` + Address Library V5 | `0` dropped frames across `45s+` @ `1080p30`, `0` WASAPI underruns, `<= 0.5 ms` `Present` overhead |
| **Tier 1 — Hook & Input Peers** | **`+30`** mods | SkyUI, MCM Helper, ENB / Community Shaders + ReShade, SmoothCam, Photo Mode, PrintScreen | `0` `Alt+Tab` black-screens, `0` lost ENB/CS passes, `CLEAN` `KeyConflictEngine` audit |
| **Tier 2 — Dense City & 4K** | **`+100`** mods | 2K/4K textures, Populated Cities, LightForge / SAM, `80–150+` city actors | Game-thread `AddTask < 250 us`, zero `Shift+F6` stutter, clean `elevated`/`critical` downgrade |
| **Tier 3 — Heavy Physics & Scripts** | **`+500`** mods | HDT-SMP cloth/hair, SPID, DynDOLOD 3 + 3D tree LODs | Background export holds `p99` `Present` delta `<= 1.5 ms` with zero audio clicks |
| **Tier 4 — Mega-List Endurance** | **`+1,000–5,000`** | Wabbajack-scale ESM/ESL + `94–96%` VRAM stress | `0` CTDs across `30` min session, clean `[VRAM TIGHT]` protection & `WM_CLOSE` teardown |

---

## 3. Phase 6 Horizon: Skyrim Cinema VR (*Handheld SimulCam Edition*)

<p align="center">
  <img src="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/assets/vr-simulcam-architecture.png" alt="Skyrim Cinema VR Handheld SimulCam Two-Stage 90 Hz Architecture" width="100%" />
</p>

VR enforces an unforgiving **`90 Hz` (`11.11 ms` per frame)** comfort ceiling — bolting a second live stereo render camera onto VR combat would cause instant reprojection. Instead, **Skyrim Cinema VR** builds on our existing **`7.14 MiB` `.screplay v2`** engine and already-implemented pure C++20 **`VrSimulCamEngine`** (`include/skyrim_cinema/vr_simulcam.h`) for a two-stage virtual production workflow:

1. **Stage A — Play Live at Locked `90 Hz`:** Fight, converse, and explore naturally in VR (`0` extra cameras rendering) while `.screplay v2` captures `Player + 3 NPCs` + `48 kHz` WASAPI audio.
2. **Stage B — Step Into the Scene Holding a 35mm Cinema Camera:**
   - **Right Controller = 6-DOF Physical Camera Rig:** Holds a tracked wireframe camera with **SLERP handheld smoothing (`12 Hz` pos / `10 Hz` rot)** and **Gyro Horizon Leveling (`0.85` strength)**.
   - **Left Controller = Wrist Viewfinder (`IVROverlay`):** Raycast onto a forearm-mounted `0.28m × 0.18m` Director Slate (`intersect_wrist_slate`) while pulling `8mm–200mm` primes & focus via thumbstick!
   - **Drop Virtual Tripods (`[1]`–`[4]`):** Crouch or reach overhead to drop locked tripods (`export_slot_as_camera_rig`) and render **unwarped, stabilized 16:9 `1080p` cinema `.mp4` prints** — with zero static `openvr_api.dll` linkage overhead on flatscreen `1.7.104.0`!
