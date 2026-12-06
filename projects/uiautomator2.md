# uiautomator2（Android UI 自动化与节点树引擎）

> 基于 Android UIAutomator 框架封装的高速 Python 自动化测试与 UI 节点树解析库，单次提取全屏控件层级树仅需约 1 秒左右（相比原生 `adb shell uiautomator dump` 快数倍），广泛用于 AI Agent 手机控制与界面定位。

- **原项目仓库**：https://github.com/openatx/uiautomator2
- **开源协议**：MIT
- **收录版本**：`v3.9.0`（GitHub 8.5K+ Stars）
- **分类标签**：`Android 自动化` `Python 库` `AI Agent`
- **归档日期**：2026-12-06

## 核心特点

1. **高速 UI 节点树抓取**：
   - 通过设备端常驻轻量化服务直接序列化 `dump_hierarchy()`，相比每次冷启动 `adb shell uiautomator dump && adb pull` 快约 8 倍，大幅降低 AI 控制手机的每步延迟。
2. **丰富的控件属性与内建 ADB 运行时**：
   - 自动附带 `adbutils` 及二进制 `adb.exe`，可直接解析控件 `text`、`content-desc`、`bounds`、`clickable` 与当前前台包名。

## 本地状态与部署提示

- **当前状态**：已安装至本机 Python 3.12（`uiautomator2==3.9.0` + `pillow==13.0.0` + `adbutils==2.12.0`），并已整合为 `C:\EXE\dsh-phone-agent` 的核心依赖（挂载为 DSH `web` profile 插件 `dsh-phone-agent`）。
- **避坑提醒**：
  - 抖音等高频重绘 App 的节点树偶发滞后于真实画面（返回上一页控件列表），**务必将节点树坐标与实时截图结合使用**。
  - 小米 / Redmi（MIUI / HyperOS）设备除了「USB 调试」外，必须在开发者选项开启 **「USB 调试（安全设置）」**，否则点击与输入操作会静默失败。
