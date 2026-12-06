# 狗头军师 (`goutoujunshi`)

> 一个“先接住情绪、再拆清事实、最后给可执行策略”的 AI 恋爱与人际关系决策 Skill。内置跨心理、法律、社会、人文、哲学、婚姻家庭与性学的知识库（整理 135 条参考资料），支持多元关系、聊天截图与 ChatLab 证据分析，以及基于同意门禁的可撤销本地 SQLite 长期记忆。

- **原项目仓库**：https://github.com/shengjidaguai-china/goutoujunshi
- **开源协议**：MIT（2026-08-17 由 PolyForm Noncommercial 1.0.0 切换为 MIT）
- **收录版本**：`main` 分支（无正式 Release，截至最新提交 `6db7354` / 2026-09-15，GitHub 10.5K+ Stars）
- **分类标签**：`AI Skill` `Codex` `关系决策` `知识工程` `本地记忆`
- **归档日期**：2026-12-06

## 核心特点

1. **轻量路由内核 + 按需加载架构**：
   - 顶层 `SKILL.md` 仅充当行为准则、证据边界与条件路由内核（通过 `scripts/validate_skill.py` 严格限制在 150 行 / 5,000 字符 / 4,500 估算 Token 预算内），默认按当前问题只加载 1–3 份参考文档，大幅节省日常上下文开销。
   - 知识层拆分极细：`references/knowledge/`（20 篇）沉淀关系科学、依恋理论、MBTI 局限、婚姻法律与安全转介等基础理论，并按 **A/B/C/D 四级证据强度**标注可信度；`references/practical/`（23 篇）聚焦话术编排、情绪价值、冲突处理、退出决策与工具适配。
2. **「情绪—事实—利益—方案—收束」五步决策工作流**：
   - 不同于只会回答“勇敢追”或“赶紧分”的话术库，强制先做 **情绪落地**（认可感受、高情绪时缩窄决策时间窗），再做 **事实拆分**（严格区隔已知事实、合理推测与关键未知，拒绝把文字脑补成读心），接着评估 **互惠、可靠、现实条件与机会成本**，最后输出首选建议、可选三档话术（稳健 / 会撩策略 / 强势边界）、观察窗口与停止条件。
   - 原生支持 **多目标对象比较**（各自独立建档与事件记录，避免信息串线）及 **多元关系**（不预设单一性别角色、性取向或单偶婚姻终点）。
3. **证据边界与 ChatLab 可选适配**：
   - 针对截图、导出文本、转述与线下互动分别设定事实边界；长记录分析前强制锁定并展示「用户 / 对象」的说话人映射，不按气泡左右或语气盲猜。
   - 通过 `references/practical/ChatLab聊天记录分析适配.md` 对接 ChatLab 已有导出数据，先执行 `--dry-run` 只读预览再窄范围检索，并强制引用消息编号（如 `[#1021]`）；明确不提供微信/QQ 加密数据库破解或直接导出功能。
4. **工程化的同意门禁本地长期记忆 (`scripts/memory_store.py`)**：
   - 无服务端与遥测，仅在用户首次明确同意（`enable --confirm`）后，在系统用户数据目录（如 Windows `%LOCALAPPDATA%\goutoujunshi\memory.sqlite3`）写入有界 SQLite 数据库（支持 `pause` / `resume` / `undo` / `forget-object` / `revoke` / `clear`）。
   - 实施严格的 **来源准入与总量上限**：`user` 档案（上限 30 条）仅接受 `user_explicit`，`object`（15 条）/ `relationship`（10 条）仅接受用户陈述/转述，ChatLab 或模型推断（`assistant_inference`）只能进入 `event`（20 条）或带置信度的 `hypothesis`（5 条）；单库总条数上限 200 条、单字段值上限 200 字符、保留最近 20 次操作撤销栈，`forget-object` 时自动清空操作历史并 `VACUUM` 彻底抹除恢复路径。
5. **经典社交体系的「去魅与伦理转译」**：
   - 在 `references/knowledge/20-经典社交体系的机制、证据与风险边界.md` 与对应实用指南中，将 Blueprint、自然流、冷读、Mystery 等社交体系拆解为可观察、可纠正、可退出的沟通能力（例如把“冷读”重构为“观察事实 + 暂定假设 + 邀请纠正”），明令禁止贬低、服从性测试、煤气灯操控、嫉妒操纵与绕过同意，并在出现家暴、跟踪、诈骗或自伤风险时立即切换安全转介流程。

## 周边生态与本地状态

- **安装包保存路径**：`C:\Users\ZHOU\Downloads\goutoujunshi-main.zip`
- **本地部署目录**：`C:\EXE\goutoujunshi`（并同步注册至 `C:\Users\ZHOU\.agents\skills\goutoujunshi` 与 `C:\Users\ZHOU\.codex\skills\goutoujunshi`）
- **桌面快捷方式**：`C:\Users\ZHOU\Desktop\狗头军师 Skill.lnk`
- **运行校验结果**：`validate_skill.py` 全项通过（`goutoujunshi validation passed`），`memory_store.py status` 正常返回 JSON 状态。
- **官方配套项目**：
  - [shengjidaguai-china/goutoujunshi-chat](https://github.com/shengjidaguai-china/goutoujunshi-chat)（738 Stars）：狗头军师 Chat（Python），面向 macOS 的微信读屏、关系分析与回复草稿悬浮窗工具（最新预览版 `v0.1.8-preview`）。
- **安装使用方式**：
  - 将仓库下载或克隆至支持 Agent Skills 的客户端本地技能目录（如 Codex / Claude Code / Antigravity 技能目录），并运行 `python scripts/validate_skill.py` 校验完整性。
- **避坑提醒**：
  - **严格遵循本地记忆与数据边界**：`memory_store.py` 仅使用 Python 标准库，无第三方依赖；若需测试记忆脚本，建议通过环境变量 `GOUTOUJUNSHI_MEMORY_DIR` 指定隔离目录，避免污染用户个人目录数据。
  - **切勿脱离证据分级使用流行框架**：项目内置的 MBTI、依恋类型与“关系 K 线”仅作低证据等级的提问线索与启发工具，不能替代真实行为观察或专业心理/法律/医疗服务。
  - **平台兼容限制**：官方原配桌面端 `goutoujunshi-chat` 目前聚焦 macOS 微信读屏；Windows 端若需分析聊天，建议配合 ChatLab 导出文件或直接粘贴文本/截图使用核心 Skill。
