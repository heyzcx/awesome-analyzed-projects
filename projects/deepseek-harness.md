# DeepSeek Harness (`dsh`)

> 由 DeepSeek AI 开源的下一代智能体框架（Agent Harness），以「**Everything is a Plugin（一切皆插件）**」为核心设计哲学，基于 Cordis 时空可组合架构将模型适配器、工具流水线、持久化日志、沙箱策略与多端交互界面全面插件化，并作为整个 DSH 社区插件生态的运行底座。

- **原项目仓库**：https://github.com/deepseek-ai/deepseek-harness
- **官方网站**：https://deepseek.com/harness
- **官方文档**：https://deepseek-harness.github.io/deepseek-harness/
- **开源协议**：MIT
- **收录版本**：仓库最新 `dsh-v0.2.3-alpha.4`（2026-12-05 发布）；本机在用 `0.2.2-rc.5`（CLI）/ `44.7.0`（桌面壳）
- **分类标签**：`AI Agent` `Agent Harness` `Cordis` `TypeScript` `插件架构`
- **归档日期**：2026-12-06

## 核心特点

1. **「一切皆插件」的 Cordis 底座**：
   - 底层由 [Cordis](https://github.com/cordiverse/cordis) 驱动（参考论文 *A Programming Paradigm for Spatiotemporal Composability*），包括 `ctx.llm`（模型适配器）、`ctx.tools`（工具注册表）、`ctx.sessions` / `ctx.sessionData`（会话日志）、`ctx.agentLoop`（智能体循环）与 `ctx.systemPrompt`（提示词组装）在内的所有核心能力均为可替换插件。
   - 插件通过 `inject` 声明服务依赖、借助五种类型化事件分发模式（`emit`、`waterfall`、`parallel`、`serial`、`bail`）挂载拦截/扩展点，并通过 `ctx.effect()` 实现可逆副作用与热重载（HMR）。
2. **Profile 分层叠放与多形态客户端**：
   - 运行中的 `dsh` 由有序的 **Bundle（组合包）** 与覆盖层叠加而成：共享底座 `dsh-base` 之上可按需叠放 `dsh-web-app`（Web UI，默认 `127.0.0.1:3080`）、`dsh-headless`（无头单次任务）、`dsh-sdk-app` / `dsh-sdk-minimal`（JSON-RPC SDK，同时支持 TypeScript 与 Python）及 `dsh-acp-app`（Agent Client Protocol 编辑器集成）。
   - 同时提供签名打包的 **Electron 桌面客户端**（`apps/desktop`），内置配套生产运行时并与 CLI 共享产品数据。
3. **能力 Seam 解耦与跨主机执行**：
   - 每项能力遵循「Service Definition（接口定义）+ Service Provider（实现方）+ Consumer（消费工具）」三元 seam 设计。替换 `ctx.fs`、`ctx.shell`、`ctx.terminals` 或 `ctx.sandbox` 的 Provider（如 `v0.2.3-alpha.4` 新增的实验性 SSH `Environment` 插件），即可将文件读写、搜索、Shell 与 PTC 执行整体迁移到远端主机或受限沙箱（含 Windows ACL 沙箱 `sandbox-windows-acl`）。
4. **仅追加审计日志与高阶自动化能力**：
   - 会话采用仅追加的 JSONL 日志（支持 `.zstd` 压缩与 `v0` 至 `vN` 增量格式迁移），`deriveMessages()` 保证每次模型请求都可从持久化事件日志精确重建，支持中断恢复、会话 Fork 与实时流式同步。
   - 内置丰富的工程与多端工具链：PTC 程序化工具调用（`ptc-runtime`）、工作流引擎（`workflow`）、浏览器/桌面操控（`browser-use` / `computer-use`）、代码评审 Forge、以及飞书/Lark、企微、钉钉、QQ、Telegram 等 IM 接入适配器。
5. **多智能体与 Agent Teams 协同**：
   - 原生支持进程内派生与 Fork（`subagent-spawn-in-process` / `subagent-fork-in-process`）、跨生态代理桥接（`subagent-acp` / `subagent-claude-code` / `subagent-codex`）以及带共享任务板的 `agent-team` 多智能体协作。

## 本地状态与部署提示

- **官方安装包保存路径**：`C:\Users\ZHOU\Downloads\deepseek-harness-0.2.2-rc.5-win-x64.exe`（约 285.7 MB，SHA-512 与杭州深度求索官方数字签名已校验通过）
- **规范本地部署目录**：`C:\EXE\DeepSeekHarness`（从官方安装包免安装解包部署，共 7,880 个文件 / 约 1.13 GB）
- **主程序与 CLI 入口**：
  - 桌面端主程序：`C:\EXE\DeepSeekHarness\DeepSeek Harness.exe`（`0.2.2-rc.5`）
  - 命令行包装器：`C:\EXE\DeepSeekHarness\dsh.cmd`（转发至内置 `resources\runtime\cli\bin\dsh.cmd`，自动沿用 `DSH_HOME=C:\AI\Deepseek\config` 保留既有插件与配置）
- **桌面快捷方式**：
  - `C:\Users\ZHOU\Desktop\DeepSeek Harness.lnk`（启动桌面客户端）
  - `C:\Users\ZHOU\Desktop\DeepSeek Harness WebUI.lnk`（一键启动 WebUI 并打开浏览器）
- **已配置 Profile（共享 `C:\AI\Deepseek\config`）**：
  - `web`（`C:\AI\Deepseek\config\profiles\web`）：已挂载 `dshmarket`、`billion-context`、`dsh-ops`、`dsh-pet`、`dsh-douyin-browser-local`、`dsh-whale-widget`、`dsh-boot-animation`、`dsh-dafeiyu` 等社区插件
  - `desktop`（`C:\AI\Deepseek\config\profiles\desktop`）：由 Electron 桌面端独占维护
- **运行校验结果**：已实测 `C:\EXE\DeepSeekHarness\dsh.cmd --version`（`0.2.2-rc.5`）、`--profile web --dump-config` 及 `dsh.cmd web --no-open`（监听 `127.0.0.1:3080` 正常、无 token 鉴权返回 401、`billion-context` 与 `llm-deepseek-account` 插件加载正常；校验后已释放测试端口）。
- **常用运行方式**：
  - 通过 npm 快速体验：`npx @deepseek-ai/dsh web`（加 `--no-open` 可仅启动服务端）
  - 本机命令行启动：`C:\AI\Deepseek\bin\dsh.cmd web` / `C:\AI\Deepseek\bin\dsh.cmd headless "任务指令"`
  - 查看当前合并后的配置树：`C:\AI\Deepseek\bin\dsh.cmd --profile web --dump-config`
  - 源码开发构建要求：pnpm `11.28.5` + Node.js `^24.22.3 || >=26.13.1`（`pnpm install && pnpm run build && pnpm dsh web`）
- **避坑与安全提醒**：
  - **PowerShell 下请调用 `dsh.cmd`**：在禁用脚本执行的 PowerShell 环境中直接输入 `dsh` 会命中 `dsh.ps1` 并触发 `UnauthorizedAccess` 报错，需改用 `C:\AI\Deepseek\bin\dsh.cmd` 或在 `cmd` 中执行。
  - **勿用外部 CLI 强改 `desktop` profile**：Electron 桌面端对 `profiles/desktop` 及其锁文件实行独占管理，桌面端增删插件请直接在应用内完成，CLI 侧请统一指定 `--profile web` 或自定义 profile。
  - **开发者预览阶段与安全边界**：官方 `SAFETY.zh.md` 明确指出项目处于快速迭代的开发者预览期（未来存在破坏性变更且尚未完成完整安全审计），内置沙箱与审批提示并非绝对安全隔离；切勿将高危凭据暴露给不可信插件，升级主版本前亦需留意社区插件的 `peerDependencies` 兼容范围。
