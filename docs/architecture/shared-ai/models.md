# 大模型与专用推理

通过 LiteLLM 使用对话模型，通过带类型的任务 API 调用专用模型。

[共享 AI 服务总览](overview.md) · [选型与状态](../../decisions/agentos-decisions.md) · [建设路线图](../../planning/agentos-roadmap.md)

## 接入与职责

| 能力 | 应用怎样接 | 平台与服务方交付什么 |
| --- | --- | --- |
| 已有大模型 | AgentScope 的 `OpenAIChatModel` 配置 LiteLLM 地址、模型别名与应用凭据。LiteLLM 转发给 vLLM，以 OpenAI 兼容协议返回。 | 推理团队维护模型与网关。公共包传递应用身份和追踪上下文，验证流式响应、工具调用与按应用计量。 |
| ML / DL / CV 专用推理 | 封装为有类型的工具或直接调用任务 API，例如传特征或图像，返回数值、类别或检测框及模型修订。 | 复用 FastAPI 模板形成推理服务。算法团队维护模型和预后处理。可导出且与原模型精度对齐时用 ONNX Runtime，其余沿用原框架。验证受控路由和真实样本结果。 |

[模型接入依据](../../research/agentscope-shared-ai-services.md#services) · [专用推理契约与对照方法](../../research/agentscope-shared-ai-services.md#specialized-models)

调用权由应用在该环境获准使用的模型和凭据限定。

## 验收条件

用应用凭据验证流式响应、工具调用及用量归属。用真实样本对比专用模型与原框架的输出，核对预后处理、模型修订及受控路由。
