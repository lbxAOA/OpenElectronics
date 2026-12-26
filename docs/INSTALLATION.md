# Installation and releases

Download the desktop installer for your operating system from [GitHub Releases](https://github.com/lbxAOA/OpenElectronics/releases/latest). Every release includes SHA-256 checksum files; verify a downloaded package before opening it.

## Release assets

| Platform | Package |
| --- | --- |
| Windows x64 | `OpenElectronics-<version>-x64.exe` and its `.update.json` marker |
| macOS arm64 | `OpenElectronics-<version>-arm64.dmg` |
| Linux x64 | `OpenElectronics-<version>.AppImage` and `openelectronics_<version>_amd64.deb` |

`SHA256SUMS-windows-x64.txt`, `SHA256SUMS-macos-arm64.txt` and `SHA256SUMS-linux-x64.txt` cover each platform, and `SHA256SUMS-all.txt` covers all installers in a release. Solver resource archives use separate pinned distribution records and are bundled inside the desktop installers.

## Windows x64

Run `OpenElectronics-<version>-x64.exe` and follow the setup wizard. The Windows update marker is published beside the installer.

## macOS arm64

Open `OpenElectronics-<version>-arm64.dmg` and drag OpenElectronics to Applications. Review the release notes and checksum if macOS displays a first-launch security prompt.

## Linux x64

On Debian 13 or a compatible glibc 2.41-or-newer system, install the `.deb` package with `sudo apt install ./openelectronics_<version>_amd64.deb`, or launch `OpenElectronics-<version>.AppImage` directly.

Linux arm64 and musl-based distributions are not currently supported.

## Verify checksums

In the directory containing the downloaded installer and checksum file, run `sha256sum -c SHA256SUMS-linux-x64.txt` on Linux, `shasum -a 256 -c SHA256SUMS-macos-arm64.txt` on macOS, or compare the output of `Get-FileHash .\OpenElectronics-<version>-x64.exe -Algorithm SHA256` with the Windows checksum entry.
