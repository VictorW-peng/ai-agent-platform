# AgentScope 配套服务选型复审

**2026-12-03 · AgentScope Python 2.0.12 · 企业内网自托管**

本文保留 Nacos、长期记忆和评测的定版源码与接口依据。平台采用方式见[共享 AI 服务设计](../architecture/shared-ai/overview.md)，接入状态与验收条件见[当前决策](../decisions/agentos-decisions.md)。

| 选型问题 | 推荐决定 |
| --- | --- |
| MCP、Prompt、Skill、Agent 能否共用一个注册中心？ | **选 Nacos 3.3.1。** 四类资源共用发布与发现入口。应用按版本取内容或解析服务端点。 |
| ReMe 与 OpenViking 是否都要启用？ | **平台可以同时支持，按应用绑定。** 需要独立共享记忆服务时首选 OpenViking，需要应用私有的工作区记忆时选 ReMe。同一份对话默认只交给一个后端抽取、写入和召回。 |
| Agent 评测是否选 OpenJudge？ | **选 OpenJudge 作为评分引擎，沿用 Langfuse 管轨迹和实验。** 复用 OpenJudge 的评分器和批量执行器，平台只补 AgentScope 2 的运行数据适配。 |

<a id="registry"></a>

## Nacos 能覆盖哪四类资源

