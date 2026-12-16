# Magpie (`yetone/magpie`)

- **原项目仓库**：[yetone/magpie](https://github.com/yetone/magpie)（签名发布仓库：[yetone/magpie-releases](https://github.com/yetone/magpie-releases)）
- **官方站点**：[usemagpie.ai](https://usemagpie.ai)
- **开源协议**：MIT（Go 语言编写）
- **收录版本**：`v0.1.6632`（2026-12-16，49.4k+ Stars）
- **归档日期**：2026-12-16
- **本地安装包**：`C:\Users\ZHOU\Downloads\magpie-v0.1.6632-windows-amd64.exe`（已通过官方 `SHA256SUMS` 校验）
- **本地部署路径**：`C:\EXE\magpie`（主程序 `magpie.exe`，已加入用户 `PATH`）
- **桌面快捷方式**：`C:\Users\ZHOU\Desktop\Magpie.lnk`

## 核心定位

把你在各家买的所有 AI 订阅账号（Claude Pro/Max、ChatGPT Plus/Pro、GitHub Copilot、Gemini Code Assist、Antigravity、SuperGrok、GLM/Kimi 编程套餐）与 API Key、本地模型全部汇总到**同一个本地网关（`127.0.0.1:3425`）**，统一暴露给 **100+ 款 AI Agent / IDE / CLI**（Claude Code、Codex、Gemini CLI、Antigravity CLI、Cursor CLI、VS Code、Zed、Cherry Studio、DeepSeek Harness 等）。**一个账号额度用尽时自动无感切换到下一个账号或下一个供应商**，打破“一订阅绑死一客户端”的限制。

## AI 多号切换核心机制

1. **订阅账号池化（Account Pooling）**：
   - 支持在同一 Provider 下添加多个订阅账号或 API Key，也支持自动读取本机已登录的 Agent 凭据（可在 `Settings → Privacy` 关闭自动发现）。
   - 支持命令行与图形界面一键切换账号（`magpie accounts` / `magpie accounts switch <provider> <account>`），无需手动备份覆盖配置文件。
2. **5 种智能路由与无感故障转移（Routing Groups）**：
   - `smart`：在有剩余额度的订阅中，优先用**最快重置额度**的那个号，避免窗口重置浪费；
   - `order`：按顺序用到限额（429/额度耗尽）再自动切下一个；
   - `rotate`：按对话轮次轮询均摊；
   - `usage`：优先用已用量最少的号；
   - `pace`：按周额度剩余速率（每小时可用余量）分配。
   - **Prompt Cache 粘性保持（Stays）**：同一段进行中的对话会尽量钉在同一个账号上，避免频繁切号把 Prompt 缓存打穿导致速度变慢和额度暴增。
   - **每日预热（Daily Warm-up）**：定时触发 Claude / ChatGPT 账号的 5 小时滚动额度窗口，最大化每日可用窗口数。
3. **跨协议转换 + 单账号独立代理（Per-Account Proxy）**：
   - 本地网关原生互转 OpenAI Chat、OpenAI Responses、Anthropic Messages、Gemini 协议（含流式、工具调用与思维链）。
   - 支持**为每个 Key 和每个账号单独配置独立出口代理**，用于多号 IP 隔离。
4. **隐私脱敏与生态插件**：
   - 可选开启本地隐私脱敏（规则 + 本地 CPU 模型），在请求发给厂商前将 API Key、密码、邮箱等替换为占位符，返回时自动还原。
   - 兼容 Bun 插件生态与 OpenCode 认证插件、New API 风格网关中间件，支持 Windows WSL 联动、局域网/Docker 共享与加密同步。

## 避坑与风控提示

- **Antigravity 账号风控极严（重点）**：Google 对第三方直连后台接口抓得很严，Magpie 已撤回高风险的内置直连登录方式，现改为通过本机官方 `agy` CLI 桥接；若频繁轮询或共享 IP 触发 `403`（违反 ToS），极易封号。对于 Antigravity 多号，**Windows 多用户独立环境 + 独立节点**仍比直接用聚合池高频轮询更稳妥。
- **单账号代理隔离注意事项**：虽然支持按账号设代理，但部分社区反馈在直接模式自动切号或插件每日签到等场景下，个别请求或客户端自身环境变量可能未同步切换代理，容易漏流到全局 IP 导致关联风控，使用前务必检查实测出口 IP。
- **默认遥测**：发布版默认每天上报一次匿名使用统计（不含账号/Key/Prompt），可在 `Settings → Privacy` 关闭或设置 `DO_NOT_TRACK=1`。
- **不适合仅单号单工具的用户**：如果你只用一个官方客户端 + 一个官方订阅，无需引入额外网关层；但只要你有 **2 个以上账号** 或想 **把 Claude/ChatGPT/国产 Coding Plan 混用在不同 Agent 里**，Magpie 是目前生态最强的本地开源方案。
