# 市面上有哪些智能体平台

调研日期为 2026 年 11 月 30 日。以火山引擎 HiAgent 和华为云智果 AgentArts 为参照，选取有官方产品或开发文档的代表性产品。下文的能力来自公开资料，未登录企业租户实测。分组反映各产品最值得对照的能力，部分产品横跨多组。

**国内通用企业平台可以先看腾讯云 ADP、阿里云百炼、百度千帆 AppBuilder、京东 JoyAgent 和讯飞星辰。** 五家都提供创建、扩展和交付智能体的入口。若重点是接管企业已有的 Agent 代码，火山引擎 AgentKit、阿里云 AgentRun 与 AWS Bedrock AgentCore 更值得比较。若重点是把智能体嵌入 ERP 或 CRM 的业务流程，金蝶苍穹 Agent 开发平台和 Salesforce Agentforce 提供了另一组样本。

## 什么样的产品算智能体平台

本次采用三个可从文档查证的条件。第一，团队可以定义或接入多个面向不同任务的智能体。第二，智能体可以使用知识、工具或业务系统执行任务。第三，产品提供可复用的运行或发布机制，让最终用户、业务系统或其他智能体实际调用。企业选型再看团队权限、版本、评测、运行记录和分发渠道。单一成品助手、单独的模型推理 API 或只提供编程接口的 SDK，均不足以单独证明厂商具备这套平台能力。

## HiAgent 和 AgentArts 各自适合拿来比较什么

