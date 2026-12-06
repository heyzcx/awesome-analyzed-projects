# dsh-market（可视化插件市场）

> 装在 DeepSeek Harness（`dsh`）里的可视化插件市场，收录 12,000+ 社区插件，支持逛一逛点一下安装、安全静态扫描预览、插件一键更新与主题一键切换，并在对话内提供 `/find-plugin` 斜杠指令。

- **原项目仓库**：https://github.com/dsh-market/dsh-market
- **官方网站**：https://dshmarket.com
- **开源协议**：MIT
- **收录版本**：`v1.86.1`（npm 包名 `dshmarket`，GitHub 14.2K+ Stars）
- **分类标签**：`DSH 插件` `插件市场` `主题切换`
- **归档日期**：2026-12-06

## 核心特点

1. **应用内浏览与一键装卸**：
   - 在 DSH 的「插件」页面增加「插件市场」页签，支持分类浏览、搜索与一键安装/更新，多数插件无需重启即可刷新生效。
2. **安装前静态扫描与安全可见**：
   - 展示插件对文件读写、网络请求、命令执行等敏感能力做的静态扫描摘要，默认不自动执行第三方构建脚本（`allowBuilds` 需用户确认）。
3. **对话内 `/find-plugin` 与 AI 推荐**：
   - DSH `0.2.0` 及以上版本中注册 `/find-plugin` 斜杠命令，支持在聊天里用自然语言找插件并弹出安装卡片；支持「收藏」与「AI 猜你喜欢」。
4. **一键主题换肤**：
   - 消费宿主的 `--dsw-alias-*` 设计令牌，支持主题一键安装与实时免重启切换。

## 本地状态与部署提示

- **当前状态**：已安装至本机 DSH `web` profile（`C:\AI\Deepseek\config\profiles\web`，版本 `dshmarket@1.86.1`）
- **官方安装命令**：
  - Web profile：`dsh plugin --profile web add dshmarket`
  - 官方桌面客户端（Electron）：在应用内「插件 → 添加插件」输入 `dshmarket`（注意包名是一个词，中间**没有短横线**）
- **避坑提醒**：
  - 官方桌面端使用的 `desktop` profile 受 Electron 应用独占管理，外部 CLI 无法直接写入，在桌面端请通过应用内界面安装。
  - 若需要免编译源码安装，可直接使用 GitHub Release 预构建包 `.tgz`。
