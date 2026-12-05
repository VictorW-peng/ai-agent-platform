# 开发预览与任务沙箱

为项目预览和单次脚本执行提供各自的身份、文件范围与生命周期。

[共享 AI 服务总览](overview.md) · [选型与状态](../../decisions/agentos-decisions.md) · [建设路线图](../../planning/agentos-roadmap.md)

## 接入与职责

选用 **OpenSandbox 的 Docker 后端**。DSH 为生成的工程按用户和项目申请预览环境，注入测试身份。运行中的业务 Agent 仅在需要执行脚本时按任务申请沙箱，交付文件、取回结果后释放。普通工具调用直接访问获准服务。正式应用常驻 Linux 主机的 Compose 项目。

平台提供申请、文件交付、执行与回收接口，并负责预览入口鉴权、资源和网络限制。联调覆盖跨项目访问、超时回收与产物读取权限。[沙箱与正式运行环境的分工](../../research/agentscope-shared-ai-services.md#platform-roles)

## 验收条件

以两个项目和两个独立任务验证文件和产物隔离。模拟执行超时，确认资源回收、配额释放，并复核预览入口和产物读取权限。
