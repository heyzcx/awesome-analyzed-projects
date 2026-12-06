# AI 恋爱大师 & YuManus 智能体 (`yu-ai-agent`)

> 由程序员鱼皮团队打造的开源企业级 AI 智能体全栈实战项目（Java 21 + Spring Boot 3.4 + Spring AI + Vue 3），包含「AI 恋爱大师」情感问答应用（支持多轮记忆、结构化恋爱报告、本地/云端 RAG 知识库）与 ReAct 模式自主规划超级智能体 `YuManus`（OpenManus Java 实现）。

- **原项目仓库**：https://github.com/liyupi/yu-ai-agent
- **开源协议**：未在仓库根目录单独声明 LICENSE（见仓库详情）
- **收录版本**：`master` 分支（2,817 Stars）
- **分类标签**：`AI 智能体` `Java` `Spring AI` `恋爱大师` `RAG` `MCP`
- **归档日期**：2026-12-06

## 核心特点

1. **「AI 恋爱大师」情感咨询应用（`LoveApp`）**：
   - 基于 Spring AI `ChatClient` + `MessageChatMemoryAdvisor` 实现多轮对话记忆（支持内存或 Kryo 文件持久化），围绕单身、恋爱、已婚三种阶段提供场景引导与 SSE 流式输出。
   - 内置单身/恋爱/已婚三篇本地知识库文档，通过 `SimpleVectorStore` 与 `KeywordMetadataEnricher` 实现基于内存向量库的 RAG 检索增强，同时提供结构化恋爱报告（`LoveReport`）输出能力与阿里云百炼知识库接入示例。
2. **自主规划超级智能体 `YuManus`（ReAct 模式）**：
   - 分层抽象 `BaseAgent -> ReActAgent -> ToolCallAgent -> YuManus`，支持自主拆解任务、循环调用工具（网页搜索、网页抓取、文件读写、终端执行、资源下载、PDF 生成等）直至调用 `terminate` 收束。
3. **前后端分离 + 独立 MCP 图片搜索服务**：
   - 后端端口 `8123`（上下文路径 `/api`，集成 Knife4j OpenAPI 文档 `/api/doc.html`），默认已排除 `DataSourceAutoConfiguration`，无需 PgVector 数据库即可直接启动调试；
   - 前端位于 `yu-ai-agent-frontend/`（Vue 3 + Vite，默认端口 `3000`），提供恋爱大师聊天室与 YuManus 智能体交互界面；另附独立 `yu-image-search-mcp-server` 演示自定义 MCP 服务端开发。

## 本地状态与部署提示

- **源码保存路径**：`C:\Users\ZHOU\Downloads\yu-ai-agent-master.zip`
- **本地部署目录**：`C:\EXE\yu-ai-agent`（配套便携 JDK 21 已部署至 `C:\EXE\jdk-21`，安装包保留在 `C:\Users\ZHOU\Downloads\OpenJDK21U-jdk_x64_windows_hotspot_21.0.13.1_2.zip`）
- **后端构建产物**：`C:\EXE\yu-ai-agent\target\yu-ai-agent-0.0.1-SNAPSHOT.jar`（已使用 JDK 21 编译打包通过）
- **外部配置覆盖**：`C:\EXE\yu-ai-agent\config\application-local.yml`
- **一键启动脚本**：`C:\EXE\yu-ai-agent\启动AI恋爱大师.bat`
- **桌面快捷方式**：`C:\Users\ZHOU\Desktop\AI 恋爱大师.lnk`
- **运行校验结果**：
  - 前端 `vite build`（1.38s）与 `vite` dev server（`http://127.0.0.1:3000/` 返回 `HTTP 200`）校验通过；
  - 后端 Jar 包启动正常，启动时会校验 `LoveAppVectorStoreConfig`（调用百炼 DashScope 填充向量库元数据），填入有效 `api-key` 后即可完整启动服务。
- **避坑提醒**：
  - **必须配置有效 DashScope API Key 才能完成后端启动**：`LoveAppVectorStoreConfig` 会在 Spring 容器启动阶段直接调用 `MyKeywordEnricher` 请求阿里云百炼，若保留占位符 `your-api-key` 会触发 `HTTP 401 InvalidApiKey` 导致后端启动失败；请在 `C:\EXE\yu-ai-agent\config\application-local.yml` 中填入真实百炼 Key 后启动。
  - **本地网络绑定**：前端启动脚本已显式追加 `--host 127.0.0.1`，避免部分代理环境或 IPv6 绑定下访问 `localhost:3000` 异常。
