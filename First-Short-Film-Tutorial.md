# Your First Short Film — Start-to-Finish Tutorial

<p align="center">
  <img src="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/assets/workflow-guide-banner.jpg" alt="Skyrim Cinema 4-Step Studio Workflow: Configure, Record, Edit (NLE), Export" width="100%" />
</p>

Welcome to the Riverwood soundstage! In this hands-on walkthrough, we'll shoot, cut, polish, and export a complete mini-movie — ***Riverwood Evening Patrol*** — exercising every major **`v0.4.0`** studio feature in around **10 minutes**.

```mermaid
flowchart LR
    S1["Stage A: Prep<br/>Project Hub & CLEAN Keys"] --> S2["Stage B: Block<br/>Shift+F11 · 2 Cams · Optics"]
    S2 --> S3["Stage C: Acquire<br/>PNG Slate + Shift+F6 Take"]
    S3 --> S4["Stage D: Cut (NLE)<br/>Monitor Audio · A · C Razor"]
    S4 --> S5["Stage E: Finish & Export<br/>-1 dBFS · Lower-Third · Play"]
```

---

## Stage A — Create Your Production & Audit Keys (`Settings` Tab)

1. Load any save outdoors (the **Riverwood bridge or town road** is a classic open set) and press **`Shift+F8`**.
2. Click **Settings → Project**:
   - Set **Project Name** to `Riverwood Evening Patrol`, **Director** to your name, and **Scene Slate** to `Scene 01`.
   - Click **`New Project (Create Folders)`** — Skyrim Cinema immediately scaffolds `Projects\Riverwood_Evening_Patrol\{Takes,Exports,Screenshots,Projects}` and routes all captures into that tidy production folder!
3. Click **Settings → Hotkeys**:
   - Confirm all 4 **Scope A** global hotkeys show **`CLEAN`** (`Shift+F8` Panel, `Shift+F6` Rec Start, `Shift+F7` Pause, `Shift+F10` Stop; `Shift+F11` is Blocking Mode).
4. Click **Settings → Workflow**:
   - Enable **`Auto-Queue Recorded Take to Timeline V1`** if you like instant timeline drops, or leave it off to log clips selectively from the Media Bin.

---

## Stage B — Two-Camera Blocking, 35mm Lenses & Lock-Off (`Record` Tab)

<p align="center">
  <img src="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/screenshots/SkyrimCinema_Director-NLE_UI-UX_Updated_04.png" alt="v0.4.0 Record Studio in Cinema Dark Studio Theme" width="100%" />
</p>

1. Switch to **Record**. Under **Profile**, pick **`Dialogue coverage`** (all built-in profiles cleanly start with **2 cameras**: `[1] Camera 1` and `[2] Camera 2`).
2. Select **`[1]`**, rename its **Camera Label** to `Riverwood Master`, and toggle **`DIRECTOR'S BLOCKING MODE (Live 3D Cam)`** ON (or press **`Shift+F11`**).
   - Notice the subtle **icy-blue/white edge glow** around your screen — that visual cue tells you Skyrim gameplay inputs are safely suspended while you block cameras!
3. Click **`Fly Full-Screen (Esc)`** (or press **`Esc`**) to hide the panel, then press **`F`** to enter **3rd-Person Set Observer**:

<p align="center">
  <img src="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/screenshots/SkyrimCinema_In-Game_Blocking_Cam1.jpg" alt="Director's Blocking Mode 3rd-Person Set Observer — Camera 1 Active" width="48%" />
  &nbsp;
  <img src="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/screenshots/SkyrimCinema_In-Game_Blocking_Cam2.jpg" alt="Director's Blocking Mode 3rd-Person Set Observer — Switched to Camera 2" width="48%" />
</p>

   - Look around your character: you'll see `[1] riverwood-master` rendered right in 3D space as an **amber wireframe cinema camera** with a **cyan FOV frustum** and **magenta focal plane**, right next to `[2] camera-2`.
   - Fly into a wide establishing angle using **`WASD` + `Space`/`C`** (`Ctrl` for fine slow trim, `Alt` for fast crane sweeps) and **`RMB Drag`**.
   - Dial your optics live: hold **`Shift+Ctrl+Z` + Scroll** to set a **`24mm` Wide** prime lens, hold **`Shift+Ctrl+V` + Scroll** to dial **`f/5.6`** crisp deep focus, toggle **`Thirds`** or **`Golden` + `Rot 90°`** in the floating Viewfinder to balance the bridge and mountains, and press **`L`** (**`Lock Off`**) to anchor Camera 1.
4. Press **`2`** to switch to `[2] Camera 2`:
   - Move closer to your character's shoulder, dial **`50mm`** or **`85mm`** (`Shift+Ctrl+Z + Scroll`), open up to **`f/2.0`** (`Shift+Ctrl+V + Scroll`) for creamy background bokeh, pull focus onto your hero (`Shift+Ctrl+F + Scroll`), and press **`L`** to **Lock Off** (enable **`Tripod`** if you want it planted in world coordinates rather than following the actor).
