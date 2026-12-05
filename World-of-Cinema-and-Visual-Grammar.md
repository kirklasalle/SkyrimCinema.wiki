<p align="center">
  <img src="images/wiki-world-of-cinema-banner.png" alt="The World of Cinema — 35mm Cinema Camera overlooking a Nordic Valley" width="100%" />
</p>

# The World of Cinema & Visual Grammar

> *"Cinema is a matter of what's in the frame and what's out."* — **Martin Scorsese**

Great virtual filmmaking is never about cranking resolution alone — it is about **intention**. When you step onto a soundstage in Whiterun or The Bannered Mare with **Skyrim Cinema**, you inherit more than a century of visual language forged by cinematographers, directors, and editors from silent-era soundstages to modern virtual production volumes.

In single-crew virtual filmmaking, **you wear two hats** as the **Operator-Editor**:
1. **The Camera Operator (*Acquisition*):** Blocking actors and tripods, choosing focal lengths, pulling T-stops and focus racks, and capturing clean plates and stills.
2. **The Editor (*Finishing*):** Sculpting rhythm on the V1/A1 timeline, cutting on action, balancing game ambience and dialogue, and delivering a finished print.

This guide translates timeless **World of Cinema** grammar straight into the dials and buttons of **Skyrim Cinema**.

---

## 1. The Psychology of 35mm Lenses (`8mm` – `200mm`)

<p align="center">
  <img src="images/wiki-lens-optics-chart.png" alt="35mm Full-Frame Prime Lens Chart — 14mm, 35mm, 50mm, 85mm, 200mm Field of View and Depth of Field" width="100%" />
</p>

Before you ever move a camera, choosing a **focal length** decides *how the viewer feels about space and emotion*. Wide lenses **stretch** distance and exaggerate motion; telephoto lenses **compress** mountains right behind a character's shoulders and isolate the smallest twitch of an eye.

| Focal Length | Lens Class | 35mm HFOV | Psychological Feel & Cinema Pedigree | Best Skyrim Scene Recipe |
|---|---|---|---|---|
| **`8mm – 12mm`** | Ultra-Wide / Fisheye | `~132° – 113°` | Towering architecture, claustrophobic distortion, visceral speed *(Terry Gilliam, Yorgos Lanthimos)* | Dragon roar overhead, tight Bleak Falls Barrow tunnels, chaotic 1st-person melee |
| **`14mm – 24mm`** | Wide | `~104° – 74°` | Expansive geography where landscape is a co-star *(John Ford, David Lean, Denis Villeneuve)* | Establishing Hold masters, horseback ridgelines, two-shots showing tavern bustle |
| **`28mm – 35mm`** | Wide-Standard | `~65° – 54°` | Classic **Spielberg** walk-and-talk intimacy — characters breathe naturally inside their world | Companion banter on the road, dynamic combat tracking, `Player POV` torchlight |
| **`40mm – 58mm`** | Standard ("Human Eye") | `~48° – 35°` | Honest, unmanipulated proportion *(Ozu, Kurosawa medium masters)* | Grounded dialogue mediums, calm narrative observation, neutral reaction beats |
| **`65mm – 100mm`** | Portrait / Short Tele | `~31° – 20°` | Flattering compression, intimate isolation, creamy background melt *(Wong Kar-wai, Roger Deakins)* | `85mm` dialogue close-ups, Over-the-Shoulder tension, quiet campfire reflections |
| **`120mm – 200mm`** | Telephoto | `~17° – 10°` | Stacked Z-depth (distant peaks feel inches behind your hero), surveillance tension *(Michael Mann)* | Sniper/hunter eavesdropping, `135mm` eye/helm detail inserts, dramatic mountain silhouettes |

> [!TIP]
> **Cinema Secret — Dolly vs. Zoom:** Moving a `24mm` camera closer (`W`) preserves natural perspective expansion as walls rush past. Standing still and zooming `24mm -> 85mm` (`Shift+Ctrl+Z + Scroll`) flattens space like a telescope. Doing **both in opposite directions** creates Alfred Hitchcock's iconic **Vertigo / Dolly Zoom** (`Shot #16`)!

---

## 2. Aperture (`T-Stops`), Exposure & Focus Pulling

*Skyrim Cinema* models a real **22-stop cinema T-stop ladder (`f/1.4` to `f/16`)** coupled to thin-lens hyperfocal Depth of Field (`Lens FX`):

