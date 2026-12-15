# Antigravity 2.x 中文汉化包 (`qqxpee/antigravity2-cn`)

> 专为 Google Antigravity 2.x 桌面端（Electron）打造的零依赖纯 Node.js 中文本地化工具：支持简体中文 / 繁體中文 / English 设置内 0 秒热切、深度汉化 Swarm / Sidecar / 原生菜单与悬浮提示，严格隔离代码与对话正文，并提供 SHA-256 校验在线自更新与启动熔断保护。

- **原项目仓库**：https://github.com/qqxpee/antigravity2-cn
- **开源协议**：MIT License
- **收录版本**：`v2.40.0_001`（2026-12-14 发布；3,863+ Stars）
- **分类标签**：`汉化工具` `Antigravity` `本地化` `Node.js`
- **归档日期**：2026-12-15

## 核心亮点

1. **零依赖纯 Node.js 引擎**：无需安装 Python 或额外 npm 依赖，直接通过 `node localization_engine.js` 对 `app.asar` 进行安全修补并自动保留原版备份。
2. **严格隔离代码与正文**：采用精准节点匹配，仅汉化客户端 UI、菜单、悬浮提示及 Swarm / Sidecar 面板，不干扰代码编辑器内容、终端输出与 AI 对话 Markdown 正文。
3. **设置内 0 秒热切三语**：安装后可在「设置 → 应用设置」中免重启随时切换简体中文、繁體中文与英文，并支持保留英文品牌名或中文化标题。
4. **安全备份与一键还原**：内置启动熔断保护，支持 `--huifu`（或交互脚本一键选择）无痕恢复官方英文原版，也支持客户端升级后双击快捷方式快速重装汉化。

## 本地部署与访问信息

- **安装包保存路径**：`C:\Users\ZHOU\Downloads\antigravity2-cn-2.40.0_001.zip`
- **本地部署路径**：`C:\EXE\antigravity2-cn`（主脚本：`C:\EXE\antigravity2-cn\localization_engine.js`，交互脚本：`C:\EXE\antigravity2-cn\install_win.bat`）
- **桌面快捷方式**：`C:\Users\ZHOU\Desktop\Antigravity 一键汉化.lnk`
- **常用命令行**：
  - 安装简体中文（保留英文品牌标题）：`node C:\EXE\antigravity2-cn\localization_engine.js --sc --brand-title=english`
  - 还原官方英文原版：`node C:\EXE\antigravity2-cn\localization_engine.js --huifu`

## 避坑与注意事项

1. **客户端自动更新后会覆盖 `app.asar`**：每当 Antigravity 官方推送新版本（例如更新至 `v2.41.1`），新安装包会覆盖 `resources\app.asar` 导致界面变回英文；只需双击桌面 `Antigravity 一键汉化.lnk` 重新注入即可（或先检查 GitHub 是否有新版词典更新）。
2. **Windows 注入期间需关闭客户端**：因为 Windows 会锁定正在运行的 `app.asar`，脚本执行时会自动关闭 `Antigravity.exe` 并在注入完成后自动重新拉起客户端。
