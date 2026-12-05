# Agent 评测

为候选版本生成可核验的样例、评分和发布依据。

[共享 AI 服务总览](overview.md) · [选型与状态](../../decisions/agentos-decisions.md) · [建设路线图](../../planning/agentos-roadmap.md)

## 接入与职责

1. **运行。** DSH 或 CLI 发起独立评测任务，用测试身份和固定样例调用候选应用。业务团队维护预期结果、允许的数据范围及关键失败用例。
2. **评分。** 适配层把 AgentScope 2 的输入、最终回答、工具调用及结果交给 OpenJudge。字段、引用范围和权限结果用确定性规则。语义质量按需使用经校准的内网裁判模型。
3. **留证与发布。** Langfuse 保存数据集、实验、轨迹，按原 trace ID 回写分数与理由。管理面将完整、通过的结果匹配到候选提交和资源版本。缺少用例或裁判超时记为未完成。Jenkins 在管理面放行后负责构建镜像和部署。

[OpenJudge 的版本及适配依据](../../research/agentos-platform-audit.md#evaluation) · [评测样例与发布条件](../../research/agentscope-shared-ai-services.md#evaluation)

## 验收条件

用同一组样例复跑候选应用并按原轨迹查到评分。分别模拟漏评、裁判超时和候选版本不符，确认管理面只放行结果完整、通过且匹配的版本。
