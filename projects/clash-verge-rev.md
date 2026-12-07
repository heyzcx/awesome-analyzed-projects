# Clash Verge Rev

- **原项目仓库**：[clash-verge-rev/clash-verge-rev](https://github.com/clash-verge-rev/clash-verge-rev)
- **收录版本**：`v2.5.10`（Windows x64）
- **归档日期**：2026-12-07
- **项目分类**：`网络代理` `Mihomo` `Tauri` `跨平台`

## 核心亮点

- **现代 Tauri + Rust 架构**：相比旧版 Electron 代理客户端内存占用更低、启动更快，原生支持 Windows / macOS / Linux。
- **内置 Mihomo (Clash.Meta) 双内核**：随包附带 `verge-mihomo.exe` 稳定内核与 `verge-mihomo-alpha.exe` Alpha 内核，完整支持 VLESS / Reality / Hysteria2 / TUIC / WireGuard 等现代协议。
- **可视化订阅与分流管理**：支持多订阅配置切换、Merge / Script 覆写规则、TUN 虚拟网卡模式、系统代理一键切换及节点延迟批量测速。

## 本地部署与安装包路径

- **官方安装包保留路径**：`C:\Users\ZHOU\Downloads\Clash.Verge_2.5.10_x64-setup.exe`
- **本地绿色部署目录**：`C:\EXE\VPN\ProxyClients\Clash-Verge-Rev`（使用 7-Zip 对官方 NSIS 安装包无痕解包，未写入系统卸载注册表）
- **主程序路径**：`C:\EXE\VPN\ProxyClients\Clash-Verge-Rev\clash-verge.exe`
- **一键启动脚本**：`C:\EXE\VPN\ProxyClients\启动_ClashVergeRev.bat`
- **桌面快捷方式**：`C:\Users\ZHOU\Desktop\Clash Verge Rev.lnk`

## 避坑与使用提示

- **官方便携包变更**：从 v2.5.x 起，官方 Release 不再单独提供 Windows `.zip` 压缩包，仅发布 NSIS 安装包（`x64-setup.exe` 依赖系统 WebView2，Win11 已预装；`fixed_webview2-setup.exe` 内置 WebView2）。用 7-Zip 解包即可免安装运行，清理 `$PLUGINSDIR`、`$TEMP` 与 `uninstall.exe` 后即为干净的绿色目录。
- **便携模式说明**：经核查 `v2.5.10` 源码 `src-tauri/src/utils/dirs.rs`，当前版本 `app_home_dir()` 直接使用系统数据目录 `%APPDATA%\io.github.clash-verge-rev.clash-verge-rev` 存放配置与日志（旧版便携模式标识逻辑已移除）。目录内已按约定预置 `.portable` 标记文件；如需多机迁移配置，可直接使用软件内置的「备份与恢复 / WebDAV 同步」功能。
- **与现有代理共存**：同时安装多个代理客户端（如 v2rayN / NekoBox）时，避免同时开启「系统代理」或「TUN 模式」，并留意本地混合端口（默认 `7897`）不要冲突。
