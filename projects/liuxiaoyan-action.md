# 刘晓艳行动 (`liuxiaoyan-action`)

> 将《三角洲行动》搜打撤/干员题材与考研名师刘晓艳课堂语音梗结合的 Godot 4.5.1 + FSRS 间隔重复背单词闯关游戏。支持网页免安装试玩、B 站 Toy 及 Windows / macOS / Android 多端运行。

- **原项目仓库**：https://github.com/gityuanbao/liuxiaoyan-action
- **在线试玩**：https://gityuanbao.github.io/liuxiaoyan-action/ （GitHub Pages）/ https://www.bilibili.com/toy/liuxiaoyan-action/index.html （B 站 Toy）
- **开源协议**：自研新增内容由 Git源宝团队保留版权（`COPYRIGHT.md`）；底层集成组件分别适用 MIT（`TypeDuel`、`ECDICT`、`ts-fsrs`、`Godot`、`React` 等）与 OFL 等开源协议（详见 `docs/licenses/THIRD-PARTY-NOTICES.md`）
- **收录版本**：`v58.1`（桌面版，2026-12-01 发布）；同步关联 `v58`（Android APK）与 `toy-v75.1`（B 站 Toy 更新包）
- **分类标签**：`英语学习` `背单词游戏` `Godot` `FSRS` `TypeScript`
- **归档日期**：2026-12-06

## 核心亮点

1. **游戏化战斗 × FSRS 6 科学记忆调度**：
   - 底层通过 `godot/bridge/study.mjs` 直接调用 `ts-fsrs`（v5.2.3，FSRS 6 算法），实现基于遗忘曲线的复习排程（默认目标保留率 `0.9`、最大间隔 `365` 天）。
   - 评分策略防“自欺式背词”：明确区分**独立拼写回忆**（`Rating.Good`）与**提示跟打/选择题识别**（`Rating.Hard`），错误或提示下的回忆模式打回重学（`Rating.Again`），且禁止通过反复照抄或短时间连刷（60 秒冷却内）来延后成熟卡片的复习时间。
2. **多学段内置词书 + 自定义词表导入**：
   - 内置整理自 `ECDICT` 开源标签的 5 本词书：中考英语（1,597 词）、高考英语（3,674 词）、大学英语四级（3,836 词）、大学英语六级（5,390 词）、考研英语（4,793 词），跨词书共享同一份单词记忆档案。
   - 支持按内置高频词前 2,000 名切换「全部词汇 / 只练基础 / 跳过基础」以及词性筛选（全部/名词/动词/形容词）；并支持导入 UTF-8 编码的 TXT、CSV、TSV、JSON 自定义词表（单文件 ≤ 2 MB、上限 12,000 条，纯英文词表自动尝试匹配内置释义）。
3. **Godot + TypeScript 双桥接跨端架构**：
   - 表现层使用 **Godot 4.5.1** 构建界面、骨骼/帧动画、特效及离线单词发音播放（`docs/speech/` 内置 6,156 个 `.ogg` 发音文件）；逻辑层复用并扩展自原 TypeScript 工程（`godot/legacy/`，源自 `8tp/typeduel`），抽离为 `godot/bridge/*.mjs`。
   - **Web 端（GitHub Pages / B 站 Toy）**：由 `web/build.mjs` 使用 `esbuild` 将桥接逻辑打包为浏览器可运行的 `docs/learning.js`（本地存储进度并支持导出 JSON 备份）。
   - **桌面端**：Godot 通过 `game_bridge.gd` 拉起本地 `127.0.0.1` Node.js HTTP 服务（`godot/bridge/server.mjs`），通过 `loader.mjs` 直接加载 `.ts` 模块，并以 `delta-v1` 增量快照协议同步 UI 状态。
4. **《三角洲行动》二创玩法与“晓艳式”情绪反馈**：
   - 融合红狼、牧羊人、露娜、骇爪、蜂医、威龙 6 位干员（答题赚取学习 XP 与「哈弗币」，30 币/抽，40 抽保底新干员，5% 概率暴击返还 300 币）、4 区域 12 关远征地图，以及 100 词体力的「英语总监」Boss 战（5,000 HP、每词 50 护甲、三阶段技能与打断压制机制）。
   - 内置 `voice_pack.gd` 与结算表情包短片（裁剪自 B 站课堂二创视频 `BV1FtBkBUEYj`），在连击、失误、胜利与失败时触发对应语录激励或“回家吧，好不好”名场面。
