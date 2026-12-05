<p align="center">
  <img src="images/wiki-nle-cutting-room.png" alt="The Editor's Cutting Room — 35mm Celluloid Splicer transitioning into Digital V1/A1 NLE" width="100%" />
</p>

# Embedded Micro NLE & Editing Craft

Every great film is written **three times**: once on the page, once on set, and once in the cutting room. **Skyrim Cinema's Edit (NLE)** tab puts a full, non-destructive **3-Pane Graphical Micro Non-Linear Editor** right inside `SkyrimCinema.dll` — so you can log takes, audition 48 kHz game audio waveforms, switch camera angles on the fly, razor-split on action, and save `.scproj.json` projects without ever closing Skyrim.

<p align="center">
  <img src="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/screenshots/SkyrimCinema_Director-NLE_UI-UX_Updated_Edit_05.png" alt="v0.4.0 Edit (NLE) Workspace — Auto-Fill Media Bin, 2-Row Monitor & V1/A1 Timeline" width="100%" />
</p>

---

## 1. Anatomy of the 3-Pane Studio

### Pane 1 (Left): Auto-Fill Media Bin
- **Full-Width Selection & Drag-and-Drop (`SC_MEDIA_TAKE`):** Every recorded `.mp4` take and `[IMG]` PNG still appears with crisp full-width labels, duration, file size, and hover metadata tooltips. Drag any clip straight onto Timeline **V1** or click **`+`** to append immediately.
- **Unclipped Dynamic Buttons (`+` / `Ren` / `Del`):** Buttons resize dynamically so labels never truncate on narrow splitters.
- **Synchronous Safe Delete:** Clicking **`Del`** opens a confirmation guard and runs synchronous `VideoPlayer::invalidate_file()` + `AudioPlaybackEngine::invalidate_file()` before touching disk — guaranteeing Windows Media Foundation never leaves file-sharing locks behind (and warning if the take is still referenced on the active timeline).

### Pane 2 (Top-Right): 2-Row GPU Video Monitor & Multi-Cam Bar
- **Row 1 (Source / Program + Audio + Windowing):**
  - Switch cleanly between **Source** (audition raw bin clips & mark `I` / `O`) and **Program (Timeline)** (watch your edited sequence with transitions and Lower-Third previews).
  - Toggle **`Monitor Audio`** (`48 kHz` WASAPI render) with **`Vol (0%–150%)`** and the live stereo L/R dBFS peak meter.
  - Click **`Pop-Out`** to detach the monitor into an independent resizable window, or tap **`S` / `M` / `L`** monitor size presets.
- **Row 2 (Composition Guides & Stills):**
  - Toggle **`Safe Guides`**, **`Thirds`** (Rule of Thirds), **`Golden`** (`Phi` Fibonacci Spiral) + **`Rot 0/90/180/270`** (rotates the Golden Spiral 90° clockwise per click), and **`Screenshot`** (saves a lossless WIC PNG frame from `VideoPlayer::copy_current_frame()` straight into your Media Bin!).
- **Camera Views Bar (`[1]`–`[4]`) & Transport:**
  - Clickable **`[1]–[4]`** rig buttons, **`Live Cut`**, **`Live Cam`**, **`Shoot 3D`**, **`Link...`**, classic NLE shuttle (**`|<`**, **`J`**, **`K`**, **`L`**, **`-1F`**, **`+1F`**, **`Space`**, **`>|`**), `I` / `O` marks, and **`A: Cut & Continue`**.

### Pane 3 (Bottom): Dual-Track V1 VID / A1 AUD Timeline
- **Toolbar:** `C: Split` (Razor), `Dup` (`Ctrl+D`), `Del`, `Undo` (`Ctrl+Z`), `Redo` (`Ctrl+Y`), zoom (`px/s`, `[` / `]`, `Ctrl + MouseWheel`), `Snap`, `Save Proj` (`Ctrl+S`), `Load Proj`, and **`Proceed to Export ->`**.
- **Clip Inspector:** Adjust **`In/Out`** trims, active **`Cam`** angle, **`Spd` (`0.25x–4.0x`)**, **`Opac`**, clip **`Vol`**, **`Mute`**, and **`Start FX` / `End FX`** transitions (`Cut`, `Fade Black`, `Fade White`, `Cross Dissolve`, `Dip Black`, `Wipe Left`, `Wipe Right`) with configurable durations.
- **Visual Tracks:** Proportional **`V1 VID`** clip blocks synced above real decoded **`A1 AUD`** 48 kHz stereo waveform bars.

<p align="center">
  <img src="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/screenshots/SkyrimCinema_Director-NLE_EditNLE_pop-out_03.png" alt="Detached Pop-Out Video Monitor alongside docked Timeline" width="48%" />
  &nbsp;
  <img src="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/screenshots/SkyrimCinema_Director-NLE_EditNLE_Resizable_02.png" alt="Expanded Resizable NLE Workspace and Multi-Take Media Bin" width="48%" />
</p>

---

## 2. Multi-Camera `.screplay v2` Editing (`A`, `Live Cut`, `Shoot 3D`)

Because every take also records a compact **`7.14 MiB` `.screplay v2`** trajectory file (Player + up to 3 nearest NPCs at `30 Hz`), your NLE can switch angles *after* the shoot:

| Feature | How It Works | When to Use It |
|---|---|---|
| **`A: Cut & Continue` (`A`)** | Appends `[In .. Playhead]` on the selected camera `[1]–[4]` onto Timeline `V1` and advances `In` automatically to the playhead. | Fast 1-pass assembly: play a conversation straight through and tap `1`, `A`, `2`, `A`! |
| **`Live Cut`** | In **Program (Timeline)** mode, clicking `[1]–[4]` splits the timeline clip right at the playhead and switches angles seamlessly. | Punching up pacing on an already-assembled master clip. |
| **`Shoot 3D`** | Uses `.screplay v2` + `RE::FreeCameraState` to reconstruct the actor performance in-engine and capture a genuine `<take>__<cam>.mp4` angle pass! | When a virtual 2D FOV crop isn't enough and you want true 3D parallax from the new angle. |
| **`Link...`** | Binds any existing `.mp4` take in your Media Bin to a camera slot `[1]–[4]` for synchronous multi-cam cutting. | Combining manually shot B-roll or second passes into one timeline. |

---

## 3. Three Golden Cutting-Room Habits for Short Films (`15s–120s`)

1. **Cut on Action, Not After It:** If your Dragonborn swings open the tavern door, trim the outgoing Wide Master *mid-swing* and open the incoming Medium Interior *mid-step*. Motion carries the eye invisibly across the cut.
2. **Use `[IMG]` Stills as Slates & Breathers:** Every **`Screenshot`** (`screencapture-NNN.png`) drops onto `V1` as a trimmable **`4.0s`** still (customizable `1.0–15.0s` in *Settings → Workflow*). Add `Fade Black` to open chapters cleanly!
3. **Let J/K/L Become Muscle Memory:** Keep three fingers on **`J`** (reverse), **`K`** (pause + instant audio silence), and **`L`** (forward `1x/2x/4x`). Hold **`K+J`** or **`K+L`** to nudge frame-by-frame (`-1F` / `+1F`) until the cut lands on the exact blade strike or syllable!

**Next:** Mix your sound and print your final master in [[Audio Mixing & Broadcast Export Studio|Audio-Mixing-and-Broadcast-Finishing]].
