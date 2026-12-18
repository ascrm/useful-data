## 43. 从零搭建一个 Agent 系统时，主流的七种架构分别是什么？如何选型？

- **考察意图**：考察候选人对 Agent 架构演进全景的掌握程度，能否打破“只知道 ReAct 和 Multi-Agent”的局限，依据场景复杂度与控制力需求选出合适架构。
- **核心结论（30 秒版）**：Agent 架构没有绝对标准，选型核心只看两件事：**场景复杂程度**与**需要多强的控制力**，整体演进路径为“单 Agent → 多 Agent 协作 → 基于图的 Workflow”。主流七种架构覆盖从轻量原型（单 Agent、ReAct）到工程可控（Plan-and-Execute、Multi-Agent、Route + Skill）再到重度生产（Blackboard、Graph Workflow）；其中在 AI Coding 或 Skill 体系场景下，**Route + Skill（让模型去选而非去想）** 是目前性价比与稳定性极高的主流方案。
- **详细回答框架**：
  1. **三大选型坐标系**
     - 选型依据：场景复杂度 + 所需控制力。
     - 演进主线：单 Agent → 多 Agent 协作 → 基于图的 Workflow。
     - AI Coding / 技能系统推荐：**Route + Skill**。
  2. **主流七种 Agent 架构拆解**
     - **1. 单 Agent 架构（Simple Single Agent）**
       - *机制*：单个大模型包揽全部（思考 → 调工具 → 输出），类似早期对话 Bot。
       - *优劣*：简单、低成本、低延迟；但任务一复杂即出现认知过载和上下文污染。适合简单对话与快速验证。
     - **2. ReAct 架构（Reason + Act）**
       - *机制*：经典“思考 → 行动 → 观察 → 再思考”循环直到结束。
       - *优劣*：具备完整链式推理与可解释性；代价是 Token 消耗大、不够稳、易跑偏，不适合大规模强可控工程系统，适合多步探索任务。
     - **3. Plan-and-Execute（先规划后执行）**
       - *机制*：Plan 阶段先拆解完整计划步骤（步骤一、二、三），Execute 阶段按计划逐步落地。
       - *优劣*：稳定性高，适合代码生成与长流程自动化；致命弱点是“计划一旦出错则全盘崩溃”，灵活性不如 ReAct。
     - **4. 多 Agent 架构（Multi-Agent）**
       - *机制*：多个角色分工协作（上层统筹协调分配 + 下层 Planner、Reviewer 等各司其职）。
       - *优劣*：任务拆解清晰、上下文污染低、扩展性强；代价是成本与通信开销高，适合复杂行业场景。
     - **5. Route + Skill 架构（强烈推荐）**
       - *核心理念*：**别让模型去想，让模型去选**。输入先经 Intent Router 意图识别，直接路由到预定义的可执行 Skill（封装能力 + 对应知识）。
       - *优劣*：稳定性极强、企业级可控、可缓存、性能与命中率极高（当前 AI Coding 与技能系统主流思路）；代价是 Skill 设计成本高且需防路由冲突。
     - **6. Blackboard（黑板系统）**
       - *机制*：由共享状态的变化来驱动各模块/Agent 执行，适合复杂协同创作场景。
       - *优劣*：状态管理非常重、出问题不易追踪；LangGraph 等引擎和分布式系统常借鉴此思路。
     - **7. Graph Workflow（有向无环图工作流，DAG Workflow）**
       - *机制*：企业级生产最重也最稳的架构，基于图编排支持条件分支、并行执行、可回溯与可重放（代表工具：LangGraph、Temporal、n8n、Prefect）。
       - *优劣*：企业级高稳定、可 Debug、完美支撑长流程生产自动化。
  3. **架构演进选型口诀**
     - 单 Agent 做简单验证 → ReAct 做多步探索 → Plan-and-Execute 做工程化 → 多 Agent 做角色协作 → Route + Skill 做精准技能系统 → Blackboard 做共享状态驱动 → Graph Workflow 扛重度生产。不用一步到位，按复杂度选档位即可。
- **高频追问 / 延伸点**：
  - **追问 1**：Route + Skill 架构既然强调“别让模型去想，让模型去选”，遇到一个跨多个 Skill 的复合型新需求，现成单个 Skill 覆盖不了怎么办？
    - *参考方向*：采用混合层级设计——一阶 Router 优先匹配精准单 Skill 直出；未命中确定 Skill 或识别出复合多步骤需求时，路由到顶层 Planner/Graph Workflow（或 ReAct 兜底编排器），把各个原子 Skill 当作工具节点组合调度。
  - **追问 2**：Graph Workflow（如 LangGraph）和传统后端编排引擎（如 Temporal、Airflow/Prefect）在 Agent 场景下怎么配合？
    - *参考方向*：LangGraph 专注于高频多轮 LLM 状态流转、循环反思（有环图）、流式输出与上下文窗口级状态管理；Temporal/Prefect 更擅长超长周期（数小时/数天）、跨微服务异步重试与基础设施级 Durable Execution。企业级重度系统常将 Temporal 作为外层持久化调度底座，内部节点调用 LangGraph/Agent 执行具体智能任务。
- **常见踩坑 / 误区**：
  - 面试一上来不管什么业务复杂度，张口就上“Multi-Agent”或“最重的图引擎”，忽视简单场景的延迟和成本代价。
  - 混淆“原生纯文本 ReAct”与“Route + Skill / Workflow 混合架构”，在需要强确定性的企业流程里指望模型每次现编步骤不出错。
- **原稿疑似口误/术语校正**：
  - 「RT加skill / root加skill」→「Route + Skill」；「chat g」→「ChatGPT（早年对话式 Bot）」；「LANGUPH / line graph」→「LangGraph」；「graft work flow / Graph workflow」→「Graph Workflow」；「N8n perfect」→「n8n、Prefect」；「眼镜线」→「演进线」。
