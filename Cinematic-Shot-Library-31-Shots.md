# The 31-Shot Cinematic Library (`profiles/shots/*.json`)

Don't want to keyframe every shot from scratch? **Skyrim Cinema (`v0.3.0+`)** ships with **31 self-contained cinematic shot presets** across **5 filmmaking categories**, loaded once at startup right inside **Record → Cinematic Shot Library (31 Shots)** (and launchable headlessly via `scripts\run_dev_scenario.bat`).

- **`Load Shot`:** Immediately applies the shot's framing, focal length, aperture, and mode so you can tweak or shoot manually.
- **`Arm Move on Rec`:** Arms the shot's timed keyframe choreography so pressing **`Shift+F6`** automatically animates the camera sweep, lens zoom, or rig cut from `0.0s`!
- **`Edit Keys`:** Loads the preset directly into the [[Keyframe Choreography Studio|Keyframe-Choreography-Studio]] for customization and `custom_*.json` saving.

---

## Live YouTube Proofs from the 31-Shot Library

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://www.youtube.com/watch?v=LQuhxelcmlU">
        <img src="https://img.youtube.com/vi/LQuhxelcmlU/hqdefault.jpg" alt="Shot 15 Hero 360 Orbit — Real-Time Live Mid-Take Lens Pulling" width="100%" />
      </a>
      <h4><a href="https://www.youtube.com/watch?v=LQuhxelcmlU">Shot #15 — <code>360-Deg Hero Orbit</code> (Live Lens Pulls)</a></h4>
      <p><strong>Telemetry:</strong> <code>01:27.02</code>, <code>2,057</code> frames + <code>4,175,520</code> WASAPI audio frames at <strong><code>0</code> dropped frames</strong> — pulling focal lengths (<code>8mm–200mm</code>) and focus live in real time mid-orbit.</p>
    </td>
    <td width="50%" valign="top">
      <a href="https://www.youtube.com/watch?v=demWmtsR2eo">
        <img src="https://img.youtube.com/vi/demWmtsR2eo/hqdefault.jpg" alt="Shot 20 DragonSoul LivePOV — Player POV 1st/3rd Free" width="100%" />
      </a>
      <h4><a href="https://www.youtube.com/watch?v=demWmtsR2eo">Shot #20 — <code>Dragon Soul Live</code> (Player POV Free)</a></h4>
      <p><strong>Telemetry:</strong> <code>00:18.15</code> at <strong><code>0</code> dropped frames</strong> — showcases <code>Player POV (1st/3rd Free)</code> with hidden game HUD on capture while freely toggling native 1st-person and orbiting 3rd-person.</p>
    </td>
  </tr>
</table>

---

## Category 1: Shot Scale (`01` – `08`, EWS to ECU)

Classic film-school framing ladder (`18mm` landscape scale all the way to `135mm` razor-thin detail):

| # | Shot Name | Preset ID | Optics | Framing & Use Case |
|---:|---|---|---|---|
| **01** | Extreme Wide / Establishing | `scale_01_extreme_wide` | `18mm` · `f/8` | Ultra-wide high establishing shot showing full Skyrim terrain and weather. |
| **02** | Wide / Master Shot | `scale_02_wide_master` | `24mm` · `f/5.6` | Classic 24mm master shot placing subject cleanly inside surrounding environment. |
| **03** | Full Shot Head-to-Toe | `scale_03_full_shot` | `35mm` · `f/4` | 35mm cinema prime framing the character full-body head to boots cleanly grounded. |
| **04** | Medium Wide / Cowboy | `scale_04_medium_wide` | `40mm` · `f/3.5` | Mid-thigh Western Cowboy framing ideal for weapons, holsters, and action walk. |
| **05** | Medium Shot Waist-Up | `scale_05_medium_shot` | `50mm` · `f/2.8` | Standard 50mm waist-up natural perspective for dialogue and clean blocking. |
| **06** | Medium Close-Up Chest-Up | `scale_06_medium_closeup` | `65mm` · `f/2.4` | Intimate chest-up portrait balancing emotion and armor detail. |
| **07** | Close-Up Head & Shoulders | `scale_07_closeup` | `85mm` · `f/2` | Classic 85mm portrait lens with shallow `f/2.0` bokeh isolating expression. |
| **08** | Extreme Close-Up Detail | `scale_08_extreme_closeup` | `135mm` · `f/1.4` | Razor-thin `f/1.4` extreme close-up on eyes, helm engraving, or tension. |

---

## Category 2: Camera Moves (`09` – `15`)

Dynamic physical dolly, truck, crane, tilt, and orbital choreography:

| # | Shot Name | Preset ID | Optics & Motion | Description |
|---:|---|---|---|---|
| **09** | Push-In Dolly (Smoothstep) | `move_01_dolly_push_in` | `50mm` · `f/2.8` · `follow` | Controlled forward dolly push-in tightening emotional focus. |
| **10** | Pull-Back Vista Reveal | `move_02_pull_back_reveal` | `50mm` · `f/2.8` · `follow` | Opens close on the Dragonborn then pulls high and wide to reveal Skyrim. |
| **11** | Lateral Truck / Tracking | `move_03_lateral_tracking` | `40mm` · `f/3.5` · `follow` | Smooth sideways profile tracking shot sweeping left-to-right past subject. |
| **12** | Crane / Jib Rise | `move_04_crane_jib_rise` | `32mm` · `f/4` · `follow` | Sweeps upward from low hero ground level to towering crane overlooking terrain. |
| **13** | Low-Angle Hero Tilt-Up | `move_05_low_angle_hero_tilt` | `24mm` · `f/4` · `follow` | Monumental 24mm low angle tilting upward for statuesque presence. |
| **14** | High-Angle Birds-Eye Descent | `move_06_birds_eye_descent` | `24mm` · `f/5.6` · `follow` | Vertical overhead descent dropping straight toward the Dragonborn below. |
| **15** | 360-Deg Hero Orbit | `move_07_hero_360_orbit` | `38mm` · `f/2.8` · `orbit` | Continuous orbital dolly circling the Dragonborn (supports live mid-take lens pulls!). |

