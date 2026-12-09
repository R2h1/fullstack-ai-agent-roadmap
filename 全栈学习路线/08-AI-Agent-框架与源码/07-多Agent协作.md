---
title: 多 Agent 协作
type: weekly-tutorial
chapter: "08"
chapter_title: AI Agent 框架与源码
order: 8
week: 7
estimated_hours: 16
difficulty: ⭐⭐⭐⭐
prerequisites:
  - 第 06 篇
outputs:
  - 内容工作室 / 产品评审会 / 投资研究小组 三个多 Agent 实战
tags: [agent, multi-agent, crewai, autogen, langgraph]
prev: "[[06-Claude与OpenAI-Agent-SDK]]"
next: "[[08-浏览器与Computer-Use]]"
created: 2026-06-19
updated: 2026-12-09
---

# 第 07 篇 · 多 Agent 协作

## 0. 一句话开场

单 Agent 像一个全能的人，什么都做但什么都不精。多 Agent 像一家公司，老板分活，每个员工只干自己擅长的，效率反而更高——这一周我们就来组建你的"AI 公司"。

## 1. 为什么要多 Agent

### 1.1 类比：饭店厨房

你一个人在家做饭，要切菜、炒菜、装盘、洗碗，做四个菜可能两小时。但米其林餐厅里：

- 主厨（Supervisor）：决定上什么菜、什么顺序
- 切配（Researcher）：洗、切、备料
- 炒锅（Writer）：负责火候
- 摆盘（Critic）：检查色香味再上桌

各司其职，二十分钟出十道菜。

### 1.2 多 Agent 的三大好处

1. **专业分工**：每个 Agent 用最适合的 prompt + 工具集
2. **上下文隔离**：调研 Agent 的 50 万字资料不会污染写作 Agent 的 context window
3. **角色明确**：让 LLM 扮演单一角色比"既是研究员又是作家"幻觉更少

### 1.3 多 Agent 的代价

- Token 成本翻倍（多 Agent 间要互相传消息）
- 延迟变高（串行执行更慢）
- 调试难（错误传播链长）
- 需要协调机制（不然吵架）

**判断准则**：单 Agent 能解决就别上多 Agent，但当任务跨领域、需要"审视自己产出"时，多 Agent 收益明显。

## 2. 多 Agent 三种拓扑

### 2.1 Supervisor（中心调度）

```
        ┌──────────┐
        │Supervisor│
        └────┬─────┘
       ┌─────┼─────┐
       ▼     ▼     ▼
    Agent A  B     C
```

- 一个老板，N 个工人
- 老板决定下一步派谁干
- 适合：任务清晰可拆解、需要全局视角
- 例子：客服系统（路由到「订单」「售后」「技术支持」）

### 2.2 Hierarchical（树形）

```
       CEO
      /   \
   Mgr1   Mgr2
   / \    / \
  A   B  C   D
```

- 多层 Supervisor
- 适合：复杂大任务（比如"做一份完整的商业计划书"）
- 例子：CrewAI 的 hierarchical process、AutoGen 的嵌套群聊

### 2.3 Network / Swarm（点对点）

```
   A ──── B
   │  ╲ ╱ │
   │  ╳   │
   │  ╱ ╲ │
   D ──── C
```

- 任意 Agent 可以叫任意 Agent
- 没有固定流程，谁的能力对就谁上
- 适合：开放性、探索性任务
- 风险：容易死循环或 token 爆炸，必须有 max_steps 兜底

### 2.4 选哪个？

| 拓扑 | 适用 | 复杂度 |
| --- | --- | --- |
| Supervisor | 多数业务场景（经验值，非统计结论） | 低 |
| Hierarchical | 大型任务、组织模拟 | 中 |
| Swarm | 创意、不确定路径 | 高 |

**新手建议**：多数情况（经验值）用 Supervisor，剩下的再考虑别的。

## 3. CrewAI 入门

### 3.1 安装

```bash
# macOS / Linux（Windows 读者看下面 PowerShell 写法）
pip install -U "crewai[tools]"
export OPENAI_API_KEY=sk-xxx
export SERPER_API_KEY=xxx      # 用到 SerperDevTool 就必须配，否则运行即报错
```

