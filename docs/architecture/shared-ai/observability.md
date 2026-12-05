# Agent 运行观测

将一次真实调用关联到应用版本、模型和工具轨迹。

[共享 AI 服务总览](overview.md) · [选型与状态](../../decisions/agentos-decisions.md) · [建设路线图](../../planning/agentos-roadmap.md)

## 接入与职责

企业公共包通过 **OpenTelemetry** 将实际运行轨迹上报已有 **Langfuse**。关联应用 ID、发布版本、运行 ID 和 trace ID，覆盖模型、工具、知识检索及按需执行的沙箱步骤。平台补齐跨服务上下文。研发能从一个错误回答定位到具体工具结果或引用来源。[追踪接入依据](../../research/agentscope-shared-ai-services.md#platform-roles)

轨迹的读取沿用 Langfuse 项目访问权限。候选版本怎样取得分数，见[Agent 评测](evaluation.md)。

## 验收条件

从一次失败请求的运行 ID 在 Langfuse 找到应用版本、检索片段来源或工具调用结果，并确认跨服务步骤关联到同一条轨迹。
