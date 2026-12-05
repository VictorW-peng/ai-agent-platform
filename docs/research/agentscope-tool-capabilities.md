# AgentScope Python 2.0.12 工具能力调研

**核对日期为 2026 年 12 月 3 日。** 官方 `stable` 当前指向 **2.0.12**，发布于 2026 年 11 月 16 日。`latest` 当前指向 **2.0.13dev**，开发版发布说明称该快照相对 2.0.12 仅更新版本号。下文引用固定版本的官方文档，示例按文档缩写或改写，未安装 SDK 或运行服务。[稳定版入口][stable] · [稳定版发布说明][change] · [开发版发布说明][dev]

企业平台的工具契约、装配与读写授权见[业务工具接入设计](../architecture/tools/design.md)。

## 一、Agent 到底可以调用什么

`Toolkit` 是 Agent 的工具入口。它接收 Python 工具、MCP 客户端和 Skill 来源，把当前可用工具的名称、描述及入参 JSON Schema 提供给模型，再将模型的调用分派给对应工具。新建一个 SDK `Agent` 时可以不配 `toolkit`。官方工具清单列的是可以装配的能力。单次调用可以返回文本或多媒体结果，也可以逐段产出。Agent Service 另有自己的默认装配，见第七节。[工具总览][tool] · [Agent 参数][config] · [消息与事件][msg] · [服务架构][service]

| 需要解决的问题 | 接入方式和实际得到的能力 | 官方依据 |
| --- | --- | --- |
| 查询业务系统、计算指标、处理文件 | 把 `ToolBase` 实例或 `FunctionTool` 放入 `Toolkit(tools=[...])`。函数由应用实现，框架提供参数描述、分派和事件接口。 | [Python 工具][py] |
| 复用其他系统已经提供的工具 | 将 `MCPClient` 放入 `Toolkit(mcps=[...])`。客户端发现服务端工具、转换结果，模型按带服务名的工具名调用。能力及数据访问范围取决于实际接入的服务和凭证。 | [MCP][mcp] · [MCP Hub][mh] |
| 复用报表编制、代码审查等操作流程 | 将目录、Skill 对象或 loader 放入 `skills_or_loaders`。模型通过 `Skill` 查看器读取 `SKILL.md`，再用已装配的工具完成步骤。例：一份要求检索知识库的 Skill，仍需要可用的检索工具。 | [Skill][skill] · [工具总览][tool] |
| 工具很多，但每个任务只需一部分 | 把工具、MCP 和 Skill 按用途组成 `ToolGroup`，让模型通过 `reset_tools` 切换当前组。分组改变模型能看到的工具，调用授权由权限系统判断。 | [工具组][groups] · [权限决策][perm] |

## 二、SDK 内置工具及实际行为

| 工具 | 功能与边界 | 官方依据 |
| --- | --- | --- |
| `Bash` | 执行 shell 命令，返回标准输出和错误输出。能按实际命令判断只读性，例如 `git status`。复合命令需要各段均只读才走只读判定；涉及敏感目标时还有工具级检查。 | [Bash][bash] · [工具级检查][checks] |
| `PowerShell` | Windows 本地工作区用它替代 `Bash`。优先 `pwsh`，回退到 `powershell.exe`；每次独立启动，变量和当前目录不跨调用保留。该工具自身对所有命令返回普通 `ASK`，最终结果还受规则和模式影响。 | [PowerShell][ps] |
| `Read` | 文本带行号，可按 `offset`、`limit` 分页。模型支持时可返回图片或 PDF 的 `DataBlock`；不支持 PDF 输入时可本地提取文本。超过 10 页的 PDF 要选页，一次最多读 20 页。 | [文件工具][files] |
| `Write`、`Edit` | `Write` 可创建文件；覆盖已有文件前须经 `Read` 读取。`Edit` 在读过的文件中做精确字符串替换，旧文本不存在会失败，出现多次须明确 `replace_all=True` 才能全部替换。 | [文件工具][files] |
| `Glob`、`Grep` | `Glob` 按路径模式找文件，`Grep` 用 ripgrep 搜索内容。单独构造时可传 `cwd`。通过 `LocalWorkspace.list_tools()` 获取时默认从 `workdir` 搜索，但绝对路径仍按其原义解释。 | [Glob 和 Grep][glob] · [本地工作区][runws] |
| `TaskCreate`、`TaskGet`、`TaskList`、`TaskUpdate` | 创建、读取、枚举、更新或删除计划项。四者共享 `agent.state.tasks_context`，可登记负责人、状态及前置依赖。完成前置任务会清理相应依赖；未解除的依赖给模型提示，运行时仍允许模型选择该任务。 | [Plan 与任务依赖][plan] |
| `AskUser` | 将问题交给界面收集答案。一次最多 4 道，每道 2–4 个选项，支持多选；前端另提供“其他”自由输入。工具声明问什么，驱动程序负责展示及回传。 | [AskUser][ask] · [人工交互][hitl] |
| `Skill`、`reset_tools` | 条件满足时由 `Toolkit` 自动装配。前者随 Skill 来源提供说明查看功能；后者在存在非 `basic` 工具组时出现。 | [Skill 查看器][skill] · [工具组][groups] |