| 参照产品 | 已公开的能力 | 可据此比较的问题 |
| --- | --- | --- |
| 火山引擎 HiAgent | 支持业务人员用提示词、知识库和插件搭建智能体；提供模型接入、评测、观测及私有化集成。官方还给出了企业知识引擎项目和 HiAgent 工作空间关联的配置步骤。[火山引擎发布说明](https://docs.volcengine.com/docs/Informationdynamics/DoubaoFoundationModeldailytokensusageexceeds500billionVolcanoEnginefullstackAIserviceupgradehelpsent?lang=zh) · [HiAgent 工作空间对接](https://docs.volcengine.com/docs/data-agent-private/connect-with-hi-agent?lang=zh) | 多个部门共用模型和知识时，平台怎样划分工作空间，又怎样评估已搭建的应用？ |
| 华为云智果 AgentArts | 提供低码编排、Managed Agents 和托管运行时。团队可以配置模型、提示词和工具让平台构建运行，也可以交付自己写好的容器镜像，由平台提供伸缩与隔离。官方更新记录将多项运行、观测和评估能力标为公测。[开发路径对照](https://support.huaweicloud.com/qs-agentarts/agentarts_04_0002.html) · [功能发布阶段](https://support.huaweicloud.com/wtsnew-agentarts/index.html) | 平台配置生成的 Agent 和研发团队独立交付的 Agent，能否使用同一套运行、观测和评估服务？ |

## 国内云厂商提供哪些搭建和运行能力

同样是搭建后发布，各家的交付对象有所不同。有的平台侧重用 API 给业务系统调用，有的侧重把应用交给员工、微信客户或智能体商店里的用户。

| 平台 | 怎样搭建、运行和发布 | 值得对照的业务场景 |
| --- | --- | --- |
| 阿里云百炼（Model Studio） | Flow Agent 提供两条开发路径。智能体可以自主调用知识库和 MCP 工具，固定步骤可以编排成工作流。新建智能体推荐 Agent 2.0，发布后通过 API 调用。钉钉、微信等内置分享渠道属于 Agent 1.0。[Flow Agent 概述](https://help.aliyun.com/zh/model-studio/flow-agent-introduction) · [分享渠道与版本说明](https://help.aliyun.com/zh/model-studio/share-an-application/) | 对于持续数十分钟的多文件分析，百炼另有 Managed Agents 服务，在服务端保存会话和事件，在独立沙箱中执行工具。跨运行保留工作文件需要开启沙箱持久化。可据此分别评估对话应用和长时任务的运行成本。[Managed Agents 运行机制](https://help.aliyun.com/zh/model-studio/managed-agents-introduction) |
| 百度智能云千帆 AppBuilder（百度千帆·Agent 开发平台） | 自主规划 Agent 可配置模型、组件和知识库，工作流 Agent 按编排步骤执行。另有多智能体模式，由主 Agent 拆分任务，并可复用已建的自主规划 Agent。自主规划应用发布后可以通过应用 API 调用，也能分发到网页、微信客服等渠道。[创建方式](https://cloud.baidu.com/doc/qianfan/s/Lmh4stuli) · [多智能体协同](https://cloud.baidu.com/doc/qianfan/s/Nmh4stsf3) · [发布配置](https://cloud.baidu.com/doc/qianfan/s/nmh4stss3) | 对需要核对企业制度或手册的知识助手，可在发布时开启原文和文档页截图展示。若还要交付独立界面，已发布的自主规划 Agent 可转为秒哒插件，再用它开发网页或小程序。[知识来源展示](https://cloud.baidu.com/doc/qianfan/s/nmh4stss3) · [发布至秒哒](https://cloud.baidu.com/doc/qianfan/s/umlg9vhrs) |
| 腾讯云智能体开发平台（Tencent Cloud ADP） | 可创建标准智能体、多智能体、单工作流，或采用 Claw 模式在独立工作空间运行代码和调用工具。发布的应用可通过 API、SDK 接入现有系统。智能工作台支持通过对话修改应用、生成评测集并分析历史对话。[产品概述](https://cloud.tencent.com/document/product/1759/104193/) · [对话式开发与调优](https://cloud.tencent.com/document/product/1759/137902) | 同时服务内部员工与外部客户时，可分别验证企业微信机器人和微信客服。已发布应用绑定微信客服后可回复客户消息；腾讯还支持将渠道设为仅用于调试，先在真实入口验证交互，再向正式渠道发布。[可接入渠道](https://cloud.tencent.com/product/adp) · [微信客服接入步骤](https://cloud.tencent.com/document/product/1759/122567) · [调试渠道发布记录](https://cloud.tencent.com/document/product/1759/104191) |
| 京东云 JoyAgent 智能体平台 | 可配置知识库、自定义插件、MCP 和工作流，将智能体发布为网页。平台还提供智能体商店以及面向开发者的资源中心。[官方文档](https://docs.jdcloud.com/cn/agents/introduction) | 适合对照企业如何同时运营两类目录：员工查找可用的智能体，开发者查找可复用的技能、提示词和模型。[智能体商店](https://docs.jdcloud.com/cn/agents/agent-center) · [资源中心入口](https://docs.jdcloud.com/cn/agents/introduction) |
| 科大讯飞星辰 Agent 开发平台 | 用提示词创建指令型助手，或在工作流中连接工具和知识库。可发布为 H5 页面或 API，发布管理中可查看工作流运行记录。[平台介绍](https://www.xfyun.cn/doc/spark/Agent01-平台介绍.html) · [开发指南](https://www.xfyun.cn/doc/spark/Agent03-开发指南.html) · [运行记录](https://www.xfyun.cn/doc/spark/Agent06-FAQ.html) | 适合比较同一项业务能力如何交付为可直接访问的页面，以及供已有系统集成的接口。 |

## 面向研发团队的开发与运行平台

这里的交付物通常是一段 Agent 代码或一个镜像。对已有自研应用的团队，更有辨识度的问题是代码如何部署、工具凭证由谁管理、一次失败的调用能追踪到哪一步。

| 平台 | 可以实际交付什么 | 值得比较的能力 |
| --- | --- | --- |
| 火山引擎 AgentKit | 使用 Studio、CLI 或 VeADK 开发部署，也有存量 Agent 迁移路径。 | 将已有 REST API 接入 MCP 网关，管理工具凭证，并查看运行记录和评测结果。适合与同厂 HiAgent 分别研究代码托管和企业应用搭建。[AgentKit 开发与部署指南](https://docs.volcengine.com/docs/agentkit?lang=zh) |
| 阿里云 AgentRun | 托管自研智能体，支持与 AgentScope、LangChain 等框架配合，并提供沙箱。 | 适合研究已有服务如何复用模型网关、工具、权限和运行监控。同厂百炼还提供独立的 Managed Agents 服务，产品选型时应明确具体服务名。[AgentRun 产品文档](https://help.aliyun.com/zh/agentrun/what-is-agentrun) · [百炼 Managed Agents](https://help.aliyun.com/zh/model-studio/managed-agents-introduction) |
| AWS Amazon Bedrock AgentCore | 将使用不同框架和模型的 Agent 以代码包或容器方式部署到 Runtime。 | 可分别使用工具网关、身份服务、记忆、运行追踪和评测。适合研究企业已有多个技术栈时，哪些基础服务可以统一。[AgentCore 官方 FAQ](https://aws.amazon.com/bedrock/agentcore/faqs/) |
| Google Cloud Gemini Enterprise Agent Platform | 从可视化 Agent Studio 或代码开发工具 ADK 起步，在托管运行时部署，接入会话与记忆。 | 同一产品覆盖智能体身份、工具注册、网关策略和质量评估。Google 将面向员工的 Gemini Enterprise app 和面向开发者的 Agent Platform 分别提供。[平台架构](https://docs.cloud.google.com/gemini-enterprise-agent-platform/agents?hl=en) · [产品区别](https://cloud.google.com/gemini-enterprise/faq) |
| Microsoft Foundry Agent Service | 可以配置 Prompt Agent，也可以提交自研代码作为 Hosted Agent，由平台提供服务端点。 | 工具集可跨 Agent 复用，结合 Entra 身份、角色权限和调用链追踪。适合与下文面向业务搭建者的 Copilot Studio 对照。[Foundry Agent Service](https://learn.microsoft.com/en-us/azure/foundry/agents/overview) |
| LangSmith Deployment | 在 LangSmith Agent Server 上运行自行开发的智能体，可选厂商云、客户云或自建基础设施。 | 适合研究状态持久化、流式输出和部署管理。以 LangChain / LangGraph 编写业务逻辑的团队，可把具体的平台产品落到 LangSmith Deployment 上考察。[部署概览](https://docs.langchain.com/langsmith/deploy-overview) · [已部署助手的配置](https://docs.langchain.com/langsmith/configuration-cloud) |

## 可直接搭建应用的平台

| 平台 | 可以实际交付什么 | 纳入调研的理由 |
| --- | --- | --- |
| Dify | 同一个 Agent 能独立发布为 Web 应用、通过服务 API 调用，也能作为工作流中的一个步骤。支持云服务和自托管。[Agent 文档](https://docs.dify.ai/en/self-host/use-dify/build/new-agent/overview) · [官方项目](https://github.com/langgenius/dify) | 适合研究哪些步骤应由业务流程固定，哪些步骤可以交给 Agent 自主调用工具。 |
| FastGPT | 把企业 HTTP 接口封装为工具，供对话 Agent 或工作流调用；发布的应用可通过应用密钥接入业务系统。也有自部署路径。[HTTP 工具](https://doc.fastgpt.cn/guide/build/tools/http_tools) · [应用 API](https://doc.fastgpt.cn/openapi/intro) · [Agent 技能与自部署说明](https://doc.fastgpt.cn/zh-CN/guide/build/skill/integration) | 适合研究如何从企业知识问答扩展到执行具体业务动作，并在已有工作流中复用该能力。 |
| 扣子编程（中国大陆） | 能搭建智能体，并发布到社交渠道或作为 HTTP API 调用。自 2026 年 11 月 30 日起，现行企业标准版和旗舰版暂停新客户下单，已购客户的使用和续费按补充公告执行。[API 介绍](https://docs.coze.cn/developer_guides_coze_api_overview) · [企业套餐补充公告](https://docs.coze.cn/enterprise-plan-adjustment-notice) | 适合研究面向创作者的搭建和分发体验。新客户做采购比较时需要单独看套餐状态。 |

## 扎根企业业务系统的平台

| 平台 | 智能体如何进入业务 | 适合比较什么 |
| --- | --- | --- |
| 金蝶苍穹 Agent 开发平台 | 通过模板、拖拽配置或 SDK/API 对接企业 SaaS 数据与流程，支持多工具调用，并提供权限管理、日志追踪和业务指标观测。[苍穹 Agent 开发平台](https://www.kingdee.com/products/cosmic_ai_services.html) | 企业管理软件如何把业务数据、流程和用户权限提供给智能体，尤其适合 ERP 场景。 |
| Microsoft Copilot Studio | 低代码构建智能体和工作流，连接组织数据与系统，发布到 Teams、Microsoft 365 Copilot 或网站等渠道。[Copilot Studio 概述](https://learn.microsoft.com/en-us/microsoft-copilot-studio/fundamentals-what-is-copilot-studio) | 业务人员如何搭建助手，以及员工如何在已有办公入口使用它。 |
| Salesforce Agentforce | 在 Agentforce Studio 内构建、测试和监控智能体。可把 Flow 或 Apex 类定义为动作，也可由既有业务流程触发已启用的 Agent。[Agentforce Studio](https://help.salesforce.com/s/articleView?id=ai.agent_builder_studio.htm&language=en_US&type=5) · [定义动作](https://developer.salesforce.com/docs/ai/agentforce/guide/ascript-ref-actions.html) · [从业务流程调用](https://developer.salesforce.com/blogs/2025/04/invoke-agentforce-agents-with-apex-and-flow) | CRM 中有两种接入方向值得借鉴。智能体可以调用业务动作，业务流程也可以在适当节点调用智能体。 |

## 对企业自建平台的启发

结合当前项目“共享 AI 服务、业务团队独立开发、统一管理与分发”的目标，建议先选三组样本。研发托管看 **AgentArts 和 AgentKit**，跟踪一个自研 Agent 从提交代码或镜像到输出运行记录的全过程；资源复用和应用分发看 **HiAgent 和 JoyAgent**，分别研究开发者如何获得授权知识、员工如何找到已上线的应用；业务整合看 **腾讯云 ADP 和金蝶苍穹**，分别研究办公渠道的用户入口，以及业务系统的数据和权限如何进入一次 Agent 任务。这样每组比较都能回答一个具体的架构问题。[项目总体架构](../architecture/overview.md)
