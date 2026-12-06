# Wi-Fi Optimizer (`zemul/wifi-optimizer`)

> 面向 AI Coding Agent（Claude Code / Codex / OpenClaw 等）的 macOS / Windows Wi-Fi 深度排查与优化 Skill：坚持“只读采集 → 分段交叉定位 → 最小可回滚改动 → 同口径复测”工程流，直击延迟尖峰、信道干扰、近场离频扫描与 VPN/DNS 代理分流问题。

- **原项目仓库**：https://github.com/zemul/wifi-optimizer
- **开源协议**：MIT License
- **收录版本**：`main` 分支（最新提交 `2026-11-30`，115 Stars）
- **分类标签**：`AI Skill` `网络排障` `Wi-Fi 优化` `Windows / macOS`
- **归档日期**：2026-12-06

## 核心亮点

1. **轻量零依赖的纯指令专家 Skill**：
   - 仓库结构极简，核心仅单个 `SKILL.md`（约 13 KB）及双语 README，不依赖任何第三方库或额外脚本，可直接粘贴 raw 链接或放入 `~/.claude/skills/wifi-optimizer/`、`~/.agents/skills/wifi-optimizer/` 启用。
2. **直击痛点的分段与长尾排查方法论**：
   - **先确认真实路由**：排查前强制验证当前是否连在目标 Wi-Fi、是否插着网线抢默认路由、是否开着 VPN/TUN 虚拟网卡。
   - **无线最后一跳隔离**：优先对网关运行高频 ping（macOS `ping -c 40 -i 0.1`、Windows `ping -n 40`）和 `1472B` 不分片大包测试，把无线侧问题与宽带出口、VPN/TUN 代理、DNS 劫持彻底剥离。
   - **看长尾而非平均值**：重点盯防网关 `max`、`stddev`、`p95` 与 `>30ms` 尖峰 `icmp_seq` 周期规律。
3. **精准定位国内高频隐蔽元凶**：
   - **近场互传 / 投屏周期性离频尖峰**（约 `0.5s` 一次）：同时覆盖苹果 AWDL（AirDrop / 隔空播放）、Windows「附近共享 / Miracast 投影 / 手机连接」（检查 `Microsoft Wi-Fi Direct Virtual Adapter`）及国产手机互传（小米互传、华为分享、Quick Share）。
   - **路由器「自动」策略与频段误区**：揭示许多路由器为保 `160MHz` 而挤进拥挤的 `36–64` 信道或踩中 DFS 雷达信道（`52–64` / `100–144`），甚至终端网卡本身仅支持 `80MHz` 却被迫承受邻居 `160MHz` 干扰，引导切换至 `149` 信道 + `80MHz` 并在无法访问路由器时提供本机兜底策略。
4. **严格的只读与隐私脱敏约束**：
   - 默认只执行 `system_profiler`、`netsh wlan`、`Get-NetAdapter`、`ping` 等只读查询命令，并明令要求 ping 期间禁止并发运行 Wi-Fi 扫描命令以免制造伪尖峰。
   - 要求回复时对真实 `SSID`（`<SSID-1>`）、`MAC/BSSID`（`xx:xx:xx:xx:xx:xx`）和网关 IP 打码；修改路由器或网卡配置前必须说明影响与回滚方式并取得用户明确同意。

## 同名与同类项目横向对比

GitHub 上存在多个同名或高度相近的项目，选型时需注意区分：

| 仓库 | Stars | 协议 | 核心差异与适用场景 |
| :--- | :--- | :--- | :--- |
| **[zemul/wifi-optimizer](https://github.com/zemul/wifi-optimizer)**（主收录） | 115 | MIT | 纯 `SKILL.md` 规范，**对 Windows（`netsh`/`PowerShell`）与 macOS 同样友好**，直击国内近场互传（小米/华为/AWDL/Windows 附近共享）离频尖峰与 `160MHz` 信道坑，即用即走。 |
| **[iAmCorey/wifi-optimizer](https://github.com/iAmCorey/wifi-optimizer)** | 100 | MIT | 工程结构极其严谨（含 `references/` 分层指南、`tests/` 单元测试、路由器页面防注入与状态机隔离），覆盖 Wi-Fi 7 MLO / TWT / Bufferbloat。**但自带 `scripts/network_probe.py` 仅原生适配 macOS/Linux**（详见下方避坑）。 |
| **[javazys/wifi-network-optimizer](https://github.com/javazys/wifi-network-optimizer)** | 1 | MIT | 扩展了全链路串行诊断脚本并支持导出离线 HTML 战报与 2x 高清对比图。 |
| **[ArcadaLabs-Jason/WifiOptimizer](https://github.com/ArcadaLabs-Jason/WifiOptimizer)** | 161 | BSD-3 | **非 Skill**，是面向 Steam Deck / PC 掌机（Decky Loader）的插件，专门解决游戏串流下的 Wi-Fi 省电断流与延迟卡顿。 |

## 本地部署与使用信息

- **当前状态**：已完成本地部署并实际运行首轮只读诊断（Windows 11 + `Killer AX1650i`）。
- **源码压缩包保留路径**：`C:\Users\ZHOU\Downloads\wifi-optimizer-main.zip`（12,957 字节，SHA-256：`A9D368318ABF0A68C2EC0A5012478BE34568F6DABB3000807BD14BF4C40C90E9`）
- **本地部署与 Skill 注册目录**：
  - `C:\EXE\wifi-optimizer`
  - `C:\Users\ZHOU\.agents\skills\wifi-optimizer`
  - `C:\Users\ZHOU\.codex\skills\wifi-optimizer`
- **桌面快捷方式**：`C:\Users\ZHOU\Desktop\Wi-Fi Optimizer Skill.lnk`
- **使用方式**：在 Codex / Claude Code / Antigravity 中直接触发 `wifi-optimizer`（中文触发词：`Wi-Fi 卡顿`、`延迟高`、`丢包`、`信道优化` 等）。

## 避坑与注意事项

1. **Windows 下的 `netsh` 定位权限与 ping 间隔限制**：Windows 11 新版执行 `netsh wlan show networks mode=bssid` 扫描周边信道时，可能要求在系统设置中开启「位置服务」权限；此外 Windows 原生 `ping.exe` 默认固定约 `1s` 发包一次，无法像 macOS 一样设置 `0.1s` 高频间隔，需要多跑几轮来捕捉周期性尖峰。
2. **若选用 `iAmCorey/wifi-optimizer`，Windows 用户勿直接依赖其探测脚本**：审阅 `iAmCorey/wifi-optimizer/scripts/network_probe.py` 源码发现，该脚本自动网关检测仅支持 macOS `route` 与 Linux `ip`；其 `parse_ping()` 正则仅匹配 POSIX 格式的 `round-trip/rtt` 输出，在 Windows `ping.exe` 下会将延迟与丢包全部解析为 `null`；且 `probe_http()` 硬编码了 `curl -o /dev/null`，在原生 Windows 环境下也会异常。Windows 端建议优先采用 `zemul/wifi-optimizer`。
3. **测试时避免同时扫描周边网络**：`SKILL.md` 特别提醒，运行网关 ping 时切勿同时执行 `netsh wlan show networks` 或开启 Wi-Fi 分析仪，因为扫描动作本身会让无线网卡短暂离频，造成虚假的周期高延迟尖峰。
