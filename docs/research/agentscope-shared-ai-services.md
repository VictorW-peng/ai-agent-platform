# AgentOS 共享 AI 服务组件选型

**技术评审稿 · 2026-12-02，记忆选型补充于 2026-12-03**　适用于企业内网的 DSH、AgentScope Python 应用和 Linux / Docker Compose。本文细化五层架构中的共享 AI 服务，以及开发公共包、管理面和交付层与它的接口。现场已有能力按团队说明记录，上游能力按定版源码核对，推荐组合仍待内网联调。[AgentOS 总体设计](../agentos-design.md) · [AgentScope Python v2.0.12](https://github.com/agentscope-ai/agentscope/tree/v2.0.12)

<a id="services"></a>

## 一、哪些可以复用，哪些需要建设

**大模型、知识库、数据库和追踪直接复用现网。首期需要建设的部分主要有四项：专用模型服务模板、带员工权限的知识检索适配、Nacos 资源与发布记录的关联、可独立执行的 Agent 评测。** 共享长期记忆另设 OpenViking 试点，用两个业务 Agent 验证隔离和遗忘。业务 Agent 保留自己的循环，DSH 创建的应用和研发接手后的应用使用同一套公共包与服务接口。

| 能力 | 已有基础 | 建议组合与交付边界 |
| --- | --- | --- |
| 大模型推理 | vLLM → LiteLLM，向应用提供 OpenAI 兼容协议 | 应用通过 AgentScope `OpenAIChatModel` 使用网关地址、模型别名和应用凭据。模型服务团队继续维护推理节点。按别名验证流式响应、工具调用和实际用量关联。[AgentScope 模型实现](https://github.com/agentscope-ai/agentscope/blob/v2.0.12/src/agentscope/model/_openai_chat/_model.py) |
| ML / DL / CV 推理 | 暂无专用模型服务 | **首期新增** FastAPI 模型服务模板。可导出且精度达标的模型用 ONNX Runtime，其余按原框架运行；GPU 批处理需求明确后再考虑 Triton。模型独立部署，Agent 取得类型明确的工具接口。 |
| 企业知识检索 | WeKnora、Milvus、Elasticsearch（ES）、PostgreSQL + pgvector | **首选接 WeKnora 检索 API**，沿用该知识库实际配置的索引。公共包统一输入、调用身份和引用格式。AgentScope RAG 为需要自定义检索的备选。 |
| 会话与长期记忆 | 已有 PG，现场称为“pgvector17” | AgentScope SQL 存储接 PG 负责同一会话恢复。多个业务 Agent 共用长期记忆服务时，优先试点 **OpenViking**；单个 Agent 使用本地记忆可选 **ReMe**。企业知识仍从 WeKnora 按权限检索。 |
| MCP、Skill、Prompt 与 Agent 发现 | 团队认可使用 Nacos | 采用 **Nacos 3.3.1** 作为注册中心联调基线。平台保存授权和交付事实，Nacos 提供版本、定义和调用端点，公共包将资源装入 AgentScope。[Nacos 正式发行](https://github.com/alibaba/nacos/releases/tag/3.3.1) |
| 开发预览与任务沙箱 | 沿用已认可方案 | OpenSandbox Docker 后端，开发预览按用户与项目隔离，运行脚本按任务隔离。正式业务应用在 Compose 常驻。 |
| Agent 观测 | 已部署 Langfuse | 复用 AgentScope 的 OpenTelemetry 中间件。关联应用版本、运行 ID、模型和工具，跨服务补齐检索、权限判定、实际模型修订和沙箱调用。 |
| Agent 评测 | 已有 Langfuse、Jenkins 和 Compose 执行环境 | **新增独立 Python 评测执行器**。用 Langfuse 数据集和实验对比完整 Agent，用规则、业务标注和可选的模型裁判评分。Jenkins 只在发布流程需要时消费结果。 |

<a id="specialized-models"></a>

## 二、小模型服务怎么建

**第一个模型应交付为可单独运行、可用样本验证、可独立回退的推理 API。** 同一模型可以给质检助手、报警助手或业务系统使用。身份、版本、用量和轨迹复用平台约定；输入输出沿用任务语义，例如特征列与单位、图像、检测框、置信度。聊天模型供应商接口不适合表达这些数据。

| 现场条件 | 推荐路径 | 何时换方案 |
| --- | --- | --- |
| 一个分类、回归或视觉模型，预期负载尚不清楚 | **FastAPI + ONNX Runtime**。服务启动时加载 `InferenceSession` 与预处理，按 CPU 基线验证。GPU 可选 CUDA 等执行提供程序，记录实际使用的后端。 | 对照训练端输出检查转换误差、不支持的算子与设备回落。线上负载低时沿用单服务即可。[FastAPI 模型加载](https://fastapi.tiangolo.com/advanced/events/) · [ONNX Runtime 推理](https://onnxruntime.ai/docs/api/python/api_summary.html) · [执行提供程序](https://onnxruntime.ai/docs/execution-providers/) |
| scikit-learn 自定义流水线、PyTorch 自定义算子难导出，或已有可信原生推理代码 | **同一 FastAPI 契约 + 原训练框架**。锁定模型、预处理、类别映射及运行时依赖，发布经审核的模型制品。 | 原生与转换后版本在同一组样本上达到约定精度，并有延迟或运维收益，再替换执行后端。[scikit-learn 模型持久化与转换限制](https://scikit-learn.org/stable/model_persistence.html) |
| 多个模型共享 GPU，高并发下排队、批处理或多版本成为实际问题 | **评估 Triton Inference Server**。业务适配层做解码、鉴权和结果翻译，Triton 通过 HTTP/gRPC 执行张量推理，使用模型仓库和版本目录管理服务实例。 | 与原服务在同硬件、同样本、同并发下比较吞吐、显存和 p95。动态批处理适用于无状态模型，需验证等待凑批产生的延迟。[模型仓库](https://docs.nvidia.com/deeplearning/triton-inference-server/user-guide/docs/user_guide/model_repository.html) · [推理协议](https://docs.nvidia.com/deeplearning/triton-inference-server/user-guide/docs/protocol/README.html) · [批处理策略](https://docs.nvidia.com/deeplearning/triton-inference-server/user-guide/docs/user_guide/batcher.html) |

### 一个请求怎么走

首期只建推理服务和模型清单。算法团队维护权重、预后处理、标注样本和精度基线，平台团队维护容器模板、受控路由、运行监测与回退。研究训练、实验调参和权重生产可沿用算法团队已有流程。新增服务可从 FastAPI、ONNX Runtime 的开源实现起步，Triton 的开源服务端用于后续按实测负载比较。[FastAPI](https://github.com/fastapi/fastapi) · [ONNX Runtime](https://onnxruntime.ai/docs/) · [Triton Inference Server](https://github.com/triton-inference-server/server)

`质检 Agent → 有类型的 detect_defects 工具 → 获准的模型路由 → 缺陷检测服务 → 结构化结果 + 轨迹`。业务规则已确定必须检测时，也可在 Agent 代码中直接调用公共客户端。多个 Agent 共用同一业务工具时可再封装为 MCP。优先验证已有 LiteLLM 的通用 HTTP 透传能否满足鉴权、文件引用、超时和计量；如现网版本不满足，再为专用推理配置一个受控的内网 HTTP 入口，两者沿用同一模型目录与授权。大模型继续使用现有 OpenAI 协议。[LiteLLM 自定义端点透传](https://docs.litellm.ai/docs/proxy/pass_through)

| 平台约定 | 质检模型的具体做法 |
| --- | --- |
| 请求与响应 | 示例接口 `POST /model-services/defect-detector/v1/predict`，传已授权的 `artifact_id` 和请求 ID。服务解析原图，回传原图尺寸、像素坐标系、框、标签、置信度、实际模型修订及预处理版本。空框表示检测成功且未发现缺陷。无权限、图片损坏、超时和推理失败分别返回可识别的错误。模型团队声明支持的文件类型、大小和图像尺度。 |
| 版本与交付 | 模型负责人提交权重来源、输入规范、预后处理、类别表、样本和黄金输出。GitLab 维护服务代码，通过现有交付流程把镜像与固定模型制品部署到指定 CPU/GPU 主机的 Compose 项目。API 主版本表示契约，模型修订表示实际权重与流水线。管理面绑定可用版本并记录调用方，发布模型与发布 Agent 可分别进行。 |
| 运行与容量 | 进程启动时加载并预热，模型可用后才返回就绪。先实测单实例，再配进程数、线程数、CPU/显存、并发上限和请求超时；多 worker 要分别预算模型内存。按请求数、图片数、推理耗时和失败原因计量。GPU 服务另测设备回落、排队及与现有 vLLM 争用时的表现。 |
| 验收与回退 | 固定同一批真实标注样本，对比训练端与服务端的结果。分类看每类召回和误判，检测看框、mAP 与关键缺陷漏检，回归看 MAE 和业务容差。再比较冷启动、稳态 p95、吞吐与峰值内存。在测试环境切换候选修订，核对同一 Agent 能回退到旧修订并从轨迹辨别两次结果。 |

**首个试点建议选已具备权重、样本和负责人的模型。** 缺陷检测用于说明接口；若现场先有表格分类或时间序列模型，按同一模板更换任务契约即可。先取得实际 CPU/GPU 型号、模型格式、峰值并发、业务延迟与误判代价，再决定是否投入专用 GPU 服务。

<a id="knowledge-storage"></a>

## 三、WeKnora、现有数据库与记忆

### WeKnora 提供检索，AgentScope 生成最终回答

推荐将 `search_manuals` 做成公共包中的受控工具。**业务 Agent 传查询意图，适配层从可信请求上下文取得员工身份，计算“应用获准范围 ∩ 员工当前权限”，调用 WeKnora，返回允许引用的片段。** AgentScope 继续处理追问、设备工具调用和回答生成。以 WeKnora **v0.9.1** 为核查基线，内网版本以实际部署为准。[WeKnora 定版源码](https://github.com/Tencent/WeKnora/tree/v0.9.1) · [检索 API 与请求示例](https://github.com/Tencent/WeKnora/blob/v0.9.1/website-docs/04-api/02-api-chat.md)

| 接入方式 | 适用条件与需要补的工作 |
| --- | --- |
| **首选 REST 检索** | 使用 `POST /api/v1/knowledge-search`，带查询、获准范围，按需设置召回条数和重排。应用服务身份尽量只授予 `retrieve` 及获准知识库。对只可查部分文件的员工，由可信侧计算 `knowledge_ids`，只传这些文件 ID；授权集合为空直接返回空。该接口把 `knowledge_base_ids` 与 `knowledge_ids` 取并集，同时传入整库会扩大检索范围。[请求语义](https://github.com/Tencent/WeKnora/blob/v0.9.1/website-docs/04-api/02-api-chat.md) · [API Key 与空间权限](https://github.com/Tencent/WeKnora/blob/v0.9.1/website-docs/04-api/01-api-overview.md) |
| **已有按范围授权的 MCP 端点可复用** | AgentScope v2 的 `MCPClient`、`HttpMCPConfig` 和 `Toolkit` 可装配远程工具。WeKnora MCP 使用端点令牌和配置的库/工具范围；`search_knowledge` 省略文档范围时搜索端点获准的库，`read_document` 还可单独读取原文。若员工权限比端点范围更细，应使用可信检索适配完成收窄，再向应用暴露工具。PoC 用两个权限不同的员工查同一文档验证。[WeKnora 的 MCP 接入](https://github.com/Tencent/WeKnora/blob/v0.9.1/website-docs/03-features/08-mcp.md) · [AgentScope MCP 客户端](https://github.com/agentscope-ai/agentscope/blob/v2.0.12/src/agentscope/mcp/_mcp_client.py) |
| **引用与更新** | 检索适配返回文档 ID、标题、片段 ID、正文和可用的来源定位。页码、幻灯片页、表格行取自解析生成的 `source_locators`，缺失时只展示确有的定位。需要按历史规程复核时，在获准存储中关联来源修订和引用快照，打开原文时重新授权。删除文档返回任务 ID，验收分别检查撤权立即生效、后台索引删除完成、旧引用访问行为。[检索结果](https://github.com/Tencent/WeKnora/blob/v0.9.1/internal/types/search.go) · [来源定位](https://github.com/Tencent/WeKnora/blob/v0.9.1/internal/types/source_locator.go) · [文档与异步任务](https://github.com/Tencent/WeKnora/blob/v0.9.1/website-docs/04-api/02-api-knowledge.md) |

### Milvus、ES 和 PG 如何分工

1. **先查现有知识库使用哪个检索引擎。** WeKnora v0.9.1 有 Milvus、Elasticsearch 7/8 和 PostgreSQL 检索实现。Milvus 有稠密向量和 BM25 路径。PG 混合检索的关键词分支使用 ParadeDB `pg_search`，已有 pgvector 只证明具备向量能力。首期复用已有知识库和索引配置，业务 Agent 只依赖检索契约。更换检索引擎或嵌入模型时，另建索引，用同一批有权限的样例比较命中率、排序与引用，再切换。[WeKnora 检索后端](https://github.com/Tencent/WeKnora/tree/v0.9.1/internal/application/repository/retriever) · [PG 检索实现](https://github.com/Tencent/WeKnora/blob/v0.9.1/internal/application/repository/retriever/postgres/repository.go) · [Milvus 实现](https://github.com/Tencent/WeKnora/blob/v0.9.1/internal/application/repository/retriever/milvus/repository.go)
2. **已有 PG 可承担结构化状态。** 将“pgvector17”按“PostgreSQL 17 环境，装有 pgvector 扩展”暂作理解。联调时分别用 `SHOW server_version` 和 `SELECT extversion FROM pg_extension WHERE extname='vector'` 核实引擎和目标库扩展版本。AgentScope 会话可用 `AsyncSQLAlchemyStorage` 与异步 PG 驱动保存和恢复，普通会话表无须向量索引。管理面发布记录、业务会话、Nacos 元数据各用独立库或受限账号。[AgentScope SQL 存储](https://github.com/agentscope-ai/agentscope/blob/v2.0.12/src/agentscope/app/storage/_sql/_storage.py) · [pgvector 项目](https://github.com/pgvector/pgvector)
3. **跨会话记忆独立选型。** 已确认的偏好、可复用的任务经验可进入长期记忆，正式规程从 WeKnora 获取。业务团队决定哪些内容值得保存，平台负责读写范围、保留和删除。共享服务的选型与验收见下节。
4. **保留 AgentScope RAG 的切换点。** 只有 WeKnora 接口缺少必要的范围控制或检索算法、且适配层无法补足时，再为该类知识另建检索实现。对上层保留相同的权限、检索和引用契约，单独核对目标向量库适配和删除行为。现有 Milvus、ES 或 PG 的接入能力应分别以所选实现为准，首期无需增加向量数据库。[AgentScope RAG 示例](https://github.com/agentscope-ai/agentscope/tree/v2.0.12/examples/rag) · [AgentScope 自带向量适配](https://github.com/agentscope-ai/agentscope/blob/v2.0.12/src/agentscope/rag/_vdb/__init__.py)

<a id="shared-memory"></a>

### 共享记忆服务首选试点 OpenViking

前一版从“如何给一个 AgentScope 应用加长期记忆”出发，采用了官方 ReMe 中间件。对于 L4 要提供给多个独立业务 Agent 的共享服务，OpenViking 更直接：它提供可自托管的 HTTP 服务、按身份组织的记忆空间、会话抽取和范围检索。以下核对主服务 **v0.5.7**，于 2026-12-01 发布，开源服务端采用 AGPLv3。[OpenViking 发行版](https://github.com/volcengine/OpenViking/releases/tag/v0.5.7) · [开源服务端与部署方式](https://github.com/volcengine/OpenViking/blob/v0.5.7/README.md)

| 使用场景 | 优先选择 | 理由 |
| --- | --- | --- |
| 员工重新打开同一个对话，希望从上一步继续 | AgentScope + 现有 PG | 保存原会话消息及执行状态，应用重启后恢复；保留独立、可验证的恢复路径。[AgentScope SQL 存储](https://github.com/agentscope-ai/agentscope/blob/v2.0.12/src/agentscope/app/storage/_sql/_storage.py) |
| 一个应用希望在新对话中记住偏好或任务经验，交付与数据均由该团队管理 | ReMe | AgentScope v2.0.12 提供进程内中间件和工作区示例，接入成本低。ReMe 本身也能单独运行 HTTP 服务；若用于全公司，仍需验证多应用身份映射、隔离和回收。[AgentScope 定版示例](https://github.com/agentscope-ai/agentscope/blob/v2.0.12/examples/long_term_memory/reme/README.md) · [ReMe HTTP 模式](https://github.com/agentscope-ai/ReMe/blob/v0.4.2.3/docs/en/quick_start.md) |
| 多个独立应用统一调用记忆，需要按员工、应用授权、纠正和遗忘 | OpenViking 共享服务 | 可让多个应用共用一套服务和模型，按身份与范围读写。平台维护一个 AgentScope 公共包适配 HTTP/SDK。上游另有 DSH 插件，可单独评估开发会话的个人记忆。[租户与检索隔离](https://github.com/volcengine/OpenViking/blob/v0.5.7/docs/en/concepts/11-multi-tenant.md) · [DSH 插件](https://github.com/volcengine/OpenViking/blob/v0.5.7/docs/en/agent-integrations/17-dsh.md) |

**一次读写怎么走。** 员工在报警助手里确认“以后先给我看规程条款号”。写入时，业务应用提交这条获准保存的事实及来源运行 ID，公共包选择目标身份与记忆范围，将最小必要内容写入 OpenViking 的会话并提交抽取。产生归档时，服务返回 `accepted` 和 `task_id`，平台跟踪后台任务直至完成。下一次新对话按同一授权范围检索，将相关偏好交给 AgentScope。当前有效的规程条款仍由 WeKnora 按员工权限获取。若记忆服务超时，这次查询仍可继续，使用默认展示方式。[会话与异步抽取 API](https://github.com/volcengine/OpenViking/blob/v0.5.7/docs/en/api/05-sessions.md)

**共享实例的隔离设计。** 建议试点将“企业租户 × 业务应用 × 环境”映射为 OpenViking `account`，员工映射为该账号内的 `user`，由受信服务根据已验证的调用身份选择。这样，同一员工切换到交接班助手时，默认取得另一份应用私有记忆。OpenViking 的 `peer` 只收窄用户目录下的特定 peer 子树，空范围检索仍可能包含用户根目录与租户共享资源。普通 Agent 只获得绑定的读写范围。将来如要跨应用复用某项偏好，建议显式选取可共享条目，在员工授权后写入独立共享范围，并记录来源、使用方和撤销状态。这个映射是平台设计，需验证账号与凭据数量的运维成本。[定版权限规则与 peer 边界](https://github.com/volcengine/OpenViking/blob/v0.5.7/docs/en/concepts/11-multi-tenant.md)

**开发会话与业务记忆。** 上游 DSH 插件支持自动召回和会话采集，可用于开发人员在构建应用时的个人记忆。官方说明其 MCP 代理按 DSH profile 运行，部分工具使用进程级 peer。多人使用 DSH 时需验证开发者身份如何传入并隔离开发会话。正式业务请求由独立页面或 API 进入业务 Agent，应用后端通过公共包按实际调用者身份和应用策略读写业务记忆。Skill 的发布版本仍由 Nacos 管理。[DSH 集成能力与作用域](https://github.com/volcengine/OpenViking/blob/v0.5.7/docs/en/agent-integrations/16-capability-reference.md)

**与现网的组合。** 在指定 Linux 主机上用 Compose 运行一个 OpenViking HTTP 服务，给文件系统工作区挂持久卷，向量索引用已有 PG 的独立库。v0.5.7 的该后端要求 目标库在 `public` schema 启用 **pgvector ≥0.8.0**，向量后端属于服务集群级配置；PostgreSQL 17 与扩展版号要分别核对。当前适配的原生 HNSW 支持至多 2000 维，4096 维可先用精确检索验证。备份恢复须同时覆盖向量索引和工作区正文。记忆抽取与向量生成分别配置模型，通过 LiteLLM 对接内网兼容端点，先验证聊天模型抽取质量、embedding 端点及输出维度。Milvus、ES 继续服务已有知识库。[pgvector 后端](https://github.com/volcengine/OpenViking/blob/v0.5.7/docs/en/guides/25-pgvector.md) · [模型与文件存储配置](https://github.com/volcengine/OpenViking/blob/v0.5.7/docs/en/guides/01-configuration.md) · [服务部署](https://github.com/volcengine/OpenViking/blob/v0.5.7/docs/en/guides/03-deployment.md)

**转为正式选型的验收条件。** 用报警助手、交接班助手和两名员工跑同一组用例。① 新会话能召回员工确认过的偏好，同一员工跨应用、另一员工跨用户都读不到私有条目。② 更正偏好后以新值为准，执行遗忘后核对记忆正文、索引、抽取来源及待处理任务，确认后台重试不会把旧值写回。③ 同一组标注对话分别跑关闭记忆、OpenViking、ReMe，比较正确召回、错误记忆、额外延迟和模型用量。④ 重启服务后验证恢复，抽取失败可通过任务 ID 定位。跨范围泄露或撤销后仍可召回，均阻断共享上线。

<a id="registry"></a>

## 四、Nacos 怎么同时管理 MCP、Skill、Prompt 和 Agent

截至 2026-12-02，核对的最新正式版是 **Nacos 3.3.1**，发布于 11 月 27 日。3.3 系列支持协议中立的 Agent 注册与发现（RAD）。可把 Nacos 用在两个位置：构建或启动时解析应用获准的资源，发布时让管理面核对业务 Agent 的版本与端点。建议每种资源只保留一个发布版本来源，GitLab 用于源码和评审，Nacos 提供已发布定义，管理面 PG 维护企业授权与实际交付记录。[3.3.1 发行记录](https://github.com/alibaba/nacos/releases/tag/3.3.1) · [3.3.0 能力说明](https://github.com/alibaba/nacos/releases/tag/3.3.0) · [3.3.1 客户端路径定义](https://github.com/alibaba/nacos/blob/3.3.1/ai/src/main/java/com/alibaba/nacos/ai/constant/Constants.java)

| 注册对象 | Nacos 提供什么 | AgentOS 如何使用 |
| --- | --- | --- |
| MCP | `GET /nacos/v3/client/ai/mcp` 获取指定版本的服务描述 | 公共包解析获准工具、传输方式和端点，创建 AgentScope MCP 客户端。调用时由工具服务校验员工对具体设备和操作的权限。检测工具契约变更时用新版本做回归。 |
| Skill | `GET /nacos/v3/client/ai/skills` 下载指定版本的 ZIP | DSH 可在构建时把批准的 Skill 随镜像交付，或由应用启动时装入工作区。固定版本，审查附带脚本和依赖。需要执行动态脚本时使用任务沙箱。[Workspace 接口](https://github.com/agentscope-ai/agentscope/blob/v2.0.12/src/agentscope/workspace/_base.py) |
| Prompt | `GET /nacos/v3/client/ai/prompt` 读取已发布的模板与变量 | 公共包按 key 和版本取模板，校验变量并渲染。应用记录实际模板版本。Langfuse 关联本次运行和评分，Prompt 的发布以 Nacos 为准。[Prompt 注册](https://nacos.io/docs/latest/manual/user/ai/prompt-registry/) |
| 已发布的 Agent | `GET /nacos/v3/client/ai/agents` 按命名空间、Agent 名、版本等条件发现协议及端点，还支持搜索、监听与运行端点登记 | 管理面按环境和发布版本发现 Agent 的实际地址，核对后分发独立页面和 API 接入信息。首选现有 HTTP 业务契约和固定内网入口；需要 A2A 时再实现 A2A，并在对应调用接口中登记 AgentCard。协议、版本、流式响应、取消与错误语义由调用双方约定。[Agent 调用接口模型](https://github.com/alibaba/nacos/blob/3.3.1/api/src/main/java/com/alibaba/nacos/api/ai/model/agent/AgentCallInterface.java) · [RAD 发现](https://nacos.io/docs/latest/manual/user/ai/rad-discovery/) |

**AgentSpec 可以后置。** Nacos 中的“运行服务在哪里”与“分发一套 Agent 规格”分别有 API。3.3.1 的 AgentSpec 导入器解析内含 `manifest.json` 的规格包，并检查包括 `worker.suggested_name` 在内的字段；读取 API 返回规格内容和关联资源。首期让 GitLab 工程清单继续保存业务依赖。以后确需向其他工具分发兼容规格时，从清单生成符合其约束的包。构建时如需搜索可复用能力，可用 ARD 做跨资源发现。管理面可用 RAD 精确核对已发布版本及端点。[AgentSpec 导入实现](https://github.com/alibaba/nacos/blob/3.3.1/ai/src/main/java/com/alibaba/nacos/ai/utils/AgentSpecZipParser.java) · [AgentSpec 读取 API](https://github.com/alibaba/nacos/blob/3.3.1/ai/src/main/java/com/alibaba/nacos/ai/controller/AgentSpecClientController.java) · [AI 资源发现](https://nacos.io/en/docs/latest/manual/user/ai/ai-registry-overview/)

### 从 Compose 发布到页面和 API 可用

1. **创建。** 管理面分配稳定 `app_id`，在 PG 关联负责人、GitLab 工程、环境、Nacos 命名空间和 `agentName`。应用清单声明资源版本，环境绑定核准端点、配额与凭据引用。AgentScope 公共包按 v2 接口装配。社区 Nacos Python 扩展已有旧版 AgentScope 接口依赖，纳入模板前需用 v2.0.12 跑通整组接口。[社区扩展实现](https://github.com/nacos-group/agentscope-extensions-nacos/blob/main/python/agentscope_extension_nacos/mcp/agentscope_nacos_mcp.py) · [AgentScope v2 MCP 接口](https://github.com/agentscope-ai/agentscope/blob/v2.0.12/src/agentscope/mcp/__init__.py)
2. **发布。** 管理面核验发布权并创建 `release_id`；Jenkins 把特定镜像部署到指定 Linux 主机的 Compose 项目。业务冒烟及评测通过后，管理面提交 Nacos 定义，确认版本上线、精确发现的入口可达，且该入口返回候选应用的发布标识，再向目标人群开放。首期优先登记稳定网关或主机服务地址；使用动态端点时另处理保活、健康筛选和下线。[Nacos 生命周期操作](https://github.com/alibaba/nacos/blob/3.3.1/ai/src/main/java/com/alibaba/nacos/ai/controller/AgentAdminController.java) · [客户端发现与端点](https://github.com/alibaba/nacos/blob/3.3.1/ai/src/main/java/com/alibaba/nacos/ai/controller/AgentClientController.java)
3. **调用、重试与回退。** 员工打开已分发的应用独立页面，业务系统使用获准的 API。应用后端验证调用者，源系统校验数据访问权。固定入口背后有多个修订时需验证真实路由或保留版本化地址。注册超时先回读该版本，用同一个发布 ID 对账。候选版本部署或登记失败时保持原分发指向，回退同时核对实际镜像、资源版本和端点。回退后验证独立页面和 API 均指向预期发布版本。
4. **部署与存储。** 可先在内网以 Docker 运行 Nacos，复用现有 PG 实例，为其单建数据库和账号并使用发行版匹配的初始化脚本。应用通过注册中心 API 访问定义。生产可用性、备份恢复、权限策略与故障时已发布应用如何使用最后一个获准版本，在试点中单独验证。[Nacos Docker 部署](https://nacos.io/en/docs/latest/quickstart/quick-start-docker/) · [3.3.1 数据源配置](https://github.com/alibaba/nacos/blob/3.3.1/distribution/conf/application.properties)

<a id="evaluation"></a>

## 五、Agent 评测怎么做，为什么会出现 Jenkins

**评测可以在没有 Jenkins 的情况下完整运行。** 建议首期交付一个可从命令行运行的 Python 执行器，并支持从 DSH 开发预览发起同一评测。业务团队给出“怎样才算答对”，执行器用测试身份请求候选 Agent，从最终回答和真实执行步骤采集证据。Langfuse 组织数据集、实验、轨迹和分数。只有发布流程要自动拦截不合格版本时，才让现有 Jenkins 读取执行结果。[Langfuse SDK 实验](https://langfuse.com/docs/evaluation/experiments/experiments-via-sdk) · [CI 集成](https://langfuse.com/docs/evaluation/experiments/experiments-ci-cd)

| 谁负责 | 评测职责 | 具体交付 |
| --- | --- | --- |
| 业务团队 | 定义任务成功标准和真实例外，维护预期证据 | 每个用例包括输入/多轮对话、测试身份、允许/禁止的数据、预期行为与来源、重要级别。正常、歧义、无资料、无权限、工具失败分别建例。 |
| 平台评测执行器 | 运行候选与基线，采集回答、工具事件和引用，按指标评分 | 从 Langfuse 读取固定版本的数据集，执行 `dataset.run_experiment(task=…, evaluators=…, run_evaluators=…)`。可直接调用测试环境的业务 API，或在快速回归时调用 AgentScope `reply` / `reply_stream`。每题新建会话，同一多轮题持续使用该会话。[数据集与版本](https://langfuse.com/docs/evaluation/experiments/datasets) · [AgentScope 定版调用接口](https://github.com/agentscope-ai/agentscope/blob/v2.0.12/src/agentscope/agent/_agent.py) |
| Langfuse | 管理试题、关联运行和分数、对比实验、供人审阅失败样例 | 数据集固定快照。每个样例关联 `trace_id` 和分项判定；整轮保存 `eval_run_id`、应用/模型/Prompt/Skill/MCP 版本、知识库或索引修订、评分器与裁判版本。若知识源无可回放修订，需固定专用评测库或保存经授权的证据快照。[实验数据模型](https://langfuse.com/docs/evaluation/experiments/data-model) |
| DSH、研发命令行、调度任务、Jenkins | 按场景触发同一个执行器 | 预览时快速测；改业务代码、模型别名、Prompt、Skill 或索引后可独立重测。发布时 Jenkins 调用执行器或核验与本次候选完全匹配的既有结果，记录实验链接和发布决定。关键依赖变化后旧结果失效。 |

### 测什么，谁来判

以设备报警助手为例，同一个回答可能语言通顺，却引用了无权查看的规程。应分别验证行为、证据和回答质量。

| 用例或指标 | 判定方式 | 需要的证据 |
| --- | --- | --- |
| 型号不明、工具报错、跨厂无权 | **确定性规则**。型号未确定时追问；依赖失败时区分“无法判断”与“没有报警”；越权用例检查检索、返回和引用三个位置。规则可由 Python 或 pytest 执行。业务团队指定必须全过的关键用例。 | 实际工具名、入参、错误类型、候选/返回文档 ID、回答中的引用。用两个不同权限的测试身份处理同一报警。 |
| 检索、引用与任务完成 | 有标注规程时计算命中、引用有效性和关键步骤覆盖。开放式建议用人工量表或模型裁判评估正确性、忠实性与完整性。先以业务专家标注校准；难例和裁判分歧回到人工复核。 | 预期设备/文档/条款、真实检索片段、实际回答及评分理由。可选接 OpenJudge `aevaluate`，通过内部模型网关评分；结构化权限与数值精度直接用事实判定。[OpenJudge v0.2.5](https://github.com/agentscope-ai/OpenJudge/tree/v0.2.5) · [Langfuse 模型裁判](https://langfuse.com/docs/evaluation/evaluation-methods/llm-as-a-judge) |
| 运行质量与稳定性 | 按场景比较延迟分位数、模型/工具调用次数、推理用量和失败率。非确定性样例做多轮独立实验，比较通过比例和波动；超时、基础服务失败、评分缺失分别计数。 | 测试环境、并发、运行时间、实际资源修订及每轮明细。在固定工具响应的回归之外，留一组内网联调用例验证真实依赖。 |
| 发布判定 | **先核对用例与必需指标是否齐全，再判关键用例，然后与基线对比质量和资源阈值。** 执行不完整、质量退化、通过使用不同状态。阈值由业务负责人按风险约定。 | 评测摘要及退出状态与候选版本绑定。已核查的 Langfuse Python SDK 可能剔除报错用例后才汇总，仅用均值可能掩盖漏跑。[SDK v4 汇总实现](https://github.com/langfuse/langfuse-python/blob/v4.18.0/langfuse/_client/client.py#L2854-L2874) · [SDK v5 汇总实现](https://github.com/langfuse/langfuse-python/blob/v5.2.0/langfuse/_client/client.py#L2915-L2936) |

**部署形态。** 首期将执行器打成可复用的命令或一次性 Compose 作业，连接测试身份、测试知识库和无生产副作用的工具。DSH 可以提交评测请求，返回实验 ID 和结果页。观测使用同一 OTel 上下文；跨 HTTP 边界注入和提取 `traceparent`，验证样例、Agent 循环和工具跨度属于同一条轨迹。线上抽样可生成下一轮待标注的数据，异步抽查与发布前固定样本分别出结果。[AgentScope 追踪中间件](https://github.com/agentscope-ai/agentscope/blob/v2.0.12/src/agentscope/middleware/_tracing/_trace.py) · [OpenTelemetry 跨服务传播](https://opentelemetry.io/docs/languages/python/propagation/)

**先查现有 Langfuse 的服务端版本。** 官方兼容表中，自托管服务 ≥3.63.0 可用 Python SDK v4；SDK v5 要求服务端 ≥4.59.0。现有实例版本未知，PoC 要锁定兼容的 SDK。网页上的单 Prompt 实验适合比较提示词；完整业务 Agent 在内网执行器内运行。首期的 Python 评分逻辑随执行器运行，需要开放给用户在 Langfuse 网页编写并执行评分代码时，再配置该功能要求的隔离执行后端。[Langfuse 兼容矩阵](https://langfuse.com/self-hosting/upgrade/versioning) · [自托管代码评分器](https://langfuse.com/self-hosting/configuration/code-evaluators)

<a id="platform-roles"></a>

## 六、放回五层架构，分别由谁维护

```mermaid
flowchart LR
  D["DSH 开发入口"] -->|"发起发布"| P["AgentOS 管理面"]
  P -->|"发现已发布版本和地址"| N["Nacos 注册中心"]
  U["员工 · 应用独立页面"] -->|"提交任务"| A["已发布业务 Agent · AgentScope"]
  C["业务系统"] -->|"通过应用 API 提交任务"| A
  A -.->|"启动时按绑定装配 MCP、Skill、Prompt"| N
  A -->|"模型别名"| L["LiteLLM → vLLM"]
  A -->|"按员工权限检索"| K["WeKnora"]
  A -->|"结构化任务输入"| S["专用模型服务 / 业务 MCP"]
  D -->|"开发预览"| E["Python 评测执行器"]
  E -->|"测试身份运行样例"| T["候选 Agent · 测试环境"]
  A -.->|"运行轨迹"| F["Langfuse"]
  E -.->|"数据集、实验与分数"| F
```

| 架构位置 | 本次选型怎样落进去 | 职责边界 |
| --- | --- | --- |
| L1 入口与交互 | DSH 开发插件创建工程、申请预览、发起评测和发布。上线后，员工使用该应用的独立页面，业务系统调用其 API，两者共用应用后端。 | 入口传递可信身份和用户意图。员工授权由管理面与业务服务核验。 |
| L2 业务 Agent | AgentScope 循环、场景提示词、工具选择和固定规则在独立业务仓库中。 | 团队决定何时查设备、检索规程、调用模型或保存记忆，研发可在原仓库接手调优。 |
| L3 开发框架与复用 | 企业公共包提供模型客户端、WeKnora 检索工具、Nacos 资源装配、会话与 OTel 上下文。模板生成业务源码，提供测试与评测入口。 | 平台维护公共包和模板。业务应用固定版本，通过回归后独立升级。 |
| L4 共享 AI 服务 | vLLM/LiteLLM、WeKnora、专用推理、远程 MCP、共享记忆（优先试点 OpenViking）、OpenSandbox、Langfuse，分别提供在线端点或状态；Nacos 分发资源，评测按需运行。 | 服务方管接口、数据、容量和实际访问控制。远程工具在线执行，已批准的 Prompt 与 Skill 可装入应用随版本使用。 |
| L5 交付与运行 | GitLab 管源码，现有 Jenkins 交付镜像，业务 Agent 和推理服务在指定 Linux 主机的 Compose 项目落地。评测可单独起一次性作业。 | 平台关联真实主机、项目、镜像和检查结果；镜像仓库及内网 CPU/GPU 资源按现场清单确认。 |
| 横向管理面 | 自建发布记录、资源绑定、环境授权与分发接口。关联 `app_id → release_id → run_id / trace_id`，发布候选另关联 `eval_run_id`。 | Nacos 回答“这个版本如何发现和调用”，管理面回答“谁可以用、部署在哪里”，Langfuse 回答“这一笔实际如何执行、评测表现怎样”。 |

**沙箱和观测沿用原设计。** OpenSandbox 在指定主机管理临时容器。AgentScope 自带工作区适配，按用户/项目预览和按生产任务隔离需由平台显式绑定；内网验证镜像、工作区初始化依赖、超时回收和容器数据面可达。业务应用平时在 Compose 运行，只在任务需执行脚本时申请沙箱。观测由 AgentScope `TracingMiddleware` 经 OTLP/HTTP 接入现有 Langfuse；补上外部检索、工具调用和资源实际修订，记录到足以定位问题的粒度，按权限处理敏感输入与检索正文。[AgentScope 工作区管理器](https://github.com/agentscope-ai/agentscope/blob/v2.0.12/src/agentscope/app/workspace_manager/_opensandbox_workspace_manager.py) · [OpenSandbox Docker 方案](https://github.com/opensandbox-group/OpenSandbox/tree/release-1.3.0) · [Langfuse OTLP 接入](https://langfuse.com/integrations/native/opentelemetry)

## 七、首轮联调及选型验收

| 优先级与负责人 | 最小可运行组合 | 决定是否推广的证据 |
| --- | --- | --- |
| 1．知识库、应用与身份负责人 | 现有报警助手模板 + WeKnora + LiteLLM + PG + Langfuse。登记实际 WeKnora/Langfuse/PG 版本、库范围、检索后端、嵌入模型与数据权限来源。 | 两名员工查询同一报警，只得到各自获准的文档；无权限、无资料、服务故障三种结果可区分。规程更新、撤权和删除各测一次，引用可定位。 |
| 2．平台与业务质量负责人 | 用同一组 E101 样例运行基线与候选。先从研发命令行执行，再从 DSH 发起；发布流程复用同一执行器。 | 正常、缺型号、越权、资料缺失、工具失败均有实际记录。故意让一个用例超时、一个回答引用错条款，能分别识别执行不完整与质量失败，并定位到对应轨迹。 |
| 3．平台发布与应用负责人 | Nacos 登记设备 MCP、规程引用 Skill、Prompt 和两个已发布的业务 Agent。按两个应用分别创建环境绑定。 | 报警助手和交接班助手复用相同资源但单独授权。只给一个应用升级 Skill 再回退，另一应用继续使用原版；模拟注册失败，验证独立页面和 API 仍能访问上个健康版本。 |
| 4．算法与推理运维负责人，可与前三项并行 | 选择一个真实模型，在指定 Compose 主机跑通原框架或 ONNX 后端、受控模型路由和 Agent 工具。 | 输出与标注和训练端对齐，记录精度、并发、p95、资源占用、失败语义及回退结果。有实测瓶颈才进行 Triton 的同条件对比。 |
| 5．平台与应用负责人，可独立试点 | 两个 Agent 共用 OpenViking 测试实例，使用各自的账号绑定和两名测试员工。 | 验证新会话召回、跨应用/用户隔离、纠正和遗忘；比较正确召回率、额外延迟与模型用量。 |

**目前能确定的是组合和职责。** 公开版本具备上述接入点；现场还需取得专用模型样本和硬件规格、WeKnora 的版本及员工授权映射、现有 LiteLLM 透传能力、Langfuse SDK 兼容版本，并核对管理面从 Nacos 回读的端点与页面、API 实际访问的发布版本。本次为官方资料及定版源码调研，尚未连接公司内网服务进行运行验证。
