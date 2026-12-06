# SnipIt

> 轻量便携的 Windows 桌面截图、标注编辑、GIF 录屏与离线 OCR 工具（提供 WPF 经典版与 WinUI 3 双版本）。

- **原项目仓库**：https://github.com/svrforum/snipit
- **开源协议**：MIT License
- **收录版本**：`v2.7.0`（发布于 2026-09-16）
- **分类标签**：`Windows 工具` `截图与标注` `GIF 录屏` `离线 OCR` `C# / .NET 9`
- **归档日期**：2026-12-06

## 核心亮点

1. **双 UI 架构并行交付（WPF + WinUI 3）**：
   - `SnipIt.exe`（WPF 版，约 77.5 MiB）：延续传统桌面操作流，经过既有回归测试验证，适合追求稳妥体验的用户。
   - `SnipIt-WinUI.exe`（WinUI 3 / Windows App SDK 1.8 版，约 247 MiB）：提供更紧凑的主界面、编辑器窗口复用、工具专属光标（十字/I-beam/箭头）、编辑/撤销结果自动写回同一历史条目，以及托盘退出前自动落盘保存。
   - 两者均为 x64 自包含单文件便携 EXE（`SelfContained` + `PublishSingleFile`），无需预先安装 .NET 9 运行时。

2. **多模式屏幕捕获与静默模式**：
   - 支持全屏截图（默认 `PrintScreen`）、活动窗口截图（`Alt + PrintScreen`）、区域选区截图（`Ctrl + Shift + C`）与多显示器支持。
   - 支持可调节背景遮罩暗度（0~100%）、8 种放大镜位置与是否包含鼠标指针。
   - **静默模式（Silent Mode）**：截图后跳过编辑窗口直接写入剪贴板并弹出 Toast 提示，按 `E` 键可随时唤醒编辑器。

3. **内置标注编辑器与 GIF 录屏**：
   - 提供选择（`V`）、画笔（`P`）、箭头（`A`）、直线（`L`）、矩形（`R`）、椭圆（`E`）、文字（`T`）、荧光笔（`H`）、马赛克/模糊（`M`）、裁剪（`C`）及撤销/重做，工具快捷键支持自定义。
   - `v2.7.0` 为双版本均加入了荧光笔自由曲线与微抖动水平自动修正，按住 `Shift` 可强制水平锁定。
   - 内置区域 GIF 录制（`Ctrl + Shift + G`，支持 15/30/60fps，基于 `AnimatedGif`），并通过原始像素缓冲复用与重复帧合并降低长帧内存占用。

4. **Windows 原生离线 OCR 与历史管理**：
   - 基于 `Windows.Media.Ocr` 实现离线文字识别，无需联网或外部 API，可识别系统已安装语言包对应的 26+ 种语言。
   - 截图历史列表采用按需异步解码与最近 32 张缩略图缓存上限策略，兼顾浏览流畅度与内存占用。

5. **带校验的应用内在线更新**：
   - 自动检查 GitHub Release 正式版，WPF 与 WinUI 版分别只匹配对应资产（`SnipIt.exe` / `SnipIt-WinUI.exe`），下载后校验 `SHA256SUMS.txt` 与资产 digest，替换前保留 `.previous-*` 回滚备份。

## 本地部署与使用信息

- **当前状态**：已部署并验证运行（WPF 便携版 `v2.7.0`，进程驻留与无响应检测均正常）。
- **安装包保存路径**：
  - `C:\Users\ZHOU\Downloads\SnipIt-v2.7.0.exe`（SHA-256：`63C40F518FC5BA17CD068160F3833BBBB15452D77E12847A9F559B8FFAE24E3E`）
  - `C:\Users\ZHOU\Downloads\SnipIt-v2.7.0-SHA256SUMS.txt`
- **本地部署路径**：`C:\EXE\SnipIt\SnipIt.exe`
- **桌面快捷方式**：`C:\Users\ZHOU\Desktop\SnipIt.lnk`
- **官方下载（v2.7.0）**：
  - WPF 便携版：`https://github.com/svrforum/snipit/releases/download/v2.7.0/SnipIt.exe`
  - WinUI 便携版：`https://github.com/svrforum/snipit/releases/download/v2.7.0/SnipIt-WinUI.exe`
- **本地源码构建**：需安装 `.NET 9 SDK`，运行根目录 `.\build.ps1` 或 `.\build-dual.ps1 -Output ./dist-dual` 即可同时编译双版本与 `SHA256SUMS.txt`。

## 避坑与注意事项

1. **界面语言仅支持韩语与英语**：`LocalizationService.cs` 当前仅内置 `Korean`（默认）与 `English`，暂未提供简体中文界面；不过离线 OCR 能力依赖 Windows 系统语言包，与界面语言独立。
2. **双版本切勿同时运行**：`SnipIt.exe` 与 `SnipIt-WinUI.exe` 共享同一套设置与历史记录存储路径，且都会注册相同的全局热键，同时运行会导致热键冲突与配置竞争。
3. **无代码签名与 SmartScreen 提示**：官方声明 `v2.7.0` 未进行商业代码签名及 VirusTotal 批量扫描，首次运行可能会触发 Windows Defender SmartScreen 拦截或个别杀软对 .NET 单文件自解压包的误报（可自行从源码构建）。
4. **WinUI 版仍处于持续打磨期**：WinUI 体积约为 WPF 版的 3.2 倍（自包含 Windows App SDK），官方提示混合 DPI 多屏环境及长时运行对比仍在持续验证中；日常主力求稳建议先用 WPF 版，尝鲜体验新编辑流可用 WinUI 版。
5. **需要目录写入权限才能应用内更新**：程序若放在受 UAC 保护的系统目录且无写权限，应用内自动更新会主动中止（不会自动提权），建议放在 `C:\EXE\SnipIt` 等普通用户可写目录。
