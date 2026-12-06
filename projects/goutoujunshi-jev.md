# 狗头军师 · Jev 自然回复 (`goutoujunshi-jev`)

> 狗头军师（`goutoujunshi`）与 Jev Chat Jarvis 策略流派的深度融合版 Codex Skill：完整保留狗头军师的跨学科知识库与可撤销本地 SQLite 长期记忆，并引入 Jev 式“起草前诊断—三档差异化短句生成—独立去 AI 味排序”自然回复编排流。

- **原项目仓库**：https://github.com/vectorAz/goutoujunshi-jev
- **开源协议**：MIT
- **收录版本**：`main` 分支（2026-11-30 更新）
- **分类标签**：`AI Skill` `Codex` `关系决策` `去AI味话术` `本地记忆`
- **归档日期**：2026-12-06

## 核心特点

1. **融合 Jev 式“起草前诊断 + 独立去 AI 味排序”工作流**：
   - 在 `references/practical/Jev去AI味起草与独立排序.md` 中借鉴 `jev-chat/jev-chat-jarvis` 的 `ReplyClient.kt` 与 `JevQuestions.kt` 设计，拆解为六步闭环：**构建输入（最近 10 条原文 + 用户口吻样本）→ 起草前诊断（识别试探/抱怨/红黄绿灯/唯一主动作）→ 生成 3 条差异化候选（稳健 / 轻松会撩 / 直接有边界）→ 独立 8 维评分与硬淘汰校验 → AI 味黑名单清理 → 第一屏极简成品输出**。
   - 默认限制每条回复不超过 40 个汉字、只承担一个主要动作，主动清除“我理解你的感受”“无论如何我都希望……”等客服式/咨询师式 AI 腔调。
2. **完整继承狗头军师内核与安全底线**：
   - 内置完整的 `references/knowledge/`（20 篇）与 `references/practical/`（24 篇，含新增的 Jev 编排模块）知识体系、ChatLab 适配规范及 `scripts/memory_store.py` 同意门禁记忆脚本。
   - 保留情绪落地、已知/推测/未知事实拆分、多对象独立建档、反操控原则与高风险危机转介边界。

## 本地状态与部署提示

- **源码保存路径**：`C:\Users\ZHOU\Downloads\goutoujunshi-jev-main.zip`
- **本地部署目录**：`C:\EXE\goutoujunshi-jev`（并同步注册至 `C:\Users\ZHOU\.agents\skills\goutoujunshi-jev` 与 `C:\Users\ZHOU\.codex\skills\goutoujunshi-jev`）
- **桌面快捷方式**：`C:\Users\ZHOU\Desktop\狗头军师 Jev Skill.lnk`
- **运行校验结果**：`validate_skill.py` 校验通过（`goutoujunshi-jev validation passed`），`memory_store.py status` 正常。
- **避坑提醒**：
  - 长期关系记忆库与原版 `goutoujunshi` 分目录独立存储在 `%LOCALAPPDATA%\goutoujunshi-jev\memory.sqlite3`，默认关闭，需首次明确同意后才会写入。
  - 若在对话中未提供用户口吻样本，建议先粘贴 5–10 条自己平时聊天的原话，去 AI 味贴合效果会明显提升。
