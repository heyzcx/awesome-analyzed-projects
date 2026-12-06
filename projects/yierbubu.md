# 一二和布布 (`RedIce007/YIERBUBU`)

> 基于 Rust + Tauri v2 + TypeScript Canvas 2D 打造的轻量透明置顶「一二和布布」桌面敲键盘宠物，支持双角色 4.7 秒交接换班、3D 透视按键投影、揉头捏脸互动与 9 种生态待机彩蛋。

- **原项目仓库**：https://github.com/RedIce007/YIERBUBU
- **开源协议**：MIT License
- **收录版本**：`v0.1.0`（Release，发布于 2026-12-03）/ `main` 最新提交 `bdc839a`（2026-12-06）
- **分类标签**：`桌面宠物` `Tauri v2` `Rust` `TypeScript` `MIT`
- **归档日期**：2026-12-06

## 核心亮点

1. **轻量原生技术栈（Tauri v2 + Canvas 2D）**：
   - 采用 Rust（Tauri v2）构建无边框透明置顶桌面容器，前端以纯 TypeScript + Canvas 2D 驱动高精度精灵图渲染与物理缓动。
   - 打包体积极其克制：Windows `v0.1.0` NSIS 安装包仅约 **2.46 MiB**（`2,577,022` bytes），macOS Universal DMG 约 **5.92 MiB**。
2. **安全、低延迟的全局键鼠监听实现**：
   - Windows 端（`src-tauri/src/pet_input/windows.rs`）放弃容易触发杀软误报或影响输入延迟的低级全局钩子（`WH_KEYBOARD_LL`），改用不可见消息窗口（`HWND_MESSAGE`）配合 **Windows Raw Input API**（`RIDEV_INPUTSINK | RIDEV_DEVNOTIFY`）接收物理键鼠事件，并对鼠标移动做 `16 ms` 节流采样。
   - 仅在内存中把键鼠动作映射为桌宠动画状态，**不记录也不联网上传任何输入内容**，配置持久化保存在 `%APPDATA%\local.yierbubu.app\desktop.json`。
3. **双角色交接换班与丰富互动手感**：
   - **一二 & 布布双角色**：拥有各自专属配色键帽、小鼠、转椅与光效（一二粉光 / 布布白光）；切换角色时完整播放 4.7 秒跳椅击掌交接动画。
   - **细腻微互动**：支持连续速打 3 秒“努力爆汗”、随输入键位转动视线、左键按住头顶揉头软弹、按住左侧脸颊拖拽捏脸（`main` 分支升级至 3x 高清图）、开启默认关闭的 3D 透视按键投影，以及开机「粗现」与退出「蹬桌下班」演出。
4. **9 种生态待机彩蛋时间轴**：
   - **短待机（闲置 25–45 秒触发）**：随机喝热茶、吸珍珠奶茶、伸懒腰、低权重吹口哨、一二专属补妆、布布专属抠鼻屎。
   - **长待机（无操作满 2 分钟）**：在转椅摸鱼与左右放风偷偷玩手机之间轮换。
   - **深夜 / 深度打盹（`23:00–05:00` 满 2 分钟或任意时段满 8 分钟）**：趴桌飘 `Zzz`，任意键鼠输入立即惊醒回工位。
5. **Windows「游戏模式」与高实用性托盘控制**（`main` 分支新增）：
   - 针对以管理员权限运行的大型游戏导致普通权限桌宠无法接收 Raw Input 的痛点，`src-tauri/src/game_mode.rs` 实现了带单实例锁等待与 `WEBVIEW2_USER_DATA_FOLDER` 配置文件隔离的一键提权重启「游戏模式」。
   - 支持无级缩放（25%–150%）、始终置顶、透明度调节、键鼠方向正反切换、鼠标穿透、隐藏/暂停响应与多屏防越界记忆。

## 同类“一二布布”开源项目横向参考

- [Boxjod/box2audio-0](https://github.com/Boxjod/box2audio-0)（88 Stars，MIT）：Python 开发的一二布布语音包合成工具。
- [Li-Jiangjiu/YierBubu](https://github.com/Li-Jiangjiu/YierBubu)（60 Stars，MIT）：支持 macOS 14+ 与 Windows 10/11 的键鼠互动桌面陪伴（暂未提供预编译 Release）。
- [funAgent/ai-bubu](https://github.com/funAgent/ai-bubu)（30 Stars，MIT）：Tauri + Vue 3 打造，专门追踪 Cursor / Claude Code / Codex / Trae 等 AI 编码活动并将其转化为布布的跑动步数。

## 本地部署与访问信息

- **当前状态**：已完成官方 `v0.1.0` 安装包下载、SHA-256 校验、静默安装至 `C:\EXE\YIERBUBU` 与实机启动校验（`yierbubu.exe` 与内嵌 `msedgewebview2.exe` 均正常运行）。
- **安装包保存路径**：
  - `C:\Users\ZHOU\Downloads\YIERBUBU_0.1.0_x64-setup.exe`（SHA-256：`FD6F59D5399BAD39179E9EC6A24EA33CD700369045C1FDAF865522035F0B6577`）
  - `C:\Users\ZHOU\Downloads\YIERBUBU-v0.1.0-SHA256SUMS.txt`
- **本地部署路径**：`C:\EXE\YIERBUBU\yierbubu.exe`（配置保存于 `%APPDATA%\local.yierbubu.app\desktop.json`）
- **桌面快捷方式**：`C:\Users\ZHOU\Desktop\YIERBUBU.lnk`
- **官方下载（`v0.1.0`）**：
  - Windows NSIS 安装包：`https://github.com/RedIce007/YIERBUBU/releases/download/v0.1.0/YIERBUBU_0.1.0_x64-setup.exe`
  - macOS Universal DMG：`https://github.com/RedIce007/YIERBUBU/releases/download/v0.1.0/YIERBUBU_0.1.0_universal.dmg`
  - 校验文件：`https://github.com/RedIce007/YIERBUBU/releases/download/v0.1.0/SHA256SUMS.txt`
- **从源码构建**：需 **Node.js 18+** 与 **Rust (`cargo`)**，在项目根目录执行 `npm install` 后运行 `npm run tauri:dev`（预览）或 `npm run tauri:build`（生成 Windows NSIS 安装包）。

## 避坑与注意事项

1. **`v0.1.0` 官方安装包与 `main` 分支存在明显功能代差**：`v0.1.0` Release 发布于 2026-12-03，而随后（12-04 至 12-06）仓库连续提交了 **3x 高清捏脸互动、伸懒腰/吹口哨/补妆/抠鼻屎待机动作、Windows 游戏模式提权、透明度调节、键鼠反向切换以及 Windows 边框修复**。如果希望体验全部新特性，建议拉取 `main` 分支自行 `npm run tauri:build` 编译，或等待作者发布下一个正式 Release。
2. **管理员窗口穿透限制**：若你经常游玩以管理员身份运行的游戏，在非「游戏模式」下普通权限桌宠可能无法捕获前台输入或被游戏覆盖，需通过设置中的「游戏模式」提权重启（需确认 UAC 弹窗）。
3. **macOS 权限与签名提醒**：macOS 版未经 Apple 公证，且开启后台全局键鼠同步需要在「系统设置 → 隐私与安全性 → 输入监控」手动授予权限；本地构建采用临时签名，每次重编后需重置 `tccutil reset ListenEvent local.yierbubu.desktop`。
4. **IP 版权与非商业边界**：代码采用 MIT 协议开源，但“一二和布布”角色形象为知名商业/网络表情包 IP，项目仅供个人桌面陪伴与学习交流，不可将角色素材用于商业用途。
