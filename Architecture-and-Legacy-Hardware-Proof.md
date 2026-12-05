# Architecture & Legacy Hardware Proof

<p align="center">
  <img src="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/assets/architecture-diagram.jpg" alt="Skyrim Cinema 4-Layer C++20 System Architecture Diagram" width="100%" />
</p>

**Skyrim Cinema** is architected so that **100% of deterministic NLE, optical, replay, governor, and VR math** compiles and runs headlessly in offline CTest suites (`23` suites in `director_tests` + `replay_buffer_tests`), cleanly isolated from Windows DX11/Media Foundation/WASAPI platform backends and SKSE64 runtime hooks.

---

## 1. 4-Layer Architecture & Module Map

```mermaid
flowchart TB
    subgraph L1["Layer 1: SKSE64 Plugin & DX11 Overlay"]
        SKSE["skse_plugin.cpp<br/>SKSE 2.3.1 Entry &amp; Lifecycle"]
        HOOK["dx11_overlay.cpp<br/>Present / ResizeBuffers Hook + WndProc ToUnicode"]
        BRIDGE["skyrim_scene_bridge.cpp<br/>SKSE::TaskInterface + ControlMap + ImageSpace DoF"]
        UI["DirectorUI<br/>6-Theme Dear ImGui Tabs + Pop-Out Monitor"]
    end

    subgraph L2["Layer 2: Live Capture & Playback Engine (skyrim_cinema_media)"]
        VREC["VideoRecorder<br/>3-Slot DX11 Staging -> MF SinkWriter"]
        ACAP["GameAudioCapture<br/>WASAPI Process Loopback (48 kHz)"]
        APLAY["AudioPlaybackEngine<br/>WASAPI Render + mix_timeline_pcm_window"]
        VPLAY["VideoPlayer<br/>Coalesced 960x540 GPU Frame Cache"]
    end

    subgraph L3["Layer 3: Pure Deterministic Core (skyrim_cinema_director + replay)"]
        SEQ["EditSequence / JklTransport<br/>V1/A1 Cuts, Transitions, .scproj.json"]
        CAM["CameraOperator / RigSolver / DevScenario<br/>35mm Optics, 31 Shots, Keyframe Curves"]
        RING["ReplayBuffer (.screplay v2)<br/>36,002-Frame Ring + SpscQueue&lt;256&gt; + SLERP"]
        GOV["ResourceGovernor / KeyConflict / VRSimulCam"]
    end

    subgraph L4["Layer 4: Offline Export & Safe File Storage"]
        VEXP["VideoExporter<br/>Float Gain + -1 dBFS Normalize + Lower-Thirds -> MP4/PNG"]
        FS["Safe File Hygiene<br/>Synchronous invalidate_file + StorageBudget"]
    end

    SKSE --> HOOK --> UI
    BRIDGE --> UI
    UI --> VREC & ACAP & APLAY & VPLAY & SEQ & CAM & GOV & VEXP
    BRIDGE --> RING
    VEXP & VPLAY & APLAY --> FS
```

| CMake Target | Role | Key Modules |
|---|---|---|
| **`skyrim_cinema_replay`** | Lock-free `SpscQueue<SceneFrame, 256>` + `ReplayBuffer` (`36,002` frames, true SLERP) | `src/replay_buffer.cpp` |
| **`skyrim_cinema_director`** | Pure C++20 NLE, 35mm optical physics, 31-shot keyframe evaluator, `ResourceGovernor`, `VrSimulCamEngine`, `KeyConflictEngine`, `SccConsole`, `.screplay` v2 | `camera_operator.cpp`, `camera_profiles.cpp`, `camera_rig_solver.cpp`, `dev_scenario.cpp`, `edit_sequence.cpp`, `hotkey_config.cpp`, `jkl_transport.cpp`, `key_conflicts.cpp`, `preflight.cpp`, `replay_file.cpp`, `resource_governor.cpp`, `scc_console.cpp`, `storage_budget.cpp`, `vr_simulcam.cpp` |
| **`skyrim_cinema_media`** | Inbox Windows Media Foundation (`H.264`/`AAC`), WIC PNGs, DX11 capture, WASAPI loopback/render, float mix + `-1 dBFS` peak normalization, 5×7 glyph lower-thirds | `audio_capture.cpp`, `audio_playback.cpp`, `video_compositor.cpp`, `video_recorder.cpp`, `video_player.cpp`, `video_exporter.cpp` |
| **`SkyrimCinema` (`DLL`)** | SKSE64 `2.3.1` + CommonLibSSE-NG (`1.7.104.0`) + Dear ImGui 6-theme UI | `skse_plugin.cpp`, `dx11_overlay.cpp`, `skyrim_scene_bridge.cpp`, `director_ui.cpp`, `console_hook.cpp` |

---

## 2. Built & Proven on Legacy 2014 Hardware

Every subsystem in Skyrim Cinema is designed around **Kirk LaSalle's verified 2014 reference workstation**:

