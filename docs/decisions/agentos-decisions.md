# AgentOS 当前决策

**设计基准 · 2026-12-03**　[总体设计](../architecture/overview.md) · [共享 AI 服务设计](../architecture/shared-ai/overview.md) · [离线架构图](../AgentOS-Design.html#decisions) · [部署与开发组件清单](../deployment/agentos-components.md)

“已有”指团队确认已部署。“已选待接入”指已定方案，仍需内网联调。“拟建设”指需要企业实现。“优先试点”指推广取决于试验结果。“备选”指适用于特定条件。待确认的基础设施事项包括企业身份对接方式，以及镜像仓库的产品、地址和主机拉取权限。

| 能力 | 当前决定 | 选择理由 | 状态 | 验证条件与依据 |
| --- | --- | --- | --- | --- |
| **开发入口与应用** | DSH 仅用于开发。业务 Agent 独立交付，页面和 API 共用一个 AgentScope Python 后端。 | 团队能从模板起步，也能接手源码修改循环。 | 已有 DSH。AgentScope 2.0.12 已选待接入。开发插件、模板与公共包拟建设。 | 从模板生成工程，用两个入口访问同一后端并验证调用权。 [框架比较](../research/agentscope-and-langchain-for-enterprise.md) |
| **大模型** | vLLM 提供推理，LiteLLM 暴露 OpenAI 兼容接口。 | 复用现网模型路由与应用凭据。 | 已有 vLLM、LiteLLM。 | 验证流式响应、工具调用和按应用计量。 [模型接入](../research/agentscope-shared-ai-services.md#services) |
| **专用推理** | 基于 FastAPI 模板交付任务 API。按精度验证选择 ONNX Runtime 或原框架。 | 图像、特征及结构化预测结果可按任务单独定义和版本化。 | 拟建设专用推理服务。 | 用真实样本对照训练端结果，验证延迟、受控路由及回退。 [专用模型](../research/agentscope-shared-ai-services.md#specialized-models) |
| **知识检索** | 优先接 WeKnora，沿用已有知识库的实际索引。 | 应用可复用手册及出处，由权限适配限制检索范围。 | 已有 WeKnora、Milvus、ES。权限适配拟建设。 | 验证不同员工可见范围、撤权生效与引用原文授权。 [检索范围](../research/agentscope-shared-ai-services.md#knowledge-storage) |
| **会话恢复** | AgentScope SQL 存储接 PostgreSQL。 | 关系存储可恢复原会话并复用现有设施。 | 已有 PostgreSQL、pgvector。SQL 存储已选待接入。 | 验证重启恢复、同用户跨应用访问被拒，并核实数据库及扩展版本。 [会话存储](../research/agentscope-shared-ai-services.md#knowledge-storage) |
| **长期记忆** | 共享服务试点 OpenViking。单应用私有工作区可选 ReMe。 | 共享服务和应用内工作区有不同的隔离与运维需求。 | OpenViking 优先试点。ReMe 备选。 | 按应用绑定单一自动记忆后端，验证跨用户隔离、更正、遗忘及旧值误召回。 [记忆复审](../research/agentos-platform-audit.md#memory) |
| **资源注册与发现** | Nacos 3.3.1 统一登记 MCP、Skill、Prompt、Agent。 | 一个目录可提供跨类型发现、版本化资源和 Agent 端点。 | 已选待接入。 | 实测 Python 适配、ARD 搜索、固定版本读取和 RAD 端点与真实部署一致。 [四类资源](../research/agentos-platform-audit.md#registry) |
| **沙箱** | OpenSandbox 使用 Docker 后端，区分项目预览和单任务执行。 | 两类任务有不同的身份、文件范围与生命周期。 | 已选待接入。入口鉴权与配额拟建设。 | 验证跨项目隔离、资源限制、产物权限和超时回收。 [隔离与运行](../research/agentscope-shared-ai-services.md#platform-roles) |
| **观测** | OpenTelemetry 对接 Langfuse，按运行关联实际调用。 | 用一次请求的轨迹定位模型、检索和工具问题。 | 已有 Langfuse。公共包追踪接入拟建设。 | 从运行 ID 回查应用版本及跨服务调用。 [观测接入](../research/agentscope-shared-ai-services.md#platform-roles) |
| **评测** | DSH 或 CLI 启动，OpenJudge 配合规则评分，Langfuse 保存实验。 | 复用评分器与批量执行，平台只补运行数据适配和结果关联。 | OpenJudge 已选待接入。适配拟建设。 | 验证工具轨迹转换、裁判一致性、漏评识别和候选版本匹配。 [评分复审](../research/agentos-platform-audit.md#evaluation) |
| **发布与运行** | 管理面核验权限和评测，Jenkins 构建并部署到指定 Linux 主机的 Compose 项目。 | 把发布决策、实际部署位置和分发范围关联到同一版本。 | 已有 GitLab、Jenkins、Linux、Docker、Compose。管理面拟建设。 | 确认企业身份对接、镜像仓库。核对部署健康与可用入口，验证失败时真实路由回切。 [运行与分发](../research/agentscope-shared-ai-services.md#registry) |

**发布验收**以候选提交和锁定的资源版本为单位。管理面核验必需样例完整、指标通过且结果匹配，再放行构建部署。Jenkins 只承担镜像构建与部署。分发前另行核对服务健康、实际发布标识和可访问入口。[发布门槛与实验结果](../research/agentscope-shared-ai-services.md#evaluation)

Higress、RocketMQ 和 DojoZero 暂缓引入。若多个应用反复为同一类 HTTP 接口编写 MCP 适配，再评估 Higress。若停机期间的报警需要补处理，再评估 RocketMQ。若固定样例难以检验 Agent 在连续事件中的判断，再评估 DojoZero。
