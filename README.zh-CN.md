<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/openelectronics-lockup-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/openelectronics-lockup.svg" />
  <img alt="OpenElectronics" src="assets/openelectronics-lockup.svg" width="312" />
</picture>

### 电气工程工作台 · Electrical Engineering Studio

面向电力电子设计的本地桌面工程工作台 —— 将 Agent 对话与可编辑层次化原理图、手动 PCB 布局、Model CAD 与物理仿真整合于同一本地应用。

[![最新版本](https://img.shields.io/github/v/release/lbxAOA/OpenElectronics?label=Release&color=2ea043)](https://github.com/lbxAOA/OpenElectronics/releases/latest)
![支持平台](https://img.shields.io/badge/Platforms-Windows%20x64%20%7C%20macOS%20arm64%20%7C%20Linux%20x64-blue)
![原生格式](https://img.shields.io/badge/Format-KiCad%2010%20Native-orange)
[![许可证](https://img.shields.io/badge/License-PolyForm%20Noncommercial%201.0.0-lightgrey)](LICENSE)

[English](README.md) · [下载最新版本](https://github.com/lbxAOA/OpenElectronics/releases/latest) · [安装与校验说明](docs/INSTALLATION.md) · [全部历史版本](https://github.com/lbxAOA/OpenElectronics/releases)

</div>

---

## 核心能力

| 模块 | 支持能力 |
| --- | --- |
| **层次化 KiCad 10 原理图** | 支持 1 张顶层 `.kicad_sch` 与最多 32 张关联子页、ERC 规则检查、SPICE 网表导出及原生 `.kicad_pro` / `.kicad_sch` / `.kicad_pcb` 保存。 |
| **手动 PCB 布局与敷铜** | 碰撞检测摆件、推挤/绕行布线与拖拽、启用区域自动重填充、DRC 检查及 Gerber/制造文件导出。 |
| **Model CAD 与 3D 预览** | 参数化外壳与实体建模、草图倒角/圆角与布尔运算、解析 STEP 导出及元件 3D STEP 预览。 |
| **集成仿真与工程分析** | 内置 **ngspice 47**（SPICE 瞬态/交流仿真）、**Gmsh + Elmer**（PCB 稳态热仿真）、铜皮 R/L 寄生参数提取与 EMC 审查工作流。 |
| **多智能体工程协作团队** | 主架构师调度 + 5 个专业角色（`schematic` / `layout` / `spice` / `analysis` / `cad`），支持 Codex、Claude Code、DeepSeek Harness、Pi 与 Antigravity CLI 审查或自动执行。 |
| **本地优先与私有历史** | 原生工程文件完全保存在本地磁盘，附带绑定目标路径的私有 Git 快照历史、PDF 工程报告与中英双语界面。 |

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

[GitHub Releases](https://github.com/lbxAOA/OpenElectronics/releases/latest) 的每次发布均内置 ngspice、Gmsh、Elmer、KiCad 10 器件库与示例工程，并附带 SHA-256 校验文件。已安装的桌面应用会自动检查 `lbxAOA/OpenElectronics` Releases 获取版本更新。

| 平台 | 安装包文件 | 校验文件 |
| --- | --- | --- |
| **Windows x64** | `OpenElectronics-<version>-x64.exe`（及 `.update.json`） | `SHA256SUMS-windows-x64.txt` |
| **macOS arm64** | `OpenElectronics-<version>-arm64.dmg` | `SHA256SUMS-macos-arm64.txt` |
| **Linux x64** | `OpenElectronics-<version>.AppImage` / `openelectronics_<version>_amd64.deb` | `SHA256SUMS-linux-x64.txt` |

平台详细安装步骤、macOS 首次启动安全提示处理、Linux glibc 2.41+ 环境要求与校验命令请参阅[安装与校验说明](docs/INSTALLATION.md)。

> [!NOTE]
> **支持范围与边界说明**
> OpenElectronics 专注于受限范围内的 KiCad 10 原生工程与已文档化的工程工作流，**不宣称**支持通用 KiCad 导入、完整的 KiCad ERC/DRC 对等能力、自动布线、通用机械 CAD 导入或生产资质认证。交付生产前请务必独立核验设计与制造输出文件。

## 许可与声明

OpenElectronics 根据 [PolyForm Noncommercial License 1.0.0](LICENSE) 分发。第三方组件与内置求解器许可声明详见 [NOTICE](NOTICE)。
