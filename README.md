<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/openelectronics-lockup-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/openelectronics-lockup.svg" />
  <img alt="OpenElectronics" src="assets/openelectronics-lockup.svg" width="312" />
</picture>

### Electrical Engineering Studio

Local-first desktop workbench for power-electronics design — combining multi-agent engineering collaboration with editable KiCad 10 hierarchical schematics, manual PCB layout, Model CAD, and integrated electrical, thermal, parasitics, and EMC workflows.

[![Latest Release](https://img.shields.io/github/v/release/lbxAOA/OpenElectronics?label=Release&color=2ea043)](https://github.com/lbxAOA/OpenElectronics/releases/latest)
![Platforms](https://img.shields.io/badge/Platforms-Windows%20x64%20%7C%20macOS%20arm64%20%7C%20Linux%20x64-blue)
![Format](https://img.shields.io/badge/Format-KiCad%2010%20Native-orange)
[![License](https://img.shields.io/badge/License-PolyForm%20Noncommercial%201.0.0-lightgrey)](LICENSE)

[简体中文](README.zh-CN.md) · [Download Latest](https://github.com/lbxAOA/OpenElectronics/releases/latest) · [Installation Guide](docs/INSTALLATION.md) · [Getting Started](docs/GETTING-STARTED.md) · [All Releases](https://github.com/lbxAOA/OpenElectronics/releases)

</div>

---

## Documentation

Choose a user guide below to learn how to install, design, simulate, and collaborate inside OpenElectronics:

| Topic | English | 简体中文 |
| --- | --- | --- |
| **Installation, Checksums & Updates** | [Installation and Releases](docs/INSTALLATION.md) | [安装与版本更新](docs/INSTALLATION.zh-CN.md) |
| **Workspace, Native Projects & Export** | [Getting Started](docs/GETTING-STARTED.md) | [快速入门与工作区](docs/GETTING-STARTED.zh-CN.md) |
| **Schematics, PCB Layout & Model CAD** | [Schematic, PCB & CAD Guide](docs/SCHEMATIC-AND-PCB.md) | [原理图、PCB 与三维建模](docs/SCHEMATIC-AND-PCB.zh-CN.md) |
| **SPICE, Thermal, Parasitics & EMC** | [Simulation & Analysis Guide](docs/SIMULATION-AND-ANALYSIS.md) | [仿真与工程分析指南](docs/SIMULATION-AND-ANALYSIS.zh-CN.md) |
| **Multi-Agent Team, Plugins & Settings** | [AI Agent & Plugins Guide](docs/AI-AGENT-AND-PLUGINS.md) | [AI 智能体团队、插件与设置](docs/AI-AGENT-AND-PLUGINS.zh-CN.md) |

## Key Capabilities

| Area | Capabilities |
| --- | --- |
| **Hierarchical KiCad 10 Schematics** | Root `.kicad_sch` plus up to 32 linked sub-sheets, Real / Virtual / All section views, ERC rule checks, SPICE netlist export, and byte-preserving native save. |
| **Manual PCB Layout & Copper Pour** | Collision-checked component placement, push/shove and walk-around routing, track drag, object locking, dynamic enabled copper zone fills, DRC checks, and manufacturing exports. |
| **Model CAD & 3D Previews** | Parametric Box/Cylinder solids, 2D sketches with corner fillets/chamfers and Booleans, extrusion, analytical STEP export, assembly explosion, and progressive path-traced rendering. |
| **Integrated Simulation & Analysis** | Bundled **ngspice 47** transient SPICE, **Gmsh 4.15.2 + Elmer 26.1** steady PCB thermal analysis, copper R/L parasitics extraction, and read-only PCB EMC geometric screening. |
| **Multi-Agent Engineering Team** | Chief Architect orchestrator + 5 specialist roles (`schematic`, `layout`, `spice`, `analysis`, `cad`) supporting **Office** workflow view and **Engineering** chat with Codex, Claude Code, DeepSeek Harness, Pi, and Antigravity CLI. |
| **Local-First Storage & History** | Native KiCad files stay on your disk with private local Git version snapshots, searchable PDF technical documentation export, and instant English / Simplified Chinese UI switching. |

## Studio Workflow

```mermaid
flowchart LR
    SCH["Hierarchical Schematic (KiCad 10)"] --> PCB["Manual PCB Layout & Zones"]
    SCH --> SPICE["SPICE Simulation (ngspice 47)"]
    PCB --> CAD["Model CAD & STEP"]
    SPICE --> THM["Layout Thermal (Gmsh + Elmer)"]
    PCB --> THM
    PCB --> EMC["Parasitics & EMC Screening"]
    AGENT["Chief Architect & Specialist Agents"] <--> SCH
    AGENT <--> PCB
    AGENT <--> SPICE
```

## Download & Install

Every release on [GitHub Releases](https://github.com/lbxAOA/OpenElectronics/releases/latest) includes desktop installers with bundled ngspice 47, Gmsh 4.15.2, Elmer 26.1, KiCad 10 libraries, curated example projects, and SHA-256 verification checksums. Installed builds check this repository automatically for newer releases.

| Platform | Installer Package | Verification Checksum |
| --- | --- | --- |
| **Windows x64** | `OpenElectronics-<version>-x64.exe` (plus `.update.json`) | `SHA256SUMS-windows-x64.txt` |
| **macOS arm64** | `OpenElectronics-<version>-arm64.dmg` | `SHA256SUMS-macos-arm64.txt` |
| **Linux x64** | `OpenElectronics-<version>.AppImage` / `openelectronics_<version>_amd64.deb` | `SHA256SUMS-linux-x64.txt` |

See the [Installation and Releases guide](docs/INSTALLATION.md) for platform instructions, macOS first-launch steps, Linux glibc 2.41+ requirements, checksum verification, and optional full 3D STEP library installation.

> [!NOTE]
> **Supported Scope & Boundaries**
> OpenElectronics targets bounded native KiCad 10 projects and documented workflows. It does **not** claim general KiCad project import, complete KiCad ERC/DRC parity, autorouting, general-purpose mechanical CAD import, thermal junction/package modeling, EMC compliance certification, or production qualification. Always review generated design and CAM files before fabrication.

## Support & License

- **Bug Reports**: Report desktop or workflow issues on [GitHub Issues](https://github.com/lbxAOA/OpenElectronics/issues) with your OS, app version, installation method, and reproduction steps.
- **License**: Distributed under the [PolyForm Noncommercial License 1.0.0](LICENSE). Third-party software notices and bundled solver attributions are included in [NOTICE](NOTICE).