```powershell
# Windows PowerShell
pip install -U "crewai[tools]"
$env:OPENAI_API_KEY="sk-xxx"
$env:SERPER_API_KEY="xxx"
```

> 版本说明：早年的教程钉 `crewai==0.80.0`（2024-11 发布），那是两年前的老版本；
> 现在 PyPI 上的当前版是 **1.x**（本章写作时 PyPI latest 为 1.15.50）。
> CrewAI **0.80 → 1.x 的 API 基本兼容**（`Agent` / `Task` / `Crew` / `Process` /
> `context=` / `kickoff(inputs=...)` 的用法都没变），所以旧代码照抄一般还能跑，
> 但新项目请直接 `pip install -U "crewai[tools]"` 拿当前版。
> 注意 `crewai-tools` 的版本必须和 `crewai` 对齐，钉死某个旧版本号会让 pip 反复回溯解析。

### 3.2 四大核心概念

- **Agent**：扮演角色的 LLM（role / goal / backstory）
- **Task**：要完成的具体任务（description / expected_output / agent）
- **Crew**：把 Agent 和 Task 组合起来的"团队"
- **Process**：sequential（串行）/ hierarchical（带 manager）

### 3.3 完整代码：模拟内容工作室

```python
from crewai import Agent, Task, Crew, Process
from crewai_tools import SerperDevTool, WebsiteSearchTool

# 每个 Agent 都要显式写 llm：CrewAI 不写会用包内置的 DEFAULT_LLM_MODEL
# （1.15.50 里是 "gpt-6-luna"，是个早就该淘汰的旧名），不要依赖默认值。
# 这里统一用 LiteLLM 风格的模型串 "厂商/模型名"。
LLM = "anthropic/claude-sonnet-5-5"

search = SerperDevTool()
web = WebsiteSearchTool()

planner = Agent(
    role="选题策划",
    goal="为科技博客挑选有传播力的选题",
    backstory="你做过 5 年新媒体主编，对热点敏锐。只做选题和大纲，绝不写正文、绝不编造数据。",
    llm=LLM,
    tools=[search],
    allow_delegation=False,
    verbose=True,
)

researcher = Agent(
    role="资料研究员",
    goal="为选题搜集 5 条以上权威资料",
    backstory="你是图书馆学博士，擅长挖一手信息。只搜集并给出来源，绝不下笔写稿。",
    llm=LLM,
    tools=[search, web],
    allow_delegation=False,
    verbose=True,
)

writer = Agent(
    role="科技作者",
    goal="写出 1500 字、有观点的中文文章",
    backstory="你是公众号 10w+ 作者，文风干练有梗。只负责成文，绝不自行搜索、绝不给出买卖建议。",
    llm=LLM,
    allow_delegation=False,
    verbose=True,
)

critic = Agent(
    role="主编",
    goal="对稿件提出修改意见，确保事实准确",
    backstory="你是前财经周刊主编，眼里揉不得沙子。只挑错和提修改意见，绝不替作者重写全文。",
    llm=LLM,
    allow_delegation=False,
    verbose=True,
)

t1 = Task(
    description="围绕 '2026 AI Agent 行业 3 个趋势' 给出 1 个标题 + 大纲",
    expected_output="一个抓眼球的标题 + 5 段大纲",
    agent=planner,
)
t2 = Task(
    description="基于大纲，搜集每个论点的 2-3 个数据 / 案例",
    expected_output="带 URL 引用的资料合集 markdown",
    agent=researcher,
    context=[t1],
)
t3 = Task(
    description="融合资料写一篇 1500 字中文文章，自然带入数据",
    expected_output="完整 markdown 文章",
    agent=writer,
    context=[t1, t2],
)
t4 = Task(
    description="校对文章：标题党？事实错误？逻辑断点？给修改清单",
    expected_output="修改清单 + 最终终稿",
    agent=critic,
    context=[t3],
)

crew = Crew(
    agents=[planner, researcher, writer, critic],
    tasks=[t1, t2, t3, t4],
    process=Process.sequential,  # 也可以 Process.hierarchical
    verbose=True,
)

result = crew.kickoff()
print(result)
```

### 3.4 sequential vs hierarchical

- `sequential`：按 task 顺序，谁的 context 就拿前面 task 的输出
- `hierarchical`：必须传 `manager_llm`，由一个 manager Agent 决定派谁干

