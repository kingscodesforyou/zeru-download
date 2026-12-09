# 泽录 Zeru · 官方安装包

[![Latest release](https://img.shields.io/github/v/release/kingscodesforyou/zeru-download)](https://github.com/kingscodesforyou/zeru-download/releases)

**泽录（Zeru）** 是一款本地优先的桌面便签：数据只存本机，核心功能永久免费，AI 能力可按需解锁。

本仓库是官方安装包的公开分发仓：官网下载按钮指向这里的 Release 资产（中文站主通道为 Gitee 镜像，这里是备用通道），客户端自动更新清单也放在这里。仓库**只托管安装包与更新清单，不含源代码**。

> 不知道选哪个文件？直接去官网点「下载」就好，页面会按你的系统自动匹配：
> [zeru.zhuriver.com](https://zeru.zhuriver.com) · [zeru.cc](https://zeru.cc)

## 直接下载（最新版本）

下面的链接永远指向最新一版，可以收藏或写进脚本：

| 平台 | 安装包 | 直链 |
| --- | --- | --- |
| Windows 10/11 (x64) | 安装程序 `.exe`（推荐） | [Zeru-CN-Setup-win-x64.exe](https://github.com/kingscodesforyou/zeru-download/releases/latest/download/Zeru-CN-Setup-win-x64.exe) |
| Windows 10/11 (x64) | MSI `.msi` | [Zeru-CN-win-x64.msi](https://github.com/kingscodesforyou/zeru-download/releases/latest/download/Zeru-CN-win-x64.msi) |
| macOS · Apple Silicon | `.dmg`（arm64） | [Zeru-CN-macos-arm64.dmg](https://github.com/kingscodesforyou/zeru-download/releases/latest/download/Zeru-CN-macos-arm64.dmg) |
| macOS · Intel | `.dmg`（x64） | [Zeru-CN-macos-x64.dmg](https://github.com/kingscodesforyou/zeru-download/releases/latest/download/Zeru-CN-macos-x64.dmg) |
| Linux (x64) | AppImage（免安装 · 支持自动更新） | [Zeru-CN-linux-x64.AppImage](https://github.com/kingscodesforyou/zeru-download/releases/latest/download/Zeru-CN-linux-x64.AppImage) |
| Linux (x64) | Debian / Ubuntu `.deb` | [Zeru-CN-linux-x64.deb](https://github.com/kingscodesforyou/zeru-download/releases/latest/download/Zeru-CN-linux-x64.deb) |
| Linux (x64) | Fedora / RHEL `.rpm` | [Zeru-CN-linux-x64.rpm](https://github.com/kingscodesforyou/zeru-download/releases/latest/download/Zeru-CN-linux-x64.rpm) |

### 两种前缀，怎么选

每个版本都会同时上传 `Zeru-CN-*` 与 `Zeru-Global-*` 两套同名制品，**功能完全一致**，区别只在默认连接的官方服务站点与默认界面语言——它们分别对应官网的两个下载入口。

* 从官网进入：按钮已经按站点选好，不用管前缀。
* 直接在本仓库下载：把上表的文件名前缀换成 `Zeru-Global-` 即可，例如 `Zeru-Global-Setup-win-x64.exe`、`Zeru-Global-macos-arm64.dmg`。

文件大小与上传时间见 [Releases](https://github.com/kingscodesforyou/zeru-download/releases) 页面。

## 安装

### Windows

1. 下载 `.exe`，双击按向导完成安装。
2. 需要批量部署、组策略或静默安装时改用 `.msi`。
3. 如遇系统安全提示，请先确认文件来自本仓库的 Releases 页面再继续。

### macOS

1. Apple Silicon（M 系列）选 `arm64`，Intel 选 `x64`。
2. 打开 `.dmg`，把「泽录」拖进「应用程序」。
3. 首次启动若提示无法验证开发者，到「系统设置 → 隐私与安全性」点「仍要打开」。

### Linux（仅 x86_64）

```bash
# AppImage：免安装，赋予执行权限后直接运行
chmod +x Zeru-CN-linux-x64.AppImage
./Zeru-CN-linux-x64.AppImage

# Debian / Ubuntu
sudo apt install ./Zeru-CN-linux-x64.deb

# Fedora / RHEL
sudo dnf install ./Zeru-CN-linux-x64.rpm
```

* Ubuntu 22.04 及以上运行 AppImage 需要 `libfuse2`（24.04 为 `libfuse2t64`），或改用 `./Zeru-CN-linux-x64.AppImage --appimage-extract-and-run`。
* 托盘图标依赖 AppIndicator；GNOME 需额外安装 AppIndicator 扩展，否则系统托盘里看不到图标，主窗口与快捷键不受影响。
* 当前只提供 `x86_64` 构建，暂无 Linux ARM 包。

## 各平台能力差异

以 **Windows 10/11 为完整能力基准**，macOS 与 Linux 按系统能力做了裁剪——核心功能一致，差异只在桌面整合层面：

| 能力 | Windows | macOS | Linux X11 | Linux Wayland |
| --- | --- | --- | --- | --- |
| 桌面嵌入态 | ✅ | ✅ | ✅ 置底 + 点击穿透（只读） | ⚠️ 降级为置底浮动窗 |
| 贴边收起 | ✅ | ✅ | ✅ | ❌ |
| 全局快捷键 | ✅ | ✅ | ✅ | ❌ 无 portal 接入 |
| 托盘图标 | ✅ | ✅ | 取决于 AppIndicator | 同 X11 |

Linux 的默认快捷键统一用 `Ctrl + Alt + Shift +` 前缀（避开桌面环境常用的 `Ctrl + Alt + 字母`），可在「设置 → 全局快捷键」里改。

## 自动更新

* **支持应用内自动更新**：Windows 安装程序（`.exe`）与 Linux AppImage。更新包经 Ed25519 签名校验，验签不通过不会安装。
* **需手动升级**：`.msi`、`.deb`、`.rpm` —— 客户端会直接给出手动下载指引，不会先下几十 MB 再告诉你装不上。
* 客户端通过下面两份清单判断是否有新版本（清单最后上传，避免拿到死链）：

  * `https://github.com/kingscodesforyou/zeru-download/releases/latest/download/latest-cn.json`
  * `https://github.com/kingscodesforyou/zeru-download/releases/latest/download/latest-global.json`

  中文客户端还会先试 Gitee 的 `updater` 通道（`gitee.com/value-bucm/zeru-download/releases/download/updater/latest-cn.json`），失败再回落到上面的 GitHub 地址。

## 历史版本

全部版本与更新日志见 [Releases](https://github.com/kingscodesforyou/zeru-download/releases)。

* 当前版本 **v1.0.0**（Windows / macOS / Linux 三端齐全），上一版 v0.1.6 只包含 Windows 与 macOS 包。
* 安装包自 v0.1.4 起统一采用上表的 `Zeru-CN-*` / `Zeru-Global-*` 命名；v0.1.3 及更早的文件名没有版区前缀（如 `Zeru-Setup-win-x64.exe`），且只提供 Windows 包。
* 每个 Release 里的 `latest-cn.json` / `latest-global.json` 是客户端更新清单，`*.app.tar.gz` 是 macOS 的自动更新增量包——两者都不需要手动下载。

Gitee 镜像：[gitee.com/value-bucm/zeru-download](https://gitee.com/value-bucm/zeru-download/releases)

## 相关链接

* 官网：[zeru.zhuriver.com](https://zeru.zhuriver.com) · [zeru.cc](https://zeru.cc)
* 使用指南：[zhuriver.com/docs](https://zeru.zhuriver.com/docs/) · [zeru.cc/docs](https://zeru.cc/docs/)
* 定价与账号：[定价与购买](https://zeru.zhuriver.com/app/pricing)
* 问题反馈与咨询：server@zhuriver.com · support@zeru.cc

## English

**Zeru** is a local-first sticky-note app for the desktop. This repository only hosts official installers and update manifests — no source code.

Grab the matching file from [Releases](https://github.com/kingscodesforyou/zeru-download/releases/latest) (`Zeru-Global-*` builds), or simply use the download button on [zeru.cc](https://zeru.cc), which picks the right package for your OS automatically:

* Windows 10/11 x64 — `Zeru-Global-Setup-win-x64.exe` (or `Zeru-Global-win-x64.msi` for managed deployment)
* macOS — `Zeru-Global-macos-arm64.dmg` (Apple Silicon) / `Zeru-Global-macos-x64.dmg` (Intel)
* Linux x64 — `Zeru-Global-linux-x64.AppImage` / `.deb` / `.rpm`

Auto-update is built in for the Windows `.exe` and the Linux AppImage; MSI, deb and rpm users update by installing the new package over the old one.

## 维护者备注

* 安装包由出包流水线在打 `v*` 标签后自动同步到本仓库同一标签的 Release（覆盖同名资产），请勿手工上传或改名。
* 站点名与出包产物的映射：`Zeru-<版区>_<ver>_<arch>-setup.exe` → `Zeru-<版区>-Setup-win-x64.exe`；`.msi` → `Zeru-<版区>-win-x64.msi`；`.dmg` / `.AppImage` / `.deb` / `.rpm` → `Zeru-<版区>-<平台>-<架构>.<ext>`。
* 更新清单 `latest-cn.json` / `latest-global.json` 里的下载地址已被改写为本仓库地址，`.sig` 签名文件不对外发布。
* 无法映射到上述命名的产物会让同步任务直接报错，不会产出半残清单——遇到发布失败先看同步日志。