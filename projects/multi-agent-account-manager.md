# 叠号 (`multi-agent-account-manager`)

> 跨平台多账号隔离与 AI 智能体协同桌面/移动端客户端（支持 Muse · Meta、Hark 等多账号独立隔离登录、群聊协作、内建代理池与加密云同步）。

- **原项目仓库**：https://github.com/ldjx7/multi-agent-account-manager
- **开源协议**：Apache-2.0（详见原仓库）
- **收录版本**：`v0.9.0`（1,147 Stars / 312 Forks）
- **分类标签**：`AI 应用` `多账号隔离` `Tauri` `MCP` `跨平台`
- **归档日期**：2026-12-17

## 核心特点

1. **多账号独立隔离环境**：
   - 支持在同一桌面端内创建并管理多个独立隔离登录环境（如 Muse · Meta、Hark 等），每个账号独立会话、互不干扰，支持快速切换与群聊协作。
2. **持续高频演进的智能化能力（v0.6 ~ v0.9）**：
   - **v0.9.0**：新增文档提取、协议与群聊修复、Pro 扩展钩子。
   - **v0.8.0**：全新 Liquid Glass UI、SQLite 存储架构与扩展浮层。
   - **v0.7.0**：内置大脑、本地与远程 Computer Use、MCP 桥接、群聊与代理池升级。
   - **v0.6.x**：支持自建零知识 WebSocket 实时同步与加密媒体互通（Docker GHCR + Cloudflare 一键部署）、内建 `sing-box`、IPv6 / HTTPS 代理与自定义排序。
3. **全平台发行支持**：
   - 官方 Release 同步提供 Windows（NSIS 安装包）、macOS（Universal `.dmg` / `.app.tar.gz`）、Android（Universal `.apk`）、iOS（`.ipa`）以及浏览器配套扩展（`account-manager-browser-extension.zip`）。

## 本地状态与部署提示

- **安装包保存路径**：`C:\Users\ZHOU\Downloads\account-manager-windows-x64-setup.exe`
- **本地部署目录**：`C:\EXE\AI应用\Diehao`（主程序 `multi-agent-account-manager.exe`，配套 `diehao-social-bridge.exe`、`sing-box.exe`、`uninstall.exe`）
- **用户数据目录**：`C:\Users\ZHOU\AppData\Local\com.ldjx.accountmanager`（与程序目录隔离，覆盖升级主程序不丢失历史配置与账号数据）
- **桌面快捷方式**：`C:\Users\ZHOU\Desktop\叠号.lnk`
- **运行校验结果**：已从 `v0.2.4` 升级至 `v0.9.0`，主程序启动正常（窗口标题 `叠号`）。
- **避坑提醒**：
  - **NSIS 安装器中文路径限制**：官方 Windows NSIS 安装包在命令行静默指定含中文字符的安装路径（如 `/S /D=C:\EXE\AI应用\Diehao`）时会返回退出码 `2` 并退出。升级或部署到含中文目录时，建议先静默解包至纯英文临时目录（如 `%TEMP%\Diehao_stage`），再将全部文件覆盖同步到 `C:\EXE\AI应用\Diehao` 并修正卸载注册表与快捷方式指向。
