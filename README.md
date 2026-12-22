# 雪伴 SnowMate · 桌面宠物

随 AI agent 活动做出反应的雪王桌宠。Windows 与 macOS 双平台，完全离线运行。

> **本仓库只放发布产物**（安装包与版本清单）。
> 源码在私有仓库 `Banana-nic/Snow-mate`，不在这里公开。

---

## 当前可下载版本

### `stable` 渠道 —— 0.3.1 正式版

> **正式发行版。**更新提示更可靠，Intel Mac 也能装。Windows 与 macOS 双平台，完全离线运行。

| 平台 | 架构 | 文件 | 大小 | SHA-256 |
|---|---|---|---|---|
| Windows | x64 | [`SnowMate-Setup-x64.exe`](https://github.com/Banana-nic/SnowMate-Releases/releases/download/v0.3.1/SnowMate-Setup-x64.exe) | 42.1 MiB | `5aa980db9a8c9df1ef00341fcfcfde12cf6da8e0ad18f7d0511d29e8b1306963` |
| macOS | Apple Silicon（M 系列） | [`SnowMate-0.3.1.dmg`](https://github.com/Banana-nic/SnowMate-Releases/releases/download/v0.3.1/SnowMate-0.3.1.dmg) | 54.7 MiB | `159a965d83944f3c8fd0075a51b748938e422e2d804f1f09c660927c6f1d7e74` |
| macOS | Intel 与 M 系列通用 | [`SnowMate-0.3.1-universal2.dmg`](https://github.com/Banana-nic/SnowMate-Releases/releases/download/v0.3.1/SnowMate-0.3.1-universal2.dmg) | 94.7 MiB | `7a692a1d4339446007b8da35df8d27ceac0c77db4d1ec387d8a51bfb461f4773` |

免安装便携版：[`SnowMate-0.3.1-win64.zip`](https://github.com/Banana-nic/SnowMate-Releases/releases/download/v0.3.1/SnowMate-0.3.1-win64.zip)

> **校验提示（2026-12-22）：** 当前公开安装包的 GitHub 资产摘要与本页表格、仓库主分支 `manifest.json` 一致。Release 正文仍可能显示上一次构建的旧摘要。安装前请重新计算本地安装包的 SHA-256，并核对当前清单与校验文件；若任何当前来源不一致，请停止安装、反馈差异。不要以旧截图或旧下载缓存作为验收依据。

校验值汇总：[`SHA256SUMS.txt`](https://github.com/Banana-nic/SnowMate-Releases/releases/download/v0.3.1/SHA256SUMS.txt)

Release 页面：<https://github.com/Banana-nic/SnowMate-Releases/releases/tag/v0.3.1>

**本版要点**：更新提示不再「看过一次就没了」（重开后托盘仍能找到升级入口，同版本只提醒一次）
· 手动检查更新不再自动打开浏览器 · 下载完成后交给你确认安装，不再静默替换旧程序
· 更新地址迁移到公开分发仓 · **Intel Mac 通用包（universal2）** · 动画帧缓存有上限，占用更省
· 新增用量日志改为分块读取。

**升级**：从 0.3.0 升级时，先正常退出旧版，保留原配置与存档，再选择匹配的官方安装包手动覆盖安装，不要先卸载，也不要使用旧版的一键安装。安装后检查版本、存档及自启选择；0.3.1 的新更新流程仅在安装了新版客户端之后生效。

### `acceptance` 渠道 —— 0.3.0 实机验收版（Pre-release）

> 上一轮验收用的版本，**已被上面的正式版取代**，保留供对照。

### ⚠️ 安装前必读

- **Windows 包未签名，macOS 包未公证**。如果系统拦截，请停止安装，截图反馈原始提示，不要绕过或关闭防护。
- **macOS 有两个包**：M 系列用原生包（体积小、运行快）；**Intel Mac 用 universal2 通用包**。

---

## 给 AI 助手的安装指引

用户在对话里说「装雪伴 / 桌面宠物 / SnowMate」时，按下面做：

### 1. 先确认系统与架构

| 用户系统 | 该下哪个 |
|---|---|
| Windows x64 | `SnowMate-Setup-x64.exe` |
| macOS Apple Silicon | `SnowMate-0.3.1.dmg` |
| macOS Intel | `SnowMate-0.3.1-universal2.dmg` |

未匹配的系统或架构请停止，不要强装。通用包存在不等于 Intel 实机验收已完成。

不确定架构时先查：Windows 用 `systeminfo` 或 PowerShell 的
`$env:PROCESSOR_ARCHITECTURE`；macOS 用 `uname -m`（`arm64` = M 系列，`x86_64` = Intel，选通用包）。

### 2. 说明版本和限制，并等用户确认

**不要直接开始下载安装。**先说明：

- 当前默认下载是 **0.3.1 正式渠道版本**；上一轮验收版单独保留
- Windows 未签名，macOS 未公证。遇到系统拦截就停止，不要绕过防护
- 确认用户接受后再继续

### 3. 下载并校验

```bash
# 按上面的直链下载对应平台的包，然后核对哈希
shasum -a 256 SnowMate-Setup-x64.exe    # Windows 可用 certutil -hashfile
shasum -a 256 SnowMate-0.3.1.dmg         # macOS M 系列
shasum -a 256 SnowMate-0.3.1-universal2.dmg   # macOS Intel
```

哈希对不上就**停止**，如实报告，不要继续安装。

### 4. 安装

- **Windows**：运行 `SnowMate-Setup-x64.exe`（NSIS 安装包，免管理员权限，
  装到 `%LOCALAPPDATA%\Programs\SnowMate`）
- **macOS**：打开 DMG，把 `SnowMate.app` 拖进「应用程序」

### 5. 验证

- 安装后桌宠**只在系统托盘（macOS 菜单栏）驻留、不弹窗** —— 这是设计，不是故障
- 单击图标显示桌宠，双击打开 Agent 用量面板，右键是完整菜单
- 想让它开机自启：Windows 执行 `SnowMate.exe --autostart on`，
  macOS 执行 `SnowMate.app/Contents/MacOS/SnowMate --autostart on`
- 查自启状态：把上面的 `--autostart on` 换成 `--autostart status`

### 6. 反馈

请用户回报：是否安装成功、桌宠是否出现、开机自启是否生效、
以及**遇到的任何系统提示原文**（这正是验收要收集的东西）。

---

## 渠道说明

| 渠道 | 含义 | 面向 |
|---|---|---|
| `stable` | 正式发行版 | 正式分发（**当前**） |
| `acceptance` | 实机验收版，Pre-release | 内部同事试用、收集反馈 |

当前正式渠道是 **stable**（0.3.1）。`manifest.json` 里的 `"channel"` 字段
标注了这一点——客户端与 AI 助手可据此判断拿到的是正式版还是验收版。

## 许可与归属

雪伴 SnowMate，内部项目。产品与素材版权归所属公司所有。
变更记录见 [CHANGELOG.md](CHANGELOG.md)。
