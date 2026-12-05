# Keyframe Choreography Studio & DEV Scenario Runner

Introduced in **`v0.4.0` (Phase 4)**, the **Keyframe Choreography Studio** brings multi-keyframe camera animation, focal-length zooms, rack focuses, T-stop pulls, Dutch rolls, and automatic `POV Snap` transitions directly inside **Record** — no external JSON editing required!

---

## 1. Authoring Moves Live in **Record → Keyframe Choreography Studio**

Expand **Keyframe Choreography Studio** right beneath the 31-Shot Library inside **Record** (or click **`Edit Keys`** on any of the 31 presets to start from an existing move):

1. **Frame Keyframe A (`0.0s`):** Fly or block your starting angle (`Shift+F11` or sliders), set your starting prime (`24mm`), aperture (`f/5.6`), focus, and Dutch Roll, then click **`+ Capture Key`**.
2. **Set Next Beat (`Time (s)`):** Move the camera to your destination pose, adjust `Time (s)` (e.g., `6.0s`), change focal length (`85mm`) or focus distance, choose an **Easing** curve, and click **`+ Capture Key`**.
3. **Choose Your Easing Curve:**
   - **`smoothstep`** — Classic organic cinema ease-in / ease-out.
   - **`linear`** — Constant mechanical speed (great for `360°` panoramas or steady dollying).
   - **`ease_in_out`** — Gentle acceleration into a sweeping arrival (`Vertigo Dolly Zoom`).
   - **`whip_snap`** — Explosive high-velocity snap transition (`Whip Pan 120°`, `Crash Zoom`).
   - **`hold`** — Locks previous keyframe values cleanly until the exact timestamp of the next key (`Multi-Cam Auto-Cut`).
4. **Optional `POV Snap` & Rig Switching:** Toggle `POV Snap` on a keyframe to snap straight into native 1st-Person on cue (as in `#21 Dragon Soul Crane -> 1st-P Snap`), or specify `switch_rig_index` to cut between blocked camera slots `[1]–[4]`.
5. **Audition Without Rolling (`Live Scrub Preview`):** Drag the scrub timeline to watch your camera and optics glide smoothly between keyframes in real time inside Skyrim!
6. **Shoot & Save (`Arm on Rec` / `Save to Library`):**
   - Click **`Arm on Rec`** so your choreography fires automatically the instant you press **`Shift+F6`**.
   - Click **`Save to Library`** to atomically write a reusable `profiles\shots\custom_<slug>.json` preset right into your Shot Library!

---

## 2. Programmatic DEV Scenario Runner & Test 5 Showcase

For automated repeatable shoots, benchmarks, and multi-tier stress telemetry, **`scripts\run_dev_scenario.bat`** arms a JSON scenario (`most_recent` save autoload, timed keyframes, auto-timeline queueing, and Lower-Third broadcast slate) and logs `1 Hz` DXGI VRAM / `Present` telemetry.

<p align="center">
  <a href="https://www.youtube.com/watch?v=Myz2Mf8AqK0">
    <img src="https://img.youtube.com/vi/Myz2Mf8AqK0/hqdefault.jpg" alt="Test 5 — DevTest01_ZoomRackFocus Programmatic DEV Scenario Showcase" width="80%" />
  </a>
</p>

**[Watch Test 5 (`DevTest01_ZoomRackFocus`) on YouTube](https://www.youtube.com/watch?v=Myz2Mf8AqK0)** — Verified live via `.\scripts\run_dev_scenario.bat --stress-telemetry tier0_baseline`: auto-loaded the latest Skyrim save, executed smoothstep `24mm -> 50mm -> 85mm -> 35mm` zoom + rack focus + T-stop (`f/5.6 -> f/1.8 -> f/4.0`) mid-walk, and exported `1080p30 + 48 kHz AAC` with Lower-Third broadcast slate!

<details>
<summary><strong>Drill-Down: Annotated JSON Keyframe Schema (Actual <code>lens_01_vertigo_dolly_zoom.json</code> &amp; <code>demo_01</code>)</strong></summary>

Here is the real JSON driving **Shot #16 — Vertigo / Dolly Zoom (`profiles/shots/lens_01_vertigo_dolly_zoom.json`)**:

```json
{
  "id": "lens_01_vertigo_dolly_zoom",
  "category": "lens",
  "name": "16 Vertigo / Dolly Zoom (Hitchcock)",
  "description": "Simultaneously dollies backward while zooming 24mm->85mm to warp background.",
  "rig_anchor": "actor_a",
  "rig_motion": "follow",
  "initial_offset": [0, 130, 124],
  "initial_focal_length_mm": 24,
  "initial_focus_distance": 130,
  "initial_f_stop": 4,
  "hide_game_hud_on_rec": true,
  "lens_fx_enabled": true,
  "lower_third_text": "VERTIGO DOLLY ZOOM",
  "lower_third_subtitle": "HITCHCOCK CONTRA-ZOOM | 24MM TO 85MM",
  "keyframes": [
    {
      "time_sec": 0,
      "offset_delta": [0, 0, 0],
      "rotation_delta_deg": [0, 0, 0],
      "focal_length_mm": 24,
      "focus_distance": 130,
      "f_stop": 4,
      "switch_rig_index": -1,
      "easing": "ease_in_out"
    },
    {
      "time_sec": 8,
      "offset_delta": [0, 260, 4],
      "rotation_delta_deg": [0, 0, 0],
      "focal_length_mm": 85,
      "focus_distance": 390,
      "f_stop": 2.8,
      "switch_rig_index": -1,
      "easing": "ease_in_out"
    }
  ]
}
```

And from `scripts/dev_scenarios/demo_01_tracking_zoom_rackfocus.json` (used in Test 5), `keyframes` steps cleanly across `0.0s` (`24mm f/5.6`), `15.0s` (`50mm f/2.8`), `30.0s` (`85mm f/1.8`), and `45.0s` (`35mm f/4.0`).

</details>

**Next:** Take your captured takes into the cutting room in [[Embedded Micro NLE & Editing Craft|Embedded-Micro-NLE-and-Editing-Craft]].
