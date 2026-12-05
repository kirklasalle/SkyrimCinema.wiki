# Themes, Projects & Settings Hub (`v0.4.0`)

In **`v0.4.0`**, **Settings** expanded into a **5-Sub-Tab Pro Production Hub** — keeping your raw takes, finished exports, stills, `.scproj.json` timelines, themes, named window layouts, and hardware diagnostics cleanly organized per film project.

---

## 1. Settings → Project (Production Scaffolder & Recent Projects)

<p align="center">
  <img src="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/screenshots/SkyrimCinema_Director-NLE_UI-UX_Updated_Settings-Project_07.png" alt="Settings — Project Sub-Tab" width="85%" />
</p>

- **Live Production Header:** `Project Name`, `Director`, `Scene Slate`, and `Notes` appear in real time at the top of the Director panel and flow directly into **Export**.
- **`New Project (Create Folders)`:** One click creates an isolated production tree:
  ```text
  Documents\My Games\Skyrim Special Edition\SkyrimCinema\Projects\<ProjectSlug>\
  ├── Takes\
  ├── Exports\
  ├── Screenshots\
  └── Projects\
  ```
- **`Apply Slate -> Lower-Third`:** Pushes your Project Name, Scene Slate, and Director straight into the **Export** tab's Lower-Third Broadcast Studio.
- **Unified 4-Folder Controls:** Pick custom `Takes`, `Exports`, `Screenshots`, or `Project File` paths anytime with Windows **`Browse...`**, **`Default`**, and **`Open`** buttons.
- **6-Slot Recent Projects Tracker:** Displays your last 6 productions; 1-click loading restores both the timeline and that project's folder paths automatically.
- **Storage Budget Watchdog:** Set recording storage caps and minimum disk reserve (`[OK]`, `[LOW STORAGE]`, or `[STORAGE FULL]` automatic partial-take safety before your SSD ever fills).

---

## 2. Settings → Workspace & Theme (6 Studio Themes & 3 Named Slots)

<p align="center">
  <img src="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/screenshots/SkyrimCinema_Director-NLE_UI-UX_Updated_Settings-Workspace-Theme_08.png" alt="Settings — Workspace & Theme Sub-Tab" width="85%" />
</p>

### 6 Live Studio Themes (Switchable Instantly)
| # | Theme Name | Palette Mood |
|---:|---|---|
| **0** | **Cinema Dark Studio *(Default)*** | Obsidian slate + subtle Nordic brass/gold accents + semantic green/red/cyan action buttons |
| **1** | **Original DEV Blue (Classic)** | Classic Dear ImGui dark slate + crisp filled frames |
| **2** | **I. Moth Priest's Codex** | Dark Apocrypha vellum + parchment & crimson seal accents |
| **3** | **II. Mzulft Oculory** | Blackreach basalt + Dwemer tonal brass & teal accents |
| **4** | **III. Solitude Projection** | 35mm projection darkroom charcoal + tungsten amber accents |
| **5** | **IV. Sovngarde Sky-Map** | Midnight High Hrothgar indigo + aurora emerald accents |

### Premiere / Avid Workspace Layouts & Snap-Resize
- **`Save Workspace` / `Restore Workspace` / `Reset Workspace`:** Saves and restores exact window geometry via `[Workspace]` in `SkyrimCinema.ini`.
- **3 Quick Layout Presets:** `Dual-Pane Studio (1260×850)`, `Compact Record Bar (690×850)`, and `Pop-Out Dual Monitors`.
- **3 Named Workspace Slots (`[WorkspaceSlot0..2]`):** Customize and recall **`Director`**, **`Editor`**, and **`Dual Monitor`** setups with one click!
- **Smart Snap-Resize:** Clicking **`Hide Takes >>`** on the Record tab smoothly snaps the studio to a sleek `~680px` compact strip; clicking **`<< Show Takes`** or switching to **Edit (NLE)** restores `~1260px` automatically.

---

## 3. Settings → Workflow (Studio Automation Defaults)

<p align="center">
  <img src="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/screenshots/SkyrimCinema_Director-NLE_UI-UX_Updated_Settings-Workflow_09.png" alt="Settings — Workflow Sub-Tab" width="85%" />
</p>

Persist your preferred defaults in `[Workflow]` inside `SkyrimCinema.ini`:
- **`Auto-Queue Recorded Take to Timeline V1`** & **`Auto-Open Edit (NLE) After Stop`**
- **`Default Hide Game HUD on Rec`** (`RE::UI::ShowMenus`)
- **`Auto-Save Project (.scproj.json) Before Export`**
- **`Default Timeline Snap`** & **`Default Live WASAPI Audio Monitoring`**
- **`Default Still Clip Duration`** (`1.0s – 15.0s`, `4.0s` default) & **`Default Transition Duration`** (`0.10s – 3.00s`)

---

## 4. Settings → Hotkeys & Settings → System & Diagnostics

<p align="center">
  <img src="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/screenshots/SkyrimCinema_Director-NLE_UI-UX_Updated_Settings-Hotkeys_10.png" alt="Settings — Hotkeys Sub-Tab" width="48%" />
  &nbsp;
  <img src="https://raw.githubusercontent.com/kirklasalle/SkyrimCinema/main/documents/screenshots/SkyrimCinema_Director-NLE_UI-UX_Updated_Settings-System-Diagnostics_11.png" alt="Settings — System & Diagnostics Sub-Tab" width="48%" />
</p>

- **Hotkeys:** Live **Scope A `RE::ControlMap` Conflict Studio** (`Function-Key Safe`, `Numpad`, `Rescan ControlMap`, `Auto-Fix`) plus the full **Scope B In-Panel NLE Shortcuts** cheat sheet.
- **System & Diagnostics:** Toggle `Trace Logging (SkyrimCinema.log)`, run **`Run Live Control Check`**, fire **`Force Reset Controls & Camera (Ctrl+Shift+F12)`**, and inspect live **Precision Resource Governor** telemetry (`VRAM Usage / Budget`, `Pressure Tier`, `Present p50/p95/p99`, `Task us`, `Working Set`, and `MFT: HW ASIC vs CPU Fallback`).

**Next:** Full reference for every shortcut and all 28 `scc` commands in [[Controls, Hotkeys & scc Console|Controls-Hotkeys-and-SCC-Commands]].
