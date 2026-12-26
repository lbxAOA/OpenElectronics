<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/openelectronics-lockup-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/openelectronics-lockup.svg" />
  <img alt="OpenElectronics" src="assets/openelectronics-lockup.svg" width="312" />
</picture>

### 电气工程工作台 · Electrical Engineering Studio

面向电力电子设计的本地优先桌面工程工作台 —— 将多智能体协同设计与可编辑的 KiCad 10 层次化原理图、手动 PCB 布局、Model CAD 以及电气、热力学、寄生参数与 EMC 分析整合于同一应用。

[![最新版本](https://img.shields.io/github/v/release/lbxAOA/OpenElectronics?label=Release&color=2ea043)](https://github.com/lbxAOA/OpenElectronics/releases/latest)
![支持平台](https://img.shields.io/badge/Platforms-Windows%20x64%20%7C%20macOS%20arm64%20%7C%20Linux%20x64-blue)
![原生格式](https://img.shields.io/badge/Format-KiCad%2010%20Native-orange)
[![许可证](https://img.shields.io/badge/License-PolyForm%20Noncommercial%201.0.0-lightgrey)](LICENSE)

[English](README.md) · [下载最新版本](https://github.com/lbxAOA/OpenElectronics/releases/latest) · [安装指南](docs/INSTALLATION.zh-CN.md) · [快速入门](docs/GETTING-STARTED.zh-CN.md) · [全部历史版本](https://github.com/lbxAOA/OpenElectronics/releases)

</div>

---

## 使用文档

按需查阅下方用户指南，快速掌握软件安装、界面模式、电路与 PCB 设计、物理仿真以及 AI 智能体配置：

| 主题 | 简体中文 | English |
| --- | --- | --- |
| **安装、校验与自动更新** | [安装与版本更新](docs/INSTALLATION.zh-CN.md) | [Installation and Releases](docs/INSTALLATION.md) |
| **工作台模式、工程管理与导出** | [快速入门与工作区](docs/GETTING-STARTED.zh-CN.md) | [Getting Started](docs/GETTING-STARTED.md) |
| **原理图、PCB 布局与三维建模** | [原理图、PCB 与三维建模](docs/SCHEMATIC-AND-PCB.zh-CN.md) | [Schematic, PCB & CAD Guide](docs/SCHEMATIC-AND-PCB.md) |
| **SPICE、热仿真、寄生参数与 EMC** | [仿真与工程分析指南](docs/SIMULATION-AND-ANALYSIS.zh-CN.md) | [Simulation & Analysis Guide](docs/SIMULATION-AND-ANALYSIS.md) |
| **多智能体团队、插件与系统设置** | [AI 智能体团队、插件与设置](docs/AI-AGENT-AND-PLUGINS.zh-CN.md) | [AI Agent & Plugins Guide](docs/AI-AGENT-AND-PLUGINS.md) |

## 核心能力

| 模块 | 支持能力 |
| --- | --- |
| **层次化 KiCad 10 原理图** | 支持 1 张顶层 `.kicad_sch` 与最多 32 张关联子页、真实/虚拟/全部元件分区视图、ERC 检查、SPICE 网表导出及原生字节保留保存。 |
| **手动 PCB 布局与敷铜** | 碰撞检测摆件、推挤与绕行布线、走线拖拽、对象锁定、启用区域动态敷铜、DRC 检查及制造文件导出。 |
| **Model CAD 与 3D 预览** | 参数化方盒/圆柱实体、草图圆角/倒角与布尔运算、拉伸建模、解析 STEP 导出、装配爆炸视图与渐进路径追踪渲染。 |
| **集成仿真与工程分析** | 内置 **ngspice 47** 瞬态 SPICE 仿真、**Gmsh 4.15.2 + Elmer 26.1** PCB 稳态热分析、铜皮 R/L 寄生参数提取及只读 PCB EMC 几何审查。 |
| **多智能体工程协作团队** | 主架构师调度 + 5 个专业角色（`schematic` / `layout` / `spice` / `analysis` / `cad`），支持 **Office** 闭环矩阵视图与 **Engineering** 对话工作区，接入 Codex、Claude Code、DeepSeek Harness、Pi 与 Antigravity CLI。 |
| **本地优先与私有历史** | 原生 KiCad 设计文件完全留存在本地磁盘，附带私有 Git 版本快照、可检索并导出 PDF 的技术文档报告与中英双语界面。 |

## 工作流概览

```mermaid
flowchart LR
    SCH["层次化原理图 (KiCad 10)"] --> PCB["手动 PCB 布局与敷铜"]
    SCH --> SPICE["SPICE 电路仿真 (ngspice 47)"]
    PCB --> CAD["Model CAD 与 STEP"]
    SPICE --> THM["PCB 热仿真 (Gmsh + Elmer)"]
    PCB --> THM
    PCB --> EMC["寄生参数提取与 EMC 审查"]
    AGENT["主架构师与专业子智能体"] <--> SCH
    AGENT <--> PCB
    AGENT <--> SPICE
```

## 下载与安装

[GitHub Releases](https://github.com/lbxAOA/OpenElectronics/releases/latest) 的每次发布均内置 ngspice 47、Gmsh 4.15.2、Elmer 26.1、KiCad 10 器件库与示例工程，并附带 SHA-256 校验文件。已安装的桌面应用会在启动后自动检查本仓库的新版本更新。

| 平台 | 安装包文件 | 校验文件 |
| --- | --- | --- |
| **Windows x64** | `OpenElectronics-<version>-x64.exe`（及 `.update.json`） | `SHA256SUMS-windows-x64.txt` |
| **macOS arm64** | `OpenElectronics-<version>-arm64.dmg` | `SHA256SUMS-macos-arm64.txt` |
| **Linux x64** | `OpenElectronics-<version>.AppImage` / `openelectronics_<version>_amd64.deb` | `SHA256SUMS-linux-x64.txt` |

各平台详细安装步骤、macOS 首次启动安全提示处理、Linux glibc 2.41+ 要求、SHA-256 校验命令以及完整 3D STEP 模型库安装方法请参阅[安装与版本更新](docs/INSTALLATION.zh-CN.md)。

> [!NOTE]
> **支持范围与边界说明**
> OpenElectronics 专注于受限范围内的 KiCad 10 原生工程与已文档化的工程工作流，**不宣称**支持通用 KiCad 工程导入、完整的 KiCad ERC/DRC 对等能力、自动布线、通用机械 CAD 导入、元器件结温建模、EMC 合规认证或生产资质认证。交付制板或贴片前，请务必独立复核设计及 CAM 文件。

## 问题反馈与许可证

- **问题反馈**：如在使用桌面版或工程工作流时遇到问题，请在 [GitHub Issues](https://github.com/lbxAOA/OpenElectronics/issues) 提交系统版本、应用版本号、安装方式及复现步骤。
- **许可证**：OpenElectronics 根据 [PolyForm Noncommercial License 1.0.0](LICENSE) 分发。第三方软件与内置求解器许可声明详见 [NOTICE](NOTICE)。