```python
# hierarchical 的完整可跑小例：2 个 Agent + 1 个总任务
from crewai import Agent, Task, Crew, Process

LLM = "anthropic/claude-sonnet-5-5"

researcher = Agent(
    role="资料研究员",
    goal="搜集事实",
    backstory="只搜集，绝不成文",
    llm=LLM,
    verbose=True,
)
writer = Agent(
    role="作者",
    goal="写成文",
    backstory="只成文，绝不自行搜索",
    llm=LLM,
    verbose=True,
)

t_overall = Task(
    description="写一篇 800 字的文章，主题：{topic}",
    expected_output="一篇文章 markdown",
)

crew = Crew(
    agents=[researcher, writer],
    tasks=[t_overall],
    process=Process.hierarchical,
    manager_llm="gpt-5",       # 层级模式必须给 manager 一个模型
    verbose=True,
)
print(crew.kickoff(inputs={"topic": "AI Agent 的现状"}))
```

> 注意：`hierarchical` 下 manager 自己会拆 task 并派给下面的人，
> 所以 `t_overall` 是"总任务"，不要再手动拆成 t1/t2 塞进 `tasks=`。

## 4. AutoGen v0.4 入门

### 4.1 背景

AutoGen 在 2025 年初做了重写，从同步 API 改为异步 + actor 模型，老代码（v0.2）大幅不兼容。本章基于 v0.4。

> ⚠️ **上游现状（2026-12）**：`microsoft/autogen` 仓库**已归档**（GitHub `archived=true`，2026-11 停更）。
> 好消息是 **PyPI 上的包仍在维护到 0.7.x**，本章讲的 v0.4+ API 依旧能装能跑；
> 但要知道它的去向：**后继是 Microsoft Agent Framework**（微软新的 Agent 框架），
> 社区另有 **AG2** 分支（原 AutoGen 团队 fork 出来的活跃分支，类名沿用 `autogen` 前缀的旧写法）。
> 本章仍用原版 `autogen-agentchat` 教学（它的多 Agent 群聊抽象更成体系），
> 但**新项目要动手前先确认一下上游状态**，别把归档仓库当成在演进的框架。

```bash
pip install "autogen-agentchat>=0.4" "autogen-ext[openai]>=0.4"
# 需要本地/Docker 代码执行沙箱（§4.4）时，必须额外装 docker extra：
pip install "autogen-ext[docker]>=0.4"
```

### 4.2 核心概念

- **AssistantAgent**：能调工具的 LLM Agent
- **UserProxyAgent**：代表"人"，负责输入与审批；**代码执行在 v0.4 已归 `CodeExecutorAgent`**（v0.2 时代的老印象是"UserProxy 能执行代码"）
- **RoundRobinGroupChat / SelectorGroupChat**：群聊容器
  （`GroupChat` 是 **v0.2 的旧类名**，v0.4 把它拆成了这两种：前者按固定顺序轮流发言，后者由模型每轮挑下一个发言者）
- **Termination**：停止条件（如关键词出现 / 轮数到）

### 4.3 完整代码：模拟产品需求评审会

```python
import asyncio
from autogen_agentchat.agents import AssistantAgent
from autogen_agentchat.teams import SelectorGroupChat
from autogen_agentchat.conditions import TextMentionTermination, MaxMessageTermination
from autogen_ext.models.openai import OpenAIChatCompletionClient

model = OpenAIChatCompletionClient(model="gpt-5")

pm = AssistantAgent(
    name="PM",
    model_client=model,
    system_message="你是产品经理，只关注用户价值和优先级。",
)
designer = AssistantAgent(
    name="Designer",
    model_client=model,
    system_message="你是 UX 设计师，关心交互流程与可用性。",
)
engineer = AssistantAgent(
    name="Engineer",
    model_client=model,
    system_message="你是后端工程师，提技术可行性、成本和风险。",
)
qa = AssistantAgent(
    name="QA",
    model_client=model,
    system_message="你是测试工程师，找漏洞、边缘 case。最后说 APPROVED 表示通过。",
)

term = TextMentionTermination("APPROVED") | MaxMessageTermination(20)

team = SelectorGroupChat(
    participants=[pm, designer, engineer, qa],
    model_client=model,
    termination_condition=term,
)

async def main():
    # 坑：run_stream() 是 async generator，不能 await（await 会报
    # TypeError: object async_generator can't be used in 'await' expression）。
    # 要的是"一边跑一边拿消息"，所以用 async for。
    async for message in team.run_stream(task="评审需求：给我们 SaaS 产品加一个 AI 周报功能"):
        print(message.content)

asyncio.run(main())
```

