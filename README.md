# OpenElectronics

**Electrical Engineering Studio** for power-electronics design. OpenElectronics brings Agent conversation together with editable schematics, manual PCB layout, Model CAD and documented electrical simulation in a local desktop application.

[简体中文](README.zh-CN.md) · [Installation](docs/INSTALLATION.md) · [Latest release](https://github.com/lbxAOA/OpenElectronics/releases/latest)

## Download

Get the desktop installer for Windows x64, macOS arm64 or Linux x64 from [GitHub Releases](https://github.com/lbxAOA/OpenElectronics/releases/latest). Releases include SHA-256 checksum files and bundled ngspice, Gmsh and Elmer resources.

See [Installation](docs/INSTALLATION.md) for platform instructions, package contents and checksum verification.

## Supported workflows and scope

- Open and save bounded KiCad 10 native projects with hierarchical multi-sheet schematics (one root `.kicad_sch` plus up to 32 linked `.kicad_sch` sub-sheets) and supporting project files locally.
- Edit component properties, wiring and design data alongside an Agent conversation.
- Perform manual PCB placement, routing and zone fills, and create Model CAD geometry for supported project components.
- Run documented SPICE, thermal and EMC analyses with the bundled resources.

OpenElectronics does not claim general KiCad import, complete KiCad ERC/DRC parity, autorouting, general-purpose mechanical CAD import or production qualification. Review design and manufacturing outputs before use.

## License

OpenElectronics is distributed under the [PolyForm Noncommercial License 1.0.0](LICENSE). Third-party notices are included in [NOTICE](NOTICE).
