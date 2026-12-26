<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/openelectronics-lockup-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/openelectronics-lockup.svg" />
  <img alt="OpenElectronics" src="assets/openelectronics-lockup.svg" width="260" />
</picture>

### Electrical Engineering Studio

Local desktop workbench for power-electronics design — combining an Agent conversation with editable hierarchical schematics, manual PCB layout, Model CAD, and documented physics simulation.

[![Latest Release](https://img.shields.io/github/v/release/lbxAOA/OpenElectronics?label=Release&color=2ea043)](https://github.com/lbxAOA/OpenElectronics/releases/latest)
![Platforms](https://img.shields.io/badge/Platforms-Windows%20x64%20%7C%20macOS%20arm64%20%7C%20Linux%20x64-blue)
![Format](https://img.shields.io/badge/Format-KiCad%2010%20Native-orange)
[![License](https://img.shields.io/badge/License-PolyForm%20Noncommercial%201.0.0-lightgrey)](LICENSE)

[简体中文](README.zh-CN.md) · [Download Latest](https://github.com/lbxAOA/OpenElectronics/releases/latest) · [Installation & Checksums](docs/INSTALLATION.md) · [All Releases](https://github.com/lbxAOA/OpenElectronics/releases)

</div>

---

## Key Capabilities

| Area | Capabilities |
| --- | --- |
| **Hierarchical KiCad 10 Schematics** | One root `.kicad_sch` plus up to 32 linked sub-sheets, ERC checks, SPICE netlist export, and native `.kicad_pro` / `.kicad_sch` / `.kicad_pcb` persistence. |
| **Manual PCB Layout & Copper Pour** | Collision-checked placement, interactive routing with push/shove and track drag, dynamic enabled zone refills, DRC checks, and Gerber/manufacturing export. |
| **Model CAD & 3D Previews** | Parametric enclosures and solids, sketch fillets/chamfers/Booleans, analytical STEP export, and component STEP previews. |
| **Integrated Simulation & Analysis** | Bundled **ngspice 47** (SPICE transient/AC), **Gmsh + Elmer** (steady PCB thermal), PCB copper R/L parasitics extraction, and EMC review workflows. |
| **Multi-Agent Engineering Team** | Chief Architect orchestrator + 5 specialist roles (`schematic`, `layout`, `spice`, `analysis`, `cad`) supporting reviewed or automatic edits through Codex, Claude Code, DeepSeek Harness, Pi, and Antigravity CLI. |
| **Local-First & Private History** | Designs stay on your local disk alongside destination-bound private Git snapshots, PDF project reports, and English / Simplified Chinese UI support. |

## Studio Workflow

```mermaid
flowchart LR
    SCH["Hierarchical Schematic (KiCad 10)"] --> PCB["Manual PCB Layout & Zones"]
    SCH --> SPICE["SPICE Simulation (ngspice 47)"]
    PCB --> CAD["Model CAD & STEP"]
    SPICE --> THM["Layout Thermal (Gmsh + Elmer)"]
    PCB --> THM
    PCB --> EMC["Parasitics & EMC Review"]
    AGENT["Chief Architect & Specialist Agents"] <--> SCH
    AGENT <--> PCB
    AGENT <--> SPICE
```

## Download & Install

Every release on [GitHub Releases](https://github.com/lbxAOA/OpenElectronics/releases/latest) includes desktop installers with bundled ngspice, Gmsh, Elmer, KiCad 10 libraries, example projects, and SHA-256 checksum files. Installed builds also check `lbxAOA/OpenElectronics` Releases automatically for newer versions.

| Platform | Installer Package | Verification Checksum |
| --- | --- | --- |
| **Windows x64** | `OpenElectronics-<version>-x64.exe` (plus `.update.json`) | `SHA256SUMS-windows-x64.txt` |
| **macOS arm64** | `OpenElectronics-<version>-arm64.dmg` | `SHA256SUMS-macos-arm64.txt` |
| **Linux x64** | `OpenElectronics-<version>.AppImage` / `openelectronics_<version>_amd64.deb` | `SHA256SUMS-linux-x64.txt` |

See the [Installation & Release Guide](docs/INSTALLATION.md) for step-by-step platform setup, macOS first-launch guidance, Linux glibc 2.41+ requirements, and checksum verification commands.

> [!NOTE]
> **Supported Scope & Boundaries**
> OpenElectronics targets bounded native KiCad 10 projects and documented workflows. It does **not** claim general KiCad project import, complete KiCad ERC/DRC parity, autorouting, general-purpose mechanical CAD import, or production qualification. Always review design and manufacturing outputs before fabrication.

## License & Notices

OpenElectronics is distributed under the [PolyForm Noncommercial License 1.0.0](LICENSE). Third-party software notices and bundled solver attributions are included in [NOTICE](NOTICE).
