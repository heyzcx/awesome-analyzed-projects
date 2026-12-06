# pymobiledevice3

> 纯 Python 3 实现的 iOS 设备通信、开发者服务与系统调试底层库（技术底座参考）。

- **原项目仓库**：https://github.com/doronz88/pymobiledevice3
- **开源协议**：GPL-3.0
- **收录版本**：`v11.69.1`
- **分类标签**：`底层开发库` `iOS` `Python` `技术参考`
- **归档日期**：2026-12-05

## 核心特点

1. **iOS 17+ 远程开发者隧道（tunneld）**：支持建立 iOS 17 / 18 / 26 所需的 CoreDevice / RemoteXPC 加密隧道与 DDI（开发者磁盘镜像）挂载。
2. **全能命令行与 SDK**：可完成设备信息读取、端口转发、截图录屏、崩溃日志抓取、定位模拟及配合 WebDriverAgent 自动化控制。
3. **社区生态基石**：Windows 上多款开源 iOS 投屏反控工具（包括自动化测试与开发者模式连接工具）都直接或间接基于其协议实现。

## 本地状态与参考定位

- **当前状态**：未单独安装（作为 iOS Windows 控制方案的技术底座参考收录，实操桌面使用已优先采用开箱即用的 `iPhoneMirror`）。
- **适用场景**：需要自行编写 Python 脚本批量管理多台 iOS 设备、挂载 DDI 或对接 WebDriverAgent 自动化时使用。
