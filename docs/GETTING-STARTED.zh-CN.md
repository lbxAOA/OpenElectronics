# 快速入门与工作区指南

OpenElectronics 将 **Agent 协作**（左侧对话或 **Office** 全流程视图）与 **可编辑的电力电子设计画布**（右侧工程视图）整合在同一个本地桌面应用中，并将工程以标准原生 **KiCad 10** 格式直接保存在您的磁盘上。

[简体中文主页](../README.zh-CN.md) · [English Guide](GETTING-STARTED.md) · [安装与版本更新](INSTALLATION.zh-CN.md) · [原理图、PCB 与三维建模](SCHEMATIC-AND-PCB.zh-CN.md)

---

## 主页（Home）与工程管理

启动 OpenElectronics 后即可进入主页工作台：

- **左侧导航栏（Rail）**：包含 **主页（Home）**、**新建工程**、**打开工程**、**插件（Plugins）**、已打开工程列表（最多同时保持 **12 个工程**）及其附属会话圆点、可用更新提醒按钮 **Update available**、**Agent** 与 **设置（Settings）**。
- **工程文件夹与示例目录（中间抽屉）**：管理当前打开的工程、**最近工程（Recent）**（默认置顶固定 **EMC Flyback**，可随时右键取消固定）、**社区导入（Community import）** 以及 9 个内置电源示例工程：
  - `emc-flyback` — EMC Flyback（默认置顶示例）
  - `lm2596-to220-5-buck` — LM2596 降压（Buck）
  - `tps61046-bga6-boost` — TPS61046 升压（Boost）
  - `lm2735-msop8-sepic` — LM2735 SEPIC
  - `lm25017-wson8-flybuck` — LM25017 Fly-Buck
  - `lm5001-soic8-boost` — LM5001 升压（Boost）
  - `lm27761-wson8-pump` — LM27761 电荷泵（Charge Pump）
  - `lmr12010-sot236-buck` — LMR12010 降压（Buck）
  - `lmr70503-bga8-buckboost` — LMR70503 升降压（Buck-Boost）
  - `lm2598-to220-7-buck` — LM2598 降压（Buck）
- **需求输入框（Prompt Composer）**：输入硬件设计需求并发送后，会直接以 **Office** 模式开启多智能体自动化设计流程；点击 **Start project** 则可新建空白工程（`Untitled project`）并保留您的需求草稿以便手动发起。

在左侧导航栏右键任意工程文件夹，可执行 **新建会话（New session）**、**置顶/取消置顶（Pin/Unpin）**、**重命名（Rename）**、**保存（Save）**、**另存为（Save as）**、**在文件管理器中显示（Explorer）** 以及 **关闭（Close）**。工程旁的圆点表示存在未保存的原生理工更改或普通文本草稿。

---

## Office 模式与 Engineering 模式

每个工程都支持通过顶部栏的 **Office | Engineering** 切换两种视图：

### Office 模式（提交需求后的默认视图）

**Office** 以全宽画布展示 **5 阶段 × 6 角色闭环硬件研发矩阵**：

- **顶层进度条（`P1`–`P5`）**：展示各阶段完成进度，并提供 **Continue design** / **Stop** 按钮以继续或暂停后台多智能体编排。
- **角色泳道与闭环数据流**：覆盖 **主架构师（Chief Architect）**、**原理图（Schematic）**、**SPICE 实验室（SPICE Lab）**、**热分析与 EMC（Thermal & EMC）**、**PCB 布局（PCB Layout）** 与 **Model CAD**，清晰呈现并行任务卡片与 4 条闭环反馈链路。
- **快速跳转编辑器**：双击任意阶段卡片即可直接跳转到对应的工程编辑器。
- **技术文档中心**：点击模式栏最右侧的文档图标，打开支持检索的弹窗，实时查看从当前已接受工程数据生成的 **Technical documentation（技术文档）**、**Current parameters（当前参数）** 与多方案 **Proposal（方案建议）**，并支持一键导出 **PDF**。

### Engineering 模式

切换到 **Engineering** 即可使用完整的专业编辑器与左侧 Agent 对话界面：

