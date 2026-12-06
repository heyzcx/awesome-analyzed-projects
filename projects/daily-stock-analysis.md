# Daily Stock Analysis (`daily_stock_analysis`)

> 基于 AI 大模型的多市场股票智能分析系统：聚合多源行情、实时新闻与社交舆情，自动生成「决策仪表盘」并定时推送，支持零成本 GitHub Actions 运行与本地 WebUI/桌面客户端。

- **原项目仓库**：https://github.com/ZhuLinsen/daily_stock_analysis
- **开源协议**：MIT
- **收录版本**：`v3.35.0`（主分支持续高频更新）
- **分类标签**：`金融分析` `AI 股票` `量化看板` `自动化推送`
- **归档日期**：2026-12-05

## 核心特点

1. **多市场覆盖**：支持 A股、港股、美股、日股、韩股、台股与 ETF 及显式登记指数（如 `600519`、`hk00700`、`AAPL`、`7203.T`、`005930.KS`、`2330.TW`）。
2. **决策仪表盘 + 大盘复盘**：AI 输出核心结论、综合评分、买卖点位、风险警报、利好催化与操作检查清单，同时支持市场大盘复盘与板块涨跌总结。
3. **内置 Agent 策略问股 & Web 工作台**：提供 `/chat` 策略问股（内置均线金叉、缠论、波浪理论、多头趋势、事件驱动、成长质量等策略）、回测、持仓管理与历史报告。
4. **多种零门槛部署形态**：
   - **GitHub Actions**：Fork 后配置 Secrets 即可每个工作日 18:00（北京时间）零服务器成本自动运行并推送到企业微信、飞书、Telegram、Discord、Slack 或邮箱。
   - **本地 WebUI / Docker / 桌面端**：官方 Release 直接提供 Windows 安装版（`daily-stock-analysis-windows-installer-v3.35.0.exe`）、Windows 免安装便携版（`daily-stock-analysis-windows-noinstall-v3.35.0.zip`）与 macOS DMG，也可暴露只读 MCP 服务与 Agent 技能。

## 本地状态与部署提示

- **安装包保存路径**：`C:\Users\ZHOU\Downloads\daily-stock-analysis-windows-noinstall-v3.35.0.zip`
- **本地部署目录**：`C:\EXE\daily_stock_analysis`（Windows 免安装便携版）
- **主程序入口**：`C:\EXE\daily_stock_analysis\Daily Stock Analysis.exe`
- **内置后端引擎**：`C:\EXE\daily_stock_analysis\resources\backend\stock_analysis\stock_analysis.exe`
- **桌面快捷方式**：`C:\Users\ZHOU\Desktop\Daily Stock Analysis.lnk`
- **金融工具专库**：已同步收录至专属金融工具仓库 [heyzcx/awesome-finance-tools](https://github.com/heyzcx/awesome-finance-tools)
- **避坑提醒**：
  - 免费行情源（AkShare / Baostock / YFinance）受上游限流与接口变动影响，长期稳定批量分析建议配置 `TUSHARE_TOKEN`、`TICKPLUS_API_KEY` 或港美股 `Longbridge` 等 Token 型数据源。
  - 若不配置搜索 API（如 SerpAPI / Tavily / 博查 / SearXNG），消息面与催化因素深度会明显下降。
  - Windows 源码运行建议放在短路径（如 `C:\dsa`），避免路径过长报错；且当前 `v3.35.0` 桌面打包版本在源码迭代中被反馈过 `templates/` 目录遗漏与飞书 SDK 导入副作用问题（主分支近期已持续跟进修复）。
  - **风险提示**：所有 AI 生成的买卖点位与评分仅供研究参考，不构成真实投资建议。
