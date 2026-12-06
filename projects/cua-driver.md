# Cua Driver (`trycua/cua`)

> 开源跨平台 Computer-Use 底层驱动（Rust 实现，包名 `cua-driver-rs`）：基于操作系统原生无障碍树（Windows UIA / macOS Accessibility / Linux AT-SPI）与截图融合，让 AI Agent 能够在后台无焦点（Background Delivery）检查与操作原生桌面应用及浏览器，并通过 MCP、CLI 或 Python / TypeScript UniFFI SDK 接入。

- **原项目仓库**：https://github.com/trycua/cua （核心子目录：[libs/cua-driver](https://github.com/trycua/cua/tree/main/libs/cua-driver)）
- **官方网站**：https://cua.ai/docs/cua-driver
- **开源协议**：`cua-driver` 本体与语言 SDK 为 **MIT License**；注意同仓的 `Cua Spaces` 与 `cua-driver-bench` 为 **FSL-1.1-MIT**，可选视觉扩展 `cua-perception` 含 **AGPL-3.0-only** 模型组件
- **收录版本**：`cua-driver-rs-v0.73.1`（最新正式版，2026-12-05 发布；仓库 34.4K+ Stars）
- **分类标签**：`Computer-Use` `桌面自动化` `MCP Server` `Rust` `Windows UIA`
- **归档日期**：2026-12-06

## 核心亮点

1. **无障碍树令牌 + 后台无焦点交付（Background Delivery）**：
   - 不像传统 `pyautogui` 只能盲点坐标或暴力抢夺鼠标焦点，`cua-driver` 优先读取原生控件树（Windows 调用 `CUIAutomation`），为每个节点分配带快照版本的 `element_token`（如 `s0000002a:11`）。
   - 当目标应用支持时，通过 `delivery_mode: "background"` 在后台完成点击、填值与状态验证，不打断用户当前在前台窗口的鼠标和键盘工作。
2. **高效率「观察—批量执行—增量验证」闭环**：
   - 支持带 `query` / `max_elements` / `max_depth` 的窄范围 `get_window_state` 读取及 `since: "latest"` 增量刷新（把 ~42K 全量树压缩到 ~2K），显著降低 Agent Token 消耗。
   - 提供 `run_steps`（单次调用串行执行已知多步操作并返回变化量）与 `run_script`（分支、循环、重试脚本化流），并在每步通过 `ActionResult` 区分 `confirmed`（经 UIA ValuePattern 回读确认）与 `unverifiable`。
3. **全生态接入形态（MCP / CLI / 原生 UniFFI SDK）**：
   - **Agent 接口**：内置 `cua-driver mcp`（stdio MCP 服务，支持 `--text-only` 为纯文本模型隐藏截图、仅保留无障碍树）及 `cua-driver call` CLI。
   - **应用嵌入 SDK**：Python（`cua_driver`）与 TypeScript（`@trycua/cua-driver`）通过 UniFFI 直连进程内 Rust 运行时，不强制依赖后台守护进程。
   - **完整自检工具链**：内置 `cua-driver doctor` 一键检查 Session ID、COM 套间模式、UIA 可达性、AppX 代理、PATH 与开机计划任务状态；支持 `ffmpeg + gdigrab` 录制 MP4 操作轨迹。
4. **丰富的周边插件生态**：
   - **Antigravity 插件**：[WeZZard/antigravity-cua-driver](https://github.com/WeZZard/antigravity-cua-driver)（15 Stars）已将其封装为 Antigravity MCP + Skill + `gui-operator` 子智能体。
   - **DSH 插件**：社区已有 [qphotoai/dsh-computer-use-windows](https://github.com/qphotoai/dsh-computer-use-windows)（10 Stars）与 [hfyydd/dsh-cua](https://github.com/hfyydd/dsh-cua) 等适配器。

## 本地部署与访问信息

- **当前状态**：已完成 `v0.73.1` 下载、SHA-256 校验、本地部署与实机运行验证（`doctor` 通过；启动 `serve` 守护进程后，`call get_screen_size '{}'` 与 `call check_permissions '{}'` 均正常返回 `1920x1080@1.25x` 与 `uia: true, post_message: true`）。
- **安装包保存路径**：`C:\Users\ZHOU\Downloads\cua-driver-rs-0.73.1-windows-x86_64-binary.zip`（SHA-256：`7A8CE0F05B86F4AF8D5E13DAA266ACD7DA3F7A926C88541187FE8937E1428AD9`）及 `cua-driver-rs-v0.73.1-checksums.txt`
- **本地部署路径**：`C:\EXE\cua-driver\cua-driver.exe`（同目录含 `cua-driver-uia.exe`、`cua_driver_sdk.dll` 等）
- **桌面快捷方式**：`C:\Users\ZHOU\Desktop\Cua Driver.lnk`（指向部署目录；CLI 工具无图形界面）
- **未加入 PATH**：需用完整路径调用，或自行加入 PATH。
- **Windows 官方安装与预编译包（`v0.73.1`）**：
  - 一键安装命令：`irm https://cua.ai/driver/install.ps1 | iex`
  - Windows x64 独立二进制包：`https://github.com/trycua/cua/releases/download/cua-driver-rs-v0.73.1/cua-driver-rs-0.73.1-windows-x86_64-binary.zip`
  - 完整包（含文档/配套）：`https://github.com/trycua/cua/releases/download/cua-driver-rs-v0.73.1/cua-driver-rs-0.73.1-windows-x86_64.zip`
- **常用诊断与启动命令**：`cua-driver --version`、`cua-driver doctor`、`cua-driver mcp`

## 避坑与注意事项

0. **默认开启遥测**：首次运行即提示 “sends content-free product telemetry by default”，`doctor` 显示 `telemetry: enabled via default`。如介意可执行 `cua-driver telemetry disable`（本机暂未改动）。

1. **Windows 后台交付并非“万能静默”**：根据官方 `WINDOWS.md` 边界说明，像 LibreOffice VCL 等依赖 `GetKeyState` 的应用会丢弃后台 `WM_CHAR`/组合键并触发 `background_unavailable`；`Ctrl+Tab` / `Ctrl+1..9` 等全局快捷键无法按 PID 隔离；部分延迟发布的 AccessKit 控件或 `PostMessage` 文本输入会返回 `effect: "unverifiable"`（立即盲目重试易造成重复输入，必须先重新采样），遇到需要提权/前台交互的窗口需升级为 `delivery_mode: "foreground"` 或直接生成文档后用 `launch_app` 打开。
2. **混合开源许可与 AGPL 传染风险**：虽然 `cua-driver` 本体与 SDK 是 MIT 协议，但同仓的 `Cua Spaces` / `cua-driver-bench` 为 **FSL-1.1-MIT**；尤其是可选视觉识别扩展 **`cua-perception`** 绑定了 **AGPL-3.0-only** 的 OmniParser 检测器，若向第三方分发或网络提供服务会触发 AGPL 源码公开义务，商业/敏感环境切勿随手安装该扩展。
3. **远离已废弃的旧包 `cuabot`**：`trycua/cua` 主 README 明确警示旧 npm 包 `cuabot` 存在已知安全漏洞（*Do not run it*），务必使用新版 Rust 实现的 `cua-driver`。
4. **移除过期 CLI 参数与旧截图工具名**：`cua-driver mcp` 已移除 `--claude-code-computer-use-compat`（传参会直接报错退出），且不再提供独立 `screenshot` 工具，需统一改用 `get_window_state`、`get_desktop_state` 或 `zoom`。
