# AI 智能体团队、插件与系统设置指南

OpenElectronics 通过 **主架构师（Chief Architect）** 与五个专业子智能体协作推动硬件工程迭代，同时将所有设计校验、修改确认与本地插件权限严格掌握在您的手中。

[简体中文主页](../README.zh-CN.md) · [English Guide](AI-AGENT-AND-PLUGINS.md) · [快速入门与工作区](GETTING-STARTED.zh-CN.md) · [仿真与工程分析指南](SIMULATION-AND-ANALYSIS.zh-CN.md)

---

## 多智能体工程团队架构

OpenElectronics 采用固定的六角色工程分工：

- **主架构师（Chief Architect / `architect`）**：负责拆解设计需求、编排阶段任务依赖、维护跨轮次黑板（Blackboard）契约与结论，并在需要决策时主动发起澄清提问。
- **五大专业角色**：
  - **Schematic**（`schematic`）：负责层次化原理图、符号选型、网络互联与 ERC 查询。
  - **Layout**（`layout`）：负责 PCB 摆件、布线、铜区敷铜与 DRC 检查。
  - **SPICE**（`spice`）：负责仿真参与开关、模型绑定、网表编译与波形分析。
  - **Thermal & EMC**（`analysis`）：负责 PCB 热仿真、铜皮寄生参数提取、EMC 几何审查与技术文档汇总。
  - **Model CAD**（`cad`）：负责 3D 外壳建模、草图拉伸、布尔运算与 STEP 导出。

彼此不冲突的只读分析任务与独立写分区编辑任务可并行执行，而最终的所有设计提交依然统一经过单工程事务队列校验并保留完整撤销历史。

---

## 接入外部 Agent 运行时

打开 **设置 → 智能体（Settings → Agents）** 即可自动扫描本机安装的外部 Agent CLI 工具：

- **支持的外部运行时**：**Codex**、**Claude Code**、**DeepSeek Harness**、**Pi** 与 **Antigravity CLI**。
- **团队并行与分角色模型配置**：在 **Agents → Agent team** 下可调整 **Parallel analysis sub-agents**（`1`–`3`），也可单独为主架构师及五个专业子角色指定不同的供应商、模型或推理深度覆盖（默认继承当前所选智能体）。
- **重要边界说明**：
  - “已检测到 CLI”仅代表本机存在对应命令行程序，**不代表**已完成账号登录或额度有效。请先按对应 CLI 工具的官方指引完成登录后再发起对话。
  - OpenElectronics 不会读取外部供应商凭据文件，也不会向 Agent 开放系统 Shell、工程外任意目录读写或无限制网络工具权限。

---

## 修改审批、消息队列、问答与画布批注

在对话输入框工具栏即可精细控制 Agent 对工程的操作方式：

- **权限模式**：
  - **Review changes** *（默认）*：只读查询类操作自动完成；凡涉及文件写入或电路/PCB/CAD 改动，均生成待审批卡片并支持单条 **Apply / Reject**、按角色分组 **Apply group / Reject group** 或多条串联 **Apply all**。
  - **Auto-approve**：通过同一校验队列自动应用受支持的修改命令，免去逐条弹窗确认。
- **运行中发送新消息策略** *（Settings → Workspace → Messages sent while the Agent is running）*：支持 **Queue**（默认：按顺序排队等待当前轮次完成后发送，可对队列消息进行编辑、提前发送或移除）以及 **Steer**（在使用 Codex 时直接将新指令注入当前运行轮次）。
- **交互式提问面板**：当主架构师需要您拍板器件方案或边界参数时，问题卡片会直接显示在输入框上方，交互过程中不会丢失尚未发送的输入草稿。
- **画布可视化批注（Annotation）**：在 Schematic、Layout 或 Model 视图开启标注工具栏，可通过 **点选对象**、**框选区域** 或 **自由手绘** 附带批注文字，最多将 **4 张**高清局部截图暂存进输入框一同发给 Agent。
- **Raw KiCad 纯净对话模式**：关闭 **Settings → Workspace → OpenElectronics harness** 开关即可切换为仅围绕手动挑选的原生 KiCad 文件进行纯文本对话分析，不触发工作台修改工具。

---

## 插件管理与扩展

点击左侧导航栏的 **Plugins** 图标，即可查看与管理当前设备上的本地插件：

- **内置本地功能模块（15 个专职单元）**：五个内置功能（**SPICE Simulation**、**Layout Thermal**、**PE Layout Skill**、**Layout Parasitics** 与 **EMC Analysis**）按专业边界精细拆分为 15 个互不重叠的独立单元，分别挂载在对应的六个智能体角色下。用户可随时启用/停用单个单元或整套插件，停用后将取消该功能运行中的任务但不会删除任何工程文件与 `.lib` 模型库。
- **安装本地 `.openelectronics-plugin` 插件**：点击 **Install plugin from file**，在审核作者、版本与权限列表（无权限 `[]` 或仅只读 `['project.read']`）并确认后安装。本地 JavaScript 插件运行在无网络、无文件写入权限的隔离 QuickJS 沙盒中，仅提供只读查询能力。

---

## 外观、语言与更新设置

按下 `Ctrl/Cmd+,`（或点击左侧栏底部设置图标）打开 **Settings**：

- **Appearance（外观与语言）**：即时切换 **English / 简体中文** 界面语言；设置 **浅色 / 深色 / 跟随系统**、主题强调色与对比度（`0`–`100`）、本地界面/正文/代码字体字号及侧栏透明效果。
- **Workspace（工作区）**：设置运行中消息排队方式（Queue / Steer）、**OpenElectronics harness** 模式开关与 **Layout shadow suggestions**。
- **Agents（智能体）**：重新扫描检测本机 CLI，调整并发度与各角色模型覆写。
- **Updates（更新与声明）**：切换 **Stable** 与需主动开启的 **Beta** 发布通道、手动检查并安装版本更新，以及在 **About** 中查看第三方开源许可声明。
