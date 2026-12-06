# AstrBot

- 原仓库：https://github.com/AstrBotDevs/AstrBot
- 收录版本：v4.30.0-beta.2
- 核心亮点：多平台聊天机器人与 Agent 框架，支持 MCP、人格、TTS 与 OneBot(aiocqhttp) 接入
- 本地部署/路径：`B:\AI\qqbot\AstrBot`（WebUI 6185，OneBot 反向 WS 6199，已接入 dsh-phone-agent MCP）
- 避坑提示：已配置 OurFreeModel 网关(18900)、Edge TTS(zh-CN-XiaoyiNeural)、大肥鱼人格。避坑：`astrbot_plugin_face_convert` 依赖已移除的 `session_llm_manager`，在 v4.30 beta 下无法加载，已移至 `C:\EXE\dafeiyu-astrbot\disabled_face_convert`。
- 归档日期：2026-12-06