> 想一次拿到完整结果再处理，用 **`result = await team.run(task=...)`**——
> `run()` 才是可 await 的，它返回 `TaskResult`（含 `.messages`）。
> 记忆法：`run_stream` 配 `async for`，`run` 配 `await`。

### 4.4 Code Execution Agent

AutoGen 自带本地 / Docker 沙箱执行。**要跑 §4.4 这段必须先装 `autogen-ext[docker]` extra**，
否则 `from autogen_ext.code_executors.docker import ...` 会直接
`ModuleNotFoundError: No module named 'docker'`。

```python
import asyncio
from autogen_agentchat.agents import AssistantAgent, CodeExecutorAgent
from autogen_agentchat.teams import SelectorGroupChat
from autogen_agentchat.conditions import MaxMessageTermination
from autogen_ext.code_executors.docker import DockerCommandLineCodeExecutor
from autogen_ext.models.openai import OpenAIChatCompletionClient

model = OpenAIChatCompletionClient(model="gpt-5")

designer = AssistantAgent(
    name="Designer",
    model_client=model,
    system_message="你是 UX 设计师，关心交互流程与可用性。",
)

async def main():
    # executor 是异步上下文管理器：用 async with 包住，退出时容器自动清理
    async with DockerCommandLineCodeExecutor(image="python:3.13-slim", timeout=60) as executor:
        # 关键 3 行：把 executor 接进 Agent，否则它建了也白建
        engineer = CodeExecutorAgent(
            name="Engineer",
            model_client=model,
            code_executor=executor,          # ← 让 Engineer 真把代码跑起来
            system_message="你是后端工程师。写代码验证可行性，先运行再回答。",
        )
        team = SelectorGroupChat(
            participants=[engineer, designer],   # ← 把 Engineer 放进 participants
            model_client=model,
            # 必须给停止条件：CodeExecutorAgent 会一直写代码→跑代码→看结果地循环，
            # 没有上限就会把 token 和容器 CPU 烧光
            termination_condition=MaxMessageTermination(20),
        )
        async for message in team.run_stream(task="估算每天 10 万条周报生成的算力成本"):
            print(message.content)

asyncio.run(main())
```

> 不用 Docker 也可以：`from autogen_ext.code_executors.local import LocalCommandLineCodeExecutor`
> 在本机直接跑代码（更方便，但没有隔离）。
>
> 沙箱安全：生产环境记得给容器加 `--network none`、只读文件系统、内存与超时上限
> （见 §12 常见错误表最后一行）。学习阶段至少把 `timeout` 设小一点。

## 5. LangGraph 多 Agent 模式

```bash
pip install langgraph langchain langchain-anthropic
```

### 5.1 Supervisor 模式（原生写法，可直接跑）

LangGraph 原生就能写 Supervisor，不用任何第三方 supervisor 库：
**一个 supervisor 节点决定下一个 worker，worker 干完把控制权交回 supervisor**。

```python
from typing import Annotated, Literal, TypedDict

from langchain.chat_models import init_chat_model
from langchain_core.messages import AIMessage
from langgraph.graph import END, StateGraph
from langgraph.graph.message import add_messages
from pydantic import BaseModel, Field

# 模型按需替换：anthropic: / openai: / deepseek: 等（要装对应的 langchain-* 包）
llm = init_chat_model("anthropic:claude-sonnet-5-5")


class Route(BaseModel):
    """让 LLM 用结构化输出选下一个 worker，比解析自由文本稳。"""

    next: Literal["researcher", "writer", "FINISH"] = Field(
        description="下一个该干活的 worker；资料够了就选 FINISH"
    )


class S(TypedDict):
    # reducer 必须挂：多个 worker 都要往 messages 里写，不挂会互相覆盖
    messages: Annotated[list, add_messages]
    next: str


def supervisor(s: S) -> dict:
    # 让 LLM 决定下一个 worker
    decision = llm.with_structured_output(Route).invoke(s["messages"]).next
    return {"next": decision}


def researcher(s: S) -> dict:
    return {"messages": [AIMessage(content="[researcher] 查到的资料：……")]}


def writer(s: S) -> dict:
    return {"messages": [AIMessage(content="[writer] 写好的稿子：……")]}


g = StateGraph(S)
g.add_node("supervisor", supervisor)
g.add_node("researcher", researcher)
g.add_node("writer", writer)
g.set_entry_point("supervisor")
# 条件边：supervisor 说 next 是谁，就去哪个节点；FINISH 直接结束
g.add_conditional_edges(
    "supervisor",
    lambda s: s["next"],
    {"researcher": "researcher", "writer": "writer", "FINISH": END},
)
# worker 干完把控制权交回 supervisor（这就是 Supervisor 的定义）
g.add_edge("researcher", "supervisor")
g.add_edge("writer", "supervisor")
app = g.compile()

result = app.invoke({"messages": [("user", "写一篇 1500 字的 Agent 教程")]})
print(result["messages"][-1].content)
```

