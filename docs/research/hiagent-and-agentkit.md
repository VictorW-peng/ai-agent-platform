# 火山引擎 HiAgent 与 AgentKit：功能与架构调研

核对日期为 2026 年 12 月 1 日。依据火山引擎的产品发布原文、开发与运维文档及官方 SDK 整理。报告给出公开可核实的产品结构和调用关系，未登录商业租户实测。架构图按职责重绘；示例中的业务系统和分工用于说明如何采用这些能力。

**HiAgent 的核心管理对象是企业中的数字员工，AgentKit 的核心管理对象是可运行的 Agent 服务及其依赖。** 前者把员工入口、智能体中心、开发运维和上岗后的改进串起来；后者把开发工程、运行版本、工具凭证、模型服务和执行记录串起来。二者都支持搭建应用、复用资产和评测。公开文档足以比较职责，尚不足以确认 HiAgent 内部以 AgentKit 作为必经运行层。[HiAgent 工作站发布](https://www.toutiao.com/article/7586893976351801862/) · [2026 年产品升级](https://mp.weixin.qq.com/s/Vnv68cHAWfcX2CnszWR6Qg) · [AgentKit 组件说明](https://docs.volcengine.com/docs/agentkit/what-is-agentkit?lang=zh)

## HiAgent

HiAgent 面向需要统一建设、交付和运营数字员工的企业。员工在同一工作空间发起任务，业务与研发团队制作岗位智能体，运营人员根据真实执行记录评估效果并修订能力。火山引擎在 2025 年 12 月 18 日发布“1+N+X”工作站，2026 年 6 月 23 日发布 HiAgent 3.0，后者重点升级智能体持续改进和数字员工全生命周期管理。[火山引擎工作站发布原文](https://www.toutiao.com/article/7586893976351801862/) · [2026 FORCE 大会](https://www.volcengine.com/event/force-2606) · [火山引擎 3.0 发布原文](https://mp.weixin.qq.com/s/Vnv68cHAWfcX2CnszWR6Qg)

### “1+N+X”的交付结构

| 组成 | 谁用、解决什么问题 | 官方公开的机制 |
| --- | --- | --- |
| **1 · AgentSphere 统一交互入口** | 一线员工从一个工作空间提出需求、跟进任务、修改产物。不同岗位可以把自己的待办、客户看板等放到画布上。 | 生成式画布支持人与多个智能体协作，意图策略将需求映射到执行动作。官方以 A2A 说明跨智能体协同，以 A2A 和 MCP 说明智能体及业务系统的集成。[工作站发布原文](https://www.toutiao.com/article/7586893976351801862/) |
| **N · 智能体中心及通用助手** | 业务团队选用办公、写作、审核等通用助手，管理员将分散在不同系统的智能体纳入统一管理。 | 同一中心可注册、调度和管理厂商预置、企业自建及第三方智能体。内容洞察示例将检索、分析和报告交给不同子智能体协作完成。[工作站发布原文](https://www.toutiao.com/article/7586893976351801862/) |
| **X · 业务智能体开发运维平台** | 企业按岗位流程搭建专用智能体。业务人员配置流程和知识，研发人员通过代码接入既有工具及系统，运营团队跟进上线效果。 | 以模板和 MCP 工具起步，支持低代码与高代码混合开发。通过评测后可灰度或分环境发布，再将线上观测数据送回优化环节。[工作站发布原文](https://www.toutiao.com/article/7586893976351801862/) |

例如，在员工发起内容洞察任务的案例里，AgentSphere 接收需求，智能体中心调度检索、分析、报告等专家，员工在工作空间使用产物。负责这些智能体的团队可以独立更新工具、评测和发布版本。这个例子说明了两条不同的工作流：一次业务请求经过入口和智能体，一次能力变更经过开发、评测和发布。[工作站发布原文](https://www.toutiao.com/article/7586893976351801862/) · [v2.2.0 发布记录](https://www.volcengine.com/news/detail/16)

### 从能力开发到效果回流

下表按一个业务智能体从创建到迭代的过程整理公开能力。各行描述逻辑职责，不能据此确定进程、集群或数据库如何部署。

| 环节 | 可由一手资料确认的能力 | 对企业平台设计的启示 |
| --- | --- | --- |
| 模型与业务知识 | 官方白皮书说明可适配豆包及第三方模型，用提示词、知识库、插件和工作流构建应用。v2.2.0 的工作流节点可调用视觉理解、文生图模型，知识侧可对接外部解析服务与数据源。[火山引擎与 IDC 白皮书，第 6.4 节](https://pdf.dfcfw.com/pdf/H3_AP202501091641873256_1.pdf#page=69) · [v2.2.0 发布记录](https://www.volcengine.com/news/detail/16) | 模型配置、知识库和工具适合成为可独立维护、供多个岗位智能体复用的资产。 |
| 工具、编排与代码扩展 | 官方 Python SDK 示例按工作空间、工具 ID 和知识库 ID 获取已有资源，通过应用凭据调用已发布智能体，并将工具、智能体、知识检索器包装为 LangChain 可调用组件。SDK 同时提供工作流、评测和观测 API。[Python SDK 示例](https://github.com/volcengine/hiagent-python-sdk/blob/main/README.zh_CN.md) · [API 源码目录](https://github.com/volcengine/hiagent-python-sdk/tree/main/libs/api/hiagent_api) | 平台对外暴露可组合的资源契约，高代码应用可以使用平台已有资产。该示例能证明 LangChain 互操作，无法确定服务端编排内核。 |
| 评测、上线与运营 | 在 v2.2.0 中，评测任务可将对象输出、评测集字段和规则变量关联起来。自动化任务可采集线上链路和日志，并进行清洗、增强和标注。工作站发布材料还说明支持灰度、多环境发布。[v2.2.0 发布记录](https://www.volcengine.com/news/detail/16) · [工作站发布原文](https://www.toutiao.com/article/7586893976351801862/) | 让线上失败样本进入评测集，下一次发布前复测同类任务，使质量变化可追踪。 |
| 3.0 的运行与改进 | 官方以合同审核演示分布式 Harness 与 Learning Loop：记录审核执行轨迹和人工反馈，用历史合同检验改动，再将经验证的执行链路封装为可复用的 Skill。数字员工管理覆盖招聘、上岗前考核、上岗后的调度协同与交付。演示呈现了改进流程，生产环境中变更的审批和生效策略仍需按交付版本核实。[火山引擎 3.0 发布原文](https://mp.weixin.qq.com/s/Vnv68cHAWfcX2CnszWR6Qg) | 建模时分别记录一次任务执行、一次质量反馈、一次能力版本变更，便于审核哪些调整真正改善了业务结果。 |

**部署与开源边界。** 火山引擎与 IDC 的白皮书明确提及 HiAgent、知识库与大模型的全栈私有化方案。开源的 Python SDK 给出了客户端接入和面向外部框架的组件示例。可从这些材料确认企业有私有化交付和二次开发两条路径，3.0 各模块的离线依赖、部署拓扑和许可范围仍需按实际交付方案核实。[白皮书，第 6.4 节](https://pdf.dfcfw.com/pdf/H3_AP202501091641873256_1.pdf#page=71) · [官方 Python SDK](https://github.com/volcengine/hiagent-python-sdk)

### HiAgent 逻辑架构

```mermaid
flowchart TD
    Employee["员工 / 业务团队"] --> Portal["AgentSphere · 任务入口与协作画布"]
    Portal --> Center["智能体中心 · 发现、纳管与调度"]
    Center --> Workers["通用 / 企业自建 / 第三方智能体"]
    Workers --> Output["业务结果与产物"]
    Output --> Employee
    Dev["开发运维平台 · 模型、知识、工具与编排"] --> Test["调试、评测与发布"]
    Test -->|交付岗位智能体| Center
    Workers -.-> Feedback["执行轨迹、日志与业务反馈"]
    Feedback -.->|形成评测样本与改进依据| Dev
```

图中实线表示使用或交付关系，虚线表示运营反馈。外部智能体纳入目录后可以被调度，具体程序仍在哪里运行，应以接入方式为准。[工作站架构](https://www.toutiao.com/article/7586893976351801862/) · [HiAgent SDK 接入示例](https://github.com/volcengine/hiagent-python-sdk/blob/main/README.zh_CN.md)

## AgentKit：从业务代码到可调用的智能体服务

AgentKit 最重要的管理对象是 **Runtime（智能体运行时）**。开发者提交代码或镜像，并配置模型、身份、网络和关联资源。平台据此提供可发布、可调用、可观测的服务。应用开发框架 VeADK 负责在代码里组织 Agent；AgentKit 的 SDK 和 CLI 负责把工程接入平台、部署和调用。已有框架可以按运行时的服务接口适配，业务编排逻辑可以继续由原团队维护。[运行时概述](https://docs.volcengine.com/docs/agentkit/agent-runtime-overview?lang=zh) · [官方 SDK 与 CLI](https://github.com/volcengine/agentkit-sdk-python) · [VeADK](https://github.com/volcengine/veadk-python)

**已有工程的迁移边界。** 以 LangGraph Server 为例，迁移工具可在原服务旁增加 AgentKit 协议路由，同时保留原有会话和流式接口。只有低代码配置可供迁移时，工具按业务语义重新生成工程；数据、凭证和执行效果要逐项核对。这一区别直接影响既有业务调用方和用户团队的迁移工作量。[存量迁移原理与框架差异](https://docs.volcengine.com/docs/agentkit/how-existing-agent-migration-works?lang=zh)

**平台治理。** 火山引擎在 2026 年 6 月发布了 Policy 和 Registry。前者约束 Agent 在身份、权限和策略范围内执行，后者面向 Agent、Skills 和工具的注册与发现。在开发文档中可进一步查证的管理对象有 A2A 空间、MCP 工具集、技能空间和访问规则；它们的协议、适用对象和配置入口各有区别。[火山引擎大会发布原文](https://mp.weixin.qq.com/s/Vnv68cHAWfcX2CnszWR6Qg) · [A2A 中心](https://docs.volcengine.com/docs/agentkit/a2a-center-overview?lang=zh) · [访问规则](https://docs.volcengine.com/docs/agentkit/create-access-rules?lang=zh)

### AgentKit 的功能与职责

| 功能 | 开发者或平台管理员实际能做什么 |
| --- | --- |
| 创建与配置 | 通过 Studio 配置模型、提示词和工具，在线调试后发布到 Runtime；用 CLI 部署自有工程；或用 Harness 模板将模型、工具、技能、知识、记忆和鉴权写进声明式配置 `harness.yaml`。三条路径允许团队选择维护配置还是维护程序。[Studio](https://docs.volcengine.com/docs/agentkit/building-and-deploying-agents-using-agentkit-studio?lang=zh) · [CLI 部署](https://docs.volcengine.com/docs/agentkit/creating-runtime-via-cli-tool?lang=zh) · [Harness](https://docs.volcengine.com/docs/agentkit/create-harness?lang=zh) |
| 部署与运维 | Runtime 承载代码或镜像，管理服务入口、版本、实例、网络和运行身份，支持弹性伸缩、最小常驻实例和单实例并发配置；发布可以先分配部分流量，也可回滚到历史版本。[灰度与回滚](https://docs.volcengine.com/docs/agentkit/Releasing_runtimes?lang=en) 以 Studio 快速开始为例，开通流程涉及函数服务、API 网关、镜像仓库和跨服务授权。自建系统评估这一模式时，要同时考虑这些平台依赖。[Runtime](https://docs.volcengine.com/docs/agentkit/agent-runtime-overview?lang=zh) · [实例配置](https://docs.volcengine.com/docs/agentkit/Updating_instance_configurations?lang=zh) · [开通与部署](https://docs.volcengine.com/docs/agentkit/quick-start-with-agentkit?lang=zh) |
| 模型与工具网关 | 将已有 REST/OpenAPI 或 MCP 服务提供给 Agent，集中做认证、路由、协议转换和凭证注入。模型网关可管理供应商密钥，并按权重路由模型组。工具实现和业务数据仍可留在企业现有系统。[网关](https://docs.volcengine.com/docs/agentkit/mcp-overview?lang=zh) |
| 身份与访问规则 | 可分别约束谁能进入某个 Agent、谁能调用某个 MCP 工具；支持按用户、部门、用户组配置规则并模拟判定。运行时访问云资源还可使用 IAM 角色。入口授权、工具授权和后端服务自身的业务授权是三个不同决策。[访问规则](https://docs.volcengine.com/docs/agentkit/create-access-rules?lang=zh) · [运行时身份](https://docs.volcengine.com/docs/agentkit/agent-runtime-overview?lang=zh) |
| 会话、记忆与知识 | Session ID 标识一次会话；短期上下文承载该会话的消息与交互内容，持久化由会话管理承担；长期记忆用于跨会话召回。企业知识库则存放、检索业务资料，例如设备规程。同一任务可同时用到这三类数据。[会话与记忆架构](https://docs.volcengine.com/docs/agentkit/ai-dialog-three-layer-memory-architecture-session-short-term-and-long-term?lang=zh) · [知识库与集成入口](https://docs.volcengine.com/docs/agentkit?lang=zh) |
| Skills 与沙箱 | Skill 可封装 SOP、说明、脚本及资源，在技能空间中组织、版本化，并供多个 Agent 引用。需要运行代码、执行命令或使用浏览器时，可申请基于 microVM 的隔离沙箱。沙箱实例有生命周期，长期保留的文件或业务记录应有独立存储安排。[Skills](https://docs.volcengine.com/docs/agentkit/skills-overview?lang=zh) · [沙箱模板](https://docs.volcengine.com/docs/agentkit/tool-overview?lang=zh) |
| 多 Agent 协作与发现 | A2A 中心以空间和 Agent Card 管理符合协议的智能体服务。调用者可发现其能力、服务端点及鉴权信息，再把任务委派给对应 Agent。MCP 主要解决“可调用哪些工具”，A2A 主要解决“可将任务交给哪个智能体”。[A2A 中心](https://docs.volcengine.com/docs/agentkit/a2a-center-overview?lang=zh) · [注册与调用示例](https://docs.volcengine.com/docs/agentkit/quick-access-a2a-center?lang=zh) |
| 观测与评测 | 基础监控看 Runtime、网关、工具等资源的请求数、错误和时延；应用观测看一次任务的会话和调用链；日志用于排查具体事件。效果评估可组合数据集、评估器和评测对象，也可从 Trace/轨迹取样。资源健康和任务完成质量可分别衡量。[观测概览](https://docs.volcengine.com/docs/agentkit/observability-overview?lang=zh) · [评估实验](https://docs.volcengine.com/docs/agentkit/create-evaluation-experiment?lang=zh) |

### AgentKit 逻辑架构

下图按组件职责重绘。上方是创建与发布路径，下方是一次运行可能使用的服务。连线表示公开的调用或关联能力，各组件按任务接入。[运行时](https://docs.volcengine.com/docs/agentkit/agent-runtime-overview?lang=zh) · [平台模块](https://docs.volcengine.com/docs/agentkit?lang=zh) · [A2A 注册与发现](https://docs.volcengine.com/docs/agentkit/a2a-center-overview?lang=zh)

```mermaid
flowchart TD
    Build["Studio / Harness 配置 / 自研代码与镜像"] -->|配置、部署、发布版本| Run["Agent Runtime · 运行业务 Agent"]
    Caller["业务系统 / 自有前端"] -->|调用已发布端点| Run
    Run --> GW["工具或模型网关"]
    GW --> External["企业 API / MCP 服务 / 模型端点"]
    Run --> Context["会话、长期记忆、企业知识检索"]
    Run --> Skills["按需加载版本化 Skill"]
    Run --> Sandbox["临时隔离沙箱"]
    Run --> A2A["A2A 中心发现其他 Agent，再委派任务"]
    Run -.-> Ops["运行指标、日志、调用链"]
    Ops -.-> Eval["选取样本做评测"]
```

**以设备异常分析为例。** 工程师把异常判定逻辑和任务步骤写在自己的 Agent 后端，以代码或镜像发布。业务前端调用运行时，Agent 按任务需要检索设备规程，通过网关调用 MES 的设备履历接口，必要时在沙箱里处理趋势文件，最后把结果返回前端。MES 继续负责设备数据和业务权限，Agent 团队负责判断何时查履历，平台负责运行、受控访问和追踪。这是基于公开组件组合的示例。[Runtime](https://docs.volcengine.com/docs/agentkit/agent-runtime-overview?lang=zh) · [网关](https://docs.volcengine.com/docs/agentkit/mcp-overview?lang=zh) · [沙箱](https://docs.volcengine.com/docs/agentkit/tool-overview?lang=zh)

## 对照到企业自建平台

| 设计问题 | HiAgent 的参考点 | AgentKit 的参考点 |
| --- | --- | --- |
| 谁能找到并使用一个 Agent？ | 员工按任务进入 AgentSphere，从统一入口协作、使用产物。 | 程序可用 A2A 中心发现符合协议的 Agent，也可直接调用已发布服务。员工目录与服务注册可以共用元数据，但服务的访问地址和面向人的业务说明各有用途。 |
| 业务逻辑维护在哪里？ | 岗位助手可以用模板、工具、工作流搭建，已有应用也能通过 SDK 使用平台能力。 | 自研代码或镜像作为后端交付物，部署配置、关联的工具和权限随环境管理。对于已有独立前端的业务，前端可以继续调用后端服务。 |
| 公共服务应该放在哪里？ | 知识、工具、模型和助手可以按工作空间提供给场景团队。 | 平台可以负责工具发现、鉴权、路由和观测，企业系统继续执行原有 API。例如查询工单的逻辑归工单系统维护，不必为了接入 MCP 再写一份。 |
| 怎样知道更新是否有效？ | 重点追踪岗位任务、业务反馈、上岗考核和效果改进。 | 重点关联发布版本、调用链、资源健康与评估实验。用同一批历史案例复测，才能比较版本对业务结果的影响。 |

对本项目既定的独立前后端源码交付方式，较自然的映射是：**业务团队拥有 Agent 循环、编排和场景代码，平台团队维护共享服务、版本登记与观测，业务运营方管理入口、使用范围和效果反馈。** 若现有 Agent 已在自己的环境中稳定运行，先接入目录、权限和观测即可；需要统一部署与伸缩的场景，再采用 Runtime 托管。这里描述的是本项目可采用的架构选择，厂商间的产品依赖和企业私有化拓扑仍应依据相应交付文档判断。[项目总体架构](../architecture/overview.md) · [HiAgent SDK](https://github.com/volcengine/hiagent-python-sdk) · [AgentKit Runtime](https://docs.volcengine.com/docs/agentkit/agent-runtime-overview?lang=zh)
