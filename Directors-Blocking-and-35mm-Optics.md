# Director's Blocking Mode & 35mm Lens Optics

**Director's Blocking Mode (`Live 3D Cam`, `Shift+F11`)** is your physical soundstage inside Skyrim. Instead of fighting awkward console `tfc` commands or guessing FOV numbers, you fly freely around your actors, inspect **3D wireframe cinema cameras**, dial **real 35mm prime lenses (`8mm–200mm`)** and **T-stops (`f/1.4–f/16`)**, lock cameras to tripods or actors, and return seamlessly to live gameplay with one tap.

<p align="center">
  <img src="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/screenshots/SkyrimCinema_Director-NLE_Record_UI_05.jpg" alt="Record Studio showing Director's Blocking Mode card and Camera Blocking table" width="48%" />
  &nbsp;
  <img src="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/screenshots/SkyrimCinema_Director-NLE_Record_UI_06.jpg" alt="Compact Record Studio with expanded Live Camera Monitor and Framing Guides" width="48%" />
</p>

---

## 1. How the Blocking State Machine Works

```mermaid
stateDiagram-v2
    [*] --> Gameplay: Normal Skyrim Controls
    Gameplay --> BlockingPanel: Shift+F11 or Check Blocking Mode
    BlockingPanel --> FullScreenFly: Esc / Shift+F8 / Fly Full-Screen
    FullScreenFly --> BlockingPanel: Esc / Shift+F8
    BlockingPanel --> Gameplay: Exit Blocking / Shift+F11
    FullScreenFly --> Gameplay: Shift+F11 (Confirm &amp; Exit)
    Gameplay --> Gameplay: Ctrl+Shift+F12 (Panic Reset)
    BlockingPanel --> Gameplay: Ctrl+Shift+F12 (Panic Reset)
    FullScreenFly --> Gameplay: Ctrl+Shift+F12 (Panic Reset)
```

- **Icy-Blue Edge Glow:** Whenever **Director's Blocking Mode** is ON, a subtle **icy-blue/white ambient glow** frames your screen edges (drawn strictly *after* capture so recordings stay spotless). If your gameplay keys feel suspended, glance at the screen border — if it glows icy-blue, press **`Shift+F11`** to exit Blocking Mode!
- **Tick-Enforced `ControlMap` Hygiene:** While Blocking Mode or the Director Panel is active, `SkyrimSceneBridge` suspends Skyrim's `ControlMap` movement/menu bits cleanly (`kSuspendControlMask`, leaving console accessible and avoiding hardcoded `F9` Quickload), then restores your saved controls cleanly on exit.

---

## 2. 3rd-Person Set Observer (`F`) & 3D Camera Props

<p align="center">
  <img src="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/screenshots/SkyrimCinema_In-Game_Blocking_Cam1.jpg" alt="3rd-Person Set Observer — Camera 1 Active with 3D Wireframe Rig, Frustum, and Focal Plane" width="48%" />
  &nbsp;
  <img src="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/screenshots/SkyrimCinema_In-Game_Blocking_Cam2.jpg" alt="3rd-Person Set Observer — Switched Live to Camera 2 (43mm)" width="48%" />
</p>

Press **`F`** during Blocking Mode to step outside the viewfinder into **3rd-Person Set Observer**:
- **Amber Wireframe Camera + Matte Box:** Your currently active rig (`[1]`–`[4]`) projected right into 3D Skyrim space.
- **Cyan FOV Frustum:** Shows the exact horizontal & vertical angle of your selected prime lens (`8mm–200mm`).
- **Magenta Focal Plane:** Visualizes the exact sharp focus plane so you can nail eye focus at `f/1.4` without guessing!
- **Floating Viewfinder:** Shows the live perspective through the active lens with **`Safe`**, **`Thirds`**, **`Golden`** + **`Rot 0/90/180/270`**, and HUD-free **`Screenshot`**.

---

## 3. 35mm Optical Physics (`8mm–200mm`, T-Stops, Focus & Dutch Roll)

