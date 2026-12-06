# JevChat Windows (`jev-chat-windows`)

> `jev-chat/jev-chat-jarvis` 生态的 Windows 桌面旁挂式聊天辅助决策客户端：通过窗口截图 + 本地离线 RapidOCR 读取当前微信或 KakaoTalk 对话，经 Jev 意图/风险判断后给出 3 条候选回复并一键填入输入框，发送键永远交由用户手动控制。

- **原项目仓库**：https://github.com/jev-chat/jev-chat-windows（母生态：[jev-chat/jev-chat-jarvis](https://github.com/jev-chat/jev-chat-jarvis)）
- **开源协议**：MIT（具体许可与署名条款见发行目录 `LICENSE` / `NOTICE`）
- **收录版本**：`v0.1.12`（2026-09-28 发布）
- **分类标签**：`AI 助手` `Windows 客户端` `离线 OCR` `微信辅助` `Jev`
- **归档日期**：2026-12-06

## 核心特点

1. **只读截图 + 本地离线 OCR，隐私边界清晰**：
   - 采用 Windows 窗口截图结合离线 **RapidOCR（中英文模型）**识别微信窗口气泡颜色与发言内容（亦支持 KakaoTalk + `Windows.Media.Ocr`），识别过程完全在本地完成，不上传截图文件、不侵入微信内存或注入钩子。
   - **发送永远手动**：点击候选回复仅将其填入聊天输入框，绝不自动替用户按发送键。
2. **「先判断、再起草、再排序」双阶段模型管线**：
   - **第一阶段（判断 · Jev）**：通过 OpenRouter 或 TypeSafe 直连调用 Jev 判断模型，评估对方真实意图、情绪紧张度、风险及三条候选的胜出概率。
   - **第二阶段（起草 · LLM）**：默认直连 **DeepSeek 官方 API**（国内响应快、单次几厘钱，亦兼容 OpenAI / Anthropic / Gemini 接口格式），结合用户设定的关系类型（恋人 / 朋友 / 同事 / 家人 / 自定义）生成三档候选回复；仅在收到对方新消息时触发调用，空闲期间零消耗。
3. **随切随跟的旁挂交互与群聊支持**：
   - 自动跟随当前激活的微信会话窗口，支持群聊发言人识别与「群聊指定回复对象」，并提供「已暂停」一键静默开关与界面中韩双语即时切换。

## 本地状态与部署提示

- **安装包保存路径**：`C:\Users\ZHOU\Downloads\jev-chat-windows-v0.1.12.zip`
- **本地部署目录**：`C:\EXE\jev-chat-windows`
- **主程序入口**：`C:\EXE\jev-chat-windows\jev-chat-windows.exe`
- **桌面快捷方式**：`C:\Users\ZHOU\Desktop\JevChat Windows.lnk`
- **运行校验结果**：`jev-chat-windows.exe` 已实测正常拉起并驻留运行，无报错闪退。
- **避坑提醒**：
  - **Key 存储位置**：首次启动需填写 `JEV_API_KEY`（OpenRouter 或 TypeSafe）与 `LLM_API_KEY`（如 DeepSeek API Key），程序将两把 Key 写入 Windows 用户环境变量（`HKCU\Environment`），其余配置存放在 exe 同目录 `config.json`。
  - **SmartScreen 拦截**：由于 exe 未购买商业代码签名，首次双击若被 Windows SmartScreen 提示，点击「更多信息」→「仍要运行」即可。
  - **窗口要求与账号风险**：使用时需保持 PC 微信主窗口处于开启且非最小化状态；注意第三方辅助工具存在与平台用户协议冲突的理论风险，请合理控制使用场景。
