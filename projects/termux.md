# Termux

- 原仓库：https://github.com/termux/termux-app
- 收录版本：v0.118.3
- 核心亮点：安卓原生 Linux 终端与包管理环境，用于在小米 MIX 2S 上本地 24h 独立托管 AstrBot 与语音桥接
- 本地部署/路径：`C:\Users\ZHOU\Downloads\termux-app_v0.118.3+github-debug_arm64-v8a.apk`（已装入 MIX 2S）
- 避坑提示：首次装包前须执行 `pkg upgrade -y` 避免 `ffmpeg` 等二进制出现 libc++ 符号链接错误；MIUI 需加省电白名单并配 `termux-wake-lock`。
- 归档日期：2026-12-07
