# 会话恢复与长期记忆

在原应用恢复会话，按应用绑定跨会话记忆后端。

[共享 AI 服务总览](overview.md) · [选型与状态](../../decisions/agentos-decisions.md) · [建设路线图](../../planning/agentos-roadmap.md)

## 接入与职责

| 需要保留什么 | AgentScope 如何接入 | 维护与隔离 |
| --- | --- | --- |
| 同一会话的消息和执行状态 | 用 AgentScope SQL 存储接已有 PostgreSQL，重启后按会话恢复。 | 业务后端先校验用户及应用归属，再读写会话。普通会话表可以直接存储。PG 与 pgvector 扩展的实际版本分别核实。 |
| 跨会话的共享记忆 | 优先试点 OpenViking。公共包把可信身份映射到获准的服务账号和读写空间。 | 平台验证应用与用户隔离、异步写入、更正及遗忘。账号或存储范围须能强制隔离。 |
| 单应用私有工作区记忆 | 按应用选用 AgentScope 原生 ReMe 中间件，加载并持久化该应用的工作区。 | 应用决定保存和召回策略。平台可支持两种后端，同一对话默认只交给一个后端自动写入和召回。 |

[会话存储依据](../../research/agentscope-shared-ai-services.md#knowledge-storage) · [记忆后端比较与试点条件](../../research/agentos-platform-audit.md#memory)

## 验收条件

应用重启后以原用户恢复会话，换应用或换用户时验证隔离。对试点长期记忆执行写入、更正与遗忘，确认不会召回已删除的内容。
