<!-- 顶部问候 -->

<h1 align="center">Hi there 👋, I'm <em>ppIsCoding</em></h1>
<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&pause=1000&color=36BCF7&center=true&vCenter=true&width=500&lines=Java+%E5%90%8E%E7%AB%AF+%2F+AI+%E5%BA%94%E7%94%A8%E5%BC%80%E5%8F%91;Spring+AI+%C2%B7+LangChain4j+%C2%B7+RAG+%C2%B7+Agent;%E6%8A%8A+AI+%E5%8F%98%E6%88%90%E8%83%BD%E8%90%BD%E5%9C%B0%E7%9A%84%E4%BA%A7%E5%93%81" alt="Typing SVG" />
</p>


<!-- 一句话定位 -->

<p align="center">
🏫 大连工业大学 · 计算机科学与技术（大三） | 💻 Java 后端 | 🤖 AI 应用开发 | 🚀 Vibe Coding 实践者
</p>


<p align="center">
<a href="https://github.com/ppIsCoding/ZeroCraft" target="_blank">
<img src="https://img.shields.io/badge/-ZeroCraft%20%C2%B7%20AI%20%E9%9B%B6%E4%BB%A3%E7%A0%81%E5%B9%B3%E5%8F%B0-181717?style=flat&logo=github&logoColor=white" />
</a>
<a href="https://github.com/ppIsCoding/outreach-console" target="_blank">
<img src="https://img.shields.io/badge/-Outreach%20Console%20%C2%B7%20Voice%20Ops-0B6B5F?style=flat&logo=github&logoColor=white" />
</a>
<a href="https://fronted-ivory.vercel.app/" target="_blank">
<img src="https://img.shields.io/badge/-P--Prism%20%C2%B7%20%E8%B6%85%E7%BA%A7%E6%99%BA%E8%83%BD%E4%BD%93%20(%E5%9C%A8%E7%BA%BF%E4%BD%93%E9%AA%8C)-6D28D9?style=flat&logo=vercel&logoColor=white" />
</a>
<a href="https://blog.csdn.net/2403_88856345?type=blog" target="_blank">
<img src="https://img.shields.io/badge/-Blog-FC5531?style=flat&logo=csdn&logoColor=white" />
</a>
<a href="mailto:13042466014@163.com">
<img src="https://img.shields.io/badge/-Email-D14836?style=flat&logo=gmail&logoColor=white" />
</a>
</p>


---

### 👋 About Me

- 🎓 大连工业大学 计算机科学与技术 本科（2024 - 2028），**GPA 3.76 / 4.00（专业前 5%）**
- 🔭 专注 **Java 后端** 与 **AI 应用开发**：RAG、Tool Calling、MCP、多智能体编排都有落地项目
- 🧩 **全栈交付**：Vue 3 + TypeScript + Spring Boot，能独立完成从页面、接口到联调的完整功能
- 🤖 熟练使用 AI 辅助开发（Vibe Coding），关注 AI 生成结果的**可预测性**：护栏、结构化输出、可观测性、成本优化
- 🌱 正在深入学习 **分布式系统** 与大模型工程化
- 🎯 2026 目标：拿到一线厂后端 / 全栈实习 offer

---

### 🏆 项目经历

#### [ZeroCraft - AI 零代码应用生成平台](https://github.com/ppIsCoding/ZeroCraft) | 核心开发

> AI Agent 自动完成素材搜集 → 代码生成 → 质检 → 构建 → 一键部署，多级缓存 + 分布式 + 异步重试保障稳定性

- 🔁 基于 **LangGraph4j** 实现多节点自动化工作流，把不确定的生成流程标准化
- 🛡️ **输入/输出护栏**：拦截敏感词与 Prompt 注入攻击，输出质量校验失败自动重试
- 📉 **成本优化**：按任务复杂度智能路由模型（生成用推理模型、分类用低成本模型）
- 📊 **可观测性**：ARMS 告警 + Prometheus / Grafana 自定义指标（Token 用量监控）
  `Spring Boot 3` `LangChain4j` `LangGraph4j` `Redis` `Prometheus`

#### [P-Prism - 超级智能体](https://github.com/ppIsCoding/p-prism) | 独立开发 · [在线体验](https://fronted-ivory.vercel.app/)

> 基于 Spring Boot 3 + Spring AI 的超级智能体，ReAct 模式自主调用工具完成复杂任务