- **Wide Open (`f/1.4` – `f/2.8`) — "Isolate the Soul":**
  - Floods the sensor with light and melts foreground torches or distant Whiterun spires into soft **bokeh**.
  - Leaves a razor-thin focal plane — pair it with manual **Focus Pull (`Shift+Ctrl+F + Scroll`)** or **Auto-Focus**.
- **Balanced (`f/4.0` – `f/5.6`) — "The Workhorse":**
  - Neutral `1.0×` exposure (`f/4.0`) with crisp facial sharpness across `35mm–65mm` dialogue coverage.
- **Stopped Down (`f/8.0` – `f/16`) — "Deep Focus" (*Orson Welles / Gregg Toland*):**
  - Both the goblet in the foreground and the Jarl on the distant throne stay tack-sharp at once — letting the viewer's eye compose across multiple planes of action without cutting!

### The Emotional Power of the Rack Focus
A **Rack Focus** (`Shot #17`) shifts sharpness from foreground to background (or vice versa) inside a single unbroken shot. Instead of cutting to tell the audience what matters next, you *turn their eyes* from a drawn dagger in the foreground to the unsuspecting guard down the corridor.

---

## 3. Shot Sizes, Angles & Camera Grammar

### The Essential Shot Scale (`Shots #01–#08`)
1. **Extreme Wide / Establishing (`18mm`):** Answers *where* and *when* — weather, Hold geography, time of day.
2. **Wide / Master (`24mm`) & Full Shot (`35mm`):** Shows head-to-boots body language and blocking choreography.
3. **Medium Wide / Cowboy (`40mm`):** Classic Western mid-thigh framing that keeps swords, quivers, and hands readable.
4. **Medium (`50mm`) & Medium Close-Up (`65mm`):** The dialogue workhorse — torso/chest-up where posture meets facial nuance.
5. **Close-Up (`85mm`) & Extreme Close-Up (`135mm`):** Pure emotion, whispered threats, eyes, or tight insert details (a lockpick, soul gem, or emblem).

### Meaningful Camera Angles
- **Eye-Level:** Empathy and equality — the camera stands shoulder-to-shoulder with the character.
- **Low Angle (`Shot #13`):** Looking upward past `24mm` geometry makes a dragon, Jarl, or paladin feel mythic and monumental.
- **High Angle / Bird's-Eye (`Shot #14`):** Looking down diminishes a trapped character or clarifies battlefield tactics.
- **Dutch Angle (`Shot #26`, `[-45°, +45°]` roll):** Tilting the horizon tells the nervous system immediately that reality is off-kilter — madness, ambush dread, Daedric corruption.

---

## 4. The 7 Timeless Rules of Filmmaking (On Set in Skyrim)

### Rule 1: The Coverage Pyramid
```mermaid
flowchart TB
    P1["Apex: Close-Ups &amp; Inserts (85mm–135mm)<br/>Emotional peak &amp; story reveals"] --> P2["Middle: Mediums &amp; Over-the-Shoulder (40mm–65mm)<br/>Conversation rhythm &amp; power shifts"]
    P2 --> P3["Foundation: Wide Master (18mm–24mm)<br/>Establishes geography &amp; actor blocking"]
```
Shoot your **Wide Master** first so the audience owns the room, step into **Medium / OTS** pairs for story beats, and save **Close-Ups** for the moments that actually earn them.

### Rule 2: The 180-Degree Line of Action

<p align="center">
  <img src="images/wiki-blocking-stage-diagram.png" alt="Overhead Cinematographer's 180-Degree Line of Action Blocking Diagram" width="100%" />
</p>

Draw an invisible line connecting two speaking characters (say, Lydia and the Dragonborn). Keep **all** your conversation cameras (`[1]` Master, `[2]` OTS, `[3]` Close-Up) on **one side** of that line:
- Character A always looks **left-to-right**; Character B always answers **right-to-left**.
- Crossing into the forbidden red semicircle flips their eyelines across a cut, making it suddenly look like both characters are staring the same direction into empty air! (Only cross the line deliberately with an unbroken dolly/orbit or neutral straight-on bridge shot.)

### Rule 3: The 30-Degree Rule
When cutting between two shots of the **same** character, change camera angle by at least **`30°`** or change focal length / shot size cleanly (e.g., `35mm` Full -> `85mm` Close-Up). Two nearly identical angles back-to-back read like a technical glitch (**jump cut**).

