# Gemini CLI (`@google/gemini-cli`)

- **原项目仓库**：[google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)
- **配套 MCP 仓库**：[modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers)（`@modelcontextprotocol/server-filesystem`）
- **收录版本**：`@google/gemini-cli@0.74.0` / `@modelcontextprotocol/server-filesystem@2.4.3`
- **归档日期**：2026-12-16
- **本地部署路径**：`C:\EXE\gemini-cli`
- **桌面快捷方式**：`C:\Users\ZHOU\Desktop\Gemini CLI.lnk`（指向 `C:\EXE\gemini-cli\start-gemini-cli.cmd`）
- **用户配置文件**：
  - `C:\Users\ZHOU\.gemini\settings.json`（挂载本地 `filesystem` MCP 服务）
  - `C:\Users\ZHOU\.gemini\trustedFolders.json`（预授权常用工作目录信任）

## 核心亮点

1. **官方开源终端 Agent**：Google 官方维护的 Gemini 命令行工具，支持直接读写当前目录文件、执行命令与扩展 MCP 工具链。
2. **原生 MCP 接入**：通过 `settings.json` 的 `mcpServers` 可直接挂载本地文件系统 MCP，将 Gemini 的可见范围精准限定在指定目录，兼顾能力与安全边界。
3. **零依赖联网启动 MCP**：将 `@modelcontextprotocol/server-filesystem` 与 `@google/gemini-cli` 同目录本地安装，直接用 `node` 启动 `dist/index.js`，避免 `npx` 联网延迟与 PowerShell 脚本策略限制。

## 本地部署与避坑提示

- **PowerShell 脚本策略坑**：本机 PowerShell 默认禁用 `.ps1` 执行，直接运行 `npm`/`npx` 会报 `PSSecurityException`，需使用 `npm.cmd`/`npx.cmd` 或将 `C:\EXE\gemini-cli\node_modules\.bin` 加入用户 `PATH` 后通过 `.cmd` 启动。
- **Folder Trust 导致 MCP 被禁用**：Gemini CLI 默认在未信任目录中禁用所有用户级 MCP 服务（`gemini mcp list` 显示 `Disabled`）。已预先写入 `C:\Users\ZHOU\.gemini\trustedFolders.json` 信任 `GOOGLE`、`Documents`、`Desktop`、`Downloads` 四个目录，验证状态已变为 `Connected`。
- **首次登录**：首次双击桌面 `Gemini CLI` 或在终端运行 `gemini` 时，按提示用 Google 账号完成 OAuth 登录，或设置环境变量 `GEMINI_API_KEY`。
