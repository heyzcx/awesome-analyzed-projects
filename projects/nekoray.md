# NekoBox for PC (MatsuriDayo/nekoray)

- **原项目仓库**：[MatsuriDayo/nekoray](https://github.com/MatsuriDayo/nekoray)
- **收录版本**：`4.0.1`（`nekoray-4.0.1-2024-12-12-windows64.zip`）
- **归档日期**：2026-12-07
- **项目分类**：`网络代理` `sing-box` `Qt6` `绿色便携`

## 核心亮点

- **原生绿色便携设计**：基于 Qt6 + C++ 构建，解压即用，所有订阅、节点、路由规则与运行日志全部保存在同级 `config\` 目录内，不污染系统 `AppData` 或注册表。
- **内置 `sing-box` 核心**：通过 `nekobox_core.exe` 驱动，支持 Shadowsocks、VMess、VLESS（含 Reality）、Trojan、Hysteria / Hysteria2、TUIC、WireGuard 等主流协议及自定义 JSON 出站。
- **轻量实用**：内置 `geoip.dat` / `geosite.dat` / `geoip.db` / `geosite.db` 规则库，支持订阅分组管理、批量真连接测速、链式代理与 TUN 模式。

## 本地部署与安装包路径

- **官方压缩包保留路径**：`C:\Users\ZHOU\Downloads\nekoray-4.0.1-2024-12-12-windows64.zip`
- **本地便携部署目录**：`C:\EXE\VPN\ProxyClients\NekoBox`（已去除压缩包顶层多余嵌套目录）
- **主程序路径**：`C:\EXE\VPN\ProxyClients\NekoBox\nekobox.exe`
- **便携数据目录**：`C:\EXE\VPN\ProxyClients\NekoBox\config`（已实测首次启动自动生成 `dashboard`、`groups`、`profiles`、`routes_box` 与 `neko.log`）
- **一键启动脚本**：`C:\EXE\VPN\ProxyClients\启动_NekoBox.bat`
- **桌面快捷方式**：`C:\Users\ZHOU\Desktop\NekoBox.lnk`

## 避坑与使用提示

- **主程序文件名变化**：仓库名仍为 `nekoray`，但 `4.0.1` 版本解压后的主程序已统一命名为 `nekobox.exe`（内核为 `nekobox_core.exe`），并非旧版的 `nekoray.exe`。
- **TUN 模式权限**：如需启用 TUN 虚拟网卡全局接管，需要以管理员权限运行 `nekobox.exe`。
- **端口冲突排查**：默认本地入站端口（如 `2080`）与系统代理开关注意不要与 v2rayN / Clash Verge Rev 同时启用。