**以阅读报告为例。** 官方 `Read` 示例传入 `model_card.input_types`，再读取 PDF 的指定页；同一工具可以按模型能力选择二进制输入或文本提取。若下一步要写摘要，工作区还需装配 `Write`。若要覆写已有摘要，须先读取目标文件，并通过对这次写入的权限检查。[文件工具][files] · [权限模式][mode]

## 三、如何加入业务工具

**已有 Python 函数。** `FunctionTool` 从函数名、docstring、类型标注生成工具名、描述和入参 Schema，可覆盖这三项，也可用 Pydantic 模型表示范围和嵌套结构。默认 `is_concurrency_safe=True`、`is_read_only=False`、`is_state_injected=False`；适配器的工具级权限行为默认为 `ASK`，最终决策仍由权限引擎给出。下面的示例把参数上限和函数的只读属性写入工具定义。[函数适配][wrap] · [权限矩阵][perm]

```python
from pydantic import BaseModel, Field
from agentscope.tool import FunctionTool, Toolkit

class PreviewInput(BaseModel):
    sections: int = Field(ge=1, le=5)

def preview_headings(sections: int) -> str:
    """Return a numbered outline for a report."""
    return "\n".join(f"Section {index}" for index in range(1, sections + 1))

preview = FunctionTool(
    preview_headings,
    input_schema=PreviewInput,
    is_read_only=True,
)
toolkit = Toolkit(tools=[preview])
```

**有独立权限、状态或流式输出的工具。** 继承 `ToolBase`，声明 `name`、`description`、`input_schema`，实现 `check_permissions()` 和 `call()`。`call()` 可给出单个 `ToolChunk` 或异步逐块产出。需要会话状态时声明 `is_state_injected=True`，框架可通过 `_agent_state` 注入。读写共用一个工具时可重写 `check_read_only(tool_input)`，按本次参数判断。官方 `WebSearch` 示例中的 `do_search(query)` 是留给应用接入的函数，文档没有随例提供搜索后端。[接口契约][iface] · [自定义工具示例][custom] · [工具级权限][checks]

**由人或客户端执行的工具。** 设置 `is_external_tool=True`，声明输入和权限逻辑，可省略本地 `call()`。Agent 产生 `RequireExternalExecutionEvent` 后暂停，由驱动方执行并返回 `ExternalExecutionResultEvent`。例如桌面应用可以读取用户当前选区，把原调用 ID、名称及文本封装成结果。这也适用于无法由服务器访问的界面状态。[外部执行工具][ext] · [外部执行流程][hitl] · [服务端客户端工具][client]

## 四、MCP、Skill 和工具组

### MCP 的发现、连接与事件

| 接入环节 | 2.0.12 文档所述行为 | 官方依据 |
| --- | --- | --- |
| 连接生命周期 | 有状态客户端支持 STDIO 或 HTTP，直接组装 Toolkit 前先 `await client.connect()`，结束后 `close()`。无状态客户端仅支持 HTTP，按次调用建立临时会话。工作区托管客户端时有自己的发现和延迟连接流程。 | [注册 MCP][mcp] · [工作区资源][res] |
| 发现与命名 | 工具名形如 `mcp__reports__get_report`。客户端可用 `enable_tools` 或 `disable_tools` 控制暴露列表；应用也可直接 `await client.list_tools()` 获取 `MCPTool` 适配器。 | [MCP 过滤与调用][mcp] |
| 更新凭证 | Streamable HTTP 可用 `set_runtime_headers()` 替换当前运行时请求头，下一次出站请求生效。进行中的请求保留原快照，运行时请求头不进入持久化配置；STDIO 和 SSE 不支持这一操作。 | [运行时请求头][headers] |
| 过程反馈 | 本地 `MCPClient(stream_progress=True)` 配合能发进度通知的服务端，`agent.reply_stream()` 可收到 `CustomEvent(name="mcp_progress")`。`reply_id`、`tool_call_id` 可关联到界面中的调用。中间通知可能跳过，最终结果独立返回；沙箱内走 Gateway 的 MCP 只返回最终结果。 | [MCP 进度][progress] · [MCP Gateway][gateway] |

