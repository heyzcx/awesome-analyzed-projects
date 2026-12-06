# Our Free Model (`dsh-our-free-model`)

> DeepSeek Harness（`dsh`）的纯挂载免费模型与多渠道聚合网关生态项目，同时提供独立 Node.js 服务（Standalone）与跨平台桌面客户端（Tauri）。无需注册或填写 Key 即可直连免密免费车道，并支持 10 个账号渠道、77 家聚合提供商、多协议本地网关、RTK 工具输出压缩与跨车道智能路由降级链。

- **原项目仓库**：https://github.com/Ebony-Vinyl/dsh-our-free-model
- **开源协议**：MIT（第三方组件附 GPL-3.0 / AGPL-3.0-only / Apache-2.0 / BUSL-1.1 边界说明，见仓库 `LICENSES/`）
- **收录版本**：`v3.0.0`（2026-12-05 发布，GitHub 95K+ Stars）
- **分类标签**：`AI 网关` `免费模型` `DSH 插件` `多渠道聚合` `桌面客户端`
- **归档日期**：2026-12-06

## 核心特点

1. **三位一体运行形态**：
   - **DSH 插件形态**：纯挂载（无构建步骤、零运行时依赖），通过鸭子类型实现 `LlmAdapter`（不强绑定 `@deepseek-ai/dsh-llm` 内部类），兼容 `dsh` `0.1.5` ~ `0.2.2-rc.5`（含 TUI 无浏览器界面环境）。
   - **独立本地服务（Standalone）**：执行 `npm run start:standalone` 即可脱离 `dsh` 独立运行，默认监听 `18900`，提供一次性管理链接与完整 React Web 控制台。
   - **Tauri 桌面客户端**：官方 Release 提供开箱即用的 Windows 安装包（`Our.Free.Model_3.0.0_x64-setup.exe`）及社区维护的 macOS Apple Silicon 构建。
2. **五大模型车道与 77 家聚合注册表**：
   - **免密免费车道**：直连 OpenCode 免密网关与 Kilo AI 公共免费池，模型清单实时拉取，并按本机出口 IP 实测可用性与地区限制（`region-limited` 自动隔离）。
   - **EAC 协付渠道**：维护者部署的签名/授权网关（支持 Cloudflare Worker HMAC-SHA256 签名与 GitHub Star 授权门禁），兼容宿主下解锁。
   - **10 个内置账号渠道**：集成自 `dsh-providers-hub`（`vendor/channel-pack/`），覆盖 LobsterAI、Qoder（国际/中国版）、TRAE、Cline、Loomy、Raccoon、MiniMax Code、ZCode、Gemini，支持多账号池与签到/额度管理。
   - **77 家聚合提供商**：内置 `src/providers/registry.json` 注册表，支持自带 API Key 或本地无账号服务（Ollama、LM Studio、llama.cpp）以 `provider/model` 接入统一清单。
   - **Magpie 模型工作台**：内嵌/可选本地引擎（基于 `yetone/magpie`），扩展订阅接入与模型管理。
3. **统一本地网关与局域网中继**：
   - 本地回环监听器（默认 `127.0.0.1:18899`）原生支持 **OpenAI Chat Completions**、**OpenAI Responses** 及 **Anthropic Messages**（含 `POST /v1/messages` 与本地估算 `count_tokens`），让 Claude Code、Codex 等外部工具直接复用模型池。
   - 可选独立的局域网中继（独立 LAN Key，仅放行模型推理路径，屏蔽管理页与回环密钥）。
4. **省 Token 管线与跨车道路由链（Combo）**：
   - **RTK 工具输出压缩**：在发送前就地压缩 `git diff`、`grep`、`ls`、构建日志等冗长 `tool_result`（实测 40KB diff 可压缩约 90% 字节），全链路 fail-open（异常即跳过），另支持 `caveman`/`ponytail` 提示词瘦身与 5 类本地直答（如额度探测、会话标题生成等）。
   - **思考预算控制与长思考断点续传**：按模型声明原生下发 `reasoning_effort` 或映射真实输出预算阶梯；针对纯思考静默截断/空停提供单次有界检查点恢复。
   - **Combo 降级链**：以 `combo:<name>` 暴露为虚拟模型，源码已支持 `fallback`、`round-robin`、`smart`、`usage`、`pace` 五种调度策略，正文输出前的配额/故障失败静默切换下一环。
5. **原生扩展市场与签名安全机制（v3.0.0 重点）**：
   - `v3.0.0` 修复了此前宿主机不识别原生扩展索引的问题，统一由同一 Installation Store 驱动 137 个原生扩展包（渠道/增强/页面）的安装、更新、回滚与卸载，并修复了黑洞镜像导致的 TLS 握手无限挂死 Bug。
   - 应用内升级与扩展索引均以客户端内 pin 的 **Ed25519 公钥**与 **SHA-256 校验清单**作为信任根，扩展运行在受控 Worker 沙箱内。

## 本地状态与部署提示

- **安装包保存路径**：`C:\Users\ZHOU\Downloads\Our.Free.Model_3.0.0_x64-setup.exe`（SHA-256 校验通过，保留 `SHA256SUMS`）
- **本地部署目录**：`C:\EXE\OurFreeModel`（v3.0.0 Windows 桌面客户端，内置 Node 运行时与服务核心）
- **主程序入口**：`C:\EXE\OurFreeModel\ofm-desktop.exe`
- **桌面快捷方式**：`C:\Users\ZHOU\Desktop\Our Free Model.lnk`
- **本地数据与默认网关端口**：`C:\Users\ZHOU\.our-free-model`，独立服务监听 `http://127.0.0.1:18900`（`/health` 已校验 HTTP 200）
- **其他获取方式**：
  - DSH 插件形态：`npm i @ebony-vinyl/dsh-our-free-model@3.0.0` 或下载 Release `dsh-our-free-model-3.0.0.tgz`
  - 源码独立启动：在 Node `^22.19.0 || >=24.0.0` 环境下执行 `npm run start:standalone`
- **避坑与安全提醒**：
  - **警惕 npm 裸名包**：npm 上不带 scope 的 `dsh-our-free-model` 为第三方修改打包，与官方仓库代码不一致且缺失签名清单与安全更新校验；务必使用带 `@ebony-vinyl/` scope 的官方包或 Release 制品。
  - **免费池与 EAC 隐私边界**：Kilo 免费池声明可能记录 prompt 用于改进服务；EAC 渠道会把整形后的完整请求体（含提示词、上下文与附件）发往维护者网关；**切勿向免费车道或共享网关发送密码、密钥、个人隐私或商业机密**，敏感任务请使用自有 API Key 或本地模型。
  - **Windows 端口绑定报错（`EACCES`）**：若本地网关默认端口 `18899` 无法绑定且返回 `EACCES`，通常是 Windows IP Helper 服务的 `netsh interface portproxy` 规则占用导致（插件会自动顺延端口并在界面提示，也可通过 `netsh interface portproxy show all` 排查）。
  - **长思考空响应或超时**：部分推理模型在思考阶段可能静默 60~70 秒且与正文共享输出上限，若频繁触发截断或空停，建议将输出上限提升至 16K 以上或选用非推理模型；免费车道虽不限额但受上游按出口 IP/Session 的速率限制（429 触发本地断路器保护）。