**三个要点**

1. `messages` 挂 `Annotated[list, add_messages]` reducer——不挂的话后写的 worker 会覆盖先写的
   （这是 §12 常见错误表里"并行结果只剩最后一个"的正解）。
2. `with_structured_output(Route)` 比让 LLM 输出纯文本再正则解析可靠得多；
   用 `Literal` 限定取值，`add_conditional_edges` 的映射表才接得上。
3. **必须设终止出口**：`FINISH → END`，再加 `max_turns` / 超时兜底，
   否则 LLM 选不出 FINISH 就会无限循环（§2.3 讲的 Swarm 死循环，同一个坑）。

> `create_react_agent` / `create_agent` 在 LangGraph 1.x 已迁移到 `langchain.agents`
> （`from langchain.agents import create_agent`；`from langgraph.prebuilt import create_react_agent`
> 仍可用但会打弃用警告）。

### 5.1.1 另一种 Supervisor：agent-as-tool

除了"条件边路由"，官方现在更推荐 **把 worker 包装成工具交给 supervisor**——
supervisor 手里拿着"research / write"两个工具，自己决定调哪个、什么时候收工。
这个写法**不需要写图**，就是普通的多 Agent 组合：

```python
from langchain.agents import create_agent
from langchain.chat_models import init_chat_model
from pydantic import BaseModel, Field

llm = init_chat_model("anthropic:claude-sonnet-5-5")


class Task(BaseModel):
    """交给子 Agent 的任务描述。"""

    question: str = Field(description="要交给这个子 Agent 的一句话任务")


# 1) 先造两个"专业" Agent
researcher = create_agent(
    llm, tools=[], name="researcher", system_prompt="你是资料研究员，只调研、只给来源。"
)
writer = create_agent(
    llm, tools=[], name="writer", system_prompt="你是作者，只成文、不自行搜索。"
)

# 2) 把它们变成 supervisor 可以调用的工具
research_tool = researcher.as_tool(
    name="research", description="需要查资料时调用", args_schema=Task
)
write_tool = writer.as_tool(
    name="write", description="需要成文时调用", args_schema=Task
)

# 3) supervisor 自己就是一个 Agent，工具列表里是上面两个
supervisor = create_agent(
    llm,
    tools=[research_tool, write_tool],
    system_prompt="你是 Supervisor。只调度：需要资料就调 research，需要成文就调 write，够了就直接给最终答复。",
)

result = supervisor.invoke({"messages": [("user", "写一篇 1500 字的 Agent 教程")]})
print(result["messages"][-1].content)
```

**两种写法怎么选**

| | 条件边路由（§5.1） | agent-as-tool（本节） |
|---|---|---|
| 状态 | 显式 `StateGraph`，看得见每一步 | 隐式，全在 Agent 循环里 |
| 落点 | 要精确控制流程、要持久化/回放 | 只是"谁给谁干活"，不想画图 |
| 代码量 | 多（要写节点和边） | 少（几个 `create_agent` + `as_tool`） |
| 官方现状 | 一直可用 | **官方现在主推这条** |

> ⚠️ 老的 `langchain-ai/langgraph-supervisor` 库**已归档**（2026-07 停更），
> 官方 README 明言不再主推、建议改用 tool-calling 方式实现 supervisor——
> 也就是本节这种 agent-as-tool 写法。详见 §13 参考链接。

