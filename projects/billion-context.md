# billion-context（超长上下文压缩插件）

> 跨多款 AI Coding Agent 的高保真上下文压缩插件与本地代理工具（CLI 命令 `bili`），通过结构化上下文压缩让 100K 小窗口也能支撑长达数周、十亿级 Token 的超长单会话，实测最高可节省约 5 倍 Token 消耗。

- **原项目仓库**：https://github.com/ranxianglei/billion-context
- **开源协议**：见仓库 `LICENSE`（GitHub 9.1K+ Stars）
- **收录版本**：`v0.1.219`（DSH npm 插件 `0.1.218`，GitHub 9.1K+ Stars）
- **分类标签**：`DSH 插件` `上下文压缩` `省 Token` `多端代理`
- **归档日期**：2026-12-06

## 核心特点

1. **小窗口承载超长会话**：
   - 通过增量与分层上下文压缩算法，在不显著损失任务细节的前提下将上下文占用压低，使 100K 级上下文窗口即可长期保持稳定会话。
2. **原生 DSH 插件与跨宿主生态**：
   - 在 DSH 中既可直接作为原生插件挂载（对 `@deepseek-ai/dsh-base` 与 `@deepseek-ai/dsh-web-app` 打入上下文压缩补丁），也兼容 Claude Code、Codex、OpenCode、Gemini CLI、pi、Kimi、Hermes 等多款客户端。
3. **自管理 Lane 代理端口与防重机制**：
   - 全局模式支持 `bili plugin install <client>`（自动备份配置为 `.bili-bak`）和 `bili <client>` 免修改配置启动器，且内置 `BILLION_CONTEXT_NATIVE` 互斥保护防止双重压缩。

## 本地状态与部署提示

- **当前状态**：已作为原生 DSH 插件安装至 `C:\AI\Deepseek\config\profiles\web`（`billion-context@0.1.218`）
- **官方安装命令**：
  - DSH 插件：`dsh plugin --profile web add billion-context`
  - 全局多客户端 CLI：`npm install -g billion-context`（提供 `bili` 命令）
- **避坑提醒**：
  - 同一宿主客户端不可同时开启「宿主原生插件」与「独立外部扩展/MITM 代理」，否则会导致双重压缩。
