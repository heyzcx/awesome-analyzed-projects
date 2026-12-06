# QtScrcpy

> 基于 Qt 与 `scrcpy` 的安卓实时投屏、多设备群控与手游键鼠映射工具。

- **原项目仓库**：https://github.com/barry-ran/QtScrcpy
- **开源协议**：Apache-2.0
- **收录版本**：`v4.2.1`
- **分类标签**：`投屏反控` `Android` `群控` `按键映射`
- **归档日期**：2026-12-05

## 核心特点

1. **多机批量群控**：支持同时连接多台安卓手机并同步批量操作，适合多设备测试或批处理场景。
2. **游戏键鼠映射**：内置 `keymap` 脚本机制，可将键盘 WASD、鼠标视角与点击映射为手机屏幕触控手势。
3. **绿色便携开箱即用**：官方直接提供包含 `adb.exe` 与 `scrcpy-server` 的 Windows 便携压缩包，解压即可运行。

## 本地部署信息

- **安装包保存路径**：`C:\Users\ZHOU\Downloads\QtScrcpy-win-x64-v4.2.1.zip`
- **本地部署目录**：`C:\EXE\QtScrcpy`
- **主程序入口**：`C:\EXE\QtScrcpy\QtScrcpy.exe`
- **桌面快捷方式**：`C:\Users\ZHOU\Desktop\QtScrcpy.lnk`

## 使用与避坑提示

- 单机日常办公反控优先用界面更现代的 **Escrcpy**；需要**多台安卓同步群控**或**手游自定义键鼠映射**时再启动 QtScrcpy。
- 同 `Escrcpy` 一样，部分国产机型需额外打开「USB 调试（安全设置）」才允许鼠标点击控制。
