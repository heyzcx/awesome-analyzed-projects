# ESP32 iPhone Agent (`esp32-iphone-agent`)

> 基于 7 美元 ESP32-S3 开发板与 AirPlay 的免越狱、免 Mac 手机自动化操控方案（Handsy / Manina AI）。

- **原项目仓库**：https://github.com/onehumanbeing/esp32-iphone-agent
- **开源协议**：MIT
- **收录版本**：`v1.0.15`
- **分类标签**：`AI Agent` `ESP32` `iOS 自动化` `硬件方案`
- **归档日期**：2026-12-05

## 核心特点

1. **硬件级跨过系统限制**：使用一块低成本 ESP32-S3 开发板通过 USB 或蓝牙 HID 模拟真实物理触控手势，配合 AirPlay 画面回传，无需 Mac、无需开发者账号或越狱（支持 iOS 16.4+）。
2. **脱离电脑独立运行**：固件刷写并配对手机辅助触控后，手机任务可由端侧/云端视觉模型接管执行。
3. **全生态覆盖**：同时提供 iOS TestFlight 应用（Handsy）、Android 应用（Manina AI）以及跨平台 CLI 工具（`esp32agent`）。

## 本地状态与参考定位

- **当前状态**：未安装/未购买硬件（调研排雷记录备忘）。
- **选型区分**：该项目主打 **AI 视觉自动代操作手机**，并非像 `escrcpy` / `iPhoneMirror` 那样给人类用电脑键鼠低延迟手动滑屏；若只是日常电脑键鼠人工操作手机，优先使用 `iPhoneMirror`。
