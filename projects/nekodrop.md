# NekoDrop

> 使用笔记本自带无线网卡在 Windows 上原生收发 AirDrop，且支持多品牌手机互传生态。

- **原项目仓库**：https://github.com/zheznanohana/nekodrop
- **收录版本**：`v2.7.1`
- **分类标签**：`跨端互传` `AirDrop` `Windows 工具` `局域网传输`
- **归档日期**：2026-12-05

## 核心特点

1. **Windows 原生 AirDrop**：直接驱动兼容的内置 PCIe / CNVi 无线网卡（Intel、Realtek RTL8852BE/CE、MediaTek MT7902 等），无需外置 USB 网卡、虚拟机或 Mac。
2. **并发模式支持**：部分 Intel 与 MediaTek 网卡支持在同一张无线网卡上同时维持 Wi-Fi 上网与 AirDrop 收发。
3. **纯用户态设计**：基于 UMDF 寄存器代理驱动与用户态无线电后端，无需关闭 Secure Boot 或开启 Windows 测试模式，卸载或出错可一键恢复 Windows 原厂 Wi-Fi。
4. **多生态扩展（实验性，默认关闭）**：支持小米澎湃 OS 互传、Google Quick Share、华为分享、LocalSend v2 及跨生态规则中继。

## 本机兼容性与部署信息

- **本机无线网卡核验**：`Killer(R) Wi-Fi 6 AX1650i 160MHz Wireless Network Adapter (201NGW)`（`PCI\VEN_8086&DEV_43F0`），设备 ID `43F0` 位于官方原生支持列表。
- **安装包保存路径**：`C:\Users\ZHOU\Downloads\nekodrop-2.7.1-setup.exe`
- **目标部署目录**：`C:\EXE\NekoDrop`
- **系统依赖提醒**：官方仅提供 Inno Setup 安装包（需管理员权限安装 UMDF 代理驱动、TAP-Windows 虚拟网卡、防火墙规则与 `NekoDropService` 服务）。

## 快速安装命令

若需安装至目标目录并自动创建桌面快捷方式，在提示 UAC 提权时点击允许即可：

```cmd
"C:\Users\ZHOU\Downloads\nekodrop-2.7.1-setup.exe" /SILENT /NORESTART /DIR="C:\EXE\NekoDrop" /TASKS="desktop" /SHOWAPP
```
