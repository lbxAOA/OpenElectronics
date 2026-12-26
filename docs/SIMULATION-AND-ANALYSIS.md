# Simulation & Engineering Analysis Guide

OpenElectronics bundles four integrated analysis workflows inside the editor toolbars — **SPICE Simulation**, **Layout Thermal**, **Layout Parasitics**, and **EMC Analysis** — without leaving your local native project.

[English README](../README.md) · [简体中文指南](SIMULATION-AND-ANALYSIS.zh-CN.md) · [Schematic, PCB & CAD](SCHEMATIC-AND-PCB.md) · [AI Agent & Plugins](AI-AGENT-AND-PLUGINS.md)

---

## SPICE Simulation (`ngspice 47`)

Click the **SPICE Simulation** icon in the Schematic toolbar to open the simulation dock above the right inspector:

### Setting Up & Running a Transient

1. **Timing**: Configure **Duration** and **Max. time step** with unit selectors (only positive finite values are supported).
2. **Component Participation**: Expand grouped categories (e.g. `R`, `C`, `L`, `D`, `U`) and toggle **Include in SPICE simulation** per component, or click any component reference to center it on the schematic. Excluded parts remain wire anchors without adding electrical stamps (`Connector` symbols default to excluded).
3. **Intrinsic & External SPICE Models** *(Component Properties → **SPICE** tab)*:
   - Supported two-terminal passives can pick intrinsic **ngspice R**, **ngspice C**, or **ngspice L** driven by component **Value**, plus capacitor **Initial voltage (V)** or inductor **Initial current (A)**.
   - Intrinsic voltage sources and pulse current sources support switching waveforms (**DC**, **PULSE**, **SIN**) with clean value translation.
   - Click the library picker button beside **File** to open **Choose SPICE model**: browse a local `.lib` file or search **Texas Instruments** unencrypted PSpice/SPICE packages online by part number, inspect declarations, resolve port mapping if prompted, and **Apply**. Known encrypted packages are labelled **Encrypted** and disabled.
   - *Tip for TI examples*: Desktop installers omit downloadable TI `.lib` libraries; open **Choose SPICE model** on the controller component to fetch its unencrypted library once before running those examples (EMC Flyback already includes its local `.lib` files).
4. **Probe & Run**: Click eligible nets or component terminals on the schematic to probe traces before or after clicking **Run**. Clicking **Stop** preserves any validated partial samples already collected.

### Waveform Viewer & Saved Results

- **Dual Cursors & Plotting**: Use **Cursor A**, toggle **Cursor B**, link cursors to move in sync, zoom regions (`Control/Cmd+Wheel` or drag), pan with right-drag, or click an axis tick to set custom **Min**, **Max**, and **Step** bounds.
- **Persistent Results**: On saved desktop projects, completed SPICE runs persist beside your project under `schematic-spice/` without altering `.kicad_sch` files.

---

## Layout Thermal (`Gmsh 4.15.2` + `Elmer 26.1`)

Click **Layout Thermal** in the Layout toolbar to solve steady-state 3D PCB copper/dielectric heat conduction and convection:

### Prerequisites

- The project must be **saved** on disk (via Save or Save as).
- The PCB must use a supported **two- or four-layer** copper stack.
- Every **enabled** copper zone on the board must already have a **saved fill** (`Fill all zones`).

### Heat Sources & Parameters

- **Heat Resource**:
  - **SPICE** *(default when SPICE Simulation is enabled)*: Imports average dissipative power from the final 20% of a verified completed SPICE transient across supported resistor, diode, switch, and MOSFET drain-to-source paths mapped to PCB footprints.
  - **Manual**: Enter independent power values (`W`, `mW`, or `µW`) per footprint, or click a reference to center it on the board.
- **Mesh & Material Controls**: Adjust **Mesh size** (default `2 mm`), ambient temperature (default `25 °C`), front/back convection (`10 W/(m²·K)`), edge convection (`5 W/(m²·K)`), copper/dielectric thermal conductivity (`400` / `0.3 W/(m·K)`), and copper/plating thickness.
- **Results & Export**: Inspect Front/Back temperature overlays on the canvas, toggle **Probe** to read local node temperatures, review the five hottest components in the upper-left summary card, or click **Export temperature map PNG**. Results save beside your project under `layout-thermal/`.

> [!NOTE]
> **Thermal Scope Boundary**
> Layout Thermal calculates **steady-state PCB temperatures** under uniform isotropic conductivity and convection assumptions. It does **not** model package junction/case temperatures, airflow/CFD, thermal radiation, heatsinks, or transient heating.

---

## Layout Parasitics

Click **Layout Parasitics** in the Layout toolbar to extract copper resistance (`mΩ`) and partial inductance (`nH`):

- **Net Extraction**: Inspects physical copper connectivity and branch junctions across all connected pads for selected nets.
- **Terminal Measurement**: Pick two distinct assigned pads or through-vias on the same net to compute the two-terminal equivalent impedance and shortest path distance.
- **Parameters & Schematic Import**: Configure **Frequency** (starts at `0 Hz`), **Copper thickness**, and **Via plating**. Once calculated, click **Copy SPICE subcircuits** or **Import into Schematic** to drop a boxed virtual `R/L` subcircuit network onto your schematic in one undoable edit.

---

## EMC Analysis

Click **EMC Analysis** in the Layout toolbar for read-only geometric PCB screening (mutually exclusive with Layout Thermal and Layout Parasitics while open):

- **Setup**: Explicitly assign critical net roles (**fast**, **switching**, **sensitive**, **supply**), optional reference nets/layers, decoupling capacitor targets, edge-intended connectors, and editable length/via/clearance budgets (roles are never guessed from net names).
- **Eight Geometric Checks**: Evaluates **Routed length**, **Via count**, **Board edge** clearance, same-layer **Net separation**, **Reference fill** overlap, **Reference vias** proximity, **Decoupling** proximity, and **Connector placement**.
- **Locating, Checklist & Reports**: Click any finding to select and center the exact track, via, pad, or footprint on the board. Record manual checklist items or justified exceptions, and download the complete **HTML/JSON review report**.

> [!NOTE]
> **EMC Screening Boundary**
> EMC Analysis performs **partial geometric screening** only. Zero findings or high geometric confidence do **not** predict emission levels or establish regulatory EMC compliance.
