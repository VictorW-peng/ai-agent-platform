# AgentOS 共享 AI 服务设计

业务应用通过 AgentScope 和企业公共包接入共享能力。模板预留接入点，应用清单锁定资源版本，管理面按应用和环境批准绑定。工具选择和业务判断留在应用代码中。下文的“已有”表示团队已部署相关设施，企业适配和内网联调另行验收。框架适配以 AgentScope Python 2.0.12 为基线。

[总体设计](agentos-design.md) · [HTML 能力图解](agentos-design.html#reuse) · [选型状态与验收](agentos-decisions.md)

## 模型与专用推理

| 能力 | 应用怎样接 | 平台与服务方交付什么 |
| --- | --- | --- |
| 已有大模型 | AgentScope 的 `OpenAIChatModel` 配置 LiteLLM 地址、模型别名与应用凭据。LiteLLM 转发给 vLLM，以 OpenAI 兼容协议返回。 | 推理团队维护模型与网关。公共包传递应用身份和追踪上下文，验证流式响应、工具调用与按应用计量。 |
| ML / DL / CV 专用推理 | 封装为有类型的工具或直接调用任务 API，例如传特征或图像，返回数值、类别或检测框及模型修订。 | 复用 FastAPI 模板形成推理服务。算法团队维护模型和预后处理。可导出且与原模型精度对齐时用 ONNX Runtime，其余沿用原框架。验证受控路由和真实样本结果。 |

[模型接入依据](research/agentscope-shared-ai-services.md#services) · [专用推理契约与对照方法](research/agentscope-shared-ai-services.md#specialized-models)

## 企业知识检索

公共包把已有 **WeKnora** 的检索 API 包装为 AgentScope 工具。适配层从可信身份取得**应用获准范围与员工当前权限的交集**，只检索允许的文档。允许集合为空时返回空结果。工具返回片段、出处和可取得的文档版本或定位，业务 Agent 负责组织回答。

知识服务沿用现网知识库实际配置的索引，已有 Milvus、Elasticsearch（ES）按该配置使用。平台负责权限映射、引用格式与撤权验证，打开引用原文时再次授权。验证时用两名权限不同的员工查询同一文档，再撤权重查。[检索接口与文档范围](research/agentscope-shared-ai-services.md#knowledge-storage)

## 会话与长期记忆

| 需要保留什么 | AgentScope 如何接入 | 维护与隔离 |
| --- | --- | --- |
| 同一会话的消息和执行状态 | 用 AgentScope SQL 存储接已有 PostgreSQL，重启后按会话恢复。 | 业务后端先校验用户及应用归属，再读写会话。普通会话表可以直接存储。PG 与 pgvector 扩展的实际版本分别核实。 |
| 跨会话的共享记忆 | 优先试点 OpenViking。公共包把可信身份映射到获准的服务账号和读写空间。 | 平台验证应用与用户隔离、异步写入、更正及遗忘。账号或存储范围须能强制隔离。 |
| 单应用私有工作区记忆 | 按应用选用 AgentScope 原生 ReMe 中间件，加载并持久化该应用的工作区。 | 应用决定保存和召回策略。平台可支持两种后端，同一对话默认只交给一个后端自动写入和召回。 |

[会话存储依据](research/agentscope-shared-ai-services.md#knowledge-storage) · [记忆后端比较与试点条件](research/agentos-platform-audit.md#memory)

## MCP、Skill、Prompt 与 Agent 注册

**Nacos 3.3.1 为注册中心的联调基线。** 开发时用 ARD 搜索可见资源。生产按绑定的精确版本读取内容。查找某个 Agent 版本的调用协议与运行端点时用 RAD。企业公共包适配 AgentScope 2 和 Nacos 客户端，管理面保存企业授权与实际发布记录。

| 注册对象 | 应用如何使用 |
| --- | --- |
| MCP Server | 按版本读取工具定义与端点，装配 AgentScope MCP 客户端。调用发生在实际 MCP Server，源系统校验操作和数据权限。 |
| Skill | 创建或启动应用时下载获准版本的包，装入应用工作区。附带脚本需要执行时使用相应的隔离环境。 |
| Prompt | 按 key 和版本读取模板，填入变量并记录实际版本。生产模板由 Nacos 分发，Langfuse 关联使用效果。 |
| Agent | 管理面用 RAD 核对获准版本、协议与端点，确认服务就绪后分发。页面和 API 访问已部署的应用。 |

[四类资源、ARD 与 RAD 接口依据](research/agentos-platform-audit.md#registry)

## 开发预览与任务沙箱

选用 **OpenSandbox 的 Docker 后端**。DSH 为生成的工程按用户和项目申请预览环境，注入测试身份。运行中的业务 Agent 仅在需要执行脚本时按任务申请沙箱，交付文件、取回结果后释放。普通工具调用直接访问获准服务。正式应用常驻 Linux 主机的 Compose 项目。

平台提供申请、文件交付、执行与回收接口，并负责预览入口鉴权、资源和网络限制。联调覆盖跨项目访问、超时回收与产物读取权限。[沙箱与正式运行环境的分工](research/agentscope-shared-ai-services.md#platform-roles)

## Agent 观测

企业公共包通过 **OpenTelemetry** 将实际运行轨迹上报已有 **Langfuse**。关联应用 ID、发布版本、运行 ID 和 trace ID，覆盖模型、工具、知识检索及按需执行的沙箱步骤。平台补齐跨服务上下文。研发能从一个错误回答定位到具体工具结果或引用来源。[追踪接入依据](research/agentscope-shared-ai-services.md#platform-roles)

## Agent 评测

1. **运行。** DSH 或 CLI 发起独立评测任务，用测试身份和固定样例调用候选应用。业务团队维护预期结果、允许的数据范围及关键失败用例。
2. **评分。** 适配层把 AgentScope 2 的输入、最终回答、工具调用及结果交给 OpenJudge。字段、引用范围和权限结果用确定性规则。语义质量按需使用经校准的内网裁判模型。
3. **留证与发布。** Langfuse 保存数据集、实验、轨迹，按原 trace ID 回写分数与理由。管理面将完整、通过的结果匹配到候选提交和资源版本。缺少用例或裁判超时记为未完成。Jenkins 在管理面放行后负责构建镜像和部署。

[OpenJudge 的版本及适配依据](research/agentos-platform-audit.md#evaluation) · [评测样例与发布条件](research/agentscope-shared-ai-services.md#evaluation)
