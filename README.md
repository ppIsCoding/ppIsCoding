<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ppIsCoding/ppIsCoding/main/assets/header-dark.svg">
  <img src="https://raw.githubusercontent.com/ppIsCoding/ppIsCoding/main/assets/header-light.svg" alt="ppIsCoding · Java Backend & AI Application" width="100%">
</picture>

<p align="center">
  <a href="https://github.com/ppIsCoding/ZeroCraft"><img src="https://img.shields.io/badge/-ZeroCraft%20%C2%B7%20AI%20%E9%9B%B6%E4%BB%A3%E7%A0%81%E5%B9%B3%E5%8F%B0-181717?style=flat&logo=github&logoColor=white" alt="ZeroCraft" /></a>
  <a href="https://github.com/ppIsCoding/p-prism"><img src="https://img.shields.io/badge/-P--Prism%20%C2%B7%20%E8%B6%85%E7%BA%A7%E6%99%BA%E8%83%BD%E4%BD%93-6D28D9?style=flat&logo=github&logoColor=white" alt="P-Prism" /></a>
  <a href="https://outreach-console-tawny.vercel.app"><img src="https://img.shields.io/badge/-Outreach%20Console%20%C2%B7%20%E5%9C%A8%E7%BA%BF%E4%BD%93%E9%AA%8C-0B6B5F?style=flat&logo=vercel&logoColor=white" alt="Outreach Console 在线体验" /></a>
</p>

---

## 👋 关于我

- 🔭 专注 **Java 后端** 与 **AI 应用开发**：RAG、Tool Calling、MCP、多智能体编排都有落地项目
- 🧩 **全栈交付**：Vue 3 + TypeScript + Spring Boot，能独立完成从页面、接口到联调的完整功能
- 🤖 工程化地使用 AI 辅助开发，关注生成结果的**可预测性**：护栏、结构化输出、可观测性、成本优化
- 🌱 正在深入学习 **分布式系统** 与大模型工程化

---

## 🚀 精选项目

| <a href="https://github.com/ppIsCoding/ZeroCraft">ZeroCraft</a> · AI 零代码应用生成平台<br><sub>用一句话，生成一个可预览、可部署的 Web 应用</sub> | <a href="https://github.com/ppIsCoding/p-prism">P-Prism</a> · 超级智能体<br><sub>基于 Spring Boot 3 + Spring AI 的 ReAct 智能体，自主规划并调用工具完成复杂任务</sub> |
| :-- | :-- |
| • **工作流**：LangGraph4j 编排「素材收集 → 提示词增强 → 模式路由 → 代码生成 → 质检 → 构建」，质检失败自动重试<br>• **护栏与成本**：输入拦截敏感词与 Prompt 注入；按任务复杂度路由模型，生成用推理模型、分类用低成本模型<br>• **可观测性**：Prometheus 自定义指标，监控 Token 用量与响应耗时<br><br>`Spring Boot 3` `LangChain4j` `LangGraph4j` `Redis` `MySQL` `Prometheus`<br><br>[查看源码 →](https://github.com/ppIsCoding/ZeroCraft) | • **分层 Agent 架构**：参考 OpenManus 设计 BaseAgent / ReActAgent / ToolCallAgent，支持任务分解与循环执行<br>• **多工具调用**：联网搜索、网页抓取、文件操作、PDF 生成，支持 MCP 协议<br>• **RAG 查询增强**：多查询扩展 + 查询重写 + 上下文增强；多轮对话与记忆持久化<br><br>`Spring AI` `ReAct` `RAG` `PGVector` `Tool Calling` `MCP`<br><br>[查看源码 →](https://github.com/ppIsCoding/p-prism) |
| <a href="https://github.com/ppIsCoding/outreach-console">Outreach Console</a> · 智能语音外呼任务看板<br><sub>面向外呼运营的批量任务控制台：创建任务 → 监控进度 → 处置异常 → 查看结果</sub> | <a href="https://github.com/ppIsCoding/clipbrief">ClipBrief</a> · 视频下载与 AI 总结<br><sub>一个链接搞定视频下载与 AI 总结：粘贴链接 → 解析清晰度 → 服务端下载 → 摘要 / 思维导图 / 字幕问答</sub> |
| • **全栈实现**：Vue 3 + TypeScript + Tailwind CSS + TanStack Query；Spring Boot 3.5 + MyBatis-Plus + H2 / MySQL，默认 mock，一键切换真实接口<br>• **实时与一致性**：WebSocket 推送任务进度；暂停 / 恢复采用乐观更新，失败自动回滚；筛选条件同步 URL<br>• **状态与质量**：覆盖加载、空数据、筛选无结果、请求失败、无权限 5 种状态；25 个单测、ESLint 0 告警<br><br>`Vue 3` `TypeScript` `Tailwind CSS` `Spring Boot` `WebSocket` `MyBatis-Plus`<br><br>[在线体验 →](https://outreach-console-tawny.vercel.app) · [查看源码 →](https://github.com/ppIsCoding/outreach-console) | • **全栈实现**：Vue 3 单页应用 + FastAPI；封装 yt-dlp 解析与下载，经 OpenAI 兼容接口调用 DeepSeek 理解视频内容<br>• **工程细节**：SSE 流式交互、SSRF 防护、配额控制，关注 SEO 与可访问性<br>• **交互细节**：下载进度、页面内错误提示与重试、320 / 390px 窄屏回归<br><br>`Vue 3` `FastAPI` `yt-dlp` `DeepSeek` `SSE` `Python`<br><br>[查看源码 →](https://github.com/ppIsCoding/clipbrief) |

<p align="center"><sub>更多项目：<a href="https://github.com/ppIsCoding/ai-code-helper">AI 编程小助手</a> · <a href="https://github.com/ppIsCoding/ai-recipe">轻食智星</a> · <a href="https://github.com/ppIsCoding/mini-spring">mini-spring</a> · <a href="https://github.com/ppIsCoding?tab=repositories">查看全部仓库 →</a></sub></p>

---

## 🛠 技术栈

| 领域 | 技术栈 |
| --- | --- |
| **后端** | Java, Spring Boot, MyBatis-Plus, Redis, Python, FastAPI |
| **AI/LLM** | Spring AI, LangChain4j, LangGraph4j, RAG (PGVector), Tool Calling, MCP, 通义千问, DeepSeek, 百度AI |
| **数据库** | MySQL, Redis, PGVector |
| **前端** | Vue 3, TypeScript, Tailwind CSS, TanStack Query, React, 微信小程序 |
| **工程化** | Git, Linux, Docker, Maven, Prometheus, Grafana |

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,spring,python,fastapi,mysql,redis,linux,docker,vue,react,git,github" alt="Tech stack" />
</p>

---

## 📫 联系

<p align="center">
  <a href="https://blog.csdn.net/2403_88856345?type=blog"><img src="https://img.shields.io/badge/CSDN-%E5%8D%9A%E5%AE%A2-FC5531?style=flat&logo=csdn&logoColor=white" alt="CSDN 博客" /></a>
</p>

<p align="center"><sub>欢迎交流技术问题与合作机会！</sub></p>
