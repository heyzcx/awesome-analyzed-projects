# DeepSeek-Balance-Whale-Widget（DSH 小鲸鱼记账挂件）

> DeepSeek Harness（`dsh`）界面右下角常驻小鲸鱼记账挂件（npm 包名 `dsh-whale-widget`），实时展示 DeepSeek API 账户余额、今日已用消费、每轮对话真实 Token 消耗与峰谷定价状态，并支持完全自定义的模块化提示泡泡。

- **原项目仓库**：https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget
- **开源协议**：MIT
- **收录版本**：`v0.4.2`（npm 包名 `dsh-whale-widget`，GitHub 7.5K+ Stars）
- **分类标签**：`DSH 插件` `余额监控` `桌面挂件`
- **归档日期**：2026-12-06

## 核心特点

1. **双通道余额查询与滚字动画**：
   - 优先使用 DSH 凭据中的 `DEEPSEEK_API_KEY`，未配置 Key 时也可直接复用 DSH「设置 → 账号与余额」登录态拉取余额；每 60 秒自动刷新并带数字滚动动画。
2. **精确记账与峰谷定价提示**：
   - 自动区分余额下降（观测消费）与充值/赠金（单独校正），逐轮监听模型真实 `usage`（含缓存命中与推理 Token）并计算费用；内置工作日峰谷时段倒计时与周末全天谷价识别。
3. **高度可定制交互泡泡**：
   - 支持点击队列、并列权重抽选、随机语句/动图、字体与跑马灯渐变配色、拖拽四边吸附及贴左镜像翻转、按压 Q 弹与自定义音效。
4. **跨工具本地用量扩展**：
   - 除 DSH 本身外，还支持读取本机 Codex CLI / 桌面版会话日志统计本地模型费用。

## 本地状态与部署提示

- **当前状态**：已安装至本机 DSH `web` profile（`C:\AI\Deepseek\config\profiles\web`，版本 `dsh-whale-widget@0.4.2`）
- **官方安装命令**：
  - Web profile：`dsh plugin --profile web add dsh-whale-widget`
  - 官方桌面客户端：在桌面端对话内让自带 `plugin_manager` 安装 `dsh-whale-widget` 或在应用插件面板中安装
- **避坑提醒**：
  - npm 包安装与 `github:` 源码安装方式**不可混用**，否则会产生同名并存冲突；若要切换来源须先 `remove` 原包。
  - 原 Codex 桌面应用版小鲸鱼挂件已迁出至独立仓库 `Yang-huai406/Codex-Whale-Public`，两者互不兼容。
