# Installation and Releases

Download the desktop installer for your operating system from [GitHub Releases](https://github.com/lbxAOA/OpenElectronics/releases/latest). Every release includes bundled ngspice, Gmsh, Elmer, KiCad 10 libraries, example projects, and SHA-256 checksum files. Verify a downloaded package before opening it.

[English README](../README.md) · [简体中文](../README.zh-CN.md) · [Latest Release](https://github.com/lbxAOA/OpenElectronics/releases/latest) · [All Releases](https://github.com/lbxAOA/OpenElectronics/releases)

## Release Assets & Checksums

| Platform | Package | Checksum File |
| --- | --- | --- |
| **Windows x64** | `OpenElectronics-<version>-x64.exe` and `OpenElectronics-<version>-x64.update.json` | `SHA256SUMS-windows-x64.txt` |
| **macOS arm64** | `OpenElectronics-<version>-arm64.dmg` | `SHA256SUMS-macos-arm64.txt` |
| **Linux x64** | `OpenElectronics-<version>.AppImage` and `openelectronics_<version>_amd64.deb` | `SHA256SUMS-linux-x64.txt` |

`SHA256SUMS-all.txt` covers every installer package in a release.

## Platform Instructions

### Windows x64

1. Download `OpenElectronics-<version>-x64.exe` (do not rename the installer if comparing against `SHA256SUMS-windows-x64.txt`).
2. Run the setup wizard, choose your installation folder, and select **Install**.
3. The `.update.json` descriptor published beside the installer enables automatic in-app update discovery.

### macOS arm64

1. Download `OpenElectronics-<version>-arm64.dmg` and open the disk image.
2. Drag **OpenElectronics** into **Applications** (a writable folder is required for in-app updates).
3. **First-launch security prompt**: Beta macOS builds use an ad hoc signature without Apple notarization. After verifying the SHA-256 checksum, open **System Settings → Privacy & Security** and select **Open Anyway**.

### Linux x64

Requires **Debian 13** or a compatible distribution with **glibc 2.41 or newer** (`linux-arm64` and `musl` are not supported).

- **Debian / `.deb`**:
  ```sh
  sudo apt install ./openelectronics_<version>_amd64.deb
  ```
- **AppImage**:
  ```sh
  chmod +x OpenElectronics-<version>.AppImage
  ./OpenElectronics-<version>.AppImage
  ```
  If FUSE is unavailable, launch with `./OpenElectronics-<version>.AppImage --appimage-extract-and-run`.

## Verify Checksums

Run the matching command in the folder where you saved the installer and checksum file:

- **Windows (PowerShell)**:
  ```powershell
  Get-FileHash .\OpenElectronics-<version>-x64.exe -Algorithm SHA256
  ```
  Compare the output hash with `SHA256SUMS-windows-x64.txt`.
- **macOS**:
  ```sh
  shasum -a 256 -c SHA256SUMS-macos-arm64.txt
  ```
- **Linux**:
  ```sh
  sha256sum -c SHA256SUMS-linux-x64.txt
  ```

## In-App Desktop Updates

Eligible desktop installations automatically check [GitHub Releases](https://github.com/lbxAOA/OpenElectronics/releases) once after the main window loads. When a newer release is available, **Update available** appears above the Agent icon to download, verify SHA-256 integrity, review unsaved work, and relaunch:

- **Windows**: Installed x64 NSIS builds using the default data directory.
- **macOS**: User-owned arm64 builds inside a writable folder such as `/Applications`.
- **Linux AppImage**: Owner-controlled x64 images in a writable directory.
- **Debian**: Installed `amd64` `.deb` packages using a PolicyKit agent (`pkexec`).

## Bundled Resources

Desktop installers bundle **ngspice 47**, **Gmsh 4.15.2**, **Elmer 26.1**, KiCad 10 symbol/footprint libraries, and local example projects. Solver resource archives use separate pinned distribution records and are not standalone installer assets.