### Rule 4: Rule of Thirds, Golden Ratio & Look Room
Toggle **`Thirds`** or **`Golden` + `Rot 0/90/180/270`** inside any Skyrim Cinema monitor:
- Anchor eyes along the upper third intersection.
- Always leave **Look Room / Lead Room** in front of a character's gaze or walking path rather than pinning their nose against the frame border.

### Rule 5: Headroom & Safe Guides
Leave `5%–10%` breathing room above helmets inside **`Safe Guides`** so YouTube/Shorts crops or lower-third slates never slice off crowns or antlers.

### Rule 6: Lock It Off (`L`) Before You Roll
Unintentional handheld drift fatigues viewers. Once a framing feels right in **Director's Blocking Mode (`Shift+F11`)**, press **`L`** (`Lock Off`) for a **Tripod** or **Follow** lock before hitting **`Shift+F6`**.

### Rule 7: Cut on Action (*Walter Murch's Rule of Six*)
In **Edit (NLE)**, trim your cuts **mid-motion** — as a character raises a shield, turns toward a doorway, or draws a sword. The human eye bridges a cut effortlessly when physical momentum carries across both shots!

---

## 5. Cinema Glossary Mapped to *Skyrim Cinema*

<details>
<summary><strong>Open Complete Operator-Editor Cinema Glossary (15 Essential Terms)</strong></summary>

| Term | Classic Film Meaning | How It Maps in *Skyrim Cinema* |
|---|---|---|
| **Operator-Editor** | Solo filmmaker shooting acquisition & cutting the final film. | **Record** blocking/capture → **Edit (NLE)** & **Export** tabs. |
| **Acquisition** | Gathering raw camera angles, sound, and reference stills on set. | Recording `.mp4` + `.sctake.json` + `.screplay v2` + WIC `.png` stills. |
| **Coverage** | All angles of a scene (Master, Medium, OTS, Inserts) so cuts always work. | 2 default cameras (`[1]`, `[2]`), expandable to `[1]–[4]` via `+ Add Cam`. |
| **Blocking** | Staging where actors stand and cameras sit before rolling. | **Director's Blocking Mode (`Shift+F11`)** + 3rd-Person Set Observer (`F`). |
| **Lock-Off** | Fixing a camera on a tripod or follow rig so nothing bumps alignment. | **`L`** / **`Lock Off`** (`Tripod World Lock` vs `Follow Lock`). |
| **Slate / Still** | Reference frame for scene ID, title cards, or graphic inserts. | **`Screenshot`** (`screencapture-NNN.png`) → Timeline V1 `4.0s` still clip. |
| **Framing Guides** | Optical reticles inside the viewfinder for balanced composition. | **`Safe`**, **`Thirds`**, **`Golden`** + **`Rot 0/90/180/270`** in all 4 monitors. |
| **Focus Pull (Rack)** | Shifting focus smoothly between near and far planes mid-shot. | **`Shift+Ctrl+F + Scroll`** (or `Focus Pull` slider / keyframes). |
| **Pulling Stops** | Adjusting iris aperture (`f/1.4–f/16`) for light & Depth of Field. | **`Shift+Ctrl+V + Scroll`** (or `f-Stop` slider). |
| **Whip Pan** | High-velocity horizontal swish connecting two framings. | **`whip_pan`** / **`whip_snap`** easing (`Shot #27`). |
| **Dolly Zoom** | Moving physically while zooming the opposite way (*Vertigo* effect). | `W/S` dolly + **`Shift+Ctrl+Z + Scroll`** (or `Shot #16`). |
| **B-Roll** | Cutaway atmosphere/detail shots laid over dialogue or narration. | Secondary rigs (`detail`, `wide`, `low`) or `[IMG]` stills on V1. |
| **Cut on Action** | Cutting mid-gesture so motion hides the edit. | Trim In/Out (`I`/`O`), **`A: Cut & Continue`**, or **`C` Razor**. |
| **Lower-Third** | Broadcast chyron identifying speaker, location, or scene slate. | **Export → Lower-Third Broadcast Studio** (3×3 grid, 4 accent themes). |
| **Deliverable** | Reviewed master video + project archive ready to screen/publish. | Final `.mp4` / `.png` sequence + `.scproj.json` from **Export**. |

</details>

---

**Ready to put cinema craft into your hands?** Continue to [[Blocking & 35mm Lens Optics|Directors-Blocking-and-35mm-Optics]].