- 🧠 参考 OpenManus 设计**分层 Agent 架构**（BaseAgent / ReActAgent / ToolCallAgent），自主规划、任务分解、循环执行
- 🔧 基于 Spring AI 注解实现联网搜索、网页抓取、文件操作、PDF 生成等**多工具调用**
- 📚 **RAG 查询增强**：多查询扩展 + 查询重写 + 上下文增强，显著提升检索召回率
- 🌐 支持多轮对话与记忆持久化，已部署线上体验
  `Spring AI` `RAG` `PGVector` `Tool Calling` `MCP`

#### [Outreach Console - 智能语音外呼任务看板](https://github.com/ppIsCoding/outreach-console) | 独立开发 · [在线体验](https://outreach-console-tawny.vercel.app)

> 面向外呼运营的批量任务控制台：创建任务 → 监控进度 → 处置异常 → 查看结果；默认 mock，一键切换真实 Spring Boot 接口

- 🧱 **全栈实现**：Vue 3 + TypeScript + Tailwind CSS + reka-ui + TanStack Query；Spring Boot 3.5 + MyBatis-Plus + H2/MySQL
- 🔄 **实时与一致性**：WebSocket 推送任务进度，暂停/恢复采用乐观更新，失败自动回滚；筛选条件同步 URL
- 🧪 **状态完整性**：覆盖加载、空数据、筛选无结果、请求失败、无权限 5 种状态；25 个单测、ESLint 0 告警
  `Vue 3` `TypeScript` `Tailwind CSS` `Spring Boot` `WebSocket` `MyBatis-Plus`

#### [AI 编程小助手](https://github.com/ppIsCoding/ai-code-helper) | 独立开发

> 基于 Spring Boot + LangChain4j 的 AI 编程学习助手：学习路线规划、项目指导、面试辅导

- 🤖 集成通义千问大模型，支持 MCP 协议与工具调用、SSE 流式响应
- 🖥️ 前后端分离：Spring Boot 3 + Vue 3 + Vite
  `Java 21` `Spring Boot` `LangChain4j` `SSE` `Vue 3`

#### [轻食智星 - AI 健康膳食助手](https://github.com/ppIsCoding/ai-recipe) | 独立开发

> 基于《中国居民膳食指南 2022》的健康菜谱推荐微信小程序

- 📷 百度 AI 拍照识别食材，AI 智能推荐菜谱，支持少盐 / 高蛋白等健康标签筛选
- 🏗️ FastAPI + LangGraph 多智能体协作架构
  `微信小程序` `FastAPI` `LangGraph` `MySQL` `百度AI`

#### [mini-spring](https://github.com/ppIsCoding/mini-spring) | 学习项目

> 手写 Spring 框架：IoC 容器、依赖注入、AOP 动态代理，深入理解设计模式与源码架构
> `Java` `Spring` `设计模式`

---

### 🏅 荣誉奖项

- 🥇 全国大学生英语竞赛 **国家级二等奖**（2025）
- 🏆 大连工业大学"挑战杯"学术科技作品竞赛 **校级一等奖**（2026）
- 📐 辽宁省数学建模竞赛校赛二等奖（2024）
- 💰 连续 3 次校级一等奖学金、2 次二等奖学金（2024 - 2026）

---

### 🛠 Tech Stack

| 领域       | 技术栈                                                       |
| ---------- | ------------------------------------------------------------ |
| **后端**   | Java, Spring Boot, MyBatis-Plus, Redis                       |
| **AI/LLM** | Spring AI, LangChain4j, LangGraph4j, RAG (PGVector), Tool Calling, MCP, 通义千问, 百度AI |
| **数据库** | MySQL, Redis, PGVector                                       |
| **前端**   | Vue 3, TypeScript, Tailwind CSS, TanStack Query, React, 微信小程序 |
| **工程化** | Git, Linux, Docker, Maven, Prometheus, Grafana               |

<p align="left">
<img src="https://skillicons.dev/icons?i=java,spring,python,fastapi,mysql,redis,linux,docker,vue,react,git,github" />
</p>


---

### 📊 GitHub Stats

<p align="center">
<img src="https://github-readme-stats.vercel.app/api?username=ppIsCoding&show_icons=true&theme=radical&hide_border=true" />
</p>
<p align="center">
<img src="https://github-readme-streak-stats.herokuapp.com/?user=ppIsCoding&theme=radical&hide_border=true" />
</p>
<p align="center">
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=ppIsCoding&size_weight=0.5&count_weight=0.5&langs_count=8&layout=compact&theme=radical&hide_border=true" />
</p>


---

### 📫 Contact

- 📮 邮箱：13042466014@163.com
- 📝 博客：[CSDN](https://blog.csdn.net/2403_88856345?type=blog)
- 💬 欢迎交流技术问题和合作机会！
