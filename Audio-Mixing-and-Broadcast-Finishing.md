# Audio Mixing & Broadcast Export Studio

Great sound sells the illusion faster than 4K textures ever could. **Skyrim Cinema** handles the entire audio chain natively — from **process-isolated game capture** and **live Music/Voice category muting** to **real-time NLE WASAPI monitoring**, **`-1.0 dBFS` Peak Normalization**, and **Lower-Third Broadcast burn-in** — with **zero external FFmpeg binaries**.

<p align="center">
  <img src="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/screenshots/SkyrimCinema_Director-NLE_UI-UX_Updated_Export_06.png" alt="v0.4.0 Export Tab — Active Project Banner, Audio Gain/Normalize & Lower-Third Studio" width="100%" />
</p>

---

## 1. Game-Only Audio Capture & Live Music/Voice Mutes

### Process-Isolated WASAPI Loopback (`48 kHz` Stereo)
Instead of recording your whole Windows desktop mix (which leaks Discord voice chat, browser videos, or Windows chimes), `GameAudioCapture` uses Windows 10 2004+ / Windows 11 **WASAPI Process Loopback** (`VIRTUAL_AUDIO_DEVICE_PROCESS_LOOPBACK` targeting `GetCurrentProcessId()`) to capture **only Skyrim's process tree** at **`48 kHz` 16-bit stereo PCM**, muxed directly into `H.264 + AAC`.

### Live `Mute Music` & `Mute Voice` Toggles (`RE::BGSSoundCategory`)
Want crisp wind, footsteps, torches, and sword clangs *without* Jeremy Soule's combat score overriding your custom edit soundtrack — or without follower barks interrupting your voiceover?
- Toggle **`Mute Music`** and/or **`Mute Voice`** directly inside the **Record** studio panel.
- Both controls mute Skyrim's native `RE::BGSSoundCategory` channels live while keeping all world SFX, weather, and ambience untouched!

---

## 2. Live NLE Audio Monitoring (`AudioPlaybackEngine`)

```mermaid
sequenceDiagram
    participant UI as DirectorUI::render (DX11 Thread)
    participant ENG as AudioPlaybackEngine (Lock + CondVar)
    participant WRK as WASAPI Render Worker (Pro Audio)
    participant MIX as mix_timeline_pcm_window

    UI->>ENG: update_playback_state(steady_1x_fwd, mode, playhead, vol, mute)
    ENG->>WRK: notify_one()
    alt Pause / Shuttle >1x / Reverse / Panel Closed
        WRK->>WRK: IAudioClient::Stop() + Reset() (Instant Silence)
    else Steady 1.0x Forward
        WRK->>MIX: Sample EditSequence window (40ms lookahead @ 48kHz)
        MIX-->>WRK: Mixed stereo int16 PCM (clip gain + transitions + master vol)
        WRK->>WRK: IAudioRenderClient::GetBuffer -> memcpy -> ReleaseBuffer
    end
```

- **Bounded `100 ms` Buffer + `40 ms` Lookahead:** Instant `Stop() + Reset()` silence on `K`, Pause, Reverse, Fast Shuttle (`2x/4x`), or Panel Close — zero awkward looping buzz.
- **4-Take LRU Cache + Hot-Swap Resilience:** Drift exceeding `220 ms` snaps immediately to the playhead, and `AUDCLNT_E_DEVICE_INVALIDATED` recovers automatically if you switch headphones mid-edit.
- **Live Stereo L/R Peak Meter:** Right beside **`Monitor Audio`** and **`Vol (0%–150%)`** sits a zero-allocation green/amber/red stereo L/R meter with dBFS hover readout.

---

## 3. Export Finishing: Project Sync, Audio Polish & Lower-Thirds

<p align="center">
  <img src="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/screenshots/SkyrimCinema_Director-NLE_Export__Rendering_02.png" alt="Live Background H.264+AAC MP4 Export Progress" width="48%" />
  &nbsp;
  <img src="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/screenshots/SkyrimCinema_Director-NLE_Export__Render_complete_03.png" alt="Completed Export with Non-Clobbering Filename Safety" width="48%" />
</p>

### Active Project Banner (`v0.4.0`)
- Displays your live `Project`, `Slate`, and `Director`, automatically naming deliverables `<ProjectName>_<SceneSlate>.mp4` when **`Auto-Sync Export Name & Folder from Project`** is checked.
- Click **`Sync All from Project (Name + Lower-Third)`** to sync both filename and broadcast chyron in one click.

### Single-Pass Float Audio Mastering (`VideoExporter`)
- **`Include Game Audio (AAC 48 kHz)`:** Mixes all timeline clips, speed ramps, `Mute` flags, and transition fades (`Cross Dissolve`, `Fade Black`, etc.) cleanly in float space prior to `int16_t` quantization.
- **`Master Audio Gain (0%–200%)`:** Boost quiet tavern ambience or tame loud dragon shouts without clipping.
- **`Peak Normalize (-1.0 dBFS)`:** Performs a fast loudness scan across the timeline and scales the entire mix so peaks kiss **`-1.0 dBFS`** cleanly — followed by synchronized **Master Fade In / Master Fade Out (`0.0s–3.0s`)** across both video and AAC audio.

### Lower-Third Broadcast Studio
- **9-Point Placement Grid (3×3)** + **`X% / Y%` fine nudging**.
- **2-Line Headline + Subtitle**, **`Start / Duration / Fade` timing window**, **Scale**, **Box Opacity (`0.00–1.00`)**, and **4 Accent Themes** (`Nordic Gold`, `Slate Blue`, `Crimson Rec`, `Minimal`).
- **Allocation-Free `5×7` Bitmap Glyph Engine:** `burn_title_overlay_rgba()` renders razor-sharp chyrons directly onto RGBA buffers with zero external font libraries — previewable live inside the **Edit (NLE) Video Monitor** before rendering!

### Video Formats, Resolutions & Rendered Exports Manager
- **Formats & Quality:** `MP4 (H.264 + AAC)` (`Fast`, `Balanced 16 Mbps`, `High`) or lossless WIC **`PNG Sequence`**.
- **Resolutions & Framerates:** `1280×720 (720p Fast / Legacy)`, `1920×1080 (1080p Balanced)`, native **`1920×1200 (16:10)`**, `1440p`, and `4K` at `24` / `30` / `60 fps`.
- **Non-Clobbering Safety & Manager:** Automatically increments filenames (`Name.mp4`, `Name (1).mp4`) unless **Overwrite Existing** is enabled. Screen finished movies immediately with **Rendered Exports → `Play`**, **`Open Exports Folder`**, or two-step **`Del` -> `Confirm Delete`**.

**Next:** Inspect real exported videos and multi-tasking stress captures in [[Showcase Gallery & Proof Vault|Showcase-Gallery-and-Proof-Vault]].