| Optical Control | Mouse / Keyboard Shortcut | Range & Behavior |
|---|---|---|
| **Prime Focal Length** | `Shift+Ctrl+Z + Scroll` (or Record slider) | Full-frame 35mm detents from **`8mm` (Ultra-Wide)** to **`200mm` (Telephoto)** mapped to `RE::PlayerCamera::worldFOV` & clamped `firstPersonFOV [55°, 95°]`. |
| **Focus Pull** | `Shift+Ctrl+F + Scroll` (or slider) | Shifts thin-lens focus plane (`15u – 4000u`); pair with **`Auto-Focus`** gaze-cone targeting. |
| **Aperture (T-Stop)** | `Shift+Ctrl+V + Scroll` (or slider) | **22-stop ladder (`f/1.4` – `f/16`)** driving Skyrim `ImageSpaceModifierInstanceDOF` blur & exposure (`Lens FX`). |
| **Dutch Angle Roll** | Record slider / Shot / Keyframe | Tilts camera horizon **`[-45°, +45°]`** without breaking upright navigation. |
| **Fly & Fine Trim** | `WASD` + `Space`/`C`, `RMB Drag` / `Arrows` | Hold **`Ctrl`** for slow micro-framing; hold **`Alt`** for fast crane sweeps. |

> [!TIP]
> **Real-Time Mid-Take Lens Pulling:** Optics are **never** frozen once `[REC]` starts! While rolling live (`Shift+F6`), use **`Shift+Ctrl+Z/F/V + Scroll`** (or drag sliders inside `Shift+F8`) to pull focal length, focus distance, T-stop, or Dutch Roll smoothly in real time — proven at **`0` dropped frames** across `2,057` frames on Shot `#15 360-Deg Hero Orbit`!

---

## 4. Camera Coverage (`1–4` Slots), Lock-Off & Player POV

- **2 Cameras by Default (`[1] Camera 1`, `[2] Camera 2`):** Built-in profiles start uncluttered with 2 editable-label cameras, expandable to **4 (`+ Add Cam` / `- Remove Cam`)**. Clicking any row in the **Camera Blocking** table previews that angle live in the monitor below.
- **Lock-Off (`L`):** Choose **Follow Lock** (tracks relative to your actor) or **Tripod World Lock** (planted permanently at exact world coordinates — ideal for static `85mm` dialogue plates or hero walk-throughs).
- **3 Playable Camera Modes:**
  1. **`Free 3D`:** Independent virtual cinema rig placed anywhere on set.
  2. **`3rd Follow`:** Tracks dynamically relative to the actor (`Actor A` or `Actor B`).
  3. **`Player POV (1st/3rd Free)`:** Preserves Skyrim's native `F` 1st/3rd toggle, scroll-wheel zoom-out, and overhead spin while recording with optional **`Hide Game HUD on Rec`** (`RE::UI::ShowMenus`) — the engine behind **`#20 Dragon Soul Live`**!

---

## 5. Custom Camera Profiles & `cinema_profiles` CLI

Click **`Save Rig Setup`** in the Record tab to persist all `1–4` locked cameras and optical settings into `profiles\<name>.json`.

<details>
<summary><strong>Drill-Down: Coordinate Contract (ADR-03) &amp; Standalone <code>cinema_profiles.exe</code> CLI</strong></summary>

- **Coordinate System:** Right-handed Z-up Skyrim units (`1.0` unit $\approx 1.428\text{ cm}$): `+X` right, `+Y` forward, `+Z` up.
- **Rotation Convention:** `[pitch_x, roll_y, yaw_z]` in degrees using intrinsic NetImmerse XYZ order (`RE::NiMatrix3::SetEulerAnglesXYZ`).
- **Standalone Profile CLI:** Build/validate profiles offline from PowerShell:
  ```powershell
  .\build\skse-release\cinema_profiles.exe list
  .\build\skse-release\cinema_profiles.exe copy .\profiles\dialogue.json my-scene "My scene" .\profiles\my-scene.json
  .\build\skse-release\cinema_profiles.exe validate .\profiles\my-scene.json
  ```

</details>

**Next:** Browse every ready-to-shoot camera grammar preset in the [[31-Shot Cinematic Library|Cinematic-Shot-Library-31-Shots]].
