# Schematic, PCB Layout & Model CAD Guide

Use **Engineering** mode to edit hierarchical schematics, browse local and online component libraries, lay out copper tracks and filled zones, verify ERC/DRC rules, and design parametric 3D Model CAD assemblies.

[English README](../README.md) · [简体中文指南](SCHEMATIC-AND-PCB.zh-CN.md) · [Getting Started](GETTING-STARTED.md) · [Simulation & Analysis](SIMULATION-AND-ANALYSIS.md)

---

## Hierarchical KiCad 10 Schematics

- **Root & Sub-Sheets**: Work with one root `.kicad_sch` plus up to **32** linked hierarchical `.kicad_sch` sub-sheets. Sheet pins match `hierarchical_label` ports cleanly across sheets, while SPICE netlist export and PCB synchronization flatten the full hierarchy.
- **Real / Virtual / All Section Views**: Use the bottom-right status switcher to toggle between **All**, **Real** (components placed on board with an assigned Footprint), and **Virtual** (simulation sources/loads or unplaced parts without a PCB footprint). Inactive sections dim to 25% so electrical context stays visible without editing accidents; saving and simulation always include the full circuit.
- **Drawing & Editing Tools**:
  - **Select (`V`) & Marquee**: Drag left-to-right to select enclosed items only, or right-to-left to select touched items.
  - **Wire (`W`)**: Orthogonal multi-segment wiring with deliberate junction splits (`Join` vs crossing).
  - **Move (`M`) vs Drag (`G`)**: `M` moves selected symbols/labels cleanly; `G` (connected drag) stretches attached wires and preserves connectivity.
  - **Rotate (`R` / `Shift+R`) & Mirror (`X` / `Y`)**: Rotate or flip components cleanly in place or during placement.
  - **Draw Component Editor**: Click **Draw component** in the top mode row to draw or refine local **Symbols** (`1.27 mm` snap) and **Footprints** (`0.25 mm` snap) with interactive pins, pads, shapes, and instant project preview.

---

## Component, Footprint & 3D Model Browser

Opening **Add** (`A`), or browsing **Footprint** / **Model** in the **Properties** inspector, opens the two-pane catalog browser:

- **Three Catalog Sources**: Switch between offline **KiCad 10** bundled libraries and online **NextPCB** and **JLCPCB** catalogs while preserving per-source search queries and categories.
- **Rich Preview Tabs**: Inspect **Symbol**, **Footprint** (2D), **3D model** (interactive orbit/zoom STEP preview), and built-in **PDF** datasheets (expandable into a full reader window via **Open in window**).
- **Live Pricing**: When browsing components with supplier offers, check live pricing and stock from **LCSC Electronics** or **HQ Online** in the **Price** card.
- **Consistent Sync**: Assigning or clearing a component's **Footprint** in Schematic synchronizes cleanly with the linked PCB inside a single undoable edit while retaining unaffected placements, tracks, nets, and copper zones.

---

## Manual PCB Layout & Copper Zones

Switch to **Layout** to lay out the linked `.kicad_pcb` board on millimeter-accurate layers:

- **Collision-Checked Placement & Drag**: Move and drag footprints with live clearances checked against pads, vias, locked tracks, cutouts, and board rules.
- **Interactive Routing**: Route copper tracks on two- to 32-layer stacks with **push/shove**, **walk-around**, and connected track/corner drag.
- **Copper Zone Fills**: Draw and manage copper pour outlines. Right-click empty canvas space and choose **Fill all zones**, or use the copper fill icon in a zone's Properties panel, to compute fills. Enabled pours refresh automatically after eligible copper edits.
- **Locking & Rules**: Lock individual pads, vias, tracks, or footprints against accidental edits. Use the **Rule** tab inside component or pad **Properties** to add **Keep away** or **Keep close** placement preferences (**Routed** or **Euclidean** distances) and pick target components or pads visually from the canvas.
- **Measure Distance**: Use the ruler tool in the Layout toolbar (or in **Model** view) to inspect exact straight-line distance, signed `ΔX`/`ΔY`/`ΔZ`, and angles without modifying design files.

---

## Electrical & Design Rule Checks (ERC / DRC / Model Checks)

- **Footer Rule Summary & Popup**: The Error / Warning counter at the lower-left corner of Schematic, Source, Layout, and Model opens the compact **Rule** panel.
- **Click-to-Locate**: Click any ERC finding, DRC violation, or missing-3D-model warning row to switch to the originating sheet/board, select the offending object, and highlight it on screen.
- **Project Rules Dialog**: Click **Rules** in the top-right mode row (or **Settings** inside the Rule popup) to configure **Schematic** ERC severities (`Error` / `Warning` / `Off`) and **Layout** DRC severities plus minimum track width, clearance, via diameter/drill, and hole clearance limits. Changes to Layout DRC limits save directly in the native project file.
- **Scope Boundary**: OpenElectronics ERC and DRC cover documented physical connectivity, pin/net checks, and saved copper geometry; they do **not** claim complete KiCad ERC/DRC parity, signal integrity checks, or manufacturing sign-off.

---

## Model CAD & 3D Visualization

Switch to **Model** to inspect the assembled board, component STEP bodies, and mechanical enclosure solids together:

- **3D Primitives & Workplane Sketches**: Insert parametric **Box** and **Cylinder** bodies, or start a **2D Sketch** on an `XY`, `XZ`, or `YZ` offset workplane (draw **Rectangle**, **Circle**, or **Polyline** contours, apply corner **Fillet**/**Chamfer**, combine up to 6 contours via **Union** / **Difference** / **Intersection**, and **Extrude** into 3D solids).
- **Solid Modifications & Board Edits**: Apply solid **Fillet**, **Chamfer**, and **Boolean** operations (`Union`, `Difference`, `Intersection`), override per-body material/opacity/color, or click the PCB body directly to adjust **Board thickness** cleanly.
- **Display, Explosion & Path-Traced Render**:
  - Toggle visibility independently for **CAD solids**, **Components**, **Board body**, **Copper**, **Solder mask**, **Silkscreen**, and the **Reference plane**.
  - Inspect internal stackup and component heights with assembly **Explosion** (`0`–`1,000 mm`, **Vertical** or **Radial** direction).
  - Toggle **Render** under **Visualization → Views** for progressive 3D path-traced lighting, ready for PNG export.
  - Export exact analytical geometry via **STEP** export or **File → Export → OpenSCAD model**.

---

## Common Keyboard Shortcuts

| Context | Shortcut | Action |
| --- | --- | --- |
| **Global / File** | `Ctrl/Cmd+O` / `Ctrl/Cmd+S` | Open project / Save project |
| | `Ctrl/Cmd+Z` | Undo edit |
| | `Ctrl+Y` or `Ctrl/Cmd+Shift+Z` | Redo edit |
| | `Ctrl/Cmd+X` / `C` / `V` / `A` / `F` | Cut / Copy / Paste / Select all / Find |
| | `Ctrl/Cmd+,` | Open **Settings** |
| **Schematic Canvas** | `V` / `H` / `W` / `A` | Select / Pan / Draw Wire / Add Component |
| | `M` / `G` | Move / Connected Drag |
| | `R` / `Shift+R` | Rotate clockwise / counter-clockwise |
| | `X` / `Y` | Mirror horizontally / vertically (during pickup) |
| | `E` / `Delete` | Inspect Properties / Delete selection |
| **Canvas Navigation** | `Space` | Fit drawing / board / 3D scene to view |
| | `Middle` or `Right` drag | Pan canvas (orbit in Model 3D) |
| | `Escape` | Cancel active tool, draft, or measurement |