### 5.2 Hierarchical（嵌套子图）

把每个团队做成一个子图，再在外层 graph 中作为节点 `g.add_node("research_team", research_team_app)`。

### 5.3 Swarm（共享 state + handoff）

`langgraph-swarm`（0.1.x，依赖 langgraph >= 1）提供 Swarm 模式，每个 Agent 有 `handoff` 工具，可显式把控制权交给别的 Agent。

```python
from langgraph_swarm import create_swarm, create_handoff_tool
to_engineer = create_handoff_tool(agent_name="engineer")
```

## 6. 三框架对比

| 维度 | CrewAI | AutoGen v0.4 | LangGraph |
| --- | --- | --- | --- |
| 心智模型 | 角色化任务流 | 群聊对话 | 显式状态图 |
| 易用性 | 高 | 中 | 中（需懂图） |
| 灵活度 | 中 | 高 | 极高 |
| 持久化 | 中（自带） | 需自己加 | 强（Checkpointer） |
| 流式 | 一般 | 强 | 强 |
| 适合场景 | 流水线 | 协作讨论 | 生产级复杂工作流 |
| 学习曲线 | 低 | 中 | 中高 |

## 7. 多 Agent 反模式

不该用多 Agent 的信号：

1. 任务能用一个 prompt + 几个工具搞定
2. 上下文 < 8K，单 Agent 完全装得下
3. 实时延迟敏感（< 2 秒响应）
4. 没有评测机制（多 Agent 出错你都不知道哪步错的）
5. 团队还没把单 Agent 玩熟

**Anthropic 的建议**（可查证，出处见 §13）：

- 《Building Effective Agents》：*"When building applications with LLMs, we recommend finding the simplest solution possible, and only increasing complexity when needed."*——**先找最简单可行的方案**，复杂度只在确实需要时才往上加（很多场景根本不需要 Agent 系统）。
- 《How we built our multi-agent research system》：多 Agent 被描述为**有效但昂贵**——
  原文数据是 "agents typically use about **4×** more tokens than chat interactions, and
  multi-agent systems use about **15×** more tokens than chats"。作者同时指出，
  多 Agent 只在"任务价值高到能覆盖这部分额外成本"时才划算。

> 所以正确的顺序是：**单 Agent 做到瓶颈了，再上多 Agent**。
> 具体倍数以官方原文为准，你的场景可能差很多——自己实测（见 §9.1）。

## 8. Agent 间通信协议

### 8.1 消息格式（推荐）

```json
{
  "from": "researcher",
  "to": "writer",
  "type": "result",
  "payload": {"summary": "...", "sources": [...]},
  "trace_id": "abc-123"
}
```

### 8.2 共享 state vs 消息传递

- 共享 state（LangGraph 风格）：所有 Agent 读写同一个 dict，方便但容易冲突
- 消息传递（AutoGen 风格）：显式发消息，更解耦但啰嗦

实战建议：核心数据放共享 state，临时讨论用消息。

## 9. 实战：AI 投资研究小组

任务：给一只股票（如 NVDA）出投研报告。

四个 Agent：

1. **行业分析师**：搜行业趋势、竞争格局
2. **财报阅读员**：解析最新季报关键指标
3. **风险分析师**：找潜在风险（监管 / 技术 / 市场）
4. **投资顾问**：综合给出买 / 持有 / 卖