下面把报表查询装进一个可选组。URL 和服务端工具名是占位值，需替换为实际 MCP 服务公布的值。这里选择无状态 HTTP，所以构造 Toolkit 前无需打开持续会话。[MCP 注册与过滤][mcp] · [工具组定义][groups]

```python
from agentscope.mcp import HttpMCPConfig, MCPClient
from agentscope.tool import Read, ToolGroup, Toolkit

reports = MCPClient(
    name="reports",
    is_stateful=False,
    mcp_config=HttpMCPConfig(url="https://reports.example/mcp"),
    enable_tools=["get_report"],
)
toolkit = Toolkit(
    tools=[Read()],
    tool_groups=[
        ToolGroup(
            name="reporting",
            description="Look up published reports.",
            instructions="Return the report identifier with each result.",
            mcps=[reports],
        )
    ],
)
```

### Skill 如何加载，工具组如何切换

注册 Skill 时可传目录路径、`Skill` 对象，或 `LocalSkillLoader(directory=..., scan_subdir=True)` 等加载器。Toolkit 初始化时扫描名称、描述和目录，只把名称和描述列入系统提示；模型确定要使用哪项 Skill 后才经 `Skill` 读取完整 Markdown。随 Skill 附带脚本时，执行步骤仍取决于 Agent 已有的命令或业务工具，以及对应权限。[Skill 工作过程][skill] · [Skill 包结构][sh]

顶层 `tools`、`mcps`、`skills_or_loaders` 组成常驻的 `basic` 组。每个可选组在 `reset_tools` 的 Schema 中对应一个布尔字段；一次调用写入**全部可选组的最终状态**，省略的组会停用。例如已有 `analysis` 和 `reporting` 时，只传 `reporting=True` 会留下 `basic` 和 `reporting`。新激活组的 `instructions` 会随结果返回，未激活组的工具 Schema 隐藏。上例的 `Read` 因而一直可见，报表查询则按任务开放。[工具组与元工具][groups]

## 五、一次工具调用怎样执行，何时需要人介入

Agent 的 ReAct 循环让模型在当前工具集合中选择下一步。框架根据工具的并发安全声明安排同轮调用，支持顺序和并发执行；权限判断依据调用参数和会话权限上下文。`reply()` 返回消息，`reply_stream()` 可以观察调用和结果的开始、增量、结束等事件。例如同一轮“读两份文件，再写汇总”，读操作可以具备并发条件，依赖前两份结果的写入须等模型拿到内容后再发起。[Agent 主循环][agent] · [工具接口][iface] · [消息与事件][msg]

| 模式 | 常见决策，在未命中优先级更高的拒绝或询问规则时 | 官方依据 |
| --- | --- | --- |
| `DEFAULT` | 权限专章写明按本次调用判定为只读时自动允许。其他调用看工具检查与允许规则，仍未决定则询问。MCP `readOnlyHint` 的同版本文档存在例外表述，见下文。 | [模式][mode] · [MCP][mcp] |
| `ACCEPT_EDITS` | 在上述只读行为之外，可自动允许配置工作目录内的 `Write`、`Edit` 及符合条件的 Bash 文件操作。涉及多个目标时要求每个目标都在已配置目录，敏感目标检查优先。 | [模式][mode] · [工具级检查][checks] |
| `EXPLORE` | 按实际参数识别只读操作并放行，其余拒绝；跳过工具自判和允许规则，显式拒绝及询问规则仍优先。 | [模式][mode] |
| `DONT_ASK` | 支持只读与工作目录内的合规编辑，凡原本需要询问的情况转为拒绝；适合没有操作者回答的调用。 | [决策矩阵][perm] · [模式][mode] |
| `BYPASS` | 显式拒绝、显式询问及适用的工具级拒绝仍有效。跳过工具发出的安全询问，未被上述判断限制时自动放行。 | [决策矩阵][perm] · [安全询问契约][checks] |

