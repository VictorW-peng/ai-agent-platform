# 企业 AgentOS 总体设计

每个业务 Agent 都是一套可修改、可独立发布的源码应用。**AgentScope Python 在业务后端内执行 Agent 循环**。平台团队维护工程模板、公共包和共享服务。业务团队在自己的仓库中决定用什么工具、怎样判断和回答。DSH 负责开发，上线后员工使用应用的独立页面，业务系统调用应用 API。

[查看总架构图](../AgentOS-Design.html#architecture) · [建设路线图](../planning/agentos-roadmap.md) · [共享 AI 服务设计](shared-ai/overview.md) · [选型决策与验证条件](../decisions/agentos-decisions.md)

## 五层架构与管理面

| 层次 | 能力与责任 | 交付给谁 |
| --- | --- | --- |
| L1 入口与交互 | DSH 开发插件创建、修改、预览应用，发起评测与发布。独立页面承接员工请求，业务 API 承接系统请求。 | 开发者取得源码工程。获准的员工和系统取得对应的生产入口。 |
| L2 业务 Agent 应用 | 每个应用拥有独立前后端。后端内的 AgentScope Python（联调基线 2.0.12）处理循环、模型与工具调用、上下文与会话、事件与中间件。场景提示词、专用工具和固定规则由业务团队编写。 | 业务团队能在原仓库修改循环、回归和单独发布。页面和 API 使用同一后端。 |
| L3 开发框架与复用 | 平台基于 AgentScope 维护工程模板和版本化 Python 公共包。模板生成前后端、清单与测试骨架，公共包封装模型和工具接入、身份传递、资源解析与追踪。 | 第二个应用从同一模板起步，锁定公共包版本，按自己的节奏升级。 |
| L4 共享 AI 服务与资源 | 多个应用按环境接入模型、知识、记忆和隔离执行，复用有版本的 MCP 定义、Skill、Prompt。平台提供观测接入和对候选应用的独立评测。 | 各应用取得自己的授权、数据范围和配额。在线服务、随应用装载的资源和离线任务各按其生命周期使用。 |
| L5 交付与运行 | GitLab 托管源码，Jenkins 构建镜像并部署。正式应用常驻指定 Linux 主机的 Docker Compose 项目。 | 运维与应用负责人可由发布记录查到镜像、主机、Compose 项目、可用入口及健康状态。 |

**横向管理面**维护应用 ID、负责人、目录、环境绑定、发布记录与分发范围。管理面检查发布者权限，核验候选版本的评测与部署结果。业务后端校验调用权。数据提供方按可信调用者身份校验具体文档或设备的访问权。Nacos 提供版本和端点发现，Langfuse 提供实际调用轨迹。

## 模块索引

| 模块 | 职责 | 设计入口 | 调研依据 |
| --- | --- | --- | --- |
| 工程模板与公共包 | 生成独立工程，复用 AgentScope 装配、身份传递和追踪接入 | [应用怎样复用平台能力](#应用怎样复用平台能力) | [框架与生态](../research/agentscope-framework-and-ecosystem.md) |
| DSH 开发入口 | 从模板创建和修改源码，预览、发起评测与发布 | [从创建到发布](#从创建到发布) | [产品职责对照](../research/hiagent-and-agentkit.md) |
| 共享 AI 服务 | 统一应用声明、环境绑定与运行记录的接入约定 | [共享服务总览](shared-ai/overview.md) | [服务分工](../research/agentscope-shared-ai-services.md#services) |
| 模型与专用推理 | 接入对话模型和有明确输入输出的专用模型 | [模型接入](shared-ai/models.md) | [专用推理契约](../research/agentscope-shared-ai-services.md#specialized-models) |
| 企业知识 | 向应用返回调用者可读的文档片段与出处 | [知识检索](shared-ai/knowledge.md) | [检索与文档权限](../research/agentscope-shared-ai-services.md#knowledge-storage) |
| 会话与记忆 | 恢复原会话，按应用绑定长期记忆后端 | [会话与长期记忆](shared-ai/memory.md) | [记忆后端复审](../research/agentos-platform-audit.md#memory) |
| 资源注册与发现 | Nacos 登记 MCP、Skill、Prompt 和 Agent。公共包按管理面批准的环境绑定读取指定版本和端点。 | [资源登记与解析](shared-ai/registry.md) | [Nacos 接口复审](../research/agentos-platform-audit.md#registry) |
| 沙箱 | 隔离开发预览与单次脚本执行 | [预览与任务沙箱](shared-ai/sandbox.md) | [沙箱接入](../research/agentscope-shared-ai-services.md#platform-roles) |
| Agent 观测 | 关联发布版本、实际模型和工具轨迹 | [运行观测](shared-ai/observability.md) | [追踪接入](../research/agentscope-shared-ai-services.md#platform-roles) |
| Agent 评测 | 运行固定样例，为候选版本生成评分与发布依据 | [评测设计](shared-ai/evaluation.md) | [评分适配](../research/agentos-platform-audit.md#evaluation) |
| 业务工具 | 公共包核对契约并装配 AgentScope Toolkit。MCP Server 执行工具，源系统校验操作和数据权限。 | [工具详设](tools/design.md) · [工具图](../AgentOS-Design.html#tools) | [SDK 工具能力](../research/agentscope-tool-capabilities.md) |
| 横向管理面 | 维护目录与绑定，核验发布权和候选版本，登记分发范围 | [五层架构与管理面](#五层架构与管理面) | [资源与发布复审](../research/agentos-platform-audit.md) |
| 交付与运行 | 构建镜像、部署至指定主机、核对实际运行版本 | [从创建到发布](#从创建到发布) | [平台分工](../research/agentscope-shared-ai-services.md#platform-roles) |

工程模板、DSH、管理面与交付运行在形成独立详设时，由本索引链接到对应目录。

## 应用怎样复用平台能力

| 复用载体 | 平台如何交付 | 应用团队如何使用 |
| --- | --- | --- |
| 工程模板 | DSH 根据所选模板生成可读写的源码和 GitLab 工程。 | 创建后在原仓库演进，研发可直接接手。 |
| 公共开发包 | 平台发布带版本的适配代码，统一处理身份、资源和轨迹。 | 锁定依赖，自行选择升级和回归时间。 |
| 共享在线服务 | 服务方维护端点、容量、隔离和访问控制。 | 以本应用的环境绑定接入，同一服务可授权给多个应用。 |
| 版本化业务资源 | 资源负责人发布 MCP 工具定义、Skill 包或 Prompt 模板。 | 复用指定版本，分别验证和回退。工具请求交给实际 MCP Server。 |

源码中的**应用清单**声明需要什么。**环境绑定**给出获准的资源、版本、端点及凭据引用。**运行记录**凭应用 ID、发布版本和运行 ID 说明这一次实际用了什么。

## 从创建到发布

1. **创建与预览。** DSH 向管理面申请应用 ID，从模板生成工程，锁定公共包和资源版本。创建者在项目沙箱中以测试身份预览。
2. **评测候选版本。** DSH 或 CLI 发起独立任务，采集候选应用的回答与工具轨迹，用 OpenJudge 和规则评分。Langfuse 关联样例、实验与分数。
3. **核验与交付。** 管理面检查发布权、环境绑定、评测完整性与通过结果，并匹配候选提交和资源版本。通过后由 Jenkins 构建镜像、部署到指定主机。
4. **开放入口。** 健康与业务检查通过，管理面核对 Nacos 端点返回的发布标识，向获准人群或系统分发页面及 API。回退需核对真实运行的镜像与路由。要让旧版在切换失败时继续服务，须保留可访问的旧实例并验证回切。

**一次 E101 请求**从独立页面或 API 进入报警助手，后端调用设备 MCP 查询型号，检索当前员工可读的手册，返回附出处的建议。应用另行上报轨迹，可凭运行 ID 在 Langfuse 回查本次调用。

[框架选型依据](../research/agentscope-and-langchain-for-enterprise.md) · [平台职责的产品对照](../research/hiagent-and-agentkit.md)
