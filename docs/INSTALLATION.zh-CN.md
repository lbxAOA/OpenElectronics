# 安装与版本更新

请前往 [GitHub Releases](https://github.com/lbxAOA/OpenElectronics/releases/latest) 下载对应操作系统的桌面安装包。每次发布的安装包均已内置 ngspice 47、Gmsh 4.15.2、Elmer 26.1、KiCad 10 符号库与封装库、入门 3D 模型及示例工程，并随附 SHA-256 校验文件。安装或打开软件包前，请务必核对校验和。

[简体中文主页](../README.zh-CN.md) · [English Guide](INSTALLATION.md) · [快速入门与工作区](GETTING-STARTED.zh-CN.md) · [下载最新版本](https://github.com/lbxAOA/OpenElectronics/releases/latest) · [全部版本](https://github.com/lbxAOA/OpenElectronics/releases)

## 支持的系统与发布文件

OpenElectronics 为以下桌面平台提供原生安装包：

| 平台 | 安装包文件 | 校验文件 | 系统要求 |
| --- | --- | --- | --- |
| **Windows x64** | `OpenElectronics-<version>-x64.exe` 与 `OpenElectronics-<version>-x64.update.json` | `SHA256SUMS-windows-x64.txt` | Windows x64 |
| **macOS arm64** | `OpenElectronics-<version>-arm64.dmg` | `SHA256SUMS-macos-arm64.txt` | Apple Silicon macOS |
| **Linux x64** | `OpenElectronics-<version>.AppImage` 与 `openelectronics_<version>_amd64.deb` | `SHA256SUMS-linux-x64.txt` | Debian 13 或 glibc 2.41+ 兼容的 Linux x64 发行版（不支持 `linux-arm64` 与 `musl`） |

`SHA256SUMS-all.txt` 包含该次发布中所有平台安装包的完整哈希值。

## 分平台安装步骤

### Windows x64

1. 下载 `OpenElectronics-<version>-x64.exe`（在对比 `SHA256SUMS-windows-x64.txt` 之前请勿重命名安装包）。
2. 运行安装向导，选择安装目录并点击 **Install**。全新安装面向当前用户账户，完成页提供 **Launch OpenElectronics** 启动选项。
3. 与安装包一同发布的 `.update.json` 描述文件用于支持使用默认数据目录的 Windows 安装版自动检查与校验更新。

### macOS arm64

1. 下载 `OpenElectronics-<version>-arm64.dmg` 并双击挂载磁盘镜像。
2. 将 **OpenElectronics** 拖拽到 **Applications（应用程序）** 目录（应用内自动更新需要所在目录具有用户写入权限）。
3. **首次启动安全提示**：macOS Beta 构建采用临时（ad hoc）签名，未包含 Apple Developer ID 公证。请先核对发布的 SHA-256 校验和，随后前往 **系统设置 → 隐私与安全性** 点击 **仍要打开（Open Anyway）**。若系统提示应用“已损坏”，请勿强行绕过，请记录版本与校验和并反馈问题。参考 [Apple 首次打开应用说明](https://support.apple.com/102445)。

### Linux x64

需要 **Debian 13** 或具备 **glibc 2.41 及以上**、X11 或 Wayland 桌面环境，且 3D 视图需要 WebGL 2 支持。

- **Debian / `.deb` 安装**（在下载目录执行安装，之后可通过系统菜单启动 **OpenElectronics** 或直接运行 `openelectronics`）：
  ```sh
  sudo apt install ./openelectronics_<version>_amd64.deb
  ```
- **AppImage 运行**：
  ```sh
  chmod +x OpenElectronics-<version>.AppImage
  ./OpenElectronics-<version>.AppImage
  ```
  如当前环境未启用 FUSE，可使用以下参数解压运行：
  ```sh
  ./OpenElectronics-<version>.AppImage --appimage-extract-and-run
  ```

## 校验安装包完整性

在存放安装包与校验文件的目录下运行对应命令：

- **Windows (PowerShell)**：
  ```powershell
  Get-FileHash .\OpenElectronics-<version>-x64.exe -Algorithm SHA256
  ```
  将输出的 SHA-256 值与 `SHA256SUMS-windows-x64.txt` 中的内容逐位核对。
- **macOS**：
  ```sh
  shasum -a 256 -c SHA256SUMS-macos-arm64.txt
  ```
- **Linux**：
  ```sh
  sha256sum -c SHA256SUMS-linux-x64.txt
  ```

## 应用内自动更新

符合条件的桌面版在主窗口加载完成后会自动检查一次 [GitHub Releases](https://github.com/lbxAOA/OpenElectronics/releases)（离线或后台检查失败会静默跳过）：

- **更新通道切换**：打开 **设置 → 更新（Settings → Updates）**，可在 **Stable**（公开正式版 `lbxAOA/OpenElectronics`）与需主动开启的 **Beta** 通道之间切换，也可手动检查、下载并重启更新。
- **左侧栏更新提醒**：检测到新版本后，左侧栏 Agent 图标上方会出现 **Update available** 下载按钮（设置图标也会显示提示圆点）。点击后将自动下载并校验 SHA-256；校验完成后会提示确认所有未保存的工程修改，确认后自动重启进入新版本。若在保存确认阶段取消，已下载的安装包仍可在本会话内稍后重试安装。
- **支持应用内更新的安装形态**：
  - **Windows**：使用默认 OpenElectronics 数据目录安装的 x64 NSIS 版本。
  - **macOS**：位于 `/Applications` 或其他当前用户可写入目录中的 arm64 应用。
  - **Linux AppImage**：位于当前用户可写入目录、归属当前用户的 x64 镜像。
  - **Debian**：已安装的 `amd64` `.deb` 软件包（通过图形化 PolicyKit 权限提示 `pkexec` 完成升级）。

## 内置资源与完整 3D STEP 模型库

桌面安装包已默认内置 **ngspice 47**、**Gmsh 4.15.2**、**Elmer 26.1**、KiCad 10 符号与封装库、基础 3D STEP 模型（`Resistor_SMD:R_0805_2012Metric`、`Capacitor_SMD:C_0805_2012Metric`、`Package_TO_SOT_SMD:SOT-23`）以及内置电源示例工程。

### 可选：添加完整官方 KiCad 10.0.0 3D STEP 模型库

如需在离线状态下为全部标准 KiCad 封装完整显示 3D 模型预览，可按以下方式手动补充官方 3D 模型包：

1. 前往 [官方 KiCad 3D 模型仓库](https://gitlab.com/kicad/libraries/kicad-packages3D/-/tree/10.0.0) 下载标定版本的 **10.0.0** 源码压缩包并解压。
2. 将解压目录中的全部 `*.3dshapes` 文件夹以及 `LICENSE.md` 原样复制到 OpenElectronics 的库模型目录中（保留文件夹名称与相对路径，例如末尾路径为 `library-models/10.0.0/Package_SO.3dshapes/SOIC-8_3.9x4.9mm_P1.27mm.step`）：

| 平台 | 模型库存放目录 |
| --- | --- |
| **Windows** | `%APPDATA%/OpenElectronics/library-models/10.0.0/` |
| **macOS** | `~/Library/Application Support/OpenElectronics/library-models/10.0.0/` |
| **Linux** | `$XDG_CONFIG_HOME/OpenElectronics/library-models/10.0.0/`（默认 `~/.config/OpenElectronics/library-models/10.0.0/`） |

3. 如果您通过环境变量 `OPENELECTRONICS_DATA_DIR` 指定了自定义应用数据目录，请将文件放置在该目录下的 `library-models/10.0.0/` 中。完成后重新打开器件预览或 Model 视图即可离线加载完整 3D 模型。
