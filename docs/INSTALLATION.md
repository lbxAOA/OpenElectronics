# Installation and Releases

Download the desktop installer for your operating system from [GitHub Releases](https://github.com/lbxAOA/OpenElectronics/releases/latest). Every release bundles ngspice 47, Gmsh 4.15.2, Elmer 26.1, KiCad 10 symbol and footprint libraries, starter 3D models, curated example projects, and SHA-256 checksum files. Verify every downloaded package before opening it.

[English README](../README.md) · [简体中文指南](INSTALLATION.zh-CN.md) · [Getting Started](GETTING-STARTED.md) · [Latest Release](https://github.com/lbxAOA/OpenElectronics/releases/latest) · [All Releases](https://github.com/lbxAOA/OpenElectronics/releases)

## Supported Systems & Release Assets

OpenElectronics provides native desktop installers for:

| Platform | Package | Checksum File | System Requirement |
| --- | --- | --- | --- |
| **Windows x64** | `OpenElectronics-<version>-x64.exe` and `OpenElectronics-<version>-x64.update.json` | `SHA256SUMS-windows-x64.txt` | Windows x64 |
| **macOS arm64** | `OpenElectronics-<version>-arm64.dmg` | `SHA256SUMS-macos-arm64.txt` | Apple Silicon macOS |
| **Linux x64** | `OpenElectronics-<version>.AppImage` and `openelectronics_<version>_amd64.deb` | `SHA256SUMS-linux-x64.txt` | Debian 13 or compatible Linux x64 with glibc 2.41+ (`linux-arm64` and `musl` are unsupported) |

`SHA256SUMS-all.txt` covers every installer package included in a release.

## Platform Instructions

### Windows x64

1. Download `OpenElectronics-<version>-x64.exe` (do not rename the installer before comparing against `SHA256SUMS-windows-x64.txt`).
2. Run the setup wizard, choose your installation folder, and select **Install**. Fresh installations apply to the current user account, and the finish page offers **Launch OpenElectronics**.
3. The `.update.json` descriptor published beside the installer enables automatic in-app update verification for installed Windows builds using the default data directory.

### macOS arm64

1. Download `OpenElectronics-<version>-arm64.dmg` and open the disk image.
2. Drag **OpenElectronics** into **Applications** (a user-writable folder is required for in-app updates).
3. **First-launch security prompt**: Beta macOS builds use an ad hoc signature without Apple Developer ID or notarization. After verifying the published SHA-256 checksum, open **System Settings → Privacy & Security** and select **Open Anyway**. If macOS reports that the application is damaged, do not bypass it — report the installer version and checksum instead. See [Apple’s first-launch guidance](https://support.apple.com/102445).

### Linux x64

Requires **Debian 13** or a compatible Linux x64 desktop environment with **glibc 2.41 or newer**, X11 or Wayland, and WebGL 2 for 3D previews.

- **Debian / `.deb`** (run from your download directory, then launch **OpenElectronics** from the application menu or run `openelectronics`):
  ```sh
  sudo apt install ./openelectronics_<version>_amd64.deb
  ```
- **AppImage**:
  ```sh
  chmod +x OpenElectronics-<version>.AppImage
  ./OpenElectronics-<version>.AppImage
  ```
  If FUSE is unavailable in your environment, launch with:
  ```sh
  ./OpenElectronics-<version>.AppImage --appimage-extract-and-run
  ```

## Verify Checksums

Run the matching command inside the folder containing your downloaded installer and checksum file:

- **Windows (PowerShell)**:
  ```powershell
  Get-FileHash .\OpenElectronics-<version>-x64.exe -Algorithm SHA256
  ```
  Compare the resulting hash against `SHA256SUMS-windows-x64.txt`.
- **macOS**:
  ```sh
  shasum -a 256 -c SHA256SUMS-macos-arm64.txt
  ```
- **Linux**:
  ```sh
  sha256sum -c SHA256SUMS-linux-x64.txt
  ```

## In-App Desktop Updates

Eligible desktop installations automatically check [GitHub Releases](https://github.com/lbxAOA/OpenElectronics/releases) once after the main window loads (offline or failed background checks fail silently):

- **Release channels**: Open **Settings → Updates** to switch between the **Stable** public release channel (`lbxAOA/OpenElectronics`) and the opt-in **Beta** channel, or click to check, download, verify, and restart manually.
- **Rail indicator**: When a newer release is found, **Update available** appears above the Agent icon (and Settings shows an indicator dot). Selecting it downloads the installer, verifies its SHA-256 checksum, prompts you to review or save unsaved work across open projects, and relaunches into the new version. Cancelling review keeps the staged update ready to apply later in the same session.
- **Platform eligibility**:
  - **Windows**: Installed x64 NSIS builds using the default OpenElectronics data directory.
  - **macOS**: User-owned arm64 builds placed inside `/Applications` or another writable folder.
  - **Linux AppImage**: Owner-controlled x64 images in a writable directory.
  - **Debian**: Installed `amd64` `.deb` packages using a PolicyKit authentication agent (`pkexec`).

## Bundled Resources & Optional Full 3D STEP Library

Desktop installers bundle **ngspice 47**, **Gmsh 4.15.2**, **Elmer 26.1**, KiCad 10 symbol and footprint libraries, starter 3D STEP models (`Resistor_SMD:R_0805_2012Metric`, `Capacitor_SMD:C_0805_2012Metric`, `Package_TO_SOT_SMD:SOT-23`), and the built-in example projects.

### Add the Official KiCad 10.0.0 3D STEP Library (Optional)

For full offline 3D component previews across standard KiCad footprints without downloading individual models:

1. Download the pinned KiCad **10.0.0** source archive from the [official KiCad 3D model repository](https://gitlab.com/kicad/libraries/kicad-packages3D/-/tree/10.0.0) and extract it.
2. Copy all `*.3dshapes` folders and `LICENSE.md` into your OpenElectronics library model directory, keeping folder names and relative paths intact (for example, ending in `library-models/10.0.0/Package_SO.3dshapes/SOIC-8_3.9x4.9mm_P1.27mm.step`):

| Platform | Library Model Directory |
| --- | --- |
| **Windows** | `%APPDATA%/OpenElectronics/library-models/10.0.0/` |
| **macOS** | `~/Library/Application Support/OpenElectronics/library-models/10.0.0/` |
| **Linux** | `$XDG_CONFIG_HOME/OpenElectronics/library-models/10.0.0/` (defaults to `~/.config/OpenElectronics/library-models/10.0.0/`) |

3. If you override the application data location with `OPENELECTRONICS_DATA_DIR`, place the files under `library-models/10.0.0/` inside that custom directory. Reopen a component preview or Model view to load the local STEP files offline.