```python
from crewai import Agent, Task, Crew, Process
from crewai_tools import SerperDevTool, ScrapeWebsiteTool

LLM = "anthropic/claude-sonnet-5-5"   # 不写 llm 会用 CrewAI 内置的默认模型（旧名，别依赖）

search, scrape = SerperDevTool(), ScrapeWebsiteTool()

industry = Agent(role="行业分析师", goal="给出 {ticker} 所在行业 5 年趋势",
                 backstory="麦肯锡 TMT 出身。只做行业分析，绝不给买卖建议。",
                 llm=LLM, tools=[search, scrape], verbose=True)
finance = Agent(role="财报分析师", goal="解析 {ticker} 最新季报",
                backstory="CFA 三级，擅长拆解利润表。只读财报，不给结论。",
                llm=LLM, tools=[search, scrape], verbose=True)
risk = Agent(role="风险分析师", goal="列 {ticker} 三大风险",
             backstory="前央行金融稳定局。只列风险，不做投资建议。",
             llm=LLM, tools=[search, scrape], verbose=True)
advisor = Agent(role="投资顾问", goal="给出明确的 BUY/HOLD/SELL 建议",
                backstory="20 年公募基金经理。只综合上面三份产出并给结论，不自行搜索。",
                llm=LLM, verbose=True)

t1 = Task(description="分析 {ticker} 所在行业的趋势与对手", agent=industry,
          expected_output="行业 5 年趋势 + 主要对手 SWOT")
t2 = Task(description="解析 {ticker} 最新一季度的营收/利润/现金流", agent=finance,
          expected_output="关键财务指标表 + 同比环比")
t3 = Task(description="找 {ticker} 三大风险并量化影响", agent=risk,
          expected_output="风险清单 + 概率/影响打分")
t4 = Task(description="综合以上输出投资建议", agent=advisor,
          expected_output="BUY/HOLD/SELL + 一页报告", context=[t1, t2, t3])

crew = Crew(agents=[industry, finance, risk, advisor],
            tasks=[t1, t2, t3, t4], process=Process.sequential, verbose=True)
print(crew.kickoff(inputs={"ticker": "NVDA"}))
```

跑完看产物，重点观察：

- 各 Agent 是否守在自己角色（risk 别去写买卖建议）
- 引用是否真实存在（要主动核查）
- token 总量（**这属于示例量级，实际数值以你自己的实测为准**，别当常数用）

> 具体怎么拿 token 数：见 §9.1「怎么量 token 成本」。

### 9.1 怎么量 token 成本

多 Agent 最贵的不是某一次调用，而是**每个 Agent 都带着完整历史重复读一遍**。
所以量 token 不是可选项，是"该不该上多 Agent"的决策依据。

**AutoGen**：usage 挂在 **model client** 上，跑完直接读（`total_usage()` 是方法不是属性）：

```python
result = await team.run(task="评审需求：…")
usage = model.total_usage()          # RequestUsage(prompt_tokens=..., completion_tokens=...)
print("prompt:", usage.prompt_tokens, "completion:", usage.completion_tokens)
print("合计:", usage.prompt_tokens + usage.completion_tokens)
```

> 注意：`TaskResult` 本身**没有** `usage` 属性（只有 `.messages` / `.stop_reason`），
> token 数要从你传进去的 `model_client` 上取。

**CrewAI**：跑完 kickoff 后读 `crew.usage_metrics`
（1.x 的字段名是 `usage_metrics`，里面有 `total_tokens` / `prompt_tokens` /
`completion_tokens` / `successful_requests`；版本间字段名可能微调，
不确定时直接 `print(crew.usage_metrics)` 看实际结构最稳）：

```python
result = crew.kickoff(inputs={"ticker": "NVDA"})
print(crew.usage_metrics)      # UsageMetrics(total_tokens=..., prompt_tokens=..., completion_tokens=...)
```

**LangGraph**：`create_agent` / `create_react_agent` 返回的图支持传 `stream_mode="updates"`
拿到每一步的产出；token 数同样从消息的 `usage_metadata` 里读：

```python
for msg in result["messages"]:
    usage = getattr(msg, "usage_metadata", None)
    if usage:
        print(usage.get("input_tokens"), usage.get("output_tokens"))
```

**怎么算"多 Agent 的倍数"**：同一份任务，
① 用**一个** Agent + 全部工具跑一遍，记 token 数 `single`；
② 用 N 个 Agent 跑同一份任务，记 token 数 `multi`；
③ 倍数 = `multi / single`。
这个比值就是多 Agent 的真实成本代价——**务必自己实测**，别引用别人的数字。

## 10. 练习

1. 把上面投资小组改成 LangGraph Supervisor 实现，并对比 token 消耗
2. 为投资小组加一个"用户提问"环节（人类可以打断追问）
3. 用 AutoGen 重写"内容工作室"，让 critic 和 writer 真的"吵架"，观察是否质量更高
4. 设计一个故意会失败的任务（比如让 risk 给买卖建议），看你的 system prompt 是否能稳住角色
5. 给整个 Crew 加上日志，输出每个 Agent 的 token / 耗时

## 11. ✅ 本周 Checklist