**一条规则如何产生作用。** 权限专章给出的判断顺序是显式 `DENY`、显式 `ASK`、按实际参数判定只读、工具自身判断、显式 `ALLOW`、模式默认处理。某些模式跳过其中部分步骤。`Write` 的规则可按 `file_path` 匹配，`Bash` 可匹配命令前缀，其他工具默认按序列化的参数匹配，并可重写匹配器。工具返回 `PASSTHROUGH` 表示继续判断。`bypass_immune=True` 的安全询问在 `DEFAULT` 和 `ACCEPT_EDITS` 中不能由允许规则消除，在 `DONT_ASK` 中转为拒绝；`BYPASS` 会跳过它。[权限矩阵][perm] · [权限规则][rule] · [安全询问契约][checks]

**同版本文档对默认只读放行有出入。** 权限矩阵及模式专章称实际只读调用在五种模式下都走快速放行，且优先于工具自身判断。MCP 专章却明确写 `readOnlyHint` 在 `EXPLORE` 和 `ACCEPT_EDITS` 可自动放行，在 `DEFAULT` 仍询问，除非匹配允许规则。对依赖“默认模式下某个 MCP 是否会弹确认框”的产品流程，这两处官方文字不足以给出唯一运行结论；应以目标 SDK 和该服务的真实声明验证。本文只确认文档描述。[权限矩阵][perm] · [模式说明][mode] · [MCP 专章][mcp]

| Agent 暂停的原因 | 宿主应如何响应 | 官方依据 |
| --- | --- | --- |
| SDK 即将执行工具，权限返回 `ASK` | 接收 `RequireUserConfirmEvent`，展示工具名和输入；返回含同一 `reply_id` 的 `UserConfirmResultEvent`。每个 `ConfirmResult` 记录是否允许，可传修改后的输入并选择是否接受建议规则。批准后由 Agent 执行，拒绝会给模型一个拒绝结果。 | [用户确认][hitl] · [权限规则][rule] |
| 工具声明需外部执行 | 接收 `RequireExternalExecutionEvent`，在客户端或外部系统完成工作，返回含原调用 `id`、`name`、`output`、状态的 `ToolResultBlock`，用 `ExternalExecutionResultEvent` 恢复同一回复。等待期间 `finished_reason=None`，剩余工具调用也会暂停。 | [外部执行][hitl] · [工具结果][msg] |

**调试和观测。** `ToolCallBlock` 用 `pending`、`asking`、`allowed`、`submitted`、`finished` 描述调用阶段；`ToolResultBlock` 可标明 `denied`、`error`、`interrupted` 或 `success` 等结果。调用进入 `finished` 时仍要检查结果状态，才能区分成功、拒绝和失败。前端需要增量内容时可消费 `ToolResultTextDeltaEvent` 或 `ToolResultDataDeltaEvent`。[调用与结果事件][msg]

## 六、工作区决定工具在哪里执行

工作区通过 `list_tools()` 返回已绑定执行后端的工具；独立构造 `Bash` 等兼容工具时也可显式传入 `backend=workspace.get_backend()`。这个接口使文件、命令及搜索工具操作相同环境。自定义 Python 函数的业务代码若需要在沙箱内操作，也应自己调用相应后端，单纯把该函数放入同一个 Toolkit 并没有文档保证会迁移 Python 执行环境。[工作区装配示例][runws] · [切换工具后端][back]

| 工作区 | 工作位置，以及重启后数据在哪里 | 官方依据 |
| --- | --- | --- |
| `LocalWorkspace` | 直接使用宿主机的 `workdir`。工作目录设定工具的默认查找位置，没有容器或操作系统级沙箱隔离。 | [运行工作区][runws] · [Workspace Manager][manager] |
| `BubblewrapWorkspace` | Linux 上以 `bwrap` 执行，宿主目录可挂到 `/workspace`，省略时可用临时目录。它与宿主共享网络命名空间，文件隔离和网络隔离需分别理解。 | [运行工作区][runws] · [Gateway][gateway] |
| `DockerWorkspace` | 工具在容器内运行；宿主 `workdir` 绑定到 `/workspace` 时可保留数据，未指定该目录的临时容器销毁时其可写层消失。 | [运行工作区][runws] |
| `E2BWorkspace`、`DaytonaWorkspace`、`OpenSandboxWorkspace` | 在对应的远端沙箱文件系统工作；按沙箱元数据或标签重新连接。存储和生命周期取决于服务及其工作区配置。 | [工作区后端表][ws] · [运行工作区][runws] |
| `K8sWorkspace` | 使用 Kubernetes Pod 执行，工作区通过 PVC 保留数据，按工作区标识派生的名称重新挂接。 | [工作区后端表][ws] · [Workspace Manager][manager] |
| `AppleContainerWorkspace` | 当前 Workspace 和 Manager 总表仅列前述七种。2.0.12 的 FAQ 列出 Apple Container，发行记录明确在 2.0.6 引入该实现、对应 Backend 和 Manager，条件为 Apple silicon、macOS 26+ 及 Apple `container` CLI。 | [FAQ][faq] · [2.0.6 发行记录][apple] · [工作区总表][ws] |