5. **兼顾桌面拼写与手机横屏碎片化刷词**：
   - 桌面端支持完整的「拼写单词」模式与选择题模式；手机横屏端（Android / B 站 Toy）专门适配了「看词选意」与「看意选词」双模式，每轮可选 5 / 10 / 15 词，并带错词橙色标注复盘与生词收藏夹。

## 本地部署与访问信息

- **当前状态**：已完成官方 `v58.1` Windows 版下载、SHA-256 校验、本地部署与启动验证（主窗口 `刘晓艳行动` 正常拉起且响应正常）。
- **安装包保存路径**：
  - `C:\Users\ZHOU\Downloads\LiuxiaoyanAction-v58.1-Windows.exe`（SHA-256：`29CEF0DE1C3E658ECA5AED5211A8B606B9C833AA2F7BBF5ABFFBDA760C88CB2E`）
  - `C:\Users\ZHOU\Downloads\SHA256SUMS-v58.1.txt`
- **本地部署路径**：`C:\EXE\liuxiaoyan-action\LiuxiaoyanAction.exe`
  - 首次运行会自动解压并校验游戏本体、离线发音库（`speech.zip`）与内置运行时（`runtime/node.exe` + `runtime/server.cjs`）至 `%LOCALAPPDATA%\LiuxiaoyanAction\versions\v58.1-b9f2171297d0b29c\`，学习存档写入 `%APPDATA%\Godot\app_userdata\刘晓艳行动`。
- **桌面快捷方式**：`C:\Users\ZHOU\Desktop\刘晓艳行动.lnk`
- **免安装体验入口**：
  - GitHub Pages 试玩版：https://gityuanbao.github.io/liuxiaoyan-action/
  - B 站 Toy 在线版：https://www.bilibili.com/toy/liuxiaoyan-action/index.html
- **其他平台官方包（Release）**：
  - macOS Universal (`v58.1`，222.3 MB)：`https://github.com/gityuanbao/liuxiaoyan-action/releases/download/v58.1/LiuxiaoyanAction-v58.1-macOS-Universal.zip`
  - Android ARM64 (`v58`，132.7 MB)：`https://github.com/gityuanbao/liuxiaoyan-action/releases/download/v58/LiuxiaoyanAction-v58-Android-Native.apk`
- **本地源码运行要求**：若自行从源码调试运行，需 **Godot 4.5.1 标准版** 与 **Node.js 22.18+**（可通过环境变量 `WORD_GAME_NODE` 指定 Node 路径）；网页本地预览可在仓库根目录执行 `python -m http.server 8000 --bind 127.0.0.1 --directory docs`。

## 避坑与注意事项

1. **官方打包版 vs 源码运行的环境差异**：官方 `v58.1` Windows EXE 实测随包内置了 `runtime/node.exe` 与打包后的 `runtime/server.cjs`，普通玩家双击即可开箱即用，**无需额外安装 Node.js**；仅当从 GitHub 源码直接运行 Godot 工程时，`godot/scripts/game_bridge.gd` 才需要依次查找 `WORD_GAME_NODE`、`C:/Program Files/nodejs/node.exe` 或全局 `node` 来原生运行 `.ts` 模块。
2. **协议与二创素材版权边界**：项目仓库根目录下 `COPYRIGHT.md` 声明新增内容归属制作方版权，并非整库 MIT 开源；同时角色立绘、哈弗币图标与语音切片二创自《三角洲行动》官方素材及 B 站课堂剪辑视频，仅限个人学习与非商业交流体验，不可用于商业用途或打包倒卖。
3. **词书覆盖范围与考纲差异**：内置 5 本词书由 `ECDICT` 按考试标签筛选生成，且剔除了短语词组、仅保留纯英文字母词头，与出版社商业词汇书或当年最新考纲存在差异；备考核心高频短语时建议利用「自定义词书」功能自行导入补充。
4. **多端功能差异与存档防丢**：
   - B 站 Toy 排行榜、每日膜拜领币及 `Toy v75.1` 中的「英语总监」三档挑战解锁依赖 B 站登录/关注验证环境；
   - Android APK 仅含测试签名，macOS 版本未经 Apple 公证，安装或首次打开可能需系统手动授权放行；
   - 网页试玩版存档保存在当前浏览器的本地站点存储中，清理浏览器数据前务必使用顶部「备份」按钮导出 JSON 存档。
