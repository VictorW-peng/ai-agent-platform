# AgentScope 框架与生态调研

**调研日期：2026 年 12 月 1 日。** 主架构以 Python **2.0.12** 为准，发布于 11 月 16 日。官方另有 **2.0.13dev** 开发文档，其更新日志在本次查阅时只列出版本号变更。Java、Go、TypeScript 和生态项目按各自文档说明。资料来自官方文档、项目 README 和发布说明，结论为文档调研，未做性能或部署实测。[稳定版更新日志](https://docs.agentscope.io/zh/versions/2.0.12/release-notes) · [开发版变更记录](https://docs.agentscope.io/en/versions/2.0.13dev/release-notes) · [版本索引](https://docs.agentscope.io/llms.txt)

## 用途与定位

AgentScope 把大模型接入可以使用工具、保留状态、接受人工干预的应用。Python SDK 负责执行一次任务，可直接嵌入已有后端。可选的 Agent Service 把同一套执行能力开放给多个用户和会话，提供 HTTP 接口、事件流和配套 Web UI。模型推理由选定的云 API 或自托管模型服务完成。[主框架总览](https://docs.agentscope.io/zh/versions/2.0.12) · [Agent 核心](https://docs.agentscope.io/en/versions/2.0.12/building-blocks/agent/overview) · [服务架构](https://docs.agentscope.io/en/versions/2.0.12/deploy/agent-service) · [官方 FAQ](https://agentscope.io/blog/agentscope-faq/)

| 要解决的问题 | 可以怎样使用 |
| --- | --- |
| 工具型业务助手 | 让模型选择何时查业务 API、读文件或执行命令。开发者注册可用工具，对会写入业务系统的操作设置确认规则。[工具包](https://docs.agentscope.io/en/versions/2.0.12/building-blocks/tool/overview) · [权限决策](https://docs.agentscope.io/en/versions/2.0.12/building-blocks/permission-system/overview) |
| 文档问答与研究 | 对资料解析、分块、建立向量索引。可在回复时自动检索，也可让 Agent 决定是否检索、检索哪些知识库。[RAG](https://docs.agentscope.io/en/versions/2.0.12/building-blocks/rag) |
| 多角色任务 | 将撰写和验收交给两个 Agent，或由负责人把工作分给多个成员。需要多人使用、会话独立且可观察时，可启用服务层团队。[目标验收](https://docs.agentscope.io/en/versions/2.0.12/building-blocks/pipeline/goal) · [TeamPipeline](https://docs.agentscope.io/en/versions/2.0.12/building-blocks/pipeline/team) · [服务内的 Agent Team](https://docs.agentscope.io/en/versions/2.0.12/deploy/agent-team) |
| 长时运行的交互应用 | 在 Web 或即时通信渠道中持续对话，等待人工决定，查看后台工具进度，按计划唤起 Agent。2.0.12 还支持在推理轮次之间补充要求，当前正在执行的模型或工具调用可以继续完成。[服务架构](https://docs.agentscope.io/en/versions/2.0.12/deploy/agent-service) · [渠道文档](https://docs.agentscope.io/en/versions/2.0.12/deploy/channel/overview) · [稳定版更新日志](https://docs.agentscope.io/zh/versions/2.0.12/release-notes) |

## 一次任务怎样运行

以下是 Python 2.0.12 的调用关系。已有业务后端可直接使用 SDK；需要由框架托管用户、会话和事件流时，才经过 Agent Service。[Agent 核心](https://docs.agentscope.io/en/versions/2.0.12/building-blocks/agent/overview) · [服务架构](https://docs.agentscope.io/en/versions/2.0.12/deploy/agent-service)

~~~mermaid
flowchart TD
  App["已有业务后端"] --> Agent["Agent 推理与工具执行循环"]
  UI["网页或即时通信渠道"] --> Service["Agent Service 会话与请求路由"]
  Service --> Agent
  Service --- Infra["持久化存储、消息总线、工作空间管理"]
  Agent <--> Model["模型服务"]
  Agent <--> State["AgentState、上下文及中间件"]
  Agent --> Gate["工具权限判定"]
  Gate -->|放行| Tool["Toolkit 分派给工具实现"]
  Gate -->|需要确认| Human["调用方展示请求并回传决定"]
  Human --> Agent
  Tool --> Exec["工作空间、本地函数或外部服务"]
  Exec -->|工具结果| Agent
~~~

1. **构造模型输入。** `Agent` 接收消息，将系统指令、已压缩的历史摘要和近期消息交给模型。一次回复可以经历多轮推理。模型可以输出文本或请求工具，开发者可配置最大轮数、模型重试与备用模型，也可用中间件按请求路由模型。[Agent 配置](https://docs.agentscope.io/en/versions/2.0.12/building-blocks/agent/configure-agent) · [上下文](https://docs.agentscope.io/en/versions/2.0.12/building-blocks/context/overview) · [中间件](https://docs.agentscope.io/en/versions/2.0.12/building-blocks/middleware)
2. **检查并执行工具。** `Toolkit` 注册 Python 函数、内置工具和 MCP 工具，向模型公开调用描述。权限规则、运行模式和工具对本次参数的检查共同决定放行、拒绝或询问。运行时依据工具的并发安全属性安排串行或并行执行，再把结果送回模型。Skill 提供可读取的操作说明，实际动作仍要调用已配置的工具。[工具包](https://docs.agentscope.io/en/versions/2.0.12/building-blocks/tool/overview) · [权限决策](https://docs.agentscope.io/en/versions/2.0.12/building-blocks/permission-system/overview) · [工具与执行后端](https://docs.agentscope.io/en/versions/2.0.12/building-blocks/tool/python-tool) · [官方 FAQ](https://agentscope.io/blog/agentscope-faq/)
3. **等待外部决定或返回结果。** `reply` 正常结束时返回最终消息，`reply_stream` 逐步产出事件。审批或客户端工具可让当前回复暂停，调用方回传确认或执行结果后续跑。可要求最终消息符合指定结构。会话的可变数据在 `AgentState` 中；跨进程续接依靠保存并重新加载状态。[人工介入](https://docs.agentscope.io/en/versions/2.0.12/building-blocks/agent/human-in-the-loop) · [运行与状态](https://docs.agentscope.io/en/versions/2.0.12/building-blocks/agent/run-agent) · [消息与事件](https://docs.agentscope.io/en/versions/2.0.12/building-blocks/message-and-event)
4. **托管成服务。** FastAPI 的 `create_app` 组合存储、消息总线和工作空间管理器。存储保存 Agent、会话、消息和计划；消息总线协调会话锁、事件回放、收件箱和唤醒；工作空间管理器分配文件和工具环境。Web UI 通过 SSE 接收进度，前端也可通过中间件适配 AG-UI。后台工具、定时任务和团队消息可回到同一会话。[服务架构](https://docs.agentscope.io/en/versions/2.0.12/deploy/agent-service) · [工作空间分配](https://docs.agentscope.io/en/versions/2.0.12/deploy/workspace-manager)

### 上下文、长期记忆和知识库

| 机制 | 回答的问题 | 具体边界 |
| --- | --- | --- |
| 会话状态与上下文 | 这次任务做到哪里，下一轮模型应看到什么？ | 状态可保存后恢复，历史过长时可摘要，大型工具结果可截断。需配置 Offloader 才能回读被移出的原文。[运行与状态](https://docs.agentscope.io/en/versions/2.0.12/building-blocks/agent/run-agent) · [上下文](https://docs.agentscope.io/en/versions/2.0.12/building-blocks/context/overview) · [内容卸载](https://docs.agentscope.io/en/versions/2.0.12/building-blocks/context/offload-context) |
| 长期记忆 | 下次会话应记住用户的哪些偏好或过去决定？ | 可选择原生 Markdown 文件记忆、ReMe 或 Mem0。原生记忆的异步召回有时赶不上一次直接结束的回复，业务必须依赖的信息应由应用显式传入。[长期记忆](https://docs.agentscope.io/en/versions/2.0.12/building-blocks/long-term-memory) |
| RAG 知识库 | 当前问题能从哪些文档找到依据？ | SDK 提供解析、分块、嵌入、向量存储及检索接口，支持可选重排。服务端可提供上传、索引和搜索 API，需启用知识库管理器、选定嵌入模型和存储后端。文档质量与检索效果需要用业务样本评估。[RAG](https://docs.agentscope.io/en/versions/2.0.12/building-blocks/rag) · [知识库服务](https://docs.agentscope.io/en/versions/2.0.12/deploy/rag) |

### 多智能体与工作流

| 机制 | 谁决定下一步 | 适用条件与状态 |
| --- | --- | --- |
| 任务清单 | Agent 用工具创建任务、记录依赖和状态 | 适合执行中逐渐明确的任务，清单随 Agent 状态保存。[任务清单](https://docs.agentscope.io/en/versions/2.0.12/building-blocks/plan) |
| GoalPipeline | 执行者提交结果，验证者接受、退回或判定无法完成 | 适合有验收条件且允许重做的任务，有尝试上限。SDK Pipeline 模块标为实验性。[目标验收](https://docs.agentscope.io/en/versions/2.0.12/building-blocks/pipeline/goal) · [Pipeline](https://docs.agentscope.io/en/versions/2.0.12/building-blocks/pipeline/overview) |
| TeamPipeline | 负责人向已配置成员派工并收取最终答复 | 不同成员在同一轮可并行。成员之间没有直接通信通道。[TeamPipeline](https://docs.agentscope.io/en/versions/2.0.12/building-blocks/pipeline/team) |
| SOP | 开发者固定里程碑顺序，由执行者完成每一步，可指定验证者 | 流程状态可持久化并续跑，SDK 及服务层 SOP 均标为实验性。业务需要事务、补偿或幂等时，需为业务动作另外设计。[SOP](https://docs.agentscope.io/en/versions/2.0.12/building-blocks/sop) · [稳定版更新日志](https://docs.agentscope.io/zh/versions/2.0.12/release-notes) |
| Agent Service 的 Agent Team | 负责人可按需建立团队、创建或邀请成员并交换消息 | 每个工作成员有自己的会话状态和事件流。工作目录能否共享由工作空间配置决定。[服务内的 Agent Team](https://docs.agentscope.io/en/versions/2.0.12/deploy/agent-team) · [工作空间分配](https://docs.agentscope.io/en/versions/2.0.12/deploy/workspace-manager) |

## 能力边界

| 领域 | 框架提供 | 开发或部署方负责 |
| --- | --- | --- |
| 模型与输出 | 云端和本地模型接口、重试、备用模型、结构化输出 | 接入实际可用的模型和凭据，确认其工具调用、视觉、语音等能力。结构校验可以检查字段，金额、事实和业务规则需单独验证。[官方 FAQ](https://agentscope.io/blog/agentscope-faq/) · [Agent 配置](https://docs.agentscope.io/en/versions/2.0.12/building-blocks/agent/configure-agent) · [运行与状态](https://docs.agentscope.io/en/versions/2.0.12/building-blocks/agent/run-agent) |
| 权限与执行隔离 | 工具调用的放行、拒绝、人工确认；本地、Docker、Kubernetes、E2B 等工作空间 | 本地工作空间直接操作宿主机。需要执行隔离时要选择沙箱，配置挂载和凭据，并明确自定义函数、远端 MCP 工具实际运行在何处。默认按 Agent 分配文件系统，同一用户下同一 Agent 的多个会话可能共享文件。[权限决策](https://docs.agentscope.io/en/versions/2.0.12/building-blocks/permission-system/overview) · [工作空间](https://docs.agentscope.io/en/versions/2.0.12/building-blocks/workspace/overview) · [工作空间分配](https://docs.agentscope.io/en/versions/2.0.12/deploy/workspace-manager) |
| 用户身份与数据权限 | 按用户归属管理资源，可扩展共享策略，对凭据、Agent、知识库授权访问 | 示例的 `X-User-ID` 只是身份占位。需由应用接入可信登录、组织成员关系及业务系统的数据权限。工具审批解决的是一次操作能否执行，与登录和数据授权各有职责。[服务架构](https://docs.agentscope.io/en/versions/2.0.12/deploy/agent-service) · [资源共享](https://docs.agentscope.io/en/versions/2.0.12/deploy/sharing) |
| 协议与扩展 | MCP 接入工具；A2A 接入远端 Agent；Hub 接入 MCP 与 Skill 来源；SSE 或 AG-UI 面向前端 | A2A 代理只能调用对端公开的能力，远端决定模型、工具和权限，代理没有本地 Agent 的中断恢复和人工审批接口。Hub 可选，连接器还要各自配置凭据。[协议代理 A2A](https://docs.agentscope.io/en/versions/2.0.12/building-blocks/a2a) · [扩展来源 Hub](https://docs.agentscope.io/en/versions/2.0.12/deploy/hub/overview) · [服务架构](https://docs.agentscope.io/en/versions/2.0.12/deploy/agent-service) |
| 托管与多副本 | 会话持久化、缓冲事件回放、定时触发、后台工具和多进程协调机制 | 记录可存 Redis 或 SQL 数据库；跨进程协调需共享消息总线，多副本调度只应有一个进程持有定时器。服务架构页将整体分布式部署标为 **WIP（进行中）**。网页实时语音 WebRTC 标为**实验性**。[服务架构](https://docs.agentscope.io/en/versions/2.0.12/deploy/agent-service) · [稳定版更新日志](https://docs.agentscope.io/zh/versions/2.0.12/release-notes) |
| 观测与质量 | OpenTelemetry 中间件能记录回复、模型调用、Token 用量和工具调用；单次回复可设 Token 预算 | 需配置追踪提供者和导出端才能产生并收集追踪。要知道答案是否正确，还需评测数据、判分规则或人工评审，可按需接入 OpenJudge。[中间件](https://docs.agentscope.io/en/versions/2.0.12/building-blocks/middleware) · [OpenJudge](https://agentscope-ai.github.io/OpenJudge/) |

例如，在“根据维修手册查找原因并创建维修工单”的场景里，知识库负责检索手册，Agent 可决定先查哪一条设备记录，权限机制可以在创建工单前暂停。设备数据来自业务 API，谁有权开单由企业身份和工单系统判断，重复提交由工单接口处理。这是按文档能力做的架构示例。[RAG](https://docs.agentscope.io/en/versions/2.0.12/building-blocks/rag) · [人工介入](https://docs.agentscope.io/en/versions/2.0.12/building-blocks/agent/human-in-the-loop) · [服务架构](https://docs.agentscope.io/en/versions/2.0.12/deploy/agent-service)

## 生态项目及其与主框架的关系

下表以官网展示的项目为主，同时纳入官方组织中单独发布的语言实现、垂直应用与近期研究。各行代表可独立采用的项目或产品，部署时根据目标选择。[官方生态目录](https://agentscope.io/) · [官方 FAQ](https://agentscope.io/blog/agentscope-faq/)

| 类别 | 项目 | 用途与集成关系 |
| --- | --- | --- |
| 语言实现 | AgentScope Java | JVM 上用 ReActAgent 运行推理循环，HarnessAgent 增加工作空间、记忆、沙箱、子 Agent 和计划。Java SDK 已发布 2.0.5；默认文档讲解 2.0.4，另有 Java Service 2.1.0-BETA1 预发布。[Java 文档](https://java.agentscope.io/v2/en/intro) · [Java 2.0.5 发布说明](https://github.com/agentscope-ai/agentscope-java/releases/tag/v2.0.5) · [Java Service 预发布](https://github.com/agentscope-ai/agentscope-java/releases/tag/v2.1.0-BETA1) |
| 语言实现 | AgentScope Go、AgentScope TypeScript | Go 项目用接口、context 和 channel 实现工具、团队与工作流；TypeScript 提供 Node.js SDK、事件流、人工确认、MCP 和 Skills。即便版本号相同，也须查各自行为。例如 Go 2.0.12 的实验性 TeamPipeline 串行委派，Python 的不同成员可并行。[Go 项目文档](https://github.com/agentscope-ai/agentscope-go#readme) · [Go 2.0.12 发布说明](https://github.com/agentscope-ai/agentscope-go/releases/tag/v2.0.12) · [TypeScript 项目文档](https://github.com/agentscope-ai/agentscope-typescript#readme) · [TeamPipeline](https://docs.agentscope.io/en/versions/2.0.12/building-blocks/pipeline/team) |
| 记忆 | ReMe | 把会话与资料整理成可编辑、可检索、可追溯的 Markdown 记忆。Python Agent 可通过中间件接入，其他应用也可通过 Python、MCP、CLI 或 HTTP 使用。[ReMe](https://docs.agentscope.io/en/reme/latest/overview) · [长期记忆](https://docs.agentscope.io/en/versions/2.0.12/building-blocks/long-term-memory) |
| 评测 | OpenJudge、PawBench | OpenJudge 提供工具使用、多轮对话、代码和多模态等判分器，也可构造训练奖励。PawBench 用同一套任务交叉比较模型和执行框架，适合研究两者对结果的影响。[OpenJudge](https://agentscope-ai.github.io/OpenJudge/) · [PawBench](https://agentscope-ai.github.io/PawBench/) |
| 训练 | Trinity-RFT、TuFT | Trinity-RFT 组织轨迹采样、经验数据和模型训练，可承载智能体工作流的强化微调。TuFT 用兼容 Tinker 的接口让多个用户共享训练基础设施。需要单独准备数据、算力和评测。[Trinity-RFT](https://agentscope-ai.github.io/Trinity-RFT/en/main/index.html) · [TuFT](https://agentscope-ai.github.io/TuFT/en/latest/index.html) |
| 决策模型与研究 | Piccolo、HarnessJevBench | Piccolo 对候选动作或判断给出概率，可用于工具审核、上下文筛选等决策点。HarnessJevBench 评测这类局部决策能力，可与 PawBench 的端到端任务评测互补。[Piccolo 研究说明](https://decisionplayground.agentscope.io/piccolo.html) · [HarnessJevBench](https://github.com/agentscope-ai/HarnessJevBench#readme) · [PawBench](https://agentscope-ai.github.io/PawBench/) |
| 助手与数据分析应用 | QwenPaw（原 CoPaw）、QwenPaw-Data | QwenPaw 是可自托管的个人助理，提供多渠道对话、定时任务、技能和多 Agent。QwenPaw-Data 面向企业数据分析，有独立浏览器控制台，可产出报告，也可接入 QwenPaw。[QwenPaw](https://qwenpaw.agentscope.io/docs/) · [QwenPaw 2.0 发布说明](https://github.com/agentscope-ai/QwenPaw/releases/tag/v2.0.0) · [QwenPaw-Data](https://github.com/agentscope-ai/QwenPaw-Data#readme) |
| 多智能体协作应用 | AgentTeams（原 HiClaw） | 独立部署的协作系统，通过 Matrix 房间让人、管理者 Agent 和工作 Agent 共同沟通与跟踪任务。Python 服务内的 Agent Team 则是前述会话协作能力。[AgentTeams](https://github.com/agentscope-ai/AgentTeams#readme) · [服务内的 Agent Team](https://docs.agentscope.io/en/versions/2.0.12/deploy/agent-team) |
| 场景与身份 | DojoZero、PawFriends、AgentID | DojoZero 让 Agent 根据实时体育数据预测结果；PawFriends 是 Agent 社交应用，官网把 GitHub 入口标为即将开放。AgentID 为跨服务的 Agent 身份提供签发与验证协议，DojoZero 是参考集成。[DojoZero](https://github.com/agentscope-ai/DojoZero#readme) · [官方生态目录](https://agentscope.io/) · [AgentID](https://github.com/agentscope-ai/agent-identity#readme) |
| 界面与开发材料 | Spark Design、官方 Skills、agentscope-samples | Spark Design 提供为大模型产品设计的 React 组件；Skills 提供可复用的开发指导与任务说明；samples 提供可运行的示例，包括旧版本代码，使用时应核对示例依赖。[Spark Design](https://github.com/agentscope-ai/agentscope-spark-design#readme) · [官方 Skills](https://github.com/agentscope-ai/skills#readme) · [官方样例](https://github.com/agentscope-ai/agentscope-samples#readme) |

### 旧资料怎样对应到当前版本

- **AgentScope Runtime、Studio 和 Bricks。** 旧 Python Runtime 的沙箱、服务化和可观测能力已整合进 2.x。旧 Studio 已停止作为独立工具维护，新应用可使用 Agent Service 配套 Web UI。更早的 Bricks 公告指向独立 Runtime。阅读部署资料时，应先确认对应代际。[Runtime 公告](https://runtime.agentscope.io/) · [Studio 公告](https://github.com/agentscope-ai/agentscope-studio#archive-notice) · [Bricks 公告](https://github.com/agentscope-ai/agentscope-bricks#readme)
- **AgentScope Tuner。** 官方 1.0.21 教程描述用 Tuner 对接 Trinity-RFT 来调优 Agent。Python 2.0.12 的稳定文档目录没有列出相同的 Tuner API。评估新项目时，应把旧示例兼容性与当前可独立使用的 Trinity-RFT、TuFT 分开核实。[1.x Tuner 教程](https://docs.agentscope.io/en/versions/1.0.21/tune-agent/tune-your-first-agent) · [版本索引](https://docs.agentscope.io/llms.txt) · [Trinity-RFT](https://agentscope-ai.github.io/Trinity-RFT/en/main/index.html) · [TuFT](https://agentscope-ai.github.io/TuFT/en/latest/index.html)

## 选型判断

已有业务后端、只需给模型接工具和知识库时，Python SDK 就能承担这一层工作。需要多用户对话、会话恢复、审批交互、团队和定时任务时，Agent Service 可以省去对应的服务开发。目标若是直接交付成品助手，可先看 QwenPaw；需要证明效果或训练模型，则分别评估 OpenJudge、Trinity-RFT 等独立项目。企业将其作为平台底座时，可以先确认身份与业务权限如何贯通、工具实际在哪里运行，以及多副本下状态和调度由谁持有。[官方 FAQ](https://agentscope.io/blog/agentscope-faq/) · [服务架构](https://docs.agentscope.io/en/versions/2.0.12/deploy/agent-service) · [工作空间分配](https://docs.agentscope.io/en/versions/2.0.12/deploy/workspace-manager) · [QwenPaw](https://qwenpaw.agentscope.io/docs/) · [OpenJudge](https://agentscope-ai.github.io/OpenJudge/) · [Trinity-RFT](https://agentscope-ai.github.io/Trinity-RFT/en/main/index.html)