| 资源 | Nacos 3.3.1 提供什么 | AgentScope 应用如何消费 |
| --- | --- | --- |
| MCP Server | 发布带版本的服务描述、工具定义与端点。远程服务可登记运行端点并保活。 | 根据批准版本和传输方式创建 MCP 客户端，向实际 MCP Server 调用工具。资源发现和工具执行各自鉴权。[MCP 定版接口](https://github.com/alibaba/nacos/blob/3.3.1/api/src/main/java/com/alibaba/nacos/api/ai/McpService.java) |
| Prompt | 按 key 发布模板、变量和版本，支持按版本读取及变更监听。 | 应用取固定版本并渲染变量，调用模型时记录实际版本。选 Nacos 管生产 Prompt 后，Langfuse 用于观察和比较效果，避免两个系统各发布一个“生产版”。[Prompt 定版接口](https://github.com/alibaba/nacos/blob/3.3.1/api/src/main/java/com/alibaba/nacos/api/ai/PromptService.java) |
| Skill | 登记并分发含 `SKILL.md` 与附属文件的版本化 ZIP，支持内容变更监听。 | 构建或启动时把批准版本装入 Agent 工作区，按权限加载说明或执行所需工具。[Skill 定版接口](https://github.com/alibaba/nacos/blob/3.3.1/api/src/main/java/com/alibaba/nacos/api/ai/SkillService.java) |
| Agent | 登记 Agent 定义、调用协议和版本，RAD 支持运行端点的登记、发现及变更监听。 | 管理面确定获准发布的版本，调用方经 RAD 解析端点，再按登记协议访问已部署的 Agent。使用现有 HTTP 接口即可，不要求所有 Agent 改造为 A2A。[RAD 指南](https://nacos.io/en/docs/latest/manual/user/ai/rad-discovery/) |

Nacos 有两个容易混淆的查询入口。**ARD 回答“有哪些可见资源”**，可以跨以上四类搜索，命中的是启用且由 `latest` 指向的在线版本。**RAD 回答“这个 Agent 版本怎么调用”**，可以取得调用协议与运行端点。已锁定的历史 Prompt、Skill、MCP 版本走各自的精确读取接口。注册成功后仍由部署系统确认实例就绪，业务服务执行员工和数据授权。[ARD 搜索范围与版本](https://nacos.io/en/docs/latest/manual/user/ai/ard-discovery/) · [RAD 端点发现](https://nacos.io/en/docs/latest/manual/user/ai/rad-discovery/)

**接入成本是一个薄适配层。** 在企业 Python 公共包中完成固定版本读取、模板渲染、Skill 装载和 MCP 客户端创建。3.3.1 的 Java SDK 提供监听接口，Python 项目先使用已验证的 Client API。社区 Nacos 扩展仍有代码引用旧版 AgentScope 的 MCP 类型，接入 2.0.12 时应以实际导出接口为准。仅为这四类资源再建设一套注册中心，没有明显收益。[社区扩展源码](https://github.com/nacos-group/agentscope-extensions-nacos/blob/main/python/agentscope_extension_nacos/mcp/agentscope_nacos_mcp.py) · [AgentScope 2.0.12 MCP 接口](https://github.com/agentscope-ai/agentscope/blob/v2.0.12/src/agentscope/mcp/__init__.py)

<a id="memory"></a>

## ReMe、OpenViking 和 Mem0 怎么选

| 方案 | 合适的职责 | 影响选型的差异 |
| --- | --- | --- |
| **ReMe** | AgentScope 应用私有的、可持久化的工作区记忆。 | 原生 `ReMeMiddleware` 在应用进程内启动，按轮将对话写回工作区。AgentScope 示例默认用 BM25，配置 embedding 后启用向量检索。ReMe 本身也可独立提供 HTTP/MCP，远程接入需使用相应客户端，并补齐服务认证和工作区隔离。[原生中间件](https://github.com/agentscope-ai/agentscope/blob/v2.0.12/examples/long_term_memory/reme/README.md) · [ReMe 远程服务](https://github.com/agentscope-ai/ReMe/blob/v0.4.2.3/docs/en/services.md) |
| **OpenViking** | 多个独立应用共用一个自托管记忆服务，各自绑定员工和读写范围。 | 用 HTTP/SDK 接入，按账号和用户组织数据，支持会话归档、异步抽取与分层检索。代价是维护正文、索引及后台任务，并为 AgentScope 做适配。0.5.7 的 `peer` 仅收窄部分目录，应用私有记忆应使用可强制隔离的账号或存储范围。[OpenViking 定版说明](https://github.com/volcengine/OpenViking/blob/v0.5.7/README.md) · [多租户范围](https://github.com/volcengine/OpenViking/blob/v0.5.7/docs/en/concepts/11-multi-tenant.md) |
| **Mem0 OSS** | 共享接口主要做事实或偏好的新增、搜索、更正、删除，并且重视 AgentScope 原生支持。 | AgentScope 2.0.12 已有 `Mem0Middleware` 和 OSS 示例。原生示例直接使用 OSS 引擎，Mem0 也可自托管成服务。选远程服务时需验证客户端接法。原生中间件应显式传可信 `user_id` 和按应用、环境区分的 `agent_id`，省略后者会失去 Agent 维度的过滤。若用不到 OpenViking 的层级上下文和归档能力，Mem0 是我会优先对照的替代项。[AgentScope 的 Mem0 示例](https://github.com/agentscope-ai/agentscope/blob/v2.0.12/examples/long_term_memory/mem0/README.md) · [Mem0 中间件定版实现](https://github.com/agentscope-ai/agentscope/blob/v2.0.12/src/agentscope/middleware/_longterm_memory/_mem0/_middleware.py) · [Mem0 自托管方式](https://docs.mem0.ai/open-source/overview) |

**对当前共享服务目标，建议保留 OpenViking，并把 ReMe 作为应用可选项。** 两套都部署也可以。最清晰的接法是应用 A 绑定 ReMe，应用 B 绑定 OpenViking。若同一个 Agent 需要读取两边，先指定每类记忆的权威来源，限定召回范围。ReMe 原生中间件会按轮自动写回，调整检索模式不会关闭写入。无法可靠隔离输入时，应拆开实例，否则一次更正或遗忘就要处理两份记录和两条抽取流程。[ReMe 写回机制](https://github.com/agentscope-ai/agentscope/blob/v2.0.12/examples/long_term_memory/reme/README.md) · [OpenViking 会话提交](https://github.com/volcengine/OpenViking/blob/v0.5.7/docs/en/api/05-sessions.md)

选 OpenViking 还是 Mem0，可以用同一组记录做对照。依次写入、更正、遗忘，再比较正确召回、旧值误召回、跨应用隔离、额外模型调用和 p95。若两者都满足数据边界，而团队只用事实读写，选适配和运维成本较低者。若需要按上下文目录检索并复核记忆来源，保留 OpenViking。会话续聊仍用 AgentScope 的会话存储。

<a id="evaluation"></a>

## OpenJudge 与 Langfuse 如何配合

**建议采用 `py-openjudge==0.2.5`。** 它有工具选择、轨迹质量等现成评分器，也允许自定义规则。单条可调用 `grader.aevaluate(...)`，批量使用 `GradingRunner.arun(dataset)`。可以通过 OpenAI 兼容地址使用内网裁判模型。与只用 Langfuse 自定义 evaluator 相比，OpenJudge 的直接收益是可复用的 Agent 专项评分器及其运行逻辑。若某个指标只需比较字段、工具参数或权限结果，直接写确定性规则即可。[0.2.5 发行包](https://pypi.org/project/py-openjudge/0.2.5/) · [Agent 评分器](https://agentscope-ai.github.io/OpenJudge/built_in_graders/agent_graders/) · [批量执行器](https://github.com/agentscope-ai/OpenJudge/blob/v0.2.5/openjudge/runner/grading_runner.py)

**AgentScope 2.0.12 需要一层数据适配。** 官网的 OpenJudge 集成示例来自 1.x，使用 `agentscope.evaluate.MetricBase`，2.0.12 的发布包没有这个模块。评测任务调用候选 Agent，采集输入、最终回答、实际工具调用及结果，将所选 grader 需要的字段交给 OpenJudge。对语义判断，先用人工标注校准裁判。裁判超时或缺少轨迹单列为未完成，避免误判为 Agent 答错。[1.x 定版教程](https://github.com/agentscope-ai/agentscope/blob/v1.0.21/docs/tutorial/zh_CN/src/task_eval_openjudge.py) · [2.0.12 源码目录](https://github.com/agentscope-ai/agentscope/tree/v2.0.12/src/agentscope)

**Langfuse 继续保存数据集、实验、轨迹和分数。** 离线回归可以直接评候选输出，线上抽样可以从 Langfuse 读取轨迹再评分。两条路径都按原 `trace_id`（需要时加 `observation_id`）回写分数和理由，记录评分器与裁判模型版本。一批样例只选一个批量执行入口，避免 Langfuse 和 OpenJudge 重复运行同一批。平台需要交付的是运行数据转换和结果回写。[OpenJudge 官方 Langfuse 集成](https://agentscope-ai.github.io/OpenJudge/integrations/langfuse/) · [Langfuse Scores API](https://langfuse.com/docs/evaluation/evaluation-methods/scores-via-sdk)

以上为定版源码和官方接口评审。企业内网的 Nacos Python 客户端覆盖、两个记忆后端的隔离与召回效果，以及内网裁判模型的评分一致性仍待联调。
