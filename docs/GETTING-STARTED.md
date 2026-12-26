# Getting Started & Workspace Guide

OpenElectronics keeps **Agent collaboration** on the left (or running across phases in **Office** mode) and **editable power-electronics design** on the right, storing projects in standard native **KiCad 10** files on your local drive.

[English README](../README.md) · [简体中文指南](GETTING-STARTED.zh-CN.md) · [Installation](INSTALLATION.md) · [Schematic, PCB & CAD](SCHEMATIC-AND-PCB.md)

---

## Home Screen & Project Management

Launch OpenElectronics to open the Home workspace:

- **Navigation Rail** *(left edge)*: Access **Home**, **New project**, **Open project**, **Plugins**, open project folders (up to **12 projects** open simultaneously) with subordinate session rings, **Update available** (when a desktop update is staged/detected), **Agent**, and **Settings**.
- **Project Folders & Catalog** *(middle drawer)*: Browse open projects, **Recent** projects (**EMC Flyback** is pinned by default alongside your native project history until unpinned), **Community import**, and the curated **Example** catalog:
  - `emc-flyback` — EMC Flyback (Pinned Recent default)
  - `lm2596-to220-5-buck` — LM2596 Buck
  - `tps61046-bga6-boost` — TPS61046 Boost
  - `lm2735-msop8-sepic` — LM2735 SEPIC
  - `lm25017-wson8-flybuck` — LM25017 Fly-Buck
  - `lm5001-soic8-boost` — LM5001 Boost
  - `lm27761-wson8-pump` — LM27761 Charge Pump
  - `lmr12010-sot236-buck` — LMR12010 Buck
  - `lmr70503-bga8-buckboost` — LMR70503 Buck-Boost
  - `lm2598-to220-7-buck` — LM2598 Buck
- **Prompt Composer** *(right surface)*: Enter a design brief to launch a new multi-agent hardware workflow in **Office** mode, or click **Start project** to create an empty schematic/PCB/Model CAD project (`Untitled project`) with your draft brief preserved for manual kickoff.

Right-click a project folder in the rail for **New session**, **Pin/Unpin**, **Rename**, **Save**, **Save as**, **Explorer** (reveal the saved project folder on disk), and **Close**. An indicator dot marks any unsaved native edits or pending file drafts.

---

## Office Mode vs Engineering Mode

Every project provides two integrated views via the top **Office | Engineering** switch:

### Office Mode (Default on Brief Submission)

**Office** presents the project as a full-width **5-phase × 6-role closed-loop hardware workflow matrix**:

- **Progress Bar (`P1`–`P5`)**: Tracks overall phase completion percentage with **Continue design** and **Stop** controls to resume or pause automated orchestration.
- **Role Swimlanes**: Displays parallel task cards, orthogonal data flows, and four closed feedback loops across **Chief Architect**, **Schematic**, **SPICE Lab**, **Thermal & EMC**, **PCB Layout**, and **Model CAD**.
- **Jump to Editor**: Double-click any workflow card to open that engineering view directly.
- **Technical Documentation**: Click the document icon at the far right of the mode bar to open a searchable dialog with live **Technical documentation**, **Current parameters**, and multi-option **Proposal** views generated from accepted project data, with one-click **PDF** export.

### Engineering Mode

Switch to **Engineering** for direct full-width schematic, layout, 3D CAD, and source editing alongside the conversational Agent panel:

- **Left Agent Conversation**: Collapsible via **Toggle sidebar**. Ask questions, attach screenshot annotations, review or auto-approve tool actions, and inspect Chief Architect delegation panels.
- **Four Engineering Modes**: Switch between **Schematic**, **Layout**, **Model**, and **Source** above the drawing canvas.
- **Top Mode Actions**: **Draw component**, **List**, **Git**, **Rules**, and **Toggle right sidebar** (revealing or hiding **Properties**, **Visualization**, **Selection**, and analysis docks).
- **Protected Navigation**: Leaving **Source** automatically validates all pending native file edits before switching views.

---

## Native KiCad 10 Files & Source Editor

OpenElectronics reads and writes native KiCad 10 files directly — **no external KiCad installation is required**:

- **Supported Project Files**: `.kicad_pro` (project settings & Model CAD definitions), one root `.kicad_sch` plus up to **32** linked hierarchical `.kicad_sch` sub-sheets, optional `.kicad_pcb` board artwork/copper, project `.kicad_dru` rules, symbol/footprint tables, and supporting files under `models/`, `footprints/`, `symbols/`, `datasheets/`.
- **Open**: Use **File → Open project** (`Ctrl/Cmd+O`) on a `.kicad_pro` or `.kicad_pcb` file. Standalone PCBs open cleanly without overwriting disk until you assign a `.kicad_pro` path via Save.
- **Byte-Preserving Save**: **Save** (`Ctrl/Cmd+S`) and **Save as** write the complete validated native file set atomically while keeping unchanged KiCad native bytes intact. Opening a project always checks unsaved changes on close or quit so work is never lost silently.
- **Source View**: Inspect and edit the raw KiCad S-expression / JSON files plus ordinary project text files (`.scad`, notes, model sidecars) in a built-in editor with syntax highlighting, line numbers, code folding, and local read-only **PDF** viewing for datasheets inside the project directory. Pending native edits validate cleanly as a single undoable transaction via **Apply** or **Discard changes**.

---

## Private Local Version History (Git)

OpenElectronics manages local version history in private application-managed bare Git repositories without polluting your native KiCad project files (requires **Git** installed on your system):

1. Save your project (built-in examples already have an initial baseline).
2. Click **Git** in the editor mode bar to open the visual Version History window.
3. Enter a summary and press **Commit** (`Ctrl+Enter`) to snapshot the validated project state without overwriting unsaved disk files.
4. Compare **Worktree** or any two snapshots side by side across **Schematic** (highlighted additions, removals, and changes), **Layout** (Before/After copper artwork), **Model** (3D views), and **Source** (highlighted native diffs).
5. Restore a single file or click **Restore version** to roll back the entire project as a single undoable edit (`Save` afterward to write to disk).

---

## Exporting Design, Documentation & Manufacturing Files

Use **File → Export** to generate output files cleanly (pending Source drafts are validated and applied before opening the OS file picker, without altering your saved baseline):

- **Schematic**: Schematic netlist (`XML`).
- **PCB** *(requires a linked board)*: Board outline (`DXF`), **Gerbers**, **Excellon** drill files, **Stencil Gerbers**, **JLCPCB** fabrication outputs, **BOM**, and **CPL** placement files.
- **Model CAD**: Analytical **STEP** export from Model view, plus **OpenSCAD** export under **File → Export** when CAD solids exist.
- **Images & Reports**: Right-click empty canvas space in Schematic, Layout, or Model and choose **Export image** (`PNG`); export **PDF** temperature maps from Layout Thermal; or export structured **PDF** reports from the **Technical documentation** dialog.

> [!IMPORTANT]
> Always inspect generated Gerber, Excellon, BOM, CPL, and STEP outputs independently before sending a design to PCB fabrication or assembly.