下例展示同一工作区的两项用途。`list_tools()`、`list_mcps()`、`list_skills()` 决定模型能使用哪些资源；`offloader=ws` 让超长结果和被压缩的消息有可回读的位置。`model` 代表调用方已配置的模型，代码位于异步上下文中。[工作区装配][runws] · [调用 Agent][run] · [上下文卸载][off]

```python
from agentscope.agent import Agent
from agentscope.tool import Toolkit
from agentscope.workspace import LocalWorkspace
from agentscope.state import AgentState
from agentscope.message import UserMsg

state = AgentState()
async with LocalWorkspace(workdir="./report-work") as ws:
    toolkit = Toolkit(
        tools=await ws.list_tools(),
        mcps=await ws.list_mcps(agent_id="analyst", session_id=state.session_id),
        skills_or_loaders=await ws.list_skills(agent_id="analyst"),
    )
    agent = Agent(
        name="analyst",
        system_prompt="Answer questions using the documents in the workspace.",
        model=model,
        toolkit=toolkit,
        offloader=ws,
        state=state,
    )
    request = UserMsg(name="user", content="List the reports in this workspace.")
    reply = await agent.reply(request)
```

**资源归属。** 工作区的 MCP 声明按 `agent_id + session_id` 隔离，在对应会话首次 `list_mcps` 时按需连接。Skill 按 `agent_id` 存放，首次访问时从种子目录创建该 Agent 的分区；可在运行中 `add_mcp`、`remove_mcp`、`add_skill`、`remove_skill`。持久化遵循后端，例如临时 Docker 工作区无法在容器销毁后恢复该声明。`initialize()` 准备环境，`close()` 释放资源，`reset()` 会清空所有会话的 MCP 声明、Skill 分区及会话状态。[工作区动态资源][res]

**沙箱中的 MCP。** 沙箱内的 Gateway 持有 MCP 连接，宿主使用 `GatewayMCPClient` 和工具代理访问沙箱内的服务。Gateway 由工作区级令牌保护；通常由后端在沙箱内部通过回环接口发起请求。这样，容器内 STDIO 工具可以留在容器里，宿主 Agent 仍能按标准工具接口调用它。通过 Gateway 执行可获得最终结果，本地客户端的 MCP 中间进度能力不适用于这一传输路径。[MCP Gateway][gateway] · [MCP 进度][progress]

## 七、Agent Service 增加了什么

Agent Service（`agentscope.app`）用 FastAPI 托管多用户、多会话 Agent，管理工作区、工具配置、会话状态和事件流。服务装配的 Agent 通常已有工作区的文件、命令、搜索工具，以及计划、调度和后台任务控制；团队工具根据会话角色出现。应用可向 `create_app` 传入异步工厂 `extra_agent_tools(user_id, agent_id, session_id)`。每次组装智能体时，服务调用工厂，将返回的工具与工作区工具合入常驻的 `basic` 组。这样可以按登录用户、租户或会话装配业务系统和凭证。独立 SDK `Agent` 的可用工具则由调用方的 Toolkit 装配决定。[服务架构与默认工具][service] · [SDK Agent 配置][config]

