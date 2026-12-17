<!-- 1. 顶部横幅：把自己的名字和方向填进 URL 参数；中文/空格要 URL 编码 -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:FF2E93,100:FF8FAB&height=200&section=header&text=Jiajun%20Wang&fontColor=ffffff&fontSize=52&fontAlignY=36&desc=Agent%20Development%20%C2%B7%20AI%20Applications&descSize=18&descAlignY=58&animation=fadeIn" alt="banner"/>

<!-- 2. 打字机效果：每条 lines 用分号分隔 -->
<p align="center">
  <a href="https://github.com/JaJum">
    <img src="https://readme-typing-svg.demolab.com?font=Nunito&weight=600&size=24&pause=1800&color=1D4ED8&center=true&vCenter=true&width=560&lines=Building+AI+Agents;Exploring+LLM+Efficiency;Open+Source+Learner" alt="typing"/>
  </a>
</p>

<!-- 3. 快速徽章：学校、方向、邮箱、GitHub -->
<p align="center">
  <img src="https://img.shields.io/badge/Student-China_Jiliang_University-1D4ED8?style=for-the-badge&logo=googlescholar&logoColor=white" alt="China Jiliang University"/>
  <img src="https://img.shields.io/badge/Student-Auckland_University_of_Technology-1D4ED8?style=for-the-badge&logo=googlescholar&logoColor=white" alt="Auckland University of Technology"/>
  <img src="https://img.shields.io/badge/Focus-Agent%20%2F%20LLM-5EEAD4?style=for-the-badge&logo=openai&logoColor=black" alt="focus"/>
  <a href="mailto:jajum@foxmail.com">
    <img src="https://img.shields.io/badge/Email-jajum%40foxmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="email"/>
  </a>
</p>

---

## 🛠️ Tech Stack

<!-- 4. 技术栈图标：assets/tech-stack.svg（skillicons.dev 同款样式，每行 7 个；增删图标需重新生成该文件） -->
<p align="center">
  <img src="./assets/tech-stack.svg" alt="tech stack"/>
</p>

---

## 📌 Pinned Projects

几个自研项目，分别覆盖 Agent 编排、多 Agent 内容生产与 Agent 底层范式(包括学习的过程)：

- **[agentic-rag-ecommerce](https://github.com/JaJum/agentic-rag-ecommerce)** —如果你看到这里，我想说这个项目不是和其它RAG项目差不多的玩具demo，我也在GitHub上浏览过很多电商智能客服项目，几乎没有是像我这种完善的<a href="https://github.com/JaJum/agentic-rag-ecommerce#3-%E6%9E%B6%E6%9E%84">graph路由路径</a>，如果你想知道更多，随时email我。这是一款可回放的 Agentic RAG 电商智能客服（FastAPI + Vue3）。用 LangGraph 状态机把问题分流到闲聊 / 快速 RAG / 多步工具 Agent，6 个业务工具覆盖知识检索、商品对比、订单查询、售后政策与转人工；每一步工具调用都落库并经 SSE 实时推送，历史会话可回放完整轨迹。配套 72 商品 / 164 chunks 的可复现数据集、48 条评测用例和 81 个后端测试，Lite 模式一条命令离线跑通（SQLite + BM25 + Mock LLM，不需要 API Key）。
- <a href="https://github.com/JaJum/bookcast">**bookcast**</a> — 把「一个主题」变成「一集播客」的全链路系统（FastAPI + React 18 + TypeScript）。用 SQLAlchemy + SQLite 建模书单、研究任务与文稿版本，Redis 拆出 research / podcast / audio 三条 RQ 队列；<a href="https://github.com/JaJum/bookcast#%E6%95%B4%E4%BD%93%E6%9E%B6%E6%9E%84">AutoGen GraphFlow</a> 依次调度策划、资料研究、脚本撰写与评审，每个阶段都落检查点、失败可从最近检查点续跑，评审不通过会自动退回改写（最多三版）。检索侧用 Goodreads / Open Library / Gutenberg 的 MCP 通道做馆藏核对，豆包 SearchInfinity 与 Tavily 双通道联网搜索；成稿后按角色用 CosyVoice2 分段 TTS，带失败重试与片段缓存，统一音量后拼成可下载的 WAV。
<p align="center">
  <img src="https://raw.githubusercontent.com/JaJum/agentic-rag-ecommerce/master/docs/architecture.svg" alt="agentic-rag-ecommerce architecture" width="100%"/>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/JaJum/bookcast/main/docs/architecture-podcast.svg" alt="bookcast architecture" width="100%"/>
</p>

- **[agentlab](https://github.com/JaJum/agentlab)** — 不用 Agent 框架、只用 OpenAI SDK 手写的范式实验场：ReAct 的核心循环、LLM 输出解析、工具执行器与 SerpApi 搜索工具，加上 Plan-and-Solve 的 Planner / Executor 拆分，以及流式与非流式两种模型调用封装，用来对照弄清「框架到底替你做了什么」。

---

<p align="center"><sub>📫 <b>jajum@foxmail.com</b> · welcome to reach out!</sub></p>
