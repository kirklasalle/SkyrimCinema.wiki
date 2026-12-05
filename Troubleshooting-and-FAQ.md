# Troubleshooting & FAQ

> [!IMPORTANT]
> **Emergency Rescue — Controls Stuck or Camera Locked?**
> Press **`Ctrl+Shift+F12`** at any time! It unconditionally closes the overlay, exits **Director's Blocking Mode**, exits `FreeCameraState`, clears `ControlMap::ignoreKeyboardMouse`, and restores all saved Skyrim gameplay controls. (Console equivalent: open `~` and run `sccreset`.)

---

## 1. Quick Fix Table

| Symptom | Most Likely Cause | Immediate Fix |
|---|---|---|
| **`Shift+F8` doesn't open the studio** | Wrong runtime (`!= 1.7.104.0`), missing Address Library V5, or hotkey conflict with another mod. | Check `Documents\My Games\Skyrim Special Edition\SKSE\SkyrimCinema.log`. Verify `versionlib-1-7-104-0.bin` exists in `Data\SKSE\Plugins\`. Run `~` → `sccopen` to open manually, then check **Settings → Hotkeys**. |
| **Gameplay keys stay blocked after closing panel** | **Director's Blocking Mode** is still ON (check for a faint **icy-blue/white glow** at screen edges). | Press **`Shift+F11`** (or open `Shift+F8` and click **`Exit Blocking`**). Use **`Ctrl+Shift+F12`** for unconditional reset. |
| **Pressing `Shift+F9` loaded my quicksave!** | Skyrim hardcodes `F9` to Quickload in DirectInput `ControlMap`. | That's why Blocking Mode uses **`Shift+F11`** (`v0.2.0+`). Never map transport hotkeys onto `F9`! |
| **No audio during NLE `Monitor Audio` playback** | Playback isn't at steady `1x` forward, `Vol` is `0%`, or take lacked WASAPI audio. | Press **`Space`** (or single **`L`** tap — `2x`/`4x` shuttle and reverse `J` intentionally mute audio), check **`Monitor Audio`** ON, raise **`Vol`**, and verify **Capture Game Audio (WASAPI)** was ON during recording. |
| **Cannot delete a take in Media Bin** | Take is actively exporting, or delete confirmation wasn't clicked. | Cancel/wait for active **Export** to finish, then click **`Del`** → **`Confirm Delete`**. Skyrim Cinema automatically runs `invalidate_file()` to close Media Foundation locks safely. |
| **Export stops early with `[STORAGE FULL]`** | Disk free space dropped below your **Storage Budget** reserve cap. | Free disk space or adjust reserve thresholds in **Settings → Project** (`sccstorage`), then resume. Partial takes are preserved cleanly! |
| **Stutter on heavy modlists (`+100` to `+5,000` mods)** | Media Foundation fell back to CPU software encoding or VRAM exceeded `92%`. | Check **Settings → System & Diagnostics**: verify `MFT: HW ASIC` and `Pressure Tier` (`normal`/`elevated`/`critical`), switch Export resolution to `720p` if needed, or close unused pop-out previews while rendering. |

---

## 2. Important File & Log Locations

- **Plugin Log:** `Documents\My Games\Skyrim Special Edition\SKSE\SkyrimCinema.log`
- **SKSE Loader Log:** `Documents\My Games\Skyrim Special Edition\SKSE\skse64.log`
- **Configuration INI:** `Documents\My Games\Skyrim Special Edition\SkyrimCinema\SkyrimCinema.ini`
- **Default Media Folders:** `Documents\My Games\Skyrim Special Edition\SkyrimCinema\{Takes,Exports,Screenshots,Projects}\`
- **Per-Project Scaffold (`New Project`):** `...\SkyrimCinema\Projects\<ProjectSlug>\{Takes,Exports,Screenshots,Projects}\`

---

## 3. Frequently Asked Questions

<details>
<summary><strong>Does Skyrim Cinema require FFmpeg, OBS, or external codec packs?</strong></summary>

**No.** All H.264 video encoding, AAC `48 kHz` audio muxing, WIC `.png` screenshots, DX11 frame capture, and WASAPI process-isolated audio capture/playback run on **Windows inbox system APIs only** (13 standard Windows DLLs, static `/MT` CRT).

</details>

<details>
<summary><strong>Does SkyrimCinema.dll phone home, collect telemetry, or touch the network?</strong></summary>

**Never.** As documented in `SECURITY.md`, `SkyrimCinema.dll` makes zero inbound or outbound network calls, contains no auto-updater, and collects zero telemetry. All `1 Hz` CSV stress reports (`--stress-telemetry`) stay strictly local under `out\stress-reports\`.

</details>

<details>
<summary><strong>Will my game audio recording pick up Discord voice chat, Spotify, or YouTube?</strong></summary>

**No.** `GameAudioCapture` uses Windows 10/11 **WASAPI Process Loopback** targeting `GetCurrentProcessId()` (`SkyrimSE.exe` tree only) — completely isolating Skyrim's audio from everything else running on your PC. And with **`Mute Music`** / **`Mute Voice`** in the Record tab, you can even strip Skyrim's soundtrack or NPC dialogue cleanly while keeping pure SFX!

</details>

<details>
<summary><strong>Can I use Skyrim Cinema alongside ENB, Community Shaders, Photo Mode, LightForge, or SAM?</strong></summary>

**Yes!** Skyrim Cinema uses zero `.esp`/`.esm` plugin slots, isolates its ImGui & DX11 state blocks, and works great as the capture/cutting/finishing studio on top of scenes staged with *Photo Mode*, *Screen Archer Menu (SAM)*, or *LightForge* (just dismiss their menus before rolling **`Shift+F6`**).

</details>

<details>
<summary><strong>How do I report a crash or bug?</strong></summary>

Open an issue on [GitHub Issues](https://github.com/kirklasalle/SkyrimCinema/issues) using the Bug Report template and attach `SKSE\SkyrimCinema.log` and `SKSE\skse64.log` (never attach personal tokens or unrelated system files).

</details>
