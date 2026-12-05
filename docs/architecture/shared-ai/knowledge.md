# 企业知识检索

将员工当前可读的文档片段及出处交给业务 Agent。

[共享 AI 服务总览](overview.md) · [选型与状态](../../decisions/agentos-decisions.md) · [建设路线图](../../planning/agentos-roadmap.md)

## 接入与职责

公共包把已有 **WeKnora** 的检索 API 包装为 AgentScope 工具。适配层从可信身份取得**应用获准范围与员工当前权限的交集**，只检索允许的文档。允许集合为空时返回空结果。工具返回片段、出处和可取得的文档版本或定位，业务 Agent 负责组织回答。

知识服务沿用现网知识库实际配置的索引，已有 Milvus、Elasticsearch（ES）按该配置使用。平台负责权限映射、引用格式与撤权验证，打开引用原文时再次授权。验证时用两名权限不同的员工查询同一文档，再撤权重查。[检索接口与文档范围](../../research/agentscope-shared-ai-services.md#knowledge-storage)

## 验收条件

同一查询以两名权限不同的员工执行，只返回各自可读的片段。撤权后重查并打开原文，确认检索和原文权限均已生效。
