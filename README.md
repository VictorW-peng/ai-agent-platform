# 企业 Agent 平台（AgentOS）

本仓库是企业 Agent 平台建设的统一入口。目前收录前期调研、架构设计、技术选型和建设规划，后续将陆续纳入代码开发模板及其他工程资源。独立维护的代码仓库也会通过链接收录在这里。

## 文档导航

初次了解平台，建议先读[总体设计](docs/architecture/overview.md)，了解平台团队和业务团队各自负责什么。也可以在本地浏览器中打开[架构图](docs/AgentOS-Design.html)，依次查看 AgentScope 平台总图、业务工具接入图，并从模块导航打开详设。

| 想了解什么 | 从哪里开始 |
| --- | --- |
| 平台先建设哪些能力，如何分阶段推进 | [建设路线图](docs/planning/agentos-roadmap.md) |
| 各组件为什么选、接入到哪一步 | [当前选型决策与验证条件](docs/decisions/agentos-decisions.md) |
| 应用如何复用模型、知识检索和记忆等能力 | [共享 AI 服务设计](docs/architecture/shared-ai/overview.md) |
| 如何把业务系统的能力接入为 Agent 工具 | [业务系统工具接入设计](docs/architecture/tools/design.md) |
| 开发和部署需要准备哪些组件 | [部署与开发组件清单](docs/deployment/agentos-components.md) |
| 选型参考了哪些框架、产品和方案 | [专题调研](docs/research/) · [历史调研归档](docs/archive/) |
