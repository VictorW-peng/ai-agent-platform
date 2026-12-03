# LangChain 开发框架与生态调研

2026 年 12 月 1 日 · 根据 LangChain 官方在线文档、API 参考及 Python、JavaScript/TypeScript 更新日志整理。下文用 Python 标识符解释运行机制，在两种语言存在差异时单独注明。[官方文档首页](https://docs.langchain.com/) · [Python 更新日志](https://docs.langchain.com/oss/python/releases/changelog) · [TypeScript 更新日志](https://docs.langchain.com/oss/javascript/releases/changelog)

## 1. LangChain 用来解决什么问题

LangChain 面向需要把大模型接入实际软件的开发者。模型能根据输入生成回答或提出工具调用，应用还需要决定给模型哪些资料和工具、怎样执行调用、何时停止，以及哪些动作要交给人。LangChain 把这些工作组织成可配置的 Agent 执行循环（官方称为 *harness*）。Python 的入口是 `create_agent`，TypeScript 的入口是 `createAgent`。只需要一次分类、抽取或生成的应用也可以直接调用模型接口。[LangChain 概览](https://docs.langchain.com/oss/python/langchain/overview) · [TypeScript 概览](https://docs.langchain.com/oss/javascript/langchain/overview) · [模型接口](https://docs.langchain.com/oss/python/langchain/models) · [Agent 执行循环](https://docs.langchain.com/oss/python/langchain/agents)

| 组件 | 它负责什么 | 什么时候直接用 |
|---|---|---|
| LangChain | 用模型、消息、工具、提示词和中间件组合 Agent。 | 做一个能查询业务系统、根据结果决定下一步的助手。[LangChain 概览](https://docs.langchain.com/oss/python/langchain/overview) |
| LangGraph | 执行有状态的图，让普通代码和模型决策共存，支持并行、持久化、暂停、恢复和流式输出。 | 流程有明确分支、必须经过的审批或需要跨进程恢复的长任务。[LangGraph 概览](https://docs.langchain.com/oss/python/langgraph/overview) |
| Deep Agents SDK | 在 LangChain Agent 上组合虚拟文件系统、上下文压缩、子代理，以及可配置的任务规划、技能和记忆。 | 长任务会积累大量中间材料，或者能把部分工作独立委派。[Deep Agents SDK](https://docs.langchain.com/oss/python/deepagents/overview) |
| LangSmith | 对 Agent 做追踪、评估、调试、部署与治理，也可接入其他框架。 | 团队需要定位线上失败、比较版本，或希望把运行基础设施交给平台。[官方文档首页](https://docs.langchain.com/) · [Agent 部署方式](https://docs.langchain.com/langsmith/deploy-overview) |

**依赖方向**是 Deep Agents SDK 使用 LangChain 的 Agent，LangChain Agent 运行在 LangGraph 上。业务可以从任意一层进入。LangSmith 横跨开发和生产环节，开源 SDK 也可在自己的进程或容器里运行。[框架、运行时与 Harness](https://docs.langchain.com/oss/python/concepts/products) · [运行上下文](https://docs.langchain.com/oss/python/langchain/runtime) · [Deep Agents SDK](https://docs.langchain.com/oss/python/deepagents/overview)

## 2. 一次请求在框架里怎样执行

以下用一个“查询并按需创建工单”的助手举例。图中工具是应用提供的函数，也可以接到远程服务。[Agent 执行循环](https://docs.langchain.com/oss/python/langchain/agents) · [工具](https://docs.langchain.com/oss/python/langchain/tools) · [运行上下文](https://docs.langchain.com/oss/python/langchain/runtime)

```mermaid
flowchart LR
    A["用户请求和本次身份上下文"] --> B["LangChain Agent"]
    B --> C["模型读取消息与可用工具"]
    C -->|请求工具| D["工具调用中间件"]
    D -->|符合审批条件| H["暂停，等待人工决定"]
    H -->|批准或修改后执行| T["工具访问业务系统"]
    H -->|拒绝| R["跳过本次工具，把反馈交给模型"]
    R --> C
    D -->|允许执行| T
    T -->|结果写回消息| C
    C -->|给出最终回答| E["文本或结构化结果"]
```

1. **准备上下文。** 消息承载角色、文本、多模态内容块和元数据。应用可以另传 `Runtime.context`，把可信用户身份、数据库连接等注入工具与中间件。这样，查询谁的工单可以由服务端身份决定，无需让模型填写用户 ID。[消息与内容块](https://docs.langchain.com/oss/python/langchain/messages) · [运行上下文](https://docs.langchain.com/oss/python/langchain/runtime) · [资源级访问控制](https://docs.langchain.com/langsmith/resource-auth)
2. **模型决策，工具执行。** 模型看到工具名称、说明和参数结构，提出要调用哪个工具及其参数。Agent 执行获准的工具，把结果放回消息，模型再决定继续还是作答。应用可以在中间件里筛选工具、调整提示词、设置调用上限、重试或提前结束。[Agent 执行循环](https://docs.langchain.com/oss/python/langchain/agents) · [工具](https://docs.langchain.com/oss/python/langchain/tools) · [中间件](https://docs.langchain.com/oss/python/langchain/middleware/overview)
3. **暂停并恢复。** 例如查询工单可自动执行，创建工单时按策略暂停。人工可以批准、修改或拒绝；面向提问的工具还可允许直接答复。LangGraph 保存线程状态，客户端用同一线程恢复。审批界面、谁有权审批、对哪张工单有写权限，仍要与业务身份系统对接。[人工决策](https://docs.langchain.com/oss/python/langchain/human-in-the-loop) · [中断与重放规则](https://docs.langchain.com/oss/python/langgraph/interrupts) · [身份与授权](https://docs.langchain.com/langsmith/auth)
4. **返回与展示。** 前端可以流式接收消息、工具调用和状态更新。若下游需要机器可读结果，Agent 可按 schema 返回经过校验的对象。它支持提供方原生结构化输出，也支持借助工具调用表达结构，取决于模型能力。例如工单返回值符合字段类型后，仍要向工单服务确认编号是否真实存在。[事件流](https://docs.langchain.com/oss/python/langchain/event-streaming) · [结构化输出](https://docs.langchain.com/oss/python/langchain/structured-output) · [模型接口](https://docs.langchain.com/oss/python/langchain/models)

**包的分工。** `langchain-core` 提供消息、工具和 `Runnable` 等公共抽象；`langchain` 提供构建 Agent 的高层接口；`langchain-openai` 等提供方包接入具体服务。`Runnable` 仍能把普通处理步骤串行、并行组合。Python v1 已将旧式 chains、部分旧 retrievers、索引辅助代码和 Hub 等迁到 `langchain-classic`；较早教程里的导入路径应结合迁移指南理解。[v1 迁移指南](https://docs.langchain.com/oss/python/migrate/langchain-v1) · [Runnable API](https://reference.langchain.com/python/langchain-core/runnables/base/Runnable) · [集成目录](https://docs.langchain.com/oss/python/integrations/providers/overview)

**模型能力边界。** LangChain 统一的是调用接口。模型推理由接入的服务负责，可以是云端 API，也可以是本地 Ollama。所选模型是否支持工具调用、原生结构化输出或特定多模态输入，仍要查该集成和模型的能力表。切换提供方后，这些能力以及在真实任务上的准确率都要重新验证。[模型接口](https://docs.langchain.com/oss/python/langchain/models) · [本地 Ollama 集成](https://docs.langchain.com/oss/python/integrations/chat/ollama)

**近期变化。** 2026 年 11 月 11 日的官方更新记录了 Python `langchain` 1.5 和 TypeScript 对应的 Decisions API 与决策型中间件。前者让分类器返回带类型的判断，后者可按判断选择模型或筛查工具调用。决策型中间件仍标为 Beta，分类器的概率判断与业务系统的硬性授权规则各有作用。两个语言生态的包名、版本号须分别核对。[Python 更新日志](https://docs.langchain.com/oss/python/releases/changelog) · [TypeScript 更新日志](https://docs.langchain.com/oss/javascript/releases/changelog) · [身份与授权](https://docs.langchain.com/langsmith/auth)

## 3. LangGraph 如何控制流程、状态和恢复

**工作流与 Agent 可以放在同一张图中。** 在 Graph API 中，State 定义共享数据，Node 是读取状态、执行工作并返回更新的函数，Edge 决定下一步，可固定也可带条件。例如“读取工单 → 判断类别 → 人工确认 → 提交”可以由代码固定，只有判断类别的节点调用模型。Graph API 可以动态派发并行任务，也可在更新状态时指定下一节点。有既有函数或其他框架代码时，Functional API 用 `@entrypoint` 和 `@task` 接入持久化、中断和流式能力。[Workflow 与 Agent](https://docs.langchain.com/oss/python/langgraph/workflows-agents) · [Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [Functional API](https://docs.langchain.com/oss/python/langgraph/functional-api)

**并行计算按步推进。** 底层 Pregel 运行时先选出本步需要执行的节点，并行运行，再统一应用状态更新。同一步中的节点在下一步才看到彼此的写入。多个分支都要更新同一字段时，需要在状态定义中指定合并方式，例如把各分支的检索结果累加。[Pregel 运行时](https://docs.langchain.com/oss/python/langgraph/pregel) · [Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api)

| 应用要保留什么 | 对应机制 | 实际范围 |
|---|---|---|
| 当前线程的消息、任务进度、待审批动作 | Checkpointer | 以 `thread_id` 组织每一步的状态快照，用于继续对话、故障恢复和回看历史。跨进程恢复需要持久后端。[Checkpointers](https://docs.langchain.com/oss/python/langgraph/checkpointers) · [中断与重放规则](https://docs.langchain.com/oss/python/langgraph/interrupts) |
| 用户偏好、跨会话事实、共享资料 | Store | 按 namespace 和 key 保存，可以跨线程读取。生产可用数据库后端；应用决定写入哪些事实以及谁能读取。[跨线程 Store](https://docs.langchain.com/oss/python/langgraph/stores) · [资源级访问控制](https://docs.langchain.com/langsmith/resource-auth) |
| 当前调用的身份、连接、依赖 | Runtime context | 程序在发起调用时传入，供工具和中间件使用。需要长期保留的信息应另行写入合适的存储。[运行上下文](https://docs.langchain.com/oss/python/langchain/runtime) · [持久化](https://docs.langchain.com/oss/python/langgraph/persistence) |

**恢复的边界是外部副作用。** 人工中断恢复时，LangGraph 会从触发中断的节点开头重新执行。假如工单系统已成功创建记录，而进程在保存完成状态之前退出，重试可能再次创建。应把写操作放到批准之后，并让工单接口按业务请求号去重或支持幂等。检查点保存的是图状态，工单数据库的提交语义由工单系统决定。[中断与重放规则](https://docs.langchain.com/oss/python/langgraph/interrupts) · [Checkpointers](https://docs.langchain.com/oss/python/langgraph/checkpointers)

## 4. 知识检索、工具与多代理怎样组合

| 需求 | 可选实现 | 决定效果的条件 |
|---|---|---|
| 文档或知识库问答 | 新建索引时可用加载器读取资料，切块后用 embedding 编码，写入向量库，再由 retriever 召回。已有 SQL、CRM 或搜索服务也可直接查询，或作为工具提供给 Agent。 | 数据新鲜度、可见权限、切块、过滤和排序影响送入模型的证据。可分别测召回质量与回答质量。[RAG 架构](https://docs.langchain.com/oss/python/deepagents/retrieval) · [语义检索教程](https://docs.langchain.com/oss/python/langchain/knowledge-base) · [检索质量](https://docs.langchain.com/oss/python/langchain/retrieval-optimization) |
| 控制何时检索 | 两步式 RAG 固定先检索再生成；Agentic RAG 由模型决定是否检索、查什么以及是否再查；混合式可增加查询校验、结果校验和重查。 | 两步式容易界定模型调用次数，适合固定知识源。多源调查能受益于动态检索，但调用次数和时延会随任务变化。[RAG 架构](https://docs.langchain.com/oss/python/deepagents/retrieval) |
| 对接业务工具或 MCP | 自定义工具可包装本地函数和 HTTP 服务。MCPAdapter 能发现远端 MCP 工具并转换为 Agent 可调用的工具。 | Python 的 `langchain.mcp` 随 `langchain[mcp]>=1.4.0` 提供，文档标为 Beta；TypeScript 当前指南要求 `@langchain/mcp-adapters` 2.0 或更高版本。服务端授权与工具实际行为仍由服务端实现。[工具](https://docs.langchain.com/oss/python/langchain/tools) · [Python MCP](https://docs.langchain.com/oss/python/langchain/mcp) · [TypeScript MCP](https://docs.langchain.com/oss/javascript/langchain/mcp) |
| 专业能力拆分 | 子代理可独立处理受委派任务并返回结果；handoff 根据状态移交控制；router 将输入分派给一个或多个专业组件；skill 让同一 Agent 按需读取专门指令。 | 先判断要解决的是上下文过长、需要并行工作，还是需要切换负责人。只增加领域知识时，skill 就能保留单一执行循环。[多代理模式](https://docs.langchain.com/oss/python/langchain/multi-agent) · [子代理](https://docs.langchain.com/oss/python/deepagents/subagents) · [Skills](https://docs.langchain.com/oss/python/deepagents/skills) |

**Deep Agents 的文件系统和记忆。** 默认 StateBackend 把文件存在图状态中，使用检查点后可在同一线程的多轮交互间保留。要跨会话共享资料，可用 StoreBackend；要访问宿主文件，可用 FilesystemBackend；还可以把不同目录路由到不同后端。大型工具结果可移出模型上下文，子代理只把结果交回主代理，减少长任务中需要反复传给模型的内容。记忆更新写入的是外部文件或存储。[Deep Agents SDK](https://docs.langchain.com/oss/python/deepagents/overview) · [文件后端](https://docs.langchain.com/oss/python/deepagents/backends) · [Deep Agents 记忆](https://docs.langchain.com/oss/python/deepagents/memory) · [子代理](https://docs.langchain.com/oss/python/deepagents/subagents)

**执行隔离另有边界。** 文件接口可以连接虚拟状态、本地磁盘或远程沙箱。Deep Agents 的声明式路径权限覆盖内置文件工具；自定义工具、MCP 工具和沙箱命令需要各自的权限或隔离机制。需要让模型执行代码时，执行所在的后端、进程凭据及网络权限决定实际可访问的资源。LangSmith Sandboxes 提供隔离的执行环境，开源 SDK 也可以选其他沙箱后端。[文件后端](https://docs.langchain.com/oss/python/deepagents/backends) · [文件权限的适用范围](https://docs.langchain.com/oss/python/deepagents/permissions) · [Sandboxes](https://docs.langchain.com/langsmith/sandboxes) · [生产配置](https://docs.langchain.com/oss/python/deepagents/going-to-production)

## 5. LangSmith 及其他生态组件

| 工程环节 | 组件与作用 |
|---|---|
| 观察线上执行 | **Observability** 把一次模型调用、工具调用或检索记为 run，一次请求的嵌套调用形成 trace，多轮 trace 可按 thread 组织。可检查“检索没找到”还是“模型读到资料仍选错工具”。**Insights** 分析使用模式和趋势。[可观测性概念](https://docs.langchain.com/langsmith/observability-concepts) · [Insights](https://docs.langchain.com/langsmith/insights) |
| 评估与改进 | **Evaluation** 用数据集和离线实验比较模型、提示词或工具版本，也能对线上交互评分。可以评最终答案、单步工具选择和完整轨迹。**OpenEvals / AgentEvals** 提供开源评估器。**Engine** 从生产追踪归纳反复出现的问题，生成评估样例，并可向已连接的代码仓库提出修复。业务团队仍需定义样例、评分标准和验收阈值。[评估方式](https://docs.langchain.com/langsmith/evaluation-types) · [Agent 评估对象](https://docs.langchain.com/langsmith/evaluation-approaches) · [OpenEvals](https://docs.langchain.com/langsmith/openevals) · [AgentEvals](https://docs.langchain.com/oss/python/langchain/test/evals) · [Engine](https://docs.langchain.com/langsmith/engine) |
| 开发、调试与无代码 | **Studio** 是可连接本地或远程 Agent Server 兼容服务的可视化 IDE，可检查状态并调试执行。**LangSmith Fleet** 面向通过模板、连接器和调度构建无代码 Agent 的用户。Studio 也能通过自然语言创建与 Fleet 同类的 Agent。[Studio](https://docs.langchain.com/langsmith/studio) · [Fleet](https://docs.langchain.com/langsmith/fleet) · [Studio 无代码构建](https://docs.langchain.com/langsmith/build-an-agent) |
| 提供运行服务 | **Agent Server** 提供 assistants（配置实例）、threads（有状态会话）、runs（一次执行）和 crons（定时触发）的 API，以及持久化、后台队列、流式输出和人工中断。**LangGraph CLI** 用于本地运行、构建这类服务。其他框架可通过适配接入。[Agent Server](https://docs.langchain.com/langsmith/agent-server) · [LangGraph CLI](https://docs.langchain.com/langsmith/cli) · [Agent 部署方式](https://docs.langchain.com/langsmith/deploy-overview) |
| 托管长任务与代码执行 | **Managed Deep Agents** 使用同一套 Deep Agents harness，由 LangSmith 运行 Agent Server、沙箱和调度。项目定义指令、模型、工具和 skills。当前官方将其标为 Cloud 和 BYOC 上的 **Beta**；独立的 **LangSmith Sandboxes** 在 Cloud、BYOC 和完整自托管环境已正式可用。[Managed Deep Agents](https://docs.langchain.com/langsmith/python/managed-deep-agents-overview) · [Deep Agents SDK](https://docs.langchain.com/oss/python/deepagents/overview) · [Sandboxes](https://docs.langchain.com/langsmith/sandboxes) |
| 管理资产与变更 | **Agent Registry** 可登记运行在 LangSmith 内外的 Agent，关联追踪、评估和部署。**Prompt & Context Hub** 对提示词、指令、技能与工具配置做版本管理，可按环境晋级，让内容变更拥有独立于代码部署的发布路径。[Agent Registry](https://docs.langchain.com/langsmith/agent-registry) · [Prompt & Context Hub](https://docs.langchain.com/langsmith/prompt-context-hub) |
| 管理模型和工具访问 | **LLM Gateway** 统一管理经它转发的模型请求、提供方凭据、回退、费用及速率策略。**Tool Gateway** 管理经它发往 MCP 服务的调用、身份凭据、阻断与审批。两者当前均为 **Beta**。应用直接调用的本地函数和绕开网关的服务请求，需要在各自入口实施策略。[LLM Gateway](https://docs.langchain.com/langsmith/llm-gateway) · [Tool Gateway](https://docs.langchain.com/langsmith/tool-gateway) |
| 前端与互操作 | **前端 SDK** 可呈现消息、工具进度与审批，支持 React、Vue、Svelte、Angular 等。协议分工也不同：MCP 连接工具，A2A 连接 Agent，ACP 连接编辑器，AG-UI 把运行事件交给用户界面。[前端 SDK](https://docs.langchain.com/oss/python/langchain/frontend/overview) · [协议分工](https://docs.langchain.com/oss/python/deepagents/ag-ui) · [Agent Server](https://docs.langchain.com/langsmith/agent-server) |
| 构建在 SDK 上的应用 | **Deep Agents Code**（`dcode`）是基于 SDK 的开源终端编码 Agent。**OpenWiki** 是基于 Deep Agents 维护 Markdown 知识库的开源 CLI，可为编码 Agent 或个人知识库保存长期上下文。二者展示了开发者能用该栈做出怎样的成品。[Deep Agents Code](https://docs.langchain.com/oss/deepagents/code/overview) · [OpenWiki](https://docs.langchain.com/oss/openwiki/overview) |

**部署要回答两个独立问题。** 一是 LangSmith 的追踪、评估和管理数据放在哪里。官方给出 Cloud、BYOC 和 Self-hosted，后两种面向 Enterprise；BYOC 的控制面在 LangChain 云，数据面在客户云。二是业务 Agent 在哪里执行。可以在自己的进程运行开源 SDK，也能选择托管 Agent Server、Hybrid 或独立运行 Agent Server。独立服务器可省去 LangSmith 控制面，官方部署指南仍要求 PostgreSQL、Redis 和 LangSmith 许可证。仅采用开源 SDK 时，这套服务器基础设施不构成前置条件。[平台托管方式](https://docs.langchain.com/langsmith/platform-setup) · [BYOC 分工](https://docs.langchain.com/langsmith/byoc) · [Agent 部署方式](https://docs.langchain.com/langsmith/deploy-overview) · [Standalone 部署](https://docs.langchain.com/langsmith/deploy-standalone-server) · [Deep Agents SDK](https://docs.langchain.com/oss/python/deepagents/overview)

## 6. 按任务选择起点

以下是根据上述机制得出的工程判断。具体模型质量、时延和成本取决于任务、数据和部署条件，未作实测。

| 典型任务 | 建议的最小起点 | 何时增加组件 |
|---|---|---|
| 分类、字段抽取、格式转换 | 模型接口配结构化输出 | 需要外部事实时加检索，需要动态选择动作时再加 Agent。[模型接口](https://docs.langchain.com/oss/python/langchain/models) · [结构化输出](https://docs.langchain.com/oss/python/langchain/structured-output) |
| 企业制度或产品手册问答 | 已有检索服务 + 两步式 RAG | 跨多个知识源且需决定下一步查什么时，引入 Agentic RAG；用召回样例和问答样例分别验证。[RAG 架构](https://docs.langchain.com/oss/python/deepagents/retrieval) · [检索质量](https://docs.langchain.com/oss/python/langchain/retrieval-optimization) |
| 能查数据和办理业务的助手 | LangChain Agent + 受限业务工具 | 有强制审批、并行分支或跨进程恢复要求时，显式定义 LangGraph 流程并配置持久检查点。[Agent 执行循环](https://docs.langchain.com/oss/python/langchain/agents) · [Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [中断与重放规则](https://docs.langchain.com/oss/python/langgraph/interrupts) |
| 长时间调查、多文件分析、委派研究 | Deep Agents SDK | 自行选择存储与执行隔离；希望托管运行并使用调度、渠道时评估 Managed Deep Agents。[Deep Agents SDK](https://docs.langchain.com/oss/python/deepagents/overview) · [生产配置](https://docs.langchain.com/oss/python/deepagents/going-to-production) · [Managed Deep Agents](https://docs.langchain.com/langsmith/python/managed-deep-agents-overview) |
| 多团队运营已有 Agent | 从 LangSmith 追踪、数据集和版本对比开始 | 需要统一管理模型或 MCP 访问时评估相应 Gateway，需要托管任务时再采用 Agent Server。[可观测性概念](https://docs.langchain.com/langsmith/observability-concepts) · [评估方式](https://docs.langchain.com/langsmith/evaluation-types) · [LLM Gateway](https://docs.langchain.com/langsmith/llm-gateway) · [Tool Gateway](https://docs.langchain.com/langsmith/tool-gateway) · [Agent 部署方式](https://docs.langchain.com/langsmith/deploy-overview) |

以工单场景为例，模型适合判断用户意图和组织答复，LangChain 负责工具调用循环，LangGraph 负责强制审批顺序与恢复，工单系统负责权限、幂等和最终写入，LangSmith 用于还原一次失败经过并比较修复前后的质量。这样可以分别验收模型选对了工具、流程走过了审批，以及工单只创建了一次。[Agent 执行循环](https://docs.langchain.com/oss/python/langchain/agents) · [中断与重放规则](https://docs.langchain.com/oss/python/langgraph/interrupts) · [身份与授权](https://docs.langchain.com/langsmith/auth) · [可观测性概念](https://docs.langchain.com/langsmith/observability-concepts) · [Agent 评估对象](https://docs.langchain.com/langsmith/evaluation-approaches)
