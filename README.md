# 企业 Agent 平台（AgentOS）

本仓库是企业 Agent 平台建设的统一入口。目前收录前期调研、架构设计、技术选型和建设规划，后续将陆续纳入代码开发模板及其他工程资源。独立维护的代码仓库也会通过链接收录在这里。

## 文档导航

打开[离线架构图](docs/AgentOS-Design.html)，先看 AgentScope 平台总图，再看共享 AI 服务中的 [Nacos 注册中心](docs/AgentOS-Design.html#registry)如何提供固定版本的工具定义和端点，接着看[业务 Agent 如何装配与调用工具](docs/AgentOS-Design.html#tools)。各模块的职责、详设和调研依据汇总在[总体设计](docs/architecture/overview.md)。

| 想了解什么 | 从哪里开始 |
| --- | --- |
| 平台先建设哪些能力，如何分阶段推进 | [建设路线图](docs/planning/agentos-roadmap.md) |
| 各组件为什么选、接入到哪一步 | [当前选型决策与验证条件](docs/decisions/agentos-decisions.md) |
| 应用如何复用模型、知识检索和记忆等能力 | [共享 AI 服务设计](docs/architecture/shared-ai/overview.md) |
| 如何把业务系统的能力接入为 Agent 工具 | [业务系统工具接入设计](docs/architecture/tools/design.md) |
| 开发和部署需要准备哪些组件 | [部署与开发组件清单](docs/deployment/agentos-components.md) |
| 选型参考了哪些框架、产品和方案 | [专题调研](docs/research/) · [历史调研归档](docs/archive/) |
