# Zeru · Official Installers

**English** · [简体中文](README.md)

[![Latest release](https://img.shields.io/github/v/release/kingscodesforyou/zeru-download)](https://github.com/kingscodesforyou/zeru-download/releases)

**Zeru** is a local-first sticky-note app for the desktop: your data stays on your machine, the core features are free forever, and AI capabilities can be unlocked when you want them.

This repository is the public distribution channel for the official installers. The download buttons on the official site point to the Release assets here (the Chinese site's primary channel is the Gitee mirror; this is the fallback), and the auto-update manifests live here too. The repository **hosts installers and update manifests only — no source code**.

> Not sure which file to pick? Just hit **Download** on the website and it will match your system automatically:
> [zeru.cc](https://zeru.cc)

## Direct downloads (latest release)

The links below always point to the newest build — bookmark them or use them in scripts:

| Platform | Package | Direct link |
| --- | --- | --- |
| Windows 10/11 (x64) | Installer `.exe` (recommended) | [Zeru-Global-Setup-win-x64.exe](https://github.com/kingscodesforyou/zeru-download/releases/latest/download/Zeru-Global-Setup-win-x64.exe) |
| Windows 10/11 (x64) | MSI `.msi` | [Zeru-Global-win-x64.msi](https://github.com/kingscodesforyou/zeru-download/releases/latest/download/Zeru-Global-win-x64.msi) |
| macOS · Apple Silicon | `.dmg` (arm64) | [Zeru-Global-macos-arm64.dmg](https://github.com/kingscodesforyou/zeru-download/releases/latest/download/Zeru-Global-macos-arm64.dmg) |
| macOS · Intel | `.dmg` (x64) | [Zeru-Global-macos-x64.dmg](https://github.com/kingscodesforyou/zeru-download/releases/latest/download/Zeru-Global-macos-x64.dmg) |
| Linux (x64) | AppImage (no install · auto-update) | [Zeru-Global-linux-x64.AppImage](https://github.com/kingscodesforyou/zeru-download/releases/latest/download/Zeru-Global-linux-x64.AppImage) |
| Linux (x64) | Debian / Ubuntu `.deb` | [Zeru-Global-linux-x64.deb](https://github.com/kingscodesforyou/zeru-download/releases/latest/download/Zeru-Global-linux-x64.deb) |
| Linux (x64) | Fedora / RHEL `.rpm` | [Zeru-Global-linux-x64.rpm](https://github.com/kingscodesforyou/zeru-download/releases/latest/download/Zeru-Global-linux-x64.rpm) |

### Two prefixes — which one do I want?

Every release ships both `Zeru-Global-*` and `Zeru-CN-*` builds with identical file names. **The features are exactly the same**; the only difference is which official service site the app connects to by default and which UI language it starts in. They correspond to the download entries on the two official sites.

* Came from the website? The button already picked the right one — ignore the prefix.
* Downloading straight from this repository? Swap the prefix for `Zeru-CN-` instead, e.g. `Zeru-CN-Setup-win-x64.exe` or `Zeru-CN-macos-arm64.dmg`.

File sizes and upload times are on the [Releases](https://github.com/kingscodesforyou/zeru-download/releases) page.

## Installation

### Windows

1. Download the `.exe` and follow the wizard.
2. For managed deployment, Group Policy or silent installs, use the `.msi` instead.
3. If Windows shows a security prompt, verify the file came from this repository's Releases page before continuing.

### macOS

1. Pick `arm64` for Apple Silicon (M-series) and `x64` for Intel.
2. Open the `.dmg` and drag **Zeru** into **Applications**.
3. If macOS says the developer cannot be verified on first launch, go to **System Settings → Privacy & Security** and click **Open Anyway**.

### Linux (x86_64 only)

```bash
# AppImage — no install, just make it executable and run
chmod +x Zeru-Global-linux-x64.AppImage
./Zeru-Global-linux-x64.AppImage

# Debian / Ubuntu
sudo apt install ./Zeru-Global-linux-x64.deb

# Fedora / RHEL
sudo dnf install ./Zeru-Global-linux-x64.rpm
```

* Running the AppImage on Ubuntu 22.04 and later needs `libfuse2` (`libfuse2t64` on 24.04), or start it with `./Zeru-Global-linux-x64.AppImage --appimage-extract-and-run`.
* The tray icon relies on AppIndicator. On GNOME you need the AppIndicator extension, otherwise no icon shows up in the tray — the main window and keyboard shortcuts are unaffected.
* Only `x86_64` builds are available; there is no Linux ARM package yet.

## Platform capabilities

**Windows 10/11 is the full-capability baseline.** macOS and Linux are trimmed to what each system allows — the core features are the same, the differences are all in desktop integration:

| Capability | Windows | macOS | Linux X11 | Linux Wayland |
| --- | --- | --- | --- | --- |
| Desktop embed | ✅ | ✅ | ✅ below windows + click-through (read-only) | ⚠️ downgraded to a floating window |
| Edge auto-hide | ✅ | ✅ | ✅ | ❌ |
| Global hotkeys | ✅ | ✅ | ✅ | ❌ no portal support |
| Tray icon | ✅ | ✅ | Depends on AppIndicator | Same as X11 |

On Linux the default hotkeys all use a `Ctrl + Alt + Shift +` prefix (avoiding the `Ctrl + Alt + <key>` combos desktop environments reserve). You can change them under **Settings → Global hotkeys**.

## Auto-update

* **In-app updates**: the Windows installer (`.exe`), macOS and the Linux AppImage. Update packages are verified with an Ed25519 signature and won't install if verification fails.
* **Manual upgrade only**: `.msi`, `.deb`, `.rpm` — the client shows you a manual download hint instead of pulling tens of megabytes and then failing.
* The client checks for new versions against these two manifests (uploaded last, so you never hit dead links):

  * `https://github.com/kingscodesforyou/zeru-download/releases/latest/download/latest-global.json`
  * `https://github.com/kingscodesforyou/zeru-download/releases/latest/download/latest-cn.json`

  The Chinese build also tries the Gitee `updater` channel first (`gitee.com/value-bucm/zeru-download/releases/download/updater/latest-cn.json`) and falls back to the GitHub URL above on failure.

## Version history

All versions and changelogs are on the [Releases](https://github.com/kingscodesforyou/zeru-download/releases) page.

* The current version is **v1.0.0** (Windows, macOS and Linux). The previous v0.1.6 only shipped Windows and macOS packages.
* Since v0.1.4 the installers use the `Zeru-CN-*` / `Zeru-Global-*` naming above. v0.1.3 and earlier had no edition prefix (e.g. `Zeru-Setup-win-x64.exe`) and were Windows-only.
* Inside each Release, `latest-cn.json` / `latest-global.json` are client update manifests and `*.app.tar.gz` are macOS delta-update bundles — you never need to download either by hand.

Gitee mirror: [gitee.com/value-bucm/zeru-download](https://gitee.com/value-bucm/zeru-download/releases)

## Links

* Website: [zeru.cc](https://zeru.cc)
* User guide: [zeru.cc/docs](https://zeru.cc/docs/)
* Pricing and account: [Pricing](https://zeru.cc/app/pricing)
* Questions and feedback: support@zeru.cc

## Maintainer notes

* After a `v*` tag, the build pipeline syncs the installers into the Release with the same tag in this repository (overwriting same-named assets). Please don't upload or rename files by hand.
* Mapping from build output to published asset names: `Zeru-<edition>_<ver>_<arch>-setup.exe` → `Zeru-<edition>-Setup-win-x64.exe`; `.msi` → `Zeru-<edition>-win-x64.msi`; `.dmg` / `.AppImage` / `.deb` / `.rpm` → `Zeru-<edition>-<platform>-<arch>.<ext>`.
* Download URLs inside `latest-cn.json` / `latest-global.json` are rewritten to this repository's addresses, and `.sig` files are not published.
* Any artifact the pipeline cannot map to the naming above fails the sync job outright, so you never get a half-written manifest — check the sync log first when a release fails.