| 服务能力 | 实际用法与边界 | 官方依据 |
| --- | --- | --- |
| 在服务中提供 MCP 和 Skill 目录 | 可选的 `GitHubMCPHub` 对接 GitHub MCP Registry，`ClawSkillHub` 对接 ClawHub，开发者也可实现自己的 Hub。用户**先安装到个人资源池，再装备到 Agent 工作区**。MCP 凭证在安装时填写，可重复装配；未配 Hub 时仍可手工添加 MCP 配置、上传 Skill 文件夹。 | [Hub 使用流程][hub] · [MCP Hub][mh] · [Skill Hub][sh] |
| 管理归属和隔离 | `/workspace/mcp` 管理当前 Agent 和会话的客户端，`/workspace/skill` 管理当前 Agent 的 Skill 分区。`WorkspaceManager` 可按用户、Agent 或会话分配工作区，默认 `PER_AGENT`，即同一用户同一 Agent 的不同会话可共享工作区；MCP 会话连接仍按前述粒度隔离。2.0.12 移除了允许客户端凭任意服务端路径导入 Skill 的旧端点。 | [服务架构][service] · [Workspace Manager][manager] · [资源归属][res] · [发布说明][change] |
| 声明仅本次聊天可用的客户端工具 | 在 `POST /chat` 请求中传 `client_external_tools`，最多 16 个，每项有唯一、以 `client__` 开头的名称、描述、`input_schema` 和可选 `read_only`。例如声明 `client__read_selection` 后，客户端读取选区，再通过 `POST /chat` 回送外部执行结果。原生提问用 `client_builtin_tools: ["AskUser"]`；返回值按 `AskUserMetadata` 校验。 | [客户端工具][client] · [HITL][hitl] |
| 多 Agent 协作 | 团队负责人可用 `TeamCreate` 建队、`AgentCreate` 创建工作 Agent、`AgentInvite` 邀请已有 Agent、`TeamSay` 通信以及 `TeamDelete` 解散团队。普通成员在这组团队工具中只获得 `TeamSay`。成员使用独立会话，消息经收件箱送达。 | [Agent Team][team] |
| IM 平台能力 | 以钉钉为例，通道可提供 `ListUsers`、`SendMessage`、`SendFile` 以及知识库的 `ListWikiSpaces`、`ListWikiNodes`、`ReadWikiDocument`。知识库按实际入站发送者的钉钉权限读取；没有可信发送者的定时或后台触发不装备这些知识库工具。 | [钉钉通道与知识库工具][ding] |

**“工具卸载”在文档中指两件不同的事。** 判断一项工作属于哪种机制，先看触发条件是运行时间还是结果长度。[服务后台执行][bg] · [结果截断][trunc] · [内容卸载][off]

| 触发条件 | 框架做什么 | 如何观察结果 | 官方依据 |
| --- | --- | --- | --- |
| 调用执行时间超过服务阈值 | Agent Service 把长调用移到后台。`create_app(tool_offload_timeout_secs=...)` 默认 10 秒，传 `None` 可关闭自动转后台。 | 完成后通过会话事件流带回结果；`GET /background-tasks`、`GET /background-tasks/{task_id}` 和 Web UI 可查看状态及耗时。 | [服务后台任务][bg] · [服务工作流程][service] |
| 已产生的结果超过上下文的 token 限制 | SDK 按 `ContextConfig.tool_result_limit` 截取放入上下文的部分并加标记。设置 `offloader=workspace` 时可把完整输出保存到工作区，返回供后续读取的引用。 | Agent 可用文件工具回读 `sessions/{session_id}/tool_result-{tool_id}.txt`。未配置 offloader 时，离开上下文的内容不经此机制保留。 | [截断机制][trunc] · [持久化布局][off] |

## 八、中间件和其他能力何时变成工具

| 扩展方式 | 生效范围和例子 | 官方依据 |
| --- | --- | --- |
| 工具实例的中间件 | `ToolMiddlewareBase.on_tool_call(tool, input_kwargs, next_handler)` 在工具执行前后检查输入、处理输出块。先注册的在最外层，`next_handler(**input_kwargs)` 统一返回异步生成器。经工具实例调用时，即使脱离 Agent 也会触发；子类实现 `call()`，框架通过 `__call__` 串起中间件。 | [工具中间件][tmid] |
| Agent 级中间件 | `MiddlewareBase.on_acting` 在 ReAct 内围绕单个工具调用，可以配合日志、预算等逻辑；外部执行器内发生的操作不经过这个钩子。`TracingMiddleware` 收到外部结果后可补建 span。 | [Agent 中间件][mid] · [工具中间件][tmid] |
| RAG 和长期记忆 | RAG 的 `agentic` 模式让模型用 `search_knowledge` 检索；ReMe 的 `agent_control` 提供 `memory_search`，Mem0 可提供 `search_memory`、`add_memory`。要将这些能力公开为工具，组装方需调用相应中间件的 `list_tools()` 并传给 `Toolkit`。`Agent.__init__` 不会替应用收集它们。 | [RAG][rag] · [长期记忆][mem] · [中间件工具提供接口][mid] |
| 实时语音 Agent | 仅向模型卡声明 `supports_tools` 的模型发送工具。工具清单和系统提示在连接时发送，会话中激活元工具组或临时新增工具不会改变已经发出的清单。实时语音使用同一 Toolkit 概念，但不能照搬文本 Agent 的动态分组行为。 | [实时语音工具调用][rt] |
| 远端 Agent | `A2AAgent` 通过 A2A 与另一个 Agent 通信，远端服务自行管理模型和工具。需要消费远端 Agent 的完整回答时可用 A2A，需要模型直接挑选某个外部系统函数时可接 MCP。 | [官方 FAQ 的 A2A 说明][faq] · [MCP][mcp] |

