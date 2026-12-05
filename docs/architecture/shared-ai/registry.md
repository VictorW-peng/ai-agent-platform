# MCP、Skill、Prompt、Agent 注册与发现

登记资源、锁定生产版本，并发现获准应用的运行端点。

[共享 AI 服务总览](overview.md) · [选型与状态](../../decisions/agentos-decisions.md) · [建设路线图](../../planning/agentos-roadmap.md)

## 接入与职责

**Nacos 3.3.1 为注册中心的联调基线。** 开发时用 ARD 搜索可见资源。生产按绑定的精确版本读取内容。查找某个 Agent 版本的调用协议与运行端点时用 RAD。企业公共包适配 AgentScope 2 和 Nacos 客户端，管理面保存企业授权与实际发布记录。

| 注册对象 | 应用如何使用 |
| --- | --- |
| MCP Server | 按版本读取工具定义与端点，装配 AgentScope MCP 客户端。调用发生在实际 MCP Server，源系统校验操作和数据权限。 |
| Skill | 创建或启动应用时下载获准版本的包，装入应用工作区。附带脚本需要执行时使用相应的隔离环境。 |
| Prompt | 按 key 和版本读取模板，填入变量并记录实际版本。生产模板由 Nacos 分发，Langfuse 关联使用效果。 |
| Agent | 管理面用 RAD 核对获准版本、协议与端点，确认服务就绪后分发。页面和 API 访问已部署的应用。 |

[四类资源、ARD 与 RAD 接口依据](../../research/agentos-platform-audit.md#registry)

工具的实现、契约比对、运行时装配与读写授权见[业务工具接入设计](../tools/design.md)。

## 验收条件

验证 ARD 搜索和生产固定版本读取。核对 RAD 解析出的端点、协议与实际运行版本，确认目录更新后已绑定应用仍读取原版本。
