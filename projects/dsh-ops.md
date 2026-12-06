# dsh-ops（DSH 底层文件与命令行工具）

> 面向 DeepSeek Harness（`dsh`）的低侵入式高效底层操作工具插件，在 Windows 平台上内置轻量 `niubash` 载荷以替代 `pwsh`，并提供动态按需工具加载、批处理与教师轨迹预设，以减少任务执行轮数与 Token 消耗。

- **原项目仓库**：https://github.com/T-Auto/dsh-ops
- **开源协议**：MIT
- **收录版本**：`v0.5.7`（npm 包名 `dsh-ops`，GitHub 6.1K+ Stars）
- **分类标签**：`DSH 插件` `效率工具` `Bash 运行时`
- **归档日期**：2026-12-06

## 核心特点

1. **Windows 轻量 Bash 运行时（`niubash`）**：
   - 随包内置约 100MB 的 `niubash` 载荷（相比约 300MB 的 Git Bash 或 1GB 的 WSL 更轻量），可在 Windows 上直接提供 `bash` 工具并按配置隐藏官方 `pwsh` 工具，也可切换使用本机 Git Bash 或 WSL。
2. **动态工具加载与 PTC SDK**：
   - 提供缓存友好的动态专项工具按需加载机制及 18 个 PTC SDK API（含 15 个文件/文档工具、批处理与结果引用），大幅降低常驻系统提示词负担。
3. **多工具并发与省 Token 优化**：
   - 提供引导 AI 单次并发调用多工具的预设，减少多轮往返耗时，且与上下文压缩类插件（如 `billion-context` / `dsh-live-compact`）兼容叠加。

## 本地状态与部署提示

- **当前状态**：已安装至本机 DSH `web` profile（`C:\AI\Deepseek\config\profiles\web`，版本 `dsh-ops@0.5.7`）
- **官方安装命令**：
  - Web profile：`dsh plugin --profile web add dsh-ops --registry https://mirrors.huaweicloud.com/repository/npm/`
  - 或通过一键脚手架：`npx --yes dsh-ops@latest install --profile web`
- **避坑提醒**：
  - **不要使用 `npmmirror` 安装**：作者明确指出 `registry.npmmirror.com` 在该包拉取上存在已知 Bug，建议使用华为云镜像（`https://mirrors.huaweicloud.com/repository/npm/`）或 npm 官方源。
  - **严格宿主版本依赖**：`peerDependencies` 要求 `@deepseek-ai/dsh >=0.2.2-rc.1 <0.2.3-0 || 0.2.3-alpha.2`（本机 DSH 为 `0.2.2-rc.5`，完全兼容）。
  - **禁止直接 `git+https` 安装**：未构建的 Git 源码检出缺少完整运行时载荷，必须通过 npm registry 发行包或完整构建 tarball 安装。