- [ ] 能画出三种多 Agent 拓扑并各举一例
- [ ] 用 CrewAI 跑通了内容工作室
- [ ] 用 AutoGen 跑通了产品评审会
- [ ] 用 LangGraph 写过 Supervisor 模式
- [ ] 能说出多 Agent 反模式三条
- [ ] 完成投资研究小组实战并核对产出
- [ ] 估算了一次任务的 token 成本
- [ ] 能估算多 Agent 相对单 Agent 的 token 倍数（并给出实测数）
- [ ] 给每个 Agent 划了「只做什么 / 绝不做什么」的边界
- [ ] worker 的输出用 reducer 汇总，没有互相覆盖

---

## 12. 🐛 常见错误

| 错误现象 | 原因 | 解决 |
|---|---|---|
| 简单任务硬上多 Agent，成本翻十倍 | 没评估「多 Agent 增益 > 成本」 | 先单 Agent + 好工具；多 Agent 只在角色确实需要不同上下文/工具时用 |
| Agent 角色越位 | system prompt 只描述任务、没划边界 | 每个 Agent 写清「只做什么 / 绝不做什么」，再加一道输出校验 |
| worker 输出互相覆盖 | 共享 state 都写同一个 key | 每个 worker 写独立 key，或用 `Annotated[list, operator.add]` 汇总 |
| 并行结果只剩最后一个 | 汇总节点没有 reducer | 汇总字段挂 reducer，否则后写的覆盖先写的 |
| token 成本失控 | 每个 Agent 都带完整历史与长 prompt | 共享「事实层」检索结果，各 Agent 只带自己角色片段 |
| AutoGen 示例跑不起来 | 还在抄 v0.2 的老 API | v0.4 是全新 API（`AssistantAgent` / `Runtime`），照官方最新示例抄；`GroupChat` 已是 v0.2 旧名，改用 `RoundRobinGroupChat` / `SelectorGroupChat` |
| `await team.run_stream(...)` 报 TypeError | 把 async generator 当普通协程 await 了 | `run_stream` 用 `async for`；要一次拿全量结果才用 `await team.run(...)` |
| `ModuleNotFoundError: No module named 'docker'` | 只装了 `autogen-ext[openai]` | 代码执行沙箱要另装 `pip install "autogen-ext[docker]"`，并把 executor 传给 `CodeExecutorAgent` |
| 报告里的引用是编的 | 没有「引用必须真实」的校验 | 让 critic Agent 专门核对引用，或加 URL 存在性检查 |
| 代码执行 Agent 跑飞 | Docker executor 没有资源限制 | `--network none`、只读文件系统、内存与超时上限 |

---

## 13. 📚 参考与延伸阅读

- CrewAI 文档：<https://docs.crewai.com>
- Microsoft AutoGen 文档（v0.4）：<https://microsoft.github.io/autogen>
  —— ⚠️ 上游仓库 `microsoft/autogen` **已归档**（2026-11）；包仍在 PyPI 维护到 0.7.x，
  后继框架是 **Microsoft Agent Framework**，社区分支见 **AG2**（<https://github.com/ag2ai/ag2>）
- LangChain 多 Agent 文档（Supervisor / Handoff / Subagent）：<https://docs.langchain.com/oss/python/langchain/multi-agent>
- `langchain-ai/langgraph-supervisor` —— ⚠️ **已归档**（2026-07 停更），官方 README 已明言
  不再主推该库、建议改用 tool-calling（agent-as-tool）方式实现 supervisor。
  现在请直接看上面的 LangChain 多 Agent 文档，或本篇 §5.1.1：<https://github.com/langchain-ai/langgraph-supervisor>
- Anthropic《Building Effective Agents》（先找最简单方案 / workflow 与 agent 的区分）：<https://www.anthropic.com/research/building-effective-agents>
- Anthropic《How we built our multi-agent research system》—— 多 Agent 的工程细节与成本（约 4× / 15× token 的原始出处）：<https://www.anthropic.com/research/multi-agent-research-system>
- 延伸阅读 · **A2A 协议**（Agent-to-Agent，Agent 互操作的另一套标准，与 MCP 互补）：<https://a2a-protocol.org>

下一周（第 08 篇），我们让 Agent 长出"手"——直接操作浏览器和电脑。
