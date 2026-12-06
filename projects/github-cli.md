# GitHub CLI (`gh`)

> GitHub 官方命令行工具，支持在终端直接完成仓库管理、PR/Issue 处理、OAuth 浏览器登录与 REST/GraphQL API 调用。

- **原项目仓库**：https://github.com/cli/cli
- **开源协议**：MIT
- **收录版本**：`v2.106.1`
- **分类标签**：`开发工具` `GitHub` `CLI`
- **归档日期**：2026-12-05

## 核心特点

1. **官方原厂 CLI**：由 GitHub 官方维护，原生适配 GitHub 认证、仓库创建、Pull Request、Release 下载与 API 自动化脚本。
2. **浏览器 OAuth 设备码授权**：支持 `gh auth login --web` 通过浏览器安全完成登录授权，并自动托管 `git` HTTPS 凭据。
3. **API 与自动化友好**：内置 `gh api` 可直接调用 REST/GraphQL 接口（如自动点 Star、查询 Release 资产、管理仓库内容），非常适合搭配 AI 工作流自动化维护收藏库。

## 本地部署信息

- **安装包保存路径**：`C:\Users\ZHOU\Downloads\gh_2.106.1_windows_amd64.zip`
- **部署目录**：`C:\EXE\gh`（免安装绿色便携版）
- **主程序入口**：`C:\EXE\gh\bin\gh.exe`
- **环境变量**：已将 `C:\EXE\gh\bin` 加入用户级 `Path`
- **桌面快捷方式**：`C:\Users\ZHOU\Desktop\GitHub CLI.lnk`
- **当前登录账号**：`heyzcx`

## 常用命令备忘

- 查看登录状态：`gh auth status`
- 为仓库点 Star：`gh api -X PUT /user/starred/<owner>/<repo>`
- 查看已创建的仓库：`gh repo list`