**其他语言实现。** Python 的版本、注册接口和权限默认值应按本文的固定版本理解。Java 2.x 文档用 `@Tool` 注册方法，并描述可选的 `ToolSearchMiddleware` 按需发现工具、在后续模型调用中公开命中的定义。TypeScript 以 `Tool` 和 Zod 定义参数。Go 以 `FunctionTool` 封装 Go 函数，由 `Toolkit` 管理工具组。这些示例分别来自对应 SDK 的官方文档，各有发布节奏。[Java 工具][java] · [TypeScript 工具][ts] · [Go 架构][go] · [Python FAQ][faq]

## 九、把这些能力放进一个设备告警助手

下面是按官方接口设计的业务示例。假设操作员要求“查这台设备最近的告警，必要时创建维修工单”。同一轮任务中，工具的可见性、执行授权和业务数据权限分别由不同组件落实。[工具组][groups] · [权限规则][rule] · [服务架构][service]

| 步骤 | 如何实现 | 谁决定结果 |
| --- | --- | --- |
| 接入设备告警 | 如果设备平台已有 MCP，就筛选其中的查询工具。如果只有 HTTP API，则用 `FunctionTool` 包装查询。Agent Service 可按当前用户装配相应凭证。 | 模型填写设备号、时间范围等业务参数，设备平台按凭证判断当前用户能看到哪些告警。[函数适配][wrap] · [MCP][mcp] · [服务扩展][service] |
| 查找处置依据 | 将设备手册接入知识库，把 `search_knowledge` 注册到 Toolkit。另写一个 Skill 说明如何判断是否需要维修。 | 模型用检索工具取得手册片段，再按 Skill 说明分析。知识库连接和检索工具由应用装配。[RAG][rag] · [Skill][skill] |
| 提交维修工单 | 将创建操作建成独立的写工具，并配置显式询问规则。前端展示设备、告警和拟提交内容，操作员确认后，工具再调用工单 API。 | AgentScope 处理确认、恢复与结果回传。工单系统判断操作员能否给这台设备开单、工单是否重复，并返回真实单号。[权限规则][rule] · [用户确认][hitl] |
| 保存分析报告 | 若需产生附件，让绑定到目标工作区的 `Write` 写入报告。需要隔离本机文件时选择沙箱后端。 | 工作区决定文件落在哪个环境。设备平台和工单系统的业务权限仍由各自的服务执行。[工作区后端][ws] · [运行工作区][runws] |

Agent Service 的默认用户身份来自占位的 `X-User-ID` 请求头。部署上述服务时，应用需要把真实登录身份映射为 `user_id`，并把业务授权落实到查询或写入请求上。用户在前端点“允许”，表达的是同意本次工具动作；设备和工单系统仍按该用户的权限处理请求。[Agent Service 鉴权][auth] · [用户确认流程][hitl]

