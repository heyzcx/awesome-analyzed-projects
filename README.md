# 个人开源项目分析与收藏索引库

本仓库用于集中归档日常分析、测评与本地部署过的开源项目，方便按分类与关键词快速检索，并记录对应的本地安装包与部署路径。所有被收录的原项目均已同步添加 GitHub Star，便于持续追踪官方版本更新。

## 目录索引

| 序号 | 项目名称 | 分类标签 | 原项目仓库 | 收录版本 | 核心定位 | 本地部署路径 / 状态 | 归档日期 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [Gopeed](projects/gopeed.md) | `下载工具` `跨平台` | [GopeedLab/gopeed](https://github.com/GopeedLab/gopeed) | `v2.0.0` | Go + Flutter 打造的开源轻量高速下载器，支持 HTTP/BT/磁力/M3U8 与扩展插件 | `C:\EXE\Gopeed` | 2026-12-05 |
| 2 | [NekoDrop](projects/nekodrop.md) | `跨端互传` `AirDrop` | [zheznanohana/nekodrop](https://github.com/zheznanohana/nekodrop) | `v2.7.1` | 使用笔记本自带无线网卡在 Windows 上原生收发 AirDrop 及多生态互传 | `C:\EXE\NekoDrop`（待管理员安装） | 2026-12-05 |
| 3 | [GitHub CLI](projects/github-cli.md) | `开发工具` `GitHub` `CLI` | [cli/cli](https://github.com/cli/cli) | `v2.106.1` | GitHub 官方命令行工具，支持浏览器 OAuth 登录、仓库管理与 API 自动化 | `C:\EXE\gh` | 2026-12-05 |
| 4 | [iPhoneMirror](projects/iphonemirror.md) | `投屏反控` `iOS` | [RayrenSX/iPhoneMirror](https://github.com/RayrenSX/iPhoneMirror) | `v1.8.5-pre7` | Windows 上基于 USB/AirPlay 与开发者 HID/蓝牙的 iPhone/iPad 投屏反控工具 | `%LOCALAPPDATA%\Programs\iPhoneMirror` | 2026-12-05 |
| 5 | [Escrcpy](projects/escrcpy.md) | `投屏反控` `Android` | [viarotel-org/escrcpy](https://github.com/viarotel-org/escrcpy) | `v3.3.1` | 基于 `scrcpy` 的图形化安卓设备实时投屏与键鼠控制桌面客户端 | `C:\EXE\远控\Escrcpy` | 2026-12-05 |
| 6 | [QtScrcpy](projects/qtscrcpy.md) | `投屏反控` `Android` | [barry-ran/QtScrcpy](https://github.com/barry-ran/QtScrcpy) | `v4.2.1` | 基于 Qt 与 `scrcpy` 的安卓投屏、多机群控与手游键鼠映射工具 | `C:\EXE\QtScrcpy` | 2026-12-05 |
| 7 | [pymobiledevice3](projects/pymobiledevice3.md) | `底层库` `iOS` | [doronz88/pymobiledevice3](https://github.com/doronz88/pymobiledevice3) | `v11.69.1` | 纯 Python 3 实现的 iOS 开发者隧道（tunneld）与系统调试底层库 | 技术底座参考（未安装） | 2026-12-05 |
| 8 | [UxPlay](projects/uxplay.md) | `AirPlay` `投屏` | [FDH2/UxPlay](https://github.com/FDH2/UxPlay) | `v1.73.7` | 开源免费的跨平台 AirPlay 画面与音频镜像接收端实现 | 备选组件参考（未安装） | 2026-12-05 |
| 9 | [ESP32 iPhone Agent](projects/esp32-iphone-agent.md) | `AI Agent` `ESP32` | [onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent) | `v1.0.15` | 结合 ESP32-S3 硬件 HID 与 AirPlay 的免越狱 iPhone AI 自动操控方案 | 硬件路线参考（未部署） | 2026-12-05 |
| 10 | [Daily Stock Analysis](projects/daily-stock-analysis.md) | `金融分析` `AI 股票` | [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | `v3.35.0` | LLM 驱动的多市场股票智能分析系统，含决策仪表盘、Agent 问股与定时推送 | `C:\EXE\daily_stock_analysis` | 2026-12-05 |
| 11 | [LocalSend](projects/localsend.md) | `跨端互传` `跨平台` | [localsend/localsend](https://github.com/localsend/localsend) | `v1.19.0` | 开源免费的跨平台局域网文件与文本互传工具（AirDrop 开源替代方案） | `C:\EXE\LocalSend` | 2026-12-05 |
| 12 | [Our Free Model](projects/dsh-our-free-model.md) | `AI 网关` `免费模型` | [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | `v3.0.0` | DSH 免费模型插件、独立多协议 AI 网关与 Tauri 桌面客户端（含 10 账号渠道与 77 家聚合注册表） | `C:\EXE\OurFreeModel` | 2026-12-06 |
| 13 | [狗头军师](projects/goutoujunshi.md) | `AI Skill` `关系决策` | [shengjidaguai-china/goutoujunshi](https://github.com/shengjidaguai-china/goutoujunshi) | `main` | 先接住情绪再拆清事实的 AI 恋爱与关系决策 Skill，含跨学科知识库、ChatLab 适配与可撤销本地记忆 | 源码分析归档（未安装） | 2026-12-06 |

---

## 分类导航

### AI Agent 与垂直 Skill
- **[狗头军师 (goutoujunshi)](projects/goutoujunshi.md)** — 涵盖情绪承接、事实/推测拆分、多对象比较与话术编排的关系决策 Skill；采用轻量路由 + 按需加载架构（20 篇知识库 + 23 篇实用指南），内置带同意门禁与来源准入校验的本地 SQLite 长期记忆脚本。

### AI 模型与网关工具
- **[Our Free Model](projects/dsh-our-free-model.md)** — 集成免密免费车道、10 个账号渠道与 77 家聚合提供商的多形态 AI 模型网关与 DSH 插件，内置 OpenAI/Anthropic 本地转发、RTK 工具输出压缩、智能降级链与 137 个原生扩展市场。

### 金融与量化工具
- **[Daily Stock Analysis](projects/daily-stock-analysis.md)** — 支持 A/港/美/日/韩/台股的 AI 每日分析与决策仪表盘，支持 GitHub Actions 零成本定时推送与本地 WebUI / 桌面版。

### 下载工具
- **[Gopeed](projects/gopeed.md)** — 无广告、无强制登录的现代多协议下载器，支持扩展市场与 NAS 7×24 挂机。

### 跨端互传
- **[LocalSend](projects/localsend.md)** — 全平台免费开源局域网文件/文本互传工具，无需登录、不走云端，支持网页发送兜底。
- **[NekoDrop](projects/nekodrop.md)** — 免 USB 网卡与虚拟机，支持 Intel / Realtek / MediaTek 指定无线网卡在 Windows 上原生收发 AirDrop，并实验性支持小米互传、Google Quick Share、华为分享与 LocalSend。

### 手机投屏与远程控制
- **[iPhoneMirror](projects/iphonemirror.md)** — Windows 开源 iOS 投屏反控首选，覆盖 iOS 17.4+ USB 原生 HID 触控与老版本蓝牙控制。
- **[Escrcpy](projects/escrcpy.md)** — 安卓日常投屏与键鼠反控主力客户端，界面现代、延迟极低。
- **[QtScrcpy](projects/qtscrcpy.md)** — 适合安卓多机群控与手游键鼠按键映射的绿色便携工具。
- **[UxPlay](projects/uxplay.md)** — 纯开源 AirPlay 接收端组件（仅收画面与声音，不含反控）。

### 开发与底层自动化
- **[GitHub CLI](projects/github-cli.md)** — GitHub 官方命令行客户端（`gh`），已配置为本地自动归档收藏库与点 Star 的核心工具。
- **[pymobiledevice3](projects/pymobiledevice3.md)** — iOS 17+ 开发者隧道与 DDI 挂载的核心 Python 开源底座。
- **[ESP32 iPhone Agent](projects/esp32-iphone-agent.md)** — 基于 ESP32-S3 模拟物理 HID 的 iPhone AI 自动化控制方案。

---

## 本地归档规范

- **安装包保留路径**：`C:\Users\ZHOU\Downloads`
- **软件本地部署目录**：`C:\EXE\<软件名称>`
- **检索方式**：在本仓库页面直接使用 `Ctrl+F`（或 GitHub 仓库内搜索）检索项目名称、功能关键词或本地路径。
