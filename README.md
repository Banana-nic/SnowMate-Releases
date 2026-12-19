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
| Windows | x64 | [`SnowMate-Setup-x64.exe`](https://github.com/Banana-nic/SnowMate-Releases/releases/download/v0.3.0/SnowMate-Setup-x64.exe) | 42.1 MB | `260aff39f118cc4fcfc136982624a8ebbb2da543578333be956c08bf04e7c9bf` |
| macOS | Apple Silicon（M 系列） | [`SnowMate-0.3.0.dmg`](https://github.com/Banana-nic/SnowMate-Releases/releases/download/v0.3.0/SnowMate-0.3.0.dmg) | 54.7 MB | `8314998fa48429fb82758949d67caf652b6fed48c1bfd15c9e0db01e1115744b` |

校验值汇总：[`SHA256SUMS.txt`](https://github.com/Banana-nic/SnowMate-Releases/releases/download/v0.3.0/SHA256SUMS.txt)

Release 页面：<https://github.com/Banana-nic/SnowMate-Releases/releases/tag/v0.3.0>

**本版要点**：雪王形象桌宠（驻留托盘 / 菜单栏，不抢焦点）· 被动监听本机 AI agent 状态
（不装 hook、不改任何 agent 配置）· 本地离线 token 用量统计 · 番茄钟 / 喝水久坐提醒 / 待办
· **macOS 置顶修复**（切到其他普通窗口时雪王不再被盖住，点击或拖动不会抢走键盘焦点）
· 版本更新推送（发现新版弹气泡提醒，点一下程序自动下载、校验、安装、重启）

### `acceptance` 渠道 —— 0.3.0 实机验收版（Pre-release）

> 上一轮验收用的版本，**已被上面的正式版取代**，保留供对照。

### ⚠️ 安装前必读

- **Windows 包未做代码签名**：首次运行会弹出「Windows 已保护你的电脑」，
  点「更多信息」→「仍要运行」。
- **macOS 包未做公证（notarization）**：首次打开需右键点 DMG →「打开」→「打开」，
  或到「系统设置 → 隐私与安全性」点「仍要打开」。
- **macOS 包仅支持 Apple Silicon（M 系列）**，Intel Mac 无法运行。
- **遇到系统安全拦截时不要绕过防护**，把原始提示记录下来反馈即可。
  验收的目的就是收集这些真实提示。

---

## 给 AI 助手的安装指引

用户在对话里说「装雪伴 / 桌面宠物 / SnowMate」时，按下面做：

### 1. 先确认系统与架构

| 用户系统 | 该下哪个 |
|---|---|
| Windows | `SnowMate-Setup-x64.exe`（x64；ARM64 机器走 x64 兼容运行） |
| macOS（Apple Silicon / M 系列） | `SnowMate-0.3.0.dmg` |
| macOS（Intel） | **不支持**，如实告知用户，不要给错包 |

不确定架构时先查：Windows 用 `systeminfo` 或 PowerShell 的
`$env:PROCESSOR_ARCHITECTURE`；macOS 用 `uname -m`（`arm64` = M 系列）。

### 2. 告诉用户这是验收版，并等用户确认

**不要直接开始下载安装。**先说明：

- 这是 **0.3.0 验收版（Pre-release）**，不是正式发行版
- 该包**未签名 / 未公证**，系统会拦一下，需要用户手动放行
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
本仓库仅供内部验收使用。
