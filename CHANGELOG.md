# 雪伴分发变更日志

## 2026-12-21 · 0.3.1 正式版下发

- 发布 0.3.1 正式版（`stable` 渠道）：Windows x64 安装包、macOS Apple Silicon 原生包、
  macOS Intel / M 系列通用包（universal2），以及免安装便携 zip。
- 三个平台产物与发布清单同源于同一次 CI 构建（run `50765090047`，tag `v0.3.1`），
  逐个核对 SHA-256 后上传；清单里的 `universal2` 条目自带校验值，Intel 用户不会拿到缺校验的包。
- 同步更新 README、稳定清单 `manifest.json`（`version` 0.3.1、`channel` stable）与本文档；
  客户端从 `releases/latest/download/manifest.json` 读到的新版本即 0.3.1。
- 0.3.0 可直接覆盖安装 0.3.1：安装目录与开机自启项不变，存档与配置保留。
- Windows 包未做代码签名，macOS 包未做公证；遇到系统拦截应停止并反馈，不绕过防护。
- **未验证项如实标注**：macOS 侧的普通窗口置顶与键盘焦点手感仍待真实 Mac 实机确认；
  Windows 侧的解锁桌面托盘点击与休眠唤醒待补验。本版自动化验证覆盖了托盘显隐、
  右键菜单与菜单退出。

## 2026-12-19 · 0.3.0 分发说明修订

- 用已公开的 Release 资产核对 Windows x64 与 macOS Apple Silicon 安装包的字节数、SHA-256 和下载链接；只改清单与文档，不替换文件、不打标签。
- 统一正式与验收渠道的描述，按真实 `install` 清单结构更新 Agent 安装指引。遇系统拦截时停止并反馈，不绕过防护。
- 已验证免登录下载和 SHA-256。新 Mac 包的置顶与焦点行为待实机复测；后续更新链路需用下一版本验收。
