# dsh-douyin-agent（大肥鱼抖音助手）

> DeepSeek Harness（`dsh`）原生抖音助手插件（包名 `dsh-douyin-browser-local`）及同名独立 Windows 桌面应用。可在专用 Microsoft Edge 中自主刷抖音、采样画面并按人格更新兴趣记忆，支持好友私信/群聊互动、观看日报与独立任务对话。

- **原项目仓库**：https://github.com/LockyBee/dsh-douyin-agent
- **开源协议**：MIT
- **收录版本**：`v1.5.0`（npm 包名 `dsh-douyin-browser-local`，GitHub 114+ Stars）
- **分类标签**：`DSH 插件` `抖音自动化` `AI Agent`
- **归档日期**：2026-12-06

## 核心特点

1. **双形态与共享记忆**：
   - DSH 插件版（`dsh-douyin-browser-local`）与独立 Windows 桌面软件（`Dafeiyu-Douyin-API`）共用人格卡（`role-card.md`）、兴趣状态（`state.json`）、观看用量与许可好友名单（默认共享 SQLite 库）。
2. **可控的自主刷抖音**：
   - 通过 Playwright 驱动本地专用 Microsoft Edge 浏览抖音电脑版，支持设定允许时段（最多 16 个窗口）、每日观看分钟数与每日模型请求数上限。
3. **好友互动与自主分享**：
   - 支持针对本地用户勾选的许可好友/群聊回复消息（群聊需 `@` 或叫设定昵称才触发），并可在观看期间通过官方面板自主分享原生作品卡片（同作品同会话自动去重）。
4. **观看日报与音频可选转写**：
   - 支持基于实际留存记录生成本地 Markdown 日报（不额外消耗模型 Token），并可选配本地 Whisper 或云端 MiMo/MiniMax 进行音频对白转写。

## 本地状态与部署提示

- **当前状态**：
  - 已作为 DSH 插件安装至 `C:\AI\Deepseek\config\profiles\web`（`dsh-douyin-browser-local@1.5.0`）
  - 独立 Windows 便携版已下载并完成 SHA-256 校验，保留于 `C:\Users\ZHOU\Downloads\Dafeiyu-Douyin-API-1.5.0-win-x64.exe`
  - 独立桌面端已部署至 `C:\EXE\dsh-douyin-agent\Dafeiyu-Douyin-API.exe`，桌面快捷方式：`大肥鱼抖音助手.lnk`，已实测启动无崩溃
- **避坑提醒**：
  - 独立版主模型 Key 与音频 Key 需自行配置（支持兼容 OpenAI 协议且支持图像理解的模型）；抖音登录与验证码需由用户在专用 Edge 窗口中手动完成。
  - 公开评论开关默认关闭，开启前请留意每日尝试次数限制；软件为第三方开源适配，并非 DeepSeek 官方发行版。