| Component | Exact Reference Specification | Engineering Budget Enforced |
|---|---|---|
| **OS** | Windows 10 Pro 64-bit | Inbox Media Foundation + Win10 Process Loopback / Shared WASAPI only |
| **CPU** | **Intel Core i5-4460 @ 3.20 GHz** (Haswell, 4 cores / 4 threads) | Zero per-frame heap churn or spinning; `Present` overhead kept tiny while workers share 4 logical CPUs |
| **RAM / Board** | 32.0 GB Dual-Channel DDR3 @ 780 MHz · LENOVO | Streaming/bounded caches (`4`-take audio LRU, single active reader pair) |
| **GPU / Display** | **NVIDIA GeForce GTX 1050 Ti (`4,095 MB` VRAM)** · HP Z24x (`1920×1200 @ 59 Hz`, 16:10) | **~`26 MiB` baseline GPU footprint** (`3`-slot staging ~`24 MiB` + `960×540` preview ~`2 MiB`) + native `1920×1200` support |
| **Storage / Audio** | Samsung SATA SSDs (850/860/870 EVO) · Realtek HD Audio | Sequential H.264 writes, atomic `.tmp`+rename, `48 kHz` shared-mode WASAPI |

### Fixed Memory Budgets
- **`.screplay v2` Ring (`ReplayBuffer`):** Fixed **`7,488,416` bytes (`~7.14 MiB`)** preallocated (`36,002` frames for 20 minutes @ 30 Hz).
- **Pre-ImGui DX11 Ring:** `3`-slot staging ring capturing strictly **before** Dear ImGui compositing (~`24 MiB` at 1080p BGRA; reclaimed to `0 MiB` when idle under Resource Governor).
- **Coalesced Preview & Crop Decode:** `VideoPlayer` caps previews at `960×540` (~`2 MiB`), and virtual camera crop decodes scale with `std::min(1920, width * 2)` so `720p` exports never waste Haswell CPU decoding full `1080p`.
- **Allocation-Free Glyph Burn-In:** Lower-third titles render directly onto RGBA buffers via an embedded `5×7` bitmap glyph table.

---

## 3. Threading Contracts & Architecture Decisions (`ADR-01`–`ADR-08`)

1. **Zero Blocking on `Present` or Game Thread:** Encoding, decoding, WASAPI audio, and MP4 export all run on dedicated background threads using lock-guarded buffers and `std::condition_variable`. All `RE::` calls execute strictly inside `SKSE::GetTaskInterface()->AddTask(...)`.
2. **Synchronous File-Lock Hygiene (`invalidate_file`):** Deleting or renaming a take synchronously waits on `VideoPlayer::invalidate_file()` and `AudioPlaybackEngine::invalidate_file()` before touching disk.
3. **Clean Pre-Unload Shutdown:** `WM_CLOSE` / `WM_DESTROY` joins all worker threads cleanly *before* `DLL_PROCESS_DETACH` loader-lock limits apply.

<details>
<summary><strong>Drill-Down: Summary of All 8 Architecture Decision Records (<code>ADR-01</code> to <code>ADR-08</code>)</strong></summary>

- **ADR-01 (SKSE 2.3.1 & Address Library V5):** Pins `CommonLibSSE-NG` for AE `1.7.104.0`, validates the 96-byte `versionlib-1-7-104-0.bin` header (`565,759` addresses, `2,263,132` bytes) exe-relatively before `SKSE::Init`, and uses a `CreateFileW` `spdlog` sink for Unicode usernames.
- **ADR-02 (`ReplayBuffer` Cadence & SLERP):** Enforces `kMinSampleInterval = 33,333 us` (~30 Hz) via time-gated accumulator and upgrades quaternion interpolation to true SLERP (`dot < 0.9995`).
- **ADR-03 (Coordinate & Optics Contract):** Right-handed Z-up (`1.0` unit $\approx 1.428\text{ cm}$), intrinsic XYZ `[pitch_x, roll_y, yaw_z]`, horizontal FOV `[1°, 179°]`, strict `[a-z0-9_-]{1,64}` IDs.
- **ADR-04 (Gate 1B Isolation Probe):** Verifies `usvfs_x64.dll` inside `cinema_isolation_probe.exe` and documents MO2 `CREATE_BREAKAWAY_FROM_JOB` limits.
- **ADR-05 (Phase 1C/1D Concurrency):** Game thread producer -> `SpscQueue<SceneFrame, 256>` -> worker consumer; two-tier future skeletal animation R&D strategy.
- **ADR-06 (Embedded Media Foundation & Distribution Hygiene):** Inbox Windows codecs only (13 Windows system DLLs, 3 SKSE exports, zero `.pdb`, Direct Steam & Local MO2 packaging only).
- **ADR-07 (Legacy Hardware 3-Audience Standard):** Preserves the i5-4460 + 4 GB GTX 1050 Ti envelope across code, tests, and documentation.
- **ADR-08 (Blocking Mode, 35mm Optics & WIC Stills):** `Shift+F11` (avoiding `F9` Quickload), tick-enforced `kSuspendControlMask` suspension, full-frame 35mm optics + `ImageSpaceModifierInstanceDOF`, and WIC PNG stills on Timeline V1.

</details>

---

## 4. Building & Packaging from Source (`/W4 /WX`, Static `/MT`)

Requires **Windows 10/11 SDK (`10.0.22000+`)**, **Visual Studio 2022 Build Tools (x64)**, **CMake 3.21+**, **Ninja**, and **vcpkg** (`VCPKG_ROOT`):

```bat
call "C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\Common7\Tools\VsDevCmd.bat" -arch=amd64 -host_arch=amd64
set "VCPKG_ROOT=C:\path\to\vcpkg"

for %%P in (standalone-debug standalone-release skse-debug skse-release) do (
  cmake --preset %%P && cmake --build --preset %%P && ctest --preset %%P --output-on-failure || exit /b 1
)
```

To generate a verified Direct Steam / Local MO2 release zip + `SHA256SUMS.txt` (including `dumpbin` ABI checks and `--check-only` validation):

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts\package_release.ps1 -Version "0.4.0"
```