[stable]: https://docs.agentscope.io/stable/en/index
[change]: https://docs.agentscope.io/en/versions/2.0.12/release-notes#v2-0-12
[dev]: https://docs.agentscope.io/en/versions/2.0.13dev/release-notes
[tool]: https://docs.agentscope.io/en/versions/2.0.12/building-blocks/tool/overview
[config]: https://docs.agentscope.io/en/versions/2.0.12/building-blocks/agent/configure-agent
[msg]: https://docs.agentscope.io/en/versions/2.0.12/building-blocks/message-and-event
[service]: https://docs.agentscope.io/en/versions/2.0.12/deploy/agent-service
[auth]: https://docs.agentscope.io/en/versions/2.0.12/deploy/agent-service#user-authentication
[py]: https://docs.agentscope.io/en/versions/2.0.12/building-blocks/tool/python-tool
[mcp]: https://docs.agentscope.io/en/versions/2.0.12/building-blocks/tool/mcp
[mh]: https://docs.agentscope.io/en/versions/2.0.12/deploy/hub/mcp-hub
[skill]: https://docs.agentscope.io/en/versions/2.0.12/building-blocks/tool/skill
[groups]: https://docs.agentscope.io/en/versions/2.0.12/building-blocks/tool/manage-tools
[perm]: https://docs.agentscope.io/en/versions/2.0.12/building-blocks/permission-system/overview
[bash]: https://docs.agentscope.io/en/versions/2.0.12/building-blocks/tool/python-tool#bash
[checks]: https://docs.agentscope.io/en/versions/2.0.12/building-blocks/permission-system/tool-check
[ps]: https://docs.agentscope.io/en/versions/2.0.12/building-blocks/tool/python-tool#powershell
[files]: https://docs.agentscope.io/en/versions/2.0.12/building-blocks/tool/python-tool#file-tools-read-write-edit
[glob]: https://docs.agentscope.io/en/versions/2.0.12/building-blocks/tool/python-tool#glob-and-grep
[runws]: https://docs.agentscope.io/en/versions/2.0.12/building-blocks/workspace/run-workspace
[plan]: https://docs.agentscope.io/en/versions/2.0.12/building-blocks/plan
[ask]: https://docs.agentscope.io/en/versions/2.0.12/building-blocks/tool/python-tool#ask-the-user
[hitl]: https://docs.agentscope.io/en/versions/2.0.12/building-blocks/agent/human-in-the-loop
[mode]: https://docs.agentscope.io/en/versions/2.0.12/building-blocks/permission-system/permission-mode
[wrap]: https://docs.agentscope.io/en/versions/2.0.12/building-blocks/tool/python-tool#wrap-function-as-tool
[iface]: https://docs.agentscope.io/en/versions/2.0.12/building-blocks/tool/python-tool#toolbase-interface
[custom]: https://docs.agentscope.io/en/versions/2.0.12/building-blocks/tool/python-tool#create-custom-tool
[ext]: https://docs.agentscope.io/en/versions/2.0.12/building-blocks/tool/python-tool#define-external-execution-tool
[client]: https://docs.agentscope.io/en/versions/2.0.12/deploy/agent-service#client-tools
[res]: https://docs.agentscope.io/en/versions/2.0.12/building-blocks/workspace/manage-resources
[headers]: https://docs.agentscope.io/en/versions/2.0.12/building-blocks/tool/mcp#update-http-headers-at-runtime
[progress]: https://docs.agentscope.io/en/versions/2.0.12/building-blocks/tool/mcp#stream-tool-progress
[gateway]: https://docs.agentscope.io/en/versions/2.0.12/building-blocks/workspace/mcp-gateway
[sh]: https://docs.agentscope.io/en/versions/2.0.12/deploy/hub/skill-hub
[agent]: https://docs.agentscope.io/en/versions/2.0.12/building-blocks/agent/overview
[rule]: https://docs.agentscope.io/en/versions/2.0.12/building-blocks/permission-system/permission-rule
[back]: https://docs.agentscope.io/en/versions/2.0.12/building-blocks/tool/python-tool#switch-tool-backend
[manager]: https://docs.agentscope.io/en/versions/2.0.12/deploy/workspace-manager
[ws]: https://docs.agentscope.io/en/versions/2.0.12/building-blocks/workspace/overview
[faq]: https://docs.agentscope.io/en/versions/2.0.12/others/faq
[apple]: https://docs.agentscope.io/en/versions/2.0.12/release-notes#v2-0-6
[run]: https://docs.agentscope.io/en/versions/2.0.12/building-blocks/agent/run-agent
[off]: https://docs.agentscope.io/en/versions/2.0.12/building-blocks/context/offload-context
[hub]: https://docs.agentscope.io/en/versions/2.0.12/deploy/hub/overview
[team]: https://docs.agentscope.io/en/versions/2.0.12/deploy/agent-team
[ding]: https://docs.agentscope.io/en/versions/2.0.12/deploy/channel/dingtalk
[bg]: https://docs.agentscope.io/en/versions/2.0.12/deploy/agent-service#background-task-status
[trunc]: https://docs.agentscope.io/en/versions/2.0.12/building-blocks/context/compress-context#truncate-tool-results
[tmid]: https://docs.agentscope.io/en/versions/2.0.12/building-blocks/tool/python-tool#tool-middleware
[mid]: https://docs.agentscope.io/en/versions/2.0.12/building-blocks/middleware
[rag]: https://docs.agentscope.io/en/versions/2.0.12/building-blocks/rag
[mem]: https://docs.agentscope.io/en/versions/2.0.12/building-blocks/long-term-memory
[rt]: https://docs.agentscope.io/en/versions/2.0.12/building-blocks/realtime/speech-to-speech
[java]: https://github.com/agentscope-ai/agentscope-java/blob/main/docs/v2/en/docs/building-blocks/tool.md
[ts]: https://github.com/agentscope-ai/agentscope-typescript/blob/main/docs/core/tool.mdx
[go]: https://github.com/agentscope-ai/agentscope-go/blob/main/docs/architecture.md
