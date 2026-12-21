<h1 align="center">Hi there 👋, I'm <em>ppIsCoding</em></h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&pause=1000&color=36BCF7&center=true&vCenter=true&width=500&lines=Java+%E5%90%8E%E7%AB%AF+%2F+AI+%E5%BA%94%E7%94%A8%E5%BC%80%E5%8F%91;Spring+AI+%C2%B7+LangChain4j+%C2%B7+RAG+%C2%B7+Agent;%E6%8A%8A+AI+%E5%8F%98%E6%88%90%E8%83%BD%E8%90%BD%E5%9C%B0%E7%9A%84%E4%BA%A7%E5%93%81" alt="Typing SVG" />
</p>

<p align="center">
💻 Java 后端 | 🤖 AI 应用开发 | 🚀 Vibe Coding 实践者
</p>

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
| **后端** | ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat&logo=springboot&logoColor=white) ![MyBatis-Plus](https://img.shields.io/badge/MyBatis--Plus-1F2937?style=flat) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white) |
| **AI / LLM** | ![Spring AI](https://img.shields.io/badge/Spring%20AI-6DB33F?style=flat&logo=spring&logoColor=white) ![LangChain4j](https://img.shields.io/badge/LangChain4j-1C3C3C?style=flat&logo=langchain&logoColor=white) ![LangGraph4j](https://img.shields.io/badge/LangGraph4j-24292E?style=flat&logo=langgraph&logoColor=white) ![RAG](https://img.shields.io/badge/RAG-7C3AED?style=flat) ![Tool Calling](https://img.shields.io/badge/Tool%20Calling-0EA5E9?style=flat) ![MCP](https://img.shields.io/badge/MCP-111827?style=flat&logo=modelcontextprotocol&logoColor=white) ![通义千问](https://img.shields.io/badge/%E9%80%9A%E4%B9%89%E5%8D%83%E9%97%AE-615CED?style=flat&logo=alibabacloud&logoColor=white) ![DeepSeek](https://img.shields.io/badge/DeepSeek-4D6BFE?style=flat&logo=deepseek&logoColor=white) ![百度AI](https://img.shields.io/badge/%E7%99%BE%E5%BA%A6AI-2932E1?style=flat&logo=baidu&logoColor=white) |
| **数据库** | ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white) ![PGVector](https://img.shields.io/badge/PGVector-4169E1?style=flat&logo=postgresql&logoColor=white) |
| **前端** | ![Vue 3](https://img.shields.io/badge/Vue%203-42B883?style=flat&logo=vuedotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white) ![TanStack Query](https://img.shields.io/badge/TanStack%20Query-FF4154?style=flat&logo=reactquery&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB) ![微信小程序](https://img.shields.io/badge/%E5%BE%AE%E4%BF%A1%E5%B0%8F%E7%A8%8B%E5%BA%8F-07C160?style=flat&logo=wechat&logoColor=white) |
| **工程化** | ![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white) ![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat&logo=apachemaven&logoColor=white) ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white) |

---

## 📈 贡献日历

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ppIsCoding/ppIsCoding/main/profile-3d-contrib/profile-3d-dark.svg">
    <img src="https://raw.githubusercontent.com/ppIsCoding/ppIsCoding/main/profile-3d-contrib/profile-3d-light.svg" alt="ppIsCoding 的 3D 贡献日历" width="100%">
  </picture>
</p>

---

## 📫 联系

<p align="center">
  <a href="https://blog.csdn.net/2403_88856345?type=blog"><img src="https://img.shields.io/badge/CSDN-%E5%8D%9A%E5%AE%A2-FC5531?style=flat&logo=csdn&logoColor=white" alt="CSDN 博客" /></a>
</p>

<p align="center"><sub>欢迎交流技术问题与合作机会！</sub></p>
