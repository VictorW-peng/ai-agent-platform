# AgentOS 部署与开发组件清单

## 公共服务与交付环境

| 准备方式 | 组件与版本 |
| --- | --- |
| 部署或接入 | Nacos **3.3.1**（联调基线） |
| 部署或接入 | OpenSandbox（Docker 后端，调研基线 **1.3.0**） |
| 单独试点 | OpenViking（调研基线 **0.5.7**） |
| 复用现网 | DeepSeek Harness（DSH）、vLLM、LiteLLM、Langfuse |
| 复用现网 | WeKnora（调研基线 **0.9.1**）、Milvus、Elasticsearch |
| 复用现网 | PostgreSQL（**17** 待核实）、pgvector（扩展版本待核实） |
| 复用现网 | GitLab、Jenkins、Linux 主机、Docker Engine、Docker Compose |
| 确认接入 | 容器镜像仓库、企业身份认证服务（产品及接入方式待确认） |
| 准备模型端点 | 业务大模型、知识库现用嵌入模型、内网评测裁判模型（重排模型按知识库现有配置） |

已有服务沿用内网部署版本。表中的调研基线供联调参考，实际版本以现场清点为准。

## 开发环境与依赖包

| 环境 | 组件与版本 |
| --- | --- |
| Agent 后端 | Python **≥3.11**、Git、AgentScope Python **2.0.12** |
| HTTP 服务 | FastAPI、Uvicorn |
| 会话存储 | SQLAlchemy asyncio **≥2.0**、Alembic **≥1.13**、异步 PostgreSQL 驱动（可用 `asyncpg`） |
| 工具与沙箱 | MCP Python SDK（`mcp` **≥2.0.0**）、OpenSandbox Python SDK、Nacos Client API 适配 |
| 观测 | OpenTelemetry Python SDK 与 OTLP 导出器（**≥1.39.0**）、Langfuse Python SDK（按内网服务端版本匹配） |
| 评测 | OpenJudge **0.2.5**（Python 包 `py-openjudge`） |
| 专用推理，按模型准备 | ONNX Runtime 或模型原框架 |
| 单应用长期记忆，备选 | ReMe（调研参考 **0.4.2.3**） |
| 业务前端 | 前端框架与构建工具由应用团队选定 |

## 平台自研项

- DSH 开发插件、AgentScope 工程模板、企业 Python 公共包
- 平台管理 API（目录、授权、资源绑定、发布与分发）
- 评测任务与结果适配、沙箱入口鉴权
- 按业务开发的 MCP Server、Skill、Prompt、专用推理 API

[当前决策](../decisions/agentos-decisions.md) · [共享服务调研](../research/agentscope-shared-ai-services.md) · [专项复审](../research/agentos-platform-audit.md) · [AgentScope 2.0.12 依赖声明](https://github.com/agentscope-ai/agentscope/blob/v2.0.12/pyproject.toml)
