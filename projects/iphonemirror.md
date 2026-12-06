# iPhoneMirror

> Windows 上基于 USB 与 AirPlay 实时投屏并反控 iPhone/iPad 的开源工具，支持 D3D11 预览、多设备独立窗口与按键映射。

- **原项目仓库**：https://github.com/RayrenSX/iPhoneMirror
- **开源协议**：GPL-3.0
- **收录版本**：`v1.8.5-pre7`
- **分类标签**：`投屏反控` `iOS` `Windows 工具`
- **归档日期**：2026-12-05

## 核心特点

1. **双控制引擎覆盖新老 iOS**：
   - **iOS 17.4+（iOS 18 / iOS 26）**：支持 USB / 无线原生开发者 HID 触控，无需安装 WebDriverAgent、无需 Apple ID 签名、无 7 天掉签问题，也无需挂蓝牙小白点。
   - **iOS 17.4 以下（如 iOS 16）**：提供内置蓝牙外设控制 + 辅助触控兜底。
2. **高质量画面与音效**：支持 USB QuickTime 与 AirPlay 投屏、声音回传、多设备独立窗口、OBS 虚拟摄像头输出及自带驱动管理界面。
3. **开源中文维护**：相比早期实验性小仓库（如 `phh235/iphone-mirror-windows`），社区活跃度高、向导清晰且内置驱动一键安装流程。

## 本地部署信息

- **安装包保存路径**：`C:\Users\ZHOU\GOOGLE\ios-mirror-tools\iPhoneMirror-Setup-v1.8.5-pre7-x64.exe`
- **本地安装目录**：`C:\Users\ZHOU\AppData\Local\Programs\iPhoneMirror`
- **主程序入口**：`C:\Users\ZHOU\AppData\Local\Programs\iPhoneMirror\iPhoneMirror.exe`
- **桌面快捷方式**：`C:\Users\ZHOU\Desktop\iPhoneMirror.lnk`

## 使用与避坑提示

- 首次连接 USB 需在软件左侧 **「驱动」** 中一键安装 USB 采集驱动，并在提示时重插数据线；同时关闭其他抢占苹果 USB 端口的助手类进程（如爱思投屏）。
- 使用有线原生触控（iOS 17.4+）需在手机端开启 **开发者模式**，并挂载对应系统版本的开发者磁盘镜像（DDI）；若下载或挂载 DDI 报错，可暂时关闭本地 TUN 代理（如 `singbox_tun`）再试。
- 拆出独立窗口若遇到无法点击，可 **右键窗口 → 固定窗口**；游戏场景若开启游戏内麦克风可能影响 USB 投屏帧率。