5. Press **`Esc`** (or **`Shift+F8`**) to bring the panel back, type `riverwood-walk` into **Custom setup name**, and click **`Save Rig Setup`**.

---

## Stage C — Capture an Opening Still Slate + Live Video Take

1. Still inside **Record**, click **`Hide Takes >>`** if you want the compact `680px` bar, click **`[1]`** to preview Camera 1 inside the **Live Camera Monitor**, and click **`Screenshot`**.
   - A HUD-free lossless WIC PNG (`screencapture-000.png`) saves to your project's `Screenshots\` folder and appears immediately as an `[IMG]` still!
2. Click **`Exit Blocking`** in the top studio card (or press **`Shift+F11`**) to lock in your blocked rigs, then press **`Esc`** to return full control to Skyrim.
3. Now roll cameras:
   - Press **`Shift+F6`** to begin recording (`1080p @ 30fps` H.264 + `48 kHz` WASAPI game audio + `.screplay` v2 actor trajectories).
   - Walk slowly across the Riverwood bridge for `25–30 seconds`.
   - *(Optional Pro Move)* Mid-walk, press **`Shift+Ctrl+Z` + Scroll** to pull your focal length live from `24mm -> 50mm`, or tap **`Shift+F7`** to test Pause/Resume!
   - Press **`Shift+F10`** to stop and finalize cleanly. A top-left toast confirms your saved `.mp4` take.

---

## Stage D — Multi-Cam Cutting & Audio Monitoring (`Edit (NLE)` Tab)

<p align="center">
  <img src="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/screenshots/SkyrimCinema_Director-NLE_UI-UX_Updated_Edit_05.png" alt="v0.4.0 Edit NLE Workspace" width="100%" />
</p>

1. Press **`Shift+F8`** and click **`Edit (NLE) ->`**.
2. **Add your Opening Still Slate:** In the **MEDIA BIN**, click **`+`** next to `[IMG] screencapture-000`. It lands on **Timeline V1** as a trimmable **`4.0s`** still clip. Drag its right edge in to `2.5s` and set **Start FX** to **`Fade Black`**.
3. **Audition Game Audio:** Double-click (or drag) your `take-0001` into the **Source Monitor**, toggle **`Monitor Audio`** ON (`Vol 100%`), and press **`Space`** (or **`L`** / **`J`** / **`K`**). Watch the stereo L/R dBFS peak meter dance in lockstep with your `48 kHz` Skyrim ambience and footsteps!
4. **Cut Multi-Cam Coverage onto V1:**
   - Click **`[1] riverwood-master`**, play `5 seconds`, and press **`A`** (**`A: Cut & Continue`**) — Skyrim Cinema appends `[In .. Playhead]` onto Timeline V1 and advances `In` automatically.
   - Click **`[2] camera-2`**, play `6 seconds`, and press **`A`** again!
   - *(Bonus Magic)* Want true 3D geometry from an angle your live take didn't shoot? Click **`Shoot 3D`** on Camera 2 to reconstruct the exact actor performance via `.screplay v2` and capture a genuine `<take>__camera-2.mp4` B-cam pass!
5. **Refine on Program Timeline:** Switch the monitor to **Program (Timeline)**, select clip 2, press **`C`** to razor-split a beat, set **Start FX** to **`Cross Dissolve`**, zoom the timeline with **`Ctrl + MouseWheel`**, and press **`Ctrl+S`** to save your `.scproj.json`.

---

## Stage E — Broadcast Polish & Final Export (`Export` Tab)

<p align="center">
  <img src="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/screenshots/SkyrimCinema_Director-NLE_UI-UX_Updated_Export_06.png" alt="v0.4.0 Export Tab" width="100%" />
</p>

1. Click **`Proceed to Export ->`**. Notice the **Active Project** banner at the top has already synced your filename to `Riverwood_Evening_Patrol_Scene_01.mp4`!
2. Click **`Sync All from Project (Name + Lower-Third)`** (or customize your **Lower-Third Broadcast Studio** headline: `"RIVERWOOD EVENING PATROL"`, subtitle: `"SCENE 01 | 35MM BLOCKING"`, `Bottom-Left` on the 3×3 grid, `3.5s` duration).
3. Keep **`MP4 (H.264)`**, `Balanced (16 Mbps)`, `1920 x 1080` (or `1280x720` / `1920x1200`), `30 fps`, and **`Include Game Audio (AAC 48 kHz)`**.
4. Set **Master Fade In = `1.00s`**, **Master Fade Out = `1.50s`**, enable **`Peak Normalize (-1 dBFS)`** for crisp balanced loudness, and click **`Render Final MP4 / PNG Video`**.
5. When **`Export complete`** appears, click **`Play`** right inside **Rendered Exports** to screen your finished Skyrim short film!

---

**Where to next?**
- Want to level up your cinematography instincts? Read [[The World of Cinema & Visual Grammar|World-of-Cinema-and-Visual-Grammar]].
- Want 1-click camera moves? Explore the [[31-Shot Cinematic Library|Cinematic-Shot-Library-31-Shots]] and [[Keyframe Choreography Studio|Keyframe-Choreography-Studio]].
