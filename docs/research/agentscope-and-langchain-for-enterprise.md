# 企业自建智能体平台，选 AgentScope 还是 LangChain

2026 年 12 月 1 日。按纯开源、内网部署、从零开发考虑。AgentScope 的具体能力以 Python 2.0.12、Java 2.0.5 为参照。

**如果要让多个团队在同一套服务上开发和运营助手，我建议先选 AgentScope Python。** 采用它的理由是，团队可以从一个已有聊天、会话、知识库、工具和资源共享的应用开始改。若公司自己已经做好这些功能，只想给某个业务系统加智能能力，LangChain 或 LangGraph 同样值得优先选。两边主要节省的是不同的开发工作。[AgentScope Python 定版说明](https://github.com/agentscope-ai/agentscope/blob/v2.0.12/README.md) · [LangChain 和 LangGraph 的分工](https://docs.langchain.com/oss/python/concepts/products)

## 从一个助手走到一个平台，工作多在哪里

写一个内部助手，开发者先解决两件事：让模型理解员工的问题，给模型几个查资料或办事的工具。这一步两边都能完成。等多个团队要用同一套服务，开发者还要决定员工从哪里打开助手、历史对话存在哪里、哪份资料可以共享、谁有权修改助手，以及任务中断后怎么继续。选型的差距主要出现在这些工作上。

| 交付给公司的东西 | 用 AgentScope Python 怎么做 | 用纯开源 LangChain 生态怎么做 |
| --- | --- | --- |
| 一个员工能实际使用的助手 | 从仓库里的 Web 界面和后端起步，配置模型、工具和知识库，复用已有的会话和文件索引。 | 用 LangChain 编写助手，用自有服务或 Aegra 提供访问接口，再选择界面和知识检索方案。Aegra 已经提供会话、运行、持久化、流式输出和人工中断。[AgentScope 服务](https://github.com/agentscope-ai/agentscope/blob/v2.0.12/README.md) · [Aegra](https://github.com/aegra/aegra) |
| 让一组员工共同使用助手和资料 | 服务已经识别助手、知识库等共享对象。开发者把“哪些员工能用、哪些人能改”的规则接进去，查询和列出资源时可以复用同一套判断。 | Aegra 允许校验员工身份，把部门和角色交给授权代码。团队要选用或开发知识库，再打通助手、知识库、员工端页面之间的共享规则。若企业已有统一知识平台，这项工作可能很小。[AgentScope 权限接口](https://github.com/agentscope-ai/agentscope/blob/v2.0.12/src/agentscope/app/access/__init__.py) · [共享机制](https://docs.agentscope.io/latest/en/deploy/sharing) · [Aegra 鉴权](https://docs.aegra.dev/guides/authentication) |
| 让一笔业务按要求办到底 | 可以让助手使用工具、请求人工确认、按步骤处理，Python 的 SOP 功能在所核对的发行版中标为实验性。 | LangGraph 让工程师把每一步、分支和等待条件写进代码，配置持久化后可以从保存的进度恢复。这适合流程规则经常变更、业务方要知道每笔任务走到哪一步的系统。[AgentScope 发行版](https://github.com/agentscope-ai/agentscope/blob/v2.0.12/README.md) · [LangGraph 状态与恢复](https://docs.langchain.com/oss/python/langgraph/persistence) |

例如，一个员工调离设备部之后，理论上仍能用公司手册助手，同时应失去设备部内部资料的访问权。AgentScope 已经留好了检查“谁能访问这个知识库”的位置。企业需要提供员工的真实身份、最新部门关系和相应规则。默认身份入口只读取请求头，默认共享策略也不会自动把部门成员加进来。若文档来自另一个业务系统且逐份授权，检索时还要沿用该系统的权限。两套框架都不会知道企业的组织规则。[身份入口源码](https://github.com/agentscope-ai/agentscope/blob/v2.0.12/src/agentscope/app/deps.py) · [资源共享说明](https://docs.agentscope.io/latest/en/deploy/sharing)

## 四个名字，各自为什么用

- **LangChain** 适合写一个会挑工具的助手。给它查询库存、查交期的接口，它根据问题决定调用什么。已有系统只缺这层能力时，可以直接选它。[LangChain Agent](https://docs.langchain.com/oss/python/langchain/agents)
- **LangGraph** 适合需要开发者规定执行路线的业务。一张申请单可以经过会签、退回、修改和再次提交，每次都要知道从哪里继续。图中的步骤和分支直接对应这些业务规则。[LangGraph](https://docs.langchain.com/oss/python/langgraph/overview)
- **Deep Agents** 适合交给助手一个目标，由它自己决定怎样完成。例如读一批历史故障记录、找出重复问题、整理成报告。它预先配好了规划、文件读写和分派子任务的能力。[Deep Agents](https://docs.langchain.com/oss/python/deepagents/overview)
- **AgentScope** 也能开发以上几类助手。Python 版对自建平台的吸引力在于，从写助手到给员工使用，有一套现成的开源服务可以接着改。Java 版则适合希望在 Java 应用里直接复用已有业务方法的团队，可以用注解把这些方法交给助手调用。[Python 服务](https://github.com/agentscope-ai/agentscope/blob/v2.0.12/README.md) · [Java 工具接口](https://github.com/agentscope-ai/agentscope-java/blob/v2.0.5/docs/v2/en/docs/building-blocks/tool.md)

## 纯开源对选型的影响

两条路线都成立。AgentScope 主框架采用 Apache-2.0。LangChain、LangGraph 和 Deep Agents 的核心库采用 MIT 许可，Aegra 是可自托管的开源运行服务。Aegra 也已经提供认证、后台运行和人工中断。以为选择 LangChain 就要从零写运行服务，会高估 AgentScope 的优势。此前列举的开源前端 Agent Chat UI 仓库已于 2026 年 11 月 3 日归档，仍可参考其代码，选前端时应按当前维护情况判断。[AgentScope 许可](https://github.com/agentscope-ai/agentscope/blob/v2.0.12/LICENSE) · [LangChain 许可](https://github.com/langchain-ai/langchain/blob/master/LICENSE) · [LangGraph 许可](https://github.com/langchain-ai/langgraph/blob/main/LICENSE) · [Deep Agents 许可](https://github.com/langchain-ai/deepagents/blob/master/LICENSE) · [Aegra](https://github.com/aegra/aegra) · [Agent Chat UI 仓库状态](https://github.com/langchain-ai/agent-chat-ui)

**建议第一版只选一套主框架。** 面向公司多个团队提供通用助手服务，选 AgentScope Python，优先复用它的员工入口、知识库、会话和共享机制。业务流程本身才是主要交付物时，选 LangGraph。以后一个助手确实要触发一段复杂流程，可以把这段流程做成它调用的工具，届时再组合。无论选哪套，公司都要负责登录对接、源系统数据权限、发布回滚、备份和业务审计。

以上判断基于公开文档与版本化源码。没有在同一内网环境对照测量两套方案的开发工时、并发或故障恢复表现。
