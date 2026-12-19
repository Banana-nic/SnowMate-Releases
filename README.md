# 雪伴 SnowMate · 桌面宠物

随 AI agent 活动做出反应的雪王桌宠。Windows 与 macOS 双平台，完全离线运行。

> **本仓库只放发布产物**（安装包与版本清单）。
> 源码在私有仓库 `Banana-nic/Snow-mate`，不在这里公开。

---

## 当前可下载版本

### `stable` 渠道 —— 0.3.0 正式版

> **正式发行版。**雪伴的第一个正式发布，Windows 与 macOS 双平台，完全离线运行。

| 平台 | 架构 | 文件 | 大小 | SHA-256 |
|---|---|---|---|---|
| Windows | x64 | [`SnowMate-Setup-x64.exe`](https://github.com/Banana-nic/SnowMate-Releases/releases/download/v0.3.0/SnowMate-Setup-x64.exe) | 42.1 MiB | `25e2f6a420f01e0d09ac51e20ae9a75ed3827aaaa16d5b57dfeee08b87b76706` |
| macOS | Apple Silicon（M 系列） | [`SnowMate-0.3.0.dmg`](https://github.com/Banana-nic/SnowMate-Releases/releases/download/v0.3.0/SnowMate-0.3.0.dmg) | 54.7 MiB | `d0b9b28b35e76b4c6d72b73669fa5d18e296dfbe4c2edfcce0cc71ce0af186bb` |
| macOS | Intel 与 M 系列通用 | [`SnowMate-0.3.0-universal2.dmg`](https://github.com/Banana-nic/SnowMate-Releases/releases/download/v0.3.0/SnowMate-0.3.0-universal2.dmg) | 95.5 MiB | `ae82d1d6bcecbd3930872c0e0ff09e5791a58a93f237d39fdb6d3e9177320b35` |

校验值汇总：[`SHA256SUMS.txt`](https://github.com/Banana-nic/SnowMate-Releases/releases/download/v0.3.0/SHA256SUMS.txt)

Release 页面：<https://github.com/Banana-nic/SnowMate-Releases/releases/tag/v0.3.0>

**本版要点**：雪王形象桌宠（驻留托盘 / 菜单栏，不抢焦点）· 被动监听本机 AI agent 状态
（不装 hook、不改任何 agent 配置）· 本地离线 token 用量统计 · 番茄钟 / 喝水久坐提醒 / 待办
· **macOS 置顶修复**（目标是普通窗口切换时保持置顶，且不抢键盘焦点；待新包实机复测）
· 新安装默认从公开分发仓检查更新；保留旧版配置的用户可能仍指向旧地址。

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
| macOS（Intel） | `SnowMate-0.3.0-universal2.dmg`（通用包） |

不确定架构时先查：Windows 用 `systeminfo` 或 PowerShell 的
`$env:PROCESSOR_ARCHITECTURE`；macOS 用 `uname -m`（`arm64` = M 系列，`x86_64` = Intel，选通用包）。

### 2. 说明版本和限制，并等用户确认

**不要直接开始下载安装。**先说明：

- 当前默认下载是 **0.3.0 正式渠道版本**；上一轮验收版单独保留
- Windows 未签名，macOS 未公证。遇到系统拦截就停止，不要绕过防护
- 确认用户接受后再继续

### 3. 下载并校验

```bash
# 按上面的直链下载对应平台的包，然后核对哈希
shasum -a 256 SnowMate-Setup-x64.exe    # Windows 可用 certutil -hashfile
shasum -a 256 SnowMate-0.3.0.dmg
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

当前正式渠道是 **stable**（0.3.0）。`manifest.json` 里的 `"channel"` 字段
标注了这一点——客户端与 AI 助手可据此判断拿到的是正式版还是验收版。

## 许可与归属

雪伴 SnowMate，内部项目。产品与素材版权归所属公司所有。
变更记录见 [CHANGELOG.md](CHANGELOG.md)。
