# OpenElectronics

**电气工程工作台**，面向电力电子设计。OpenElectronics 将 Agent 对话与可编辑原理图、手动 PCB 布局、Model CAD 和有文档说明的电气仿真整合到本地桌面应用中。

[English](README.md) · [安装说明](docs/INSTALLATION.md) · [最新版本](https://github.com/lbxAOA/OpenElectronics/releases/latest)

## 下载

在 [GitHub Releases](https://github.com/lbxAOA/OpenElectronics/releases/latest) 下载适用于 Windows x64、macOS arm64 或 Linux x64 的桌面安装包。每次发布均附带 SHA-256 校验文件，并内置 ngspice、Gmsh 与 Elmer 资源。

平台安装步骤、安装包清单与校验方法见[安装说明](docs/INSTALLATION.md)。

## 支持的工作流与范围

- 在本地打开并保存受支持范围内的 KiCad 10 原生工程，支持多页层次化原理图（1 张顶层 `.kicad_sch` 与最多 32 张关联 `.kicad_sch` 子页）及相关工程文件。
- 在 Agent 对话旁编辑元件属性、连线与设计数据。
- 进行手动 PCB 布局、布线和敷铜填充，并为受支持工程元件创建 Model CAD 几何。
- 使用内置资源运行有文档说明的 SPICE、热分析与 EMC 分析工作流。

OpenElectronics 不宣称支持通用 KiCad 导入、完整的 KiCad ERC/DRC 对等能力、自动布线、通用机械 CAD 导入或生产资质认证。请在使用前核验设计与制造输出文件。

## 许可

OpenElectronics 根据 [PolyForm Noncommercial License 1.0.0](LICENSE) 分发。第三方声明见 [NOTICE](NOTICE)。
