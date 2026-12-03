# AgentOS 当前决策

**2026-12-03**　[总体设计](./agentos-design.md) · [离线架构图](./agentos-design.html)

**已有**指团队确认已部署的设施。**已选待接入**指方案已选、仍需完成企业集成和验证。**拟建设**指平台需要开发的能力。**优先试点**指先用业务样例验证再决定是否推广。**备选**记录适用条件，**待确认**记录仍缺的现场信息。

| 能力 | 当前选择 | 状态 | 待验证事项 | 调研依据 |
| --- | --- | --- | --- | --- |
| 入口与应用开发 | DSH 仅作为开发入口，用于创建、预览、评测和发起发布。已发布应用由员工通过各自的独立页面使用，或由业务系统通过其 API 调用。业务 Agent 以独立源码和前后端交付，AgentScope Python 承载循环，企业模板和公共包提供复用。 | 已有 DSH。已选待接入 AgentScope。拟建设 DSH 开发插件、模板与公共包。 | 验证 DSH 创建与测试预览。发布后分别从独立页面和 API 调用同一后端，核验调用权及结果，研发可在原仓库接手。 | [框架比较](research/agentscope-and-langchain-for-enterprise.md) · [平台职责对照](research/hiagent-and-agentkit.md) |
| 大模型 | vLLM 提供推理，LiteLLM 向应用提供 OpenAI 兼容接口。 | 已有 | 按应用凭据验证流式响应、工具调用、模型别名和用量关联。 | [模型与现有服务](research/agentscope-shared-ai-services.md#services) |
| ML / DL / CV 专用推理 | 用 FastAPI 构建服务模板。可转换且精度达标时用 ONNX Runtime，其余采用原框架。需要 GPU 批处理时再比较 Triton。 | 拟建设模板。备选 Triton。 | 用真实模型比较训练端和服务端输出，验证网关路由、延迟和版本回退。 | [小模型服务](research/agentscope-shared-ai-services.md#specialized-models) |
| 企业知识检索 | 接 WeKnora 检索 API，权限定为员工与应用可读范围的交集。沿用知识库实际使用的索引。 | 已有 WeKnora、Milvus 和 ES。拟建设权限适配。 | 用不同权限员工查同一手册，验证引用、撤权和文档删除。 | [知识库接入](research/agentscope-shared-ai-services.md#knowledge-storage) |
| 会话恢复 | AgentScope SQL 存储对接 PostgreSQL，按应用和用户恢复原会话。 | 已有 PostgreSQL + pgvector。已选待接入 SQL 存储。 | 重启后恢复同一会话，验证账号与数据隔离，分别核实 PG 和扩展版本。 | [存储分工](research/agentscope-shared-ai-services.md#knowledge-storage) |
| 跨会话记忆 | 共用长期记忆服务先试 OpenViking，单应用采用本地工作区时可选 ReMe。 | 优先试点 OpenViking。备选 ReMe。 | 两个助手、两名员工验证新会话召回、应用隔离、更正和遗忘；确认 pgvector 扩展版本与工作区持久化。 | [记忆服务比较](research/agentscope-shared-ai-services.md#shared-memory) |
| 资源注册与 Agent 发现 | Nacos 管 MCP 定义、Skill、Prompt 版本和已发布 Agent 端点。采用 3.3.1 作为联调基线。 | 已选待接入 | 用固定版本装配资源，单应用升级再回退。确认 Nacos 发现的端点指向实际发布实例。 | [Nacos 注册与发现](research/agentscope-shared-ai-services.md#registry) |
| 预览与任务沙箱 | OpenSandbox 使用 Docker 后端，项目预览和单次脚本执行分别申请隔离环境。 | 已选待接入 | 验证内网初始化、跨用户隔离、资源限制、产物取回和超时回收。 | [执行与运行边界](research/agentscope-shared-ai-services.md#platform-roles) |
| Agent 观测 | 业务 Agent 经 OpenTelemetry 将请求、模型、知识和工具轨迹关联到 Langfuse。 | 已有 Langfuse。拟建设公共包接入。 | 跟踪一笔跨服务请求，从运行 ID 定位应用版本、模型及实际调用。 | [追踪与上下文](research/agentscope-shared-ai-services.md#evaluation) |
| Agent 评测 | 独立 Python 执行器跑样例，Langfuse 记录实验与得分。DSH、命令行均可触发，Jenkins 在发布时核验结果。 | 拟建设执行器。已有 Langfuse 和 Jenkins。 | 核查 SDK 与服务端兼容性。分别识别漏跑用例与回答错误，结果须匹配候选提交和资源版本。 | [评测与发布判定](research/agentscope-shared-ai-services.md#evaluation) |
| 交付、治理与分发 | GitLab 管源码，Jenkins 构建并部署到指定 Linux 主机的 Docker Compose 项目。管理面维护授权、发布记录和分发范围。 | 已有交付设施。拟建设管理接口。待确认镜像仓库和企业身份对接方式。 | 核实仓库产品、地址和主机拉取权限；验证可信员工身份传递、发布权、数据权限和失败回退。 | [从发布到分发](research/agentscope-shared-ai-services.md#registry) · [分层职责](research/agentscope-shared-ai-services.md#platform-roles) |
