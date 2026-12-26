# AI Agent Team, Plugins & Settings Guide

OpenElectronics coordinates multi-agent hardware engineering workflows across the **Chief Architect** orchestrator and five specialist agents while keeping project validation, approvals, and local plugins firmly under your control.

[English README](../README.md) · [简体中文指南](AI-AGENT-AND-PLUGINS.zh-CN.md) · [Getting Started](GETTING-STARTED.md) · [Simulation & Analysis](SIMULATION-AND-ANALYSIS.md)

---

## Multi-Agent Engineering Team

OpenElectronics uses a fixed six-role engineering team:

- **Chief Architect** (`architect`): Breaks down user requests into staged plans, manages cross-domain dependencies, maintains the shared session blackboard, and raises clarification questions when design decisions need your input.
- **Five Specialist Roles**:
  - **Schematic** (`schematic`) — Hierarchical circuits, symbols, net connectivity, and ERC queries.
  - **Layout** (`layout`) — PCB component placement, routing, copper zones, and DRC queries.
  - **SPICE** (`spice`) — Simulation participation, model assignment, netlist compilation, and waveforms.
  - **Thermal & EMC** (`analysis`) — PCB Layout Thermal, copper R/L parasitics, EMC geometric screening, and technical documentation exports.
  - **Model CAD** (`cad`) — 3D enclosures, workplane sketches, solid extrusions/Booleans, and STEP export.

Independent read/analysis tasks and non-overlapping write partitions run concurrently while preserving single-queue validation and project undo integrity.

---

## Connecting External Agent Runtimes

OpenElectronics automatically detects locally installed external Agent CLIs under **Settings → Agents**:

- **Supported Providers**: **Codex**, **Claude Code**, **DeepSeek Harness**, **Pi**, and **Antigravity CLI**.
- **Per-Role Configuration**: Under **Agent team** in **Settings → Agents**, adjust **Parallel analysis sub-agents** (`1`–`3`) and optionally override the provider, model, or reasoning effort individually for **Chief Architect** and each of the five specialist roles (`Inherit active agent` by default).
- **Important Boundaries**:
  - Detection confirms whether a CLI binary exists on your machine — it does **not** sign in for you or confirm remote API authentication/quota. Ensure your chosen CLI is signed in through its own setup before sending requests.
  - OpenElectronics never exposes your shell, arbitrary files outside active project scope, or credential stores to external agent providers.

---

## Review Modes, Message Queue, Questions & Annotations

Control how Agent tools modify your project directly from the chat composer:

- **Permission Mode**:
  - **Review changes** *(default)*: Read queries execute immediately, while file writes and design mutations pause as review cards showing exact parameters. Approve via **Apply** / **Reject**, batch per specialist via **Apply group** / **Reject group**, or click **Apply all** when multiple reviews are queued.
  - **Auto-approve**: Supported commands run automatically through the same validated transaction queue without interrupting manual review.
- **Running Message Handling** *(Settings → Workspace → Messages sent while the Agent is running)*: Choose **Queue** (default — queues follow-up messages cleanly until the active turn finishes, with **Edit**, **Send next**, or **Remove** controls) or **Steer** (injects text immediately into an active Codex turn).
- **Interactive Question Cards**: When the Chief Architect needs your decision across options or custom parameters, a non-blocking question card appears directly above the composer without discarding your unsent draft.
- **Visual Canvas Annotations**: Click the **Annotation** toolbar icon in Schematic, Layout, or Model to attach up to **4 screenshots** (by element pick, rectangle marquee, or freehand sketch with notes) directly into the composer tray.
- **Raw KiCad Mode**: Toggle off **Settings → Workspace → OpenElectronics harness** for plain-text chat over manually selected native KiCad files without OpenElectronics design tools.

---

## Managing Plugins

Click **Plugins** in the left rail to inspect and customize OpenElectronics plugins installed on this machine:

- **Built-in Local Features (`15` Atomic Role Units)**: The five built-in features (**SPICE Simulation**, **Layout Thermal**, **PE Layout Skill**, **Layout Parasitics**, and **EMC Analysis**) are partitioned cleanly across the six specialist Agent roles with zero duplicate overlap. Toggle individual units or entire plugins without erasing project files or `.lib` models.
- **Installing Local `.openelectronics-plugin` Packages**: Click **Install plugin from file** to inspect a local version-1 plugin package's publisher, version, and requested permissions (`[]` or `['project.read']`) before confirming installation. Local JavaScript plugins execute inside isolated, network-free read-only QuickJS workers.

---

## Appearance, Language & Updates Settings

Press `Ctrl/Cmd+,` (or click **Settings** in the rail) to open the configuration dialog:

- **Appearance**: Switch UI language immediately between **English** and **简体中文**; select **Light / Dark / System** theme, accent presets or custom colors, **Contrast** (`0`–`100`), local typography families/sizes, and translucent sidebar opacity.
- **Workspace**: Configure Queue/Steer handling, **OpenElectronics harness**, and **Layout shadow suggestions**.
- **Agents**: Re-detect CLIs and customize multi-agent team parallelism and model/effort overrides.
- **Updates**: Choose **Stable** vs opt-in **Beta** update channel, check for new GitHub releases manually, and review third-party notices under **About**.