- **左侧 Agent 对话区**：可通过 **Toggle sidebar** 折叠/展开；支持提问、附加截图批注、审查/自动执行工具修改，以及查看主架构师任务分配与黑板看板。
- **四大专业编辑器**：通过画布上方标签栏切换 **Schematic**（原理图）、**Layout**（PCB 布局）、**Model**（三维建模）与 **Source**（原生源码）。
- **右上角工程操作**：包含 **Draw component**（绘制自定义器件）、**List**（清单）、**Git**（私有版本历史）、**Rules**（规则配置）以及 **Toggle right sidebar**（展开/隐藏 **Properties**、**Visualization**、**Selection** 与分析侧栏）。
- **自动校验保护**：离开 **Source** 视图前会自动校验所有待应用修改，避免写入无效语法。

---

## KiCad 10 原生工程文件与源码视图

OpenElectronics 直接原生读写 KiCad 10 工程文件 —— **无需本机安装 KiCad**：

- **支持的原生文件**：`.kicad_pro`（工程设置与 Model CAD 数据）、1 张顶层 `.kicad_sch` 与最多 **32 张**关联 `.kicad_sch` 层次化子页、可选 `.kicad_pcb` 单板文件、`.kicad_dru` 设计规则、符号/封装库表，以及 `models/`、`footprints/`、`symbols/`、`datasheets/` 下的工程支持文件。
- **打开工程**：通过 **File → Open project**（`Ctrl/Cmd+O`）选择 `.kicad_pro` 或 `.kicad_pcb`。仅打开 `.kicad_pcb` 时不会自动创建工程文件，首次保存时再指定 `.kicad_pro` 位置。
- **原生字节保留保存**：**Save**（`Ctrl/Cmd+S`）与 **Save as** 会以原子方式保存完整有效文件集，同时保留未改动部分的 KiCad 原生字节与元数据；关闭工程或退出应用时会对全部未保存更改与源码草稿进行安全确认。
- **Source 源码编辑器**：在文件树中查看工程目录，使用内置语法高亮编辑器直接编辑原生 KiCad 文件及普通工程文本（如 `.scad`），或使用内置 **PDF** 阅读器查阅工程目录中的器件手册（Datasheet PDF）。原生源码修改会通过 **Apply** / **Discard changes** 作为单个可撤销事务整体提交。

---

## 私有本地版本历史（Git）

OpenElectronics 在应用专属的私有本地 Git 仓库中管理版本快照，不会污染您的 KiCad 原生文件（需本机单独安装 **Git**）：

1. 先保存工程（内置示例默认包含初始基准版本）。
2. 点击顶部工具栏中的 **Git** 打开版本历史独立窗口。
3. 输入提交说明并点击 **Commit**（或 `Ctrl+Enter`），即可为当前已验证的完整工程创建快照（不会覆盖磁盘上尚未保存的修改）。
4. 可在 **Worktree** 与任意历史版本之间并排可视化对比：**Schematic**（高亮新增/删除/改动对象）、**Layout**（对比前后铜皮与封装）、**Model**（3D 视图对比）与 **Source**（源码差异对比）。
5. 可还原单个文件或点击 **Restore version** 将整个工程回滚到选定版本（生成一条完整撤销记录，确认无误后再执行 **Save** 写入磁盘）。

---

## 导出设计、技术报告与制板生产文件

通过 **File → Export** 导出所需文件（导出前若存在待应用的 Source 草稿会先完成校验并应用，同时保留当前的保存状态与基线）：

- **原理图输出**：原理图网表（`XML`）。
- **PCB 制板输出** *（需工程关联有 `.kicad_pcb`）*：板框轮廓（`DXF`）、**Gerber** 制造文件、**Excellon** 钻孔文件、钢网 Gerber（**Stencil Gerbers**）、**JLCPCB** 制板包、物料清单（**BOM**）与贴片坐标（**CPL**）。
- **Model CAD 输出**：在 **Model** 视图导出解析 **STEP** 实体文件；当存在 CAD 实体时，**File → Export** 还支持导出 **OpenSCAD** 模型。
- **图像与文档报告**：在 Schematic / Layout / Model 空白画布右键选择 **Export image**（`PNG`）；在热仿真导出温度图 PNG；或在 **Technical documentation** 弹窗中导出 **PDF** 技术文档。

> [!IMPORTANT]
> 发送给 PCB 制板厂或 SMT 贴片厂前，请务必独立检查所有导出的 Gerber、Excellon、BOM、CPL 及 STEP 文件。
