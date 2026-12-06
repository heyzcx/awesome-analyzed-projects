# dsh-boot-animation（DSH 开机片头动画）

> 为 DeepSeek Harness（`dsh`）添加全屏开机片头动画的插件：每次打开 DSH（或打开侧边栏钉住的特定会话）时铺满窗口播放一段片头动画，支持 Esc 随时跳过与更换自定义视频。

- **原项目仓库**：https://github.com/NativeDog1/dsh-boot-animation
- **开源协议**：见仓库 `LICENSE`（GitHub 436+ Stars）
- **收录版本**：npm `v0.6.7` / Release `v0.4.2`（GitHub 436+ Stars）
- **分类标签**：`DSH 插件` `UI 美化` `启动动画`
- **归档日期**：2026-12-06

## 核心特点

1. **免构建零版本门禁**：
   - 刻意不声明任何 `@deepseek-ai/dsh-*` 静态 `peerDependencies`，客户端通过动态注入获取 `slots` / `uiSession`，避免因 DSH 升级（`0.1.5-rc` / `0.1.7-rc` / `0.2.x`）被版本兼容闸门跳过。
2. **全屏覆盖与窗口按钮让位**：
   - 播放层采用 `position: fixed` 铺满视口；针对桌面端右上角窗口控制按钮会自动下移「跳过」按钮，且支持按 `Esc` 立即关闭动画。
3. **支持按会话钉住与替换视频**：
   - 支持侧边栏页脚图钉为特定会话设置每次打开必播，并支持三种方式替换为自定义 `.mp4` 片头视频。

## 本地状态与部署提示

- **当前状态**：已安装至本机 DSH `web` profile（`C:\AI\Deepseek\config\profiles\web`，版本 `dsh-boot-animation@0.6.7`）
- **官方安装命令**：
  - npm 安装：`dsh plugin --profile web add dsh-boot-animation`
  - GitHub 源码直装：`dsh plugin --profile web add github:NativeDog1/dsh-boot-animation`
- **避坑提醒**：
  - 安装或升级插件后必须重启 `dsh web`（或桌面客户端），并在浏览器页面按 `Ctrl + Shift + R` **硬刷新**（普通 F5 会命中 `immutable` 缓存导致看不到最新片头）。
