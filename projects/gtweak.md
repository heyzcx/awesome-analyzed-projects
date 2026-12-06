# GTweak (`Greedeks/GTweak`)

> 基于 C# / WPF（`.NET Framework 4.8` + `WPF-UI`）打造的开源便携式 Windows 10/11 全能系统精简、隐私反遥测、服务优化与界面定制工具（原生支持简体中文界面）。

- **原项目仓库**：https://github.com/Greedeks/GTweak
- **开源协议**：BSD-3-Clause License
- **收录版本**：`5.5.8`（发布于 2026-11-20；1,880+ Stars）
- **分类标签**：`Windows 优化` `系统精简` `反遥测` `WPF` `C#`
- **归档日期**：2026-12-06

## 核心亮点

1. **单文件免安装便携设计 + 原生多语言（含简体中文）**：
   - 基于 Windows 10/11 自带的 `.NET Framework 4.8` 构建，利用 `Costura.Fody` 将依赖打包进约 **6.59 MiB** 的单文件 `GTweak.exe`，双击以管理员身份即可运行，内置 `zh-cn` 简体中文语言包与全局模糊搜索（`FuzzySearchService`）。
2. **覆盖六大维度的深度 Windows 调优（`Modules/Tweaks/`）**：
   - **隐私与反遥测（`ConfidentialityTweaks`）**：一键关闭 Windows、NVIDIA、Intel 的后台遥测、诊断计划任务与事件收集，并支持通过 `hosts` 与防火墙屏蔽微软遥测域名。
   - **预装精简与去 AI 化（`AppxPackageHandler`）**：卸载 Windows 10/11 预装 UWP 应用、OneDrive、Edge，以及禁用/移除 Cortana、Copilot 与 Windows Recall。
   - **服务、更新与安全开关（`ServicesTweaks` / `DefenderTweaks`）**：暂停或禁用 Windows Update 并清理更新缓存、精简非必要系统服务；支持关闭 Windows Defender（含 `AclPermissionsBackup` 备份原始权限以便恢复）、SmartScreen、VBS（基于虚拟化的安全性）与 UAC。
   - **硬件性能与体验修复（`SystemTweaks` / `InterfaceTweaks`）**：开启「卓越性能」电源计划、关闭鼠标指针加速/粘滞键、修复 **Realtek 声卡省电导致的播放首秒延迟/爆音**，以及定制任务栏布局、主题与关闭系统广告横幅/SCOOBE 弹窗。
3. **系统维护、配置导入导出与高权限执行器**：
   - 内置内存清理（`MemoryCleaner`）、NTFS 磁盘压缩省空间（`NTFSCompressor`）、硬件实时监控（`HardwareProvider` / `MonitoringProvider`）、系统还原点管理（`SystemRestoreService`）与注册表导出备份（`RegistryExporter`）。
   - 内置 `TrustedInstaller.cs`、`TakingOwnership.cs` 与文件句柄解锁器（`UnlockHandleHelper`），支持直接以 `TrustedInstaller` 最高系统权限运行自定义 `.ps1` / `.bat` / `.cmd` / `.reg` 脚本，并支持将整套勾选方案导出/导入为装机预设配置文件。

## 本地部署与访问信息

- **当前状态**：已完成源码模块与系统风险审计（暂未下载部署至本地 `C:\EXE`，以免触发 Windows Defender 拦截或误操作破坏环境）。
- **官方下载（`v5.5.8`）**：
  - 单文件便携版：`https://github.com/Greedeks/GTweak/releases/download/5.5.8/GTweak.exe`（约 6.59 MiB）
  - 压缩包版：`https://github.com/Greedeks/GTweak/releases/download/5.5.8/GTweak.zip`（约 4.56 MiB）
- **运行前置条件**：Windows 10（Build 18362.116+）/ Windows 11 原版系统、`.NET Framework 4.8`、必须以管理员身份运行。

## 避坑与高危注意事项（必看）

1. **严禁在本机勾选「卸载 Edge 及 WebView2」**：`GTweak` 的 Edge 卸载项会连带彻底移除系统 **WebView2 Runtime**！而本机已部署的 **一二和布布 (`YIERBUBU`) 桌宠、Tauri 架构客户端（如 OurFreeModel 桌面端）及众多现代软件均强依赖 `msedgewebview2.exe`**，一旦误删会导致这些软件全部瘫痪无法打开。
2. **Windows Defender 与杀软必报拦截**：因程序集成了 `TrustedInstaller` 提权、修改 Defender ACL 权限及 `WinLicenseHandler`（HWID/KMS 激活）功能，Windows Defender 与主流杀软普遍会将其拦截报毒（官方 README 明确提示需手动添加排除项）。下载或运行前请务必核对官方 GitHub Release 来源。
3. **调优前必须先创建系统还原点**：涉及禁用系统服务、关闭 VBS / Defender 或修改底层注册表属于深水区操作，改动前务必先通过软件内置的 `SystemRestoreService` 创建还原点，且一次不要盲目全选；切勿在第三方魔改/精简版 Windows 镜像上混用。
4. **谨慎禁用 IPv6 与网络组件**：软件内含禁用 IPv6 / Teredo / 系统诊断服务选项；在运行 `singbox_tun` 代理隧道或局域网互传（`LocalSend` / `NekoDrop`）的机器上，无故关闭底层网络协议栈可能引发本地发现或分流异常。