---

## Category 3: Lens & Optical Showcase (`16` – `19`)

Signature cinematographer lens tricks driven by keyframed focal length, T-stop, and focus pulls:

| # | Shot Name | Preset ID | Optics | Optical Effect |
|---:|---|---|---|---|
| **16** | Vertigo / Dolly Zoom (Hitchcock) | `lens_01_vertigo_dolly_zoom` | `24mm -> 85mm` · `f/4 -> f/2.8` | Dollies backward (`+260u`) while zooming `24mm -> 85mm` so subject size holds while mountains warp! |
| **17** | Rack Focus Near to Far | `lens_02_rack_focus_near_far` | `85mm` · `f/1.8` | Holds frame steady while pulling razor-sharp focus from foreground to horizon and back. |
| **18** | Crash Zoom Whip-Snap | `lens_03_crash_zoom` | `28mm -> 105mm` · `f/4` | Holds wide calm frame then snaps explosively into a `105mm` tight reaction shot. |
| **19** | Shallow f/1.4 Bokeh Portrait | `lens_04_bokeh_portrait_f14` | `85mm` · `f/1.4` | Creamy `85mm f/1.4` shallow depth-of-field portrait with gentle micro-breathing drift. |

---

## Category 4: Player POV & Special Cameras (`20` – `28`)

| # | Shot Name | Preset ID | Optics & Mode | Special Capability |
|---:|---|---|---|---|
| **20** | Dragon Soul Live (1st/3rd POV Free) | `special_01_dragon_soul_live_pov` | `35mm` · `f/4` · `player_pov_free` | Kirk's signature Dragon Soul mode: scroll out, spin overhead, crane down, tap `F` into 1st-P seamlessly with HUD hidden. |
| **21** | Dragon Soul Crane -> 1st-P Snap | `special_02_dragon_soul_auto_crane_snap` | `32mm` · `f/2.8` · `orbit` | Automated choreo: spins high overhead, cranes down tight, then snaps directly into 1st-Person (`POV Snap`). |
| **22** | 1st-P POV Immersion | `special_03_pov_immersion_35mm` | `35mm` · `f/4` | Locked 1st-Person with 35mm cinema optics, safe synced hands FOV `[55°–95°]`, and hidden HUD. |
| **23** | 1st-P POV Aim / Sight Zoom | `special_04_pov_aim_zoom` | `35mm -> 75mm` · `f/3.5` | Opens at `35mm`, zooms into sharp `75mm` bow/sight target lock, then releases. |
| **24** | 1st-P POV Torchlight Dungeon | `special_05_pov_torchlight_24mm` | `24mm` · `f/2` | Wide `24mm` fast `f/2.0` first-person dungeon walk amplifying depth in tight interiors. |
| **25** | NPC Eye-Line POV (`Actor B`) | `special_06_npc_eyeline_pov` | `50mm` · `f/2.4` · `actor_b_pov` | Places camera inside Actor B's eye-line looking back at the Dragonborn mid-scene. |
| **26** | Dutch Angle Tension (+20° Tilt) | `special_07_dutch_angle_tension` | `32mm` · `f/2.8` | Off-axis tilted horizon tightening from `+15°` to `+24°` for unease or combat dread. |
| **27** | Whip Pan 120-Deg Snap Reveal | `special_08_whip_pan_120` | `35mm` · `f/4` · `whip_pan` | Holds steady, then whips `120°` violently horizontally on `whip_snap` easing to a new beat. |
| **28** | 360-Deg Center Panorama Sweep | `special_09_panorama_360_center` | `24mm` · `f/8` · `panorama_360` | Camera planted dead-center rotating a smooth `360°` across the entire Skyrim horizon. |

---

## Category 5: Multi-Cam Coverage (`29` – `31`)

| # | Shot Name | Preset ID | Optics | Automated Multi-Rig Choreography |
|---:|---|---|---|---|
| **29** | Multi-Cam Dialogue Auto-Cut (A/B) | `multicam_01_dialogue_ab` | `45mm` · `f/2.8` | Automatically alternates between Camera 1 (Two-Shot) and Camera 2 (Actor A Close). |
| **30** | 3-Beat Coverage (Wide -> Med -> Close) | `multicam_02_establishing_to_close` | `24mm` · `f/5.6` | Cuts cleanly from Wide Master (Slot 1) to Medium/Close reaction (Slot 2) with tightened lens. |
| **31** | Action Multi-Rig Dynamic Switch | `multicam_03_action_coverage` | `28mm` · `f/4` | Walk-safe dynamic action sequence jumping across rigs with tightening telephoto finish. |

<details>
<summary><strong>Drill-Down: Launch Any Shot Directly from Command Line (<code>run_dev_scenario.bat</code>)</strong></summary>

```bat
:: List all 31 built-in shot presets
scripts\run_dev_scenario.bat --list

:: Interactive categorized menu
scripts\run_dev_scenario.bat --menu

:: Arm Shot #16 (Vertigo Dolly Zoom) or #20 (Dragon Soul Live) directly
scripts\run_dev_scenario.bat --shot 16
scripts\run_dev_scenario.bat --shot special_01_dragon_soul_live_pov --stress-telemetry tier0_baseline
```

</details>

**Want to build your own custom choreographed moves?** Jump to [[Keyframe Choreography Studio|Keyframe-Choreography-Studio]].
