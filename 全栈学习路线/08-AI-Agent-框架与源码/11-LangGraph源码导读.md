---
title: LangGraph 源码导读
type: weekly-tutorial
chapter: "08"
chapter_title: AI Agent 框架与源码
order: 12
week: 11
prerequisites:
  - 第 10 篇
outputs:
  - 源码注释
tags: [agent, langgraph, source-code, pregel, checkpointer]
prev: "[[10-可观测性]]"
next: "[[12-写mini-agent-sdk]]"
created: 2026-06-19
updated: 2026-12-09
---

# 第 11 篇 · LangGraph 源码导读

## 0. 一句话开场

会用框架的人多，懂框架的人少。这周我们一起把 LangGraph 拆开看，搞懂它的"图执行引擎"是怎么写的——既能让你写 bug 时一眼看出根因，也是面试 Agent 工程师的硬通货。

## 1. 为什么读源码

类比：开车的人多，懂发动机原理的人少。但能修车、能改装、能造车的人，永远是更稀缺的。

具体收益：

- 出 bug 时不用瞎猜（"为什么 state 没更新？"——你看一眼 channel 实现就知道了）
- 性能优化心里有数（哪些操作 O(n)、哪些操作 O(1)）
- 设计自己 Agent SDK 时有「最佳实践参考」（第 12 篇我们就要造一个）
- 面试时谈源码，比谈使用经验高一档

## 2. 准备工作

> **本章基于 LangGraph `1.2.25`**（PyPI 当前 latest），全篇提到的每个源码路径都以这个 tag 为准。1.x 相比 0.2 做过一次大规模目录重构（模块名加下划线前缀、`prebuilt` 拆成独立包、checkpoint 拆成独立包），**按 0.2 时代老博客的路径找文件一定找不到**——这正是本章要解决的问题。

```bash
git clone https://github.com/langchain-ai/langgraph.git
cd langgraph
git checkout 1.2.25  # 选个稳定 tag，避免主干太动
code .  # VS Code 或 Cursor，方便跳转
```

> **tag 命名坑**：langgraph 的 git tag **没有 `v` 前缀**。`git checkout v1.2.25` 会报 `pathspec 'v1.2.25' did not match`——正确写法是 `git checkout 1.2.25`（0.2 时代同理，写 `0.2.73` 而非 `v0.2.73`）。
>
> 子包用 `==` 分隔成独立 tag，例如 `sdk==0.2.15`、`prebuilt==0.2.3`（这类 tag 名里的 `==` 在 shell 里要加引号：`git checkout 'sdk==0.2.15'`）。

库结构（核心包 `libs/langgraph/langgraph/`，1.2.25 实测）：

```
graph/
  __init__.py
  state.py      # StateGraph, CompiledStateGraph
  _branch.py    # BranchSpec（条件边的分支定义）
  _node.py      # StateNodeSpec / StateNode 类型定义
  message.py    # MessagesState 等便捷类
pregel/
  __init__.py   # 只导出 Pregel, NodeBuilder
  main.py       # Pregel 类本身（引擎入口）
  _loop.py      # 主循环（PregelLoop / SyncPregelLoop / AsyncPregelLoop）
  _read.py      # PregelNode（节点读 channel）
  _write.py     # ChannelWrite（节点写 channel）
  _runner.py    # 任务调度器（PregelRunner）
  _retry.py     # 重试逻辑（arun_with_retry）
  _algo.py      # superstep 算法（prepare_next_tasks / apply_writes）
  _io.py        # 输入输出处理（map_input / read_channels）
  types.py      # 只是 langgraph.types 的 deprecated 再导出
channels/
  base.py
  last_value.py
  topic.py
  binop.py
  any_value.py / ephemeral_value.py / untracked_value.py / ...
managed/
  base.py       # ManagedValue 抽象（运行时依赖注入）
  is_last_step.py
```

独立包（同一 monorepo，但**不是** `libs/langgraph/langgraph/` 下的目录）：

```
libs/checkpoint/langgraph/checkpoint/        # 持久化（langgraph-checkpoint 包）
  base/__init__.py   # Checkpoint / CheckpointMetadata
  memory/__init__.py # MemorySaver
  serde/jsonplus.py  # msgpack 序列化
libs/prebuilt/langgraph/prebuilt/            # 预置组件（langgraph-prebuilt 包）
  chat_agent_executor.py  # ReAct Agent 旧执行器（v1 起 create_react_agent 已迁到 langchain；官方入口是 langchain.agents.create_agent）
  tool_node.py
```

阅读心法：**先 demo 再源码**。先用框架跑通最小例子，再把那个例子的执行流程"在源码里走一遍"。

> **看源码片段的约定**：本章的代码块是**从源码里摘录的片段**，用 `...` 表示省略的参数与函数体，有些块还保留了源码里的位置参数 + 关键字参数混排（原样摘录，未做重排）。这些块**不是可直接运行的完整代码**，读的时候关注「参数有哪些、做了什么」即可；想跑完整实现，去对应文件看全，或用 pip 装上 `langgraph==1.2.25` 后自己 `inspect.signature` 核对。

## 3. StateGraph 内部

### 3.1 add_node 做了什么

打开 `graph/state.py` 找 `def add_node`（1.2.25 真实签名，省略了一堆可选项）：

```python
def add_node(
    self,
    node: str | StateNode[NodeInputT, ContextT],
    action: StateNode[NodeInputT, ContextT] | None = None,
    *,
    defer: bool = False,
    metadata: dict[str, Any] | None = None,
    input_schema: type[NodeInputT] | None = None,
    retry_policy: RetryPolicy | Sequence[RetryPolicy] | None = None,
    cache_policy: CachePolicy | None = None,
    error_handler: StateNode[Any, ContextT] | None = None,
    destinations: dict[str, str] | tuple[str, ...] | None = None,
    timeout: float | timedelta | TimeoutPolicy | None = None,
    trace_policy: TracePolicy | None = None,
) -> Self:
    ...
```

名字推断的逻辑（1.2.25 原文）：

```python
if not isinstance(node, str):
    action = node
    if isinstance(action, Runnable):
        node = action.get_name()      # Runnable 走 get_name()，不是 .name 属性
    else:
        node = getattr(action, "__name__", action.__class__.__name__)
```

然后落到 `self.nodes[name] = StateNodeSpec(...)`：

```python
self.nodes[node] = StateNodeSpec[StateT, ContextT](
    coerce_to_runnable(action, name=node, trace=False),  # 关键：统一包成 Runnable
    metadata,
    input_schema=self.state_schema,
    retry_policy=retry_policy,
    cache_policy=cache_policy,
    ...
)
```

关键：所有 node 被包成 `Runnable`（LangChain 的统一抽象，提供 invoke / batch / stream / astream）。

> **0.2 → 1.x 的两处改名**：0.2 时代的关键字是 `input=` 和 `retry=`，1.x 改成 `input_schema=` 和 `retry_policy=`。老参数**仍然接受但会发弃用警告**（实装验证：`LangGraphDeprecatedSinceV05`，提示 "use `input_schema` instead" / "use `retry_policy` instead"），照抄老教程会看到一片黄色警告。

### 3.2 add_edge / add_conditional_edges

```python
self.edges.add((start_key, end_key))                       # 普通边，存的是集合
self.branches[source][name] = BranchSpec.from_path(path, path_map, True)  # 条件边
```

存的是「图的拓扑」，没有任何执行逻辑。

> 0.2 时代条件边存的是 `Branch(condition, ends, then)`；1.x 改成 `BranchSpec`（定义在 `graph/_branch.py`），字段是 `path` / `ends` / `input_schema`，且 `then` 这个参数在 1.x 已移除。

### 3.3 compile 的产物

```python
def compile(
    self,
    checkpointer: Checkpointer = None,
    *,
    cache: BaseCache | None = None,
    store: BaseStore | None = None,
    interrupt_before: All | list[str] | None = None,
    interrupt_after: All | list[str] | None = None,
    debug: bool = False,
    name: str | None = None,
    transformers: Sequence[Callable[[tuple[str, ...]], Any]] | None = None,
) -> CompiledStateGraph[StateT, ContextT, InputT, OutputT]:
    ...
    compiled = CompiledStateGraph[StateT, ContextT, InputT, OutputT](
        builder=self,
        schema_to_mapper={},
        context_schema=self.context_schema,
        nodes={},
        channels={
            **self.channels,                              # ← 每个 state 字段一个 channel
            **self.managed,                              # ← 运行时依赖（不进 checkpoint）
            START: EphemeralValue(self.input_schema),
        },
        input_channels=START,
        stream_mode="updates",
        output_channels=output_channels,
        stream_channels=stream_channels,
        checkpointer=checkpointer,
        ...
    )
    compiled.attach_node(START, None)
    for key, node in self.nodes.items():
        compiled.attach_node(key, node)                   # ← 每个 node 变成 PregelNode
    return compiled
```

`CompiledStateGraph` 才是真正可跑的对象，继承自 `Pregel`（MRO 实测：`CompiledStateGraph → Pregel → PregelProtocol → Runnable`）。它做了：

- 把每个 node 变成 `PregelNode`（含 channels / triggers / mapper / writers / bound / retry_policy 等字段，定义在 `pregel/_read.py`）
- 把 state schema 变成 channels（每个字段一个 channel）
- 把边变成 channel 订阅关系

> **坑：`self._build_channels()` 这个方法不存在**（0.2 时代也不是这个名字）。1.2.25 的真实机制是：`StateGraph.__init__` 里调 `_add_schema(self.state_schema)`，它内部调模块级函数 `_get_channels(schema)`（在 `graph/state.py`）——`_get_channels` 对每个字段调 `_get_channel`，后者按优先级选：显式指定 `BaseChannel` 子类 → 有 reducer 的走 `BinaryOperatorAggregate` → 都没有就用 `LastValue` 兜底。

记住：**StateGraph 是搭积木，CompiledStateGraph / Pregel 才是引擎**。

## 4. Pregel 模型简介

Pregel 是 Google 2010 年提出的图计算模型（论文："Pregel: A System for Large-Scale Graph Processing"），核心思想叫 **BSP（Bulk Synchronous Parallel）**：

```
loop:
    1. 收消息（每个顶点收上一轮发来的消息）
    2. 顶点计算（基于自身状态 + 消息）
    3. 发消息（给邻居）
    4. 同步屏障（所有顶点都做完，才进入下一轮）
直到没有顶点活跃
```

每一轮叫 **superstep**。LangGraph 把每个 node 当作一个顶点，channel 当作消息通道。

为什么这么设计？

- 同步屏障让并行执行可预测（不会出现"A 还没跑完，B 就读到一半数据"）
- 容易做 checkpoint（每个 superstep 之间状态一致）
- 容易做 streaming（一个 superstep 一个事件）

## 5. Pregel 在 LangGraph 中的实现

### 5.1 主循环 PregelLoop

`pregel/_loop.py`（1.2.25），简化伪代码：

```python
class PregelLoop:
    def tick(self) -> bool:                       # 注意：是同步方法，不是 async
        # 1. 选出本轮要跑的 task（真实入口是 self._prepare_tasks_and_emit_checkpoint()）
        self._prepare_tasks_and_emit_checkpoint()
        if not self.tasks:
            self.status = "done"
            return False  # 没活了，退出
        ...
        return True

    def _prepare_tasks_and_emit_checkpoint(self) -> None:
        self.tasks = prepare_next_tasks(
            self.checkpoint, self.checkpoint_pending_writes, self.nodes,
            self.channels, self.managed, self.config, self.step, self.stop,
            for_execution=True,
        )

    def after_tick(self) -> None:
        # 3. 应用写入到 channels（同步屏障）
        self.updated_channels = apply_writes(
            self.checkpoint, self.channels, self.tasks.values(),
            self.checkpointer_get_next_version, self.trigger_to_nodes,
        )
        # 4. 持久化 checkpoint（_put_checkpoint → checkpointer.aput）
```

外层（`pregel/main.py` 里驱动）：

```python
while loop.tick():                 # 1. 选任务
    for _ in runner.tick(...):      # 2. 执行（并发，PregelRunner）
        yield from _output(...)     # 3. 流式输出
    loop.after_tick()               # 4. 应用写入 + 落 checkpoint
```

> **1.x 的关键变化**：0.2 时代一个 `PregelLoop.tick()` 就把「选任务 → 执行 → 应用写入 → 落 checkpoint」全干了；1.x 拆成了 **两个对象**：`PregelLoop`（状态机，`_loop.py`）负责选任务和应用写入，`PregelRunner`（执行器，`_runner.py`）负责真正跑节点。同步屏障的语义没变，但代码位置变了——想看重试逻辑去 `_retry.py`，想看任务调度去 `_runner.py`。

### 5.2 PregelExecutableTask

1.2.25 实测：定义在 **`langgraph/types.py`**（不是 `pregel/` 下；`pregel/types.py` 只是它的 deprecated 再导出），是一个 **dataclass**：

```python
@dataclass(**_T_DC_KWARGS)
class PregelExecutableTask:
    name: str
    input: Any
    proc: Runnable
    writes: deque[tuple[str, Any]]     # 节点产生的 channel 写入
    config: RunnableConfig
    triggers: Sequence[str]
    retry_policy: Sequence[RetryPolicy]
    cache_key: CacheKey | None
    id: str
    path: tuple[str | int | tuple, ...]
    writers: Sequence[Runnable] = ()
    subgraphs: Sequence[PregelProtocol] = ()
    timeout: TimeoutPolicy | None = None
```

每个 task = 「这一轮要跑的某个节点的某次实例」。同一节点可能被 fan-out 多次（map-reduce 场景）。

> **0.2 → 1.x 的差异**：0.2 时代它是 `NamedTuple`、定义在 `langgraph/types.py`、`writes` 是 `list`；1.x 改成 dataclass（`writes` 改成 `deque`），并多出 `config` / `cache_key` / `writers` / `subgraphs` / `timeout` 五个字段。**完整字段以 `langgraph/types.py` 为准**。

### 5.3 prepare_next_tasks

`pregel/_algo.py`（1.2.25；0.2 时代这个文件叫 `pregel/algo.py`）：

- 看每个节点 `triggers`（订阅的 channel）有没有"被更新过"
- 有更新 → 该节点入选本轮 task
- 通过 `Send` 包发起的 fan-out 也在这里展开（`prepare_push_task_send`）

1.2.25 的真实签名（注意比 0.2 多了 `pending_writes` / `managed` / `store` / `cache_policy` 等参数）：

```python
def prepare_next_tasks(
    checkpoint: Checkpoint,
    pending_writes: list[PendingWrite],
    processes: Mapping[str, PregelNode],
    channels: Mapping[str, BaseChannel],
    managed: ManagedValueMapping,
    config: RunnableConfig,
    step: int,
    stop: int,
    *,
    for_execution: bool,
    store: BaseStore | None = None,
    checkpointer: BaseCheckpointSaver | None = None,
    ...
) -> dict[str, PregelTask] | dict[str, PregelExecutableTask]:
    ...
```

## 6. Channel：节点间通信

### 6.1 LastValue

`channels/last_value.py`：每次 update 覆盖前值。这是最常见的字段类型（没有配 reducer 的字段都落到它）。

```python
class LastValue(Generic[Value], BaseChannel[Value, Value, Value]):
    """Stores the last value received, can receive at most one value per step."""

    def update(self, values: Sequence[Value]) -> bool:
        if len(values) == 0:
            return False
        if len(values) != 1:
            msg = create_error_message(
                message=f"At key '{self.key}': Can receive only one value per step. "
                        "Use an Annotated key to handle multiple values.",
                error_code=ErrorCode.INVALID_CONCURRENT_GRAPH_UPDATE,
            )
            raise InvalidUpdateError(msg)
        self.value = values[-1]
        return True

    def get(self) -> Value:
        if self.value is MISSING:
            raise EmptyChannelError()
        return self.value
```

如果两个并行 node 都写同一个 LastValue 字段 → 报错（实装验证：`InvalidUpdateError: At key 'v': Can receive only one value per step. Use an Annotated key to handle multiple values.`）。这就是为什么「并行写 messages 必须用 reducer」。

### 6.2 Topic

`channels/topic.py`：节点间的 **pub/sub 通道**。默认 `accumulate=False`，也就是**每个 superstep 结束后会清空**——只把本步收到的广播留给订阅者，不做累积。

```python
class Topic(Generic[Value], BaseChannel[Sequence[Value], Value | list[Value], list[Value]]):
    def __init__(self, typ: type[Value], accumulate: bool = False) -> None:
        super().__init__(typ)
        self.accumulate = accumulate
        self.values = list[Value]()

    def update(self, values: Sequence[Value | list[Value]]) -> bool:
        updated = False
        if not self.accumulate:
            updated = bool(self.values)
            self.values = list[Value]()      # ← 每步先清空（这才是 Topic 的关键语义）
        if flat_values := tuple(_flatten(values)):
            updated = True
            self.values.extend(flat_values)
        return updated
```

要在 state 里显式声明才走 Topic（实装验证：`_get_channel` 认得 `Annotated[..., Topic(...)]`）：

```python
from langgraph.channels.topic import Topic
from typing import Annotated

feeds: Annotated[list, Topic(int)]                 # 每步清空
feeds2: Annotated[list, Topic(int, accumulate=True)]  # 跨步累积
```

> **⚠️ 常见误解：`messages` 字段不是 Topic。**
>
> `messages` 走的是 **BinaryOperatorAggregate**（见 §6.3），不是 Topic。实装验证（langgraph 1.2.25）：
>
> ```
> MessagesState.__annotations__ = {'messages': Annotated[list[AnyMessage], add_messages]}
> _get_channels(MessagesState) → {'messages': BinaryOperatorAggregate}   # 不是 Topic
> ```
>
> 两者是完全不同的机制：
>
> | | Topic | BinaryOperatorAggregate |
> |---|---|---|
> | 定位 | 节点间 pub/sub 广播 | state 字段的**合并策略** |
> | 合并方式 | 追加到列表 | 用二元算子（reducer）合并两个值 |
> | 生命周期 | 默认每步清空（`accumulate=False`） | 值一直累积在 checkpoint 里 |
> | 声明方式 | `Annotated[T, Topic(...)]` | `Annotated[T, add_messages]` |
>
> `add_messages` 之所以看着像 Topic，是因为它的**效果**是追加消息——但实现路径是「拿旧值和新值调一次 `add_messages(old, new)`，返回新值」，属于算子聚合，不是广播。

### 6.3 BinaryOperatorAggregate

`channels/binop.py`：用任意二元算子聚合（求和 / 取最大 / 拼接）。

```python
from operator import add
counter: Annotated[int, add]   # 多个写入会被加起来
```

`messages` 就是这一族：state.py 的 `_is_field_binop()` 看到 `Annotated` 里的元数据是个**二元可调用对象**，就生成 `BinaryOperatorAggregate(typ, meta[-1])`。实装验证：

```python
chans, managed, hints = _get_channels(MessagesState)
chans["messages"].operator is add_messages   # True
```

### 6.4 ManagedValue（不是 channel）

「把运行时依赖注入到节点」这套机制在 1.x 里叫 **ManagedValue**，它**不在 `channels/` 目录**——`channels/` 里只有真正的 channel 实现。

- 1.2.25 路径：`managed/base.py`（抽象基类 `ManagedValue`）+ `managed/is_last_step.py`（`IsLastStep` / `RemainingSteps` 两个现成实现）
- 实装验证：`channels/context.py` 在 1.2.25 **已不存在**；`langgraph.managed` 只导出 `IsLastStep` / `RemainingSteps`

```python
# managed/is_last_step.py
class IsLastStepManager(ManagedValue[bool]):
    @staticmethod
    def get(scratchpad: PregelScratchpad) -> bool:
        return scratchpad.step == scratchpad.stop - 1

IsLastStep = Annotated[bool, IsLastStepManager]
```

ManagedValue 的语义是：**编译期决定、运行期取值，不进 checkpoint**。

> **0.2 → 1.x 的位置变化**：0.2 时代有个 `channels/context.py`，但它**只有 3 行**，是个转发垫片——`from langgraph.managed.context import Context as ContextManagedValue; Context = ContextManagedValue.of`，本体在 `managed/context.py`。它从来就不是一个 channel。1.x 把 `Context` 换成了更通用的 `Runtime`（`langgraph/runtime.py`），配合 `StateGraph(context_schema=...)` 使用。
>
> ```python
> from langgraph.runtime import Runtime
>
> class Context(TypedDict):
>     db_conn: str
>
> graph = StateGraph(State, context_schema=Context)
>
> def node(state: State, runtime: Runtime[Context]) -> dict:
>     conn = runtime.context["db_conn"]      # 运行期注入，不进 checkpoint
>     ...
> ```

## 7. 中断（interrupt）实现

人工审批 / 长任务暂停 必备。

### 7.1 静态 interrupt

`compile(interrupt_before=["payment"])`：在执行 `payment` 节点前，PregelLoop 停下并把状态保存。下次 `invoke(None, config)` 时从 checkpoint 恢复继续跑。

1.2.25 的真实实现（`pregel/_loop.py` 的 `tick()`）：

```python
if self.interrupt_before and should_interrupt(
    self.checkpoint, self.interrupt_before, self.tasks.values()
):
    self.status = "interrupt_before"
    raise GraphInterrupt()
```

注意是**抛 `GraphInterrupt` 异常**（不是简单 break），由上层捕获后落 checkpoint；`interrupt_after` 同理（`self.status = "interrupt_after"` 后同样 `raise GraphInterrupt()`）。

### 7.2 动态 interrupt

```python
from langgraph.types import interrupt
def node(state):
    answer = interrupt({"question": "你确认转账吗？"})
    return {"confirmed": answer}
```

源码里：`interrupt()` 抛出 `GraphInterrupt` 异常 → PregelLoop catch → 标记任务挂起 → 持久化 → 等待 `Command(resume=...)` 注入。

1.2.25 的 `interrupt()` 实现在 `langgraph/types.py`（实装验证）：第一次调用时构造 `Interrupt(value=..., id=..., response_schema=...)` 并 `raise GraphInterrupt((interrupt,))`；恢复后**从节点开头重新执行**，靠 `scratchpad.interrupt_counter()` 计数跳过已经回答过的那几个 `interrupt()` 调用。所以节点里有多处 `interrupt()` 时，恢复值按调用顺序一一对应。

阅读时找：`pregel/_runner.py` 中的 `GraphInterrupt` 处理分支（1.2.25 实测在 594 / 698 行附近；`_loop.py` 里也有几处 `GraphInterrupt`，那是「静态中断」和「挂起任务」的路径）。0.2 时代这个文件叫 `pregel/runner.py`，没有下划线。

## 8. Checkpointer 设计

### 8.1 数据模型

1.2.25 实测（`libs/checkpoint/langgraph/checkpoint/base/__init__.py`）：

```python
class Checkpoint(TypedDict):
    v: int
    id: str           # 当前 checkpoint id
    ts: str           # ISO 8601 时间
    channel_values: dict[str, Any]
    channel_versions: ChannelVersions
    versions_seen: dict[str, ChannelVersions]   # {node_id: {channel: version}}
    updated_channels: list[str] | None          # 本次 checkpoint 更新了哪些 channel
```

> **0.2 → 1.x 的字段差异**：0.2 时代的 `Checkpoint` 第七个字段是 `pending_sends: list`；1.2.25 换成了 `updated_channels`。`pending_sends` 这个概念没消失——它挪到了 `CheckpointTuple.pending_writes`（以及 `base/__init__.py` 里读 checkpoint 的兼容分支），不再是 `Checkpoint` 的字段。

### 8.2 父子关系

父子关系记录在 **metadata** 里，不在 `Checkpoint` 本体。1.2.25 实测：

```python
class CheckpointMetadata(TypedDict, total=False):
    source: Literal["input", "loop", "update", "fork"]
    step: int
    parents: dict[str, str]     # ← checkpoint namespace → 父 checkpoint id
    run_id: str
    counters_since_delta_snapshot: dict[str, tuple[int, int]]
```

> **⚠️ 1.x 里没有 `parent_checkpoint_id` 这个键**。0.2 时代 `parent_checkpoint_id` 在 `CheckpointMetadata` 里；1.x 改成了 **`parents: dict[str, str]`**（key 是 checkpoint namespace，value 是父 checkpoint 的 id），因为一个 checkpoint 可能有多个父（子图场景）。
>
> 同一个 thread 是一条链，分叉（fork）会产生子链——这就是 time-travel debugging 的基础。
>
> **顺带一提**：如果你去看 SQLite 的建表语句，会发现 `checkpoints` 表里**确实有一列叫 `parent_checkpoint_id`**——但那是**存储层**的字段，和 metadata 里的 `parents` 不是一回事。实装验证：`SqliteSaver.put()` 写入时这列取的是 `config["configurable"].get("checkpoint_id")`（即调用方声称的父 checkpoint），而 metadata 里的 `parents` 是引擎自己算的。看表结构时别把这两者混起来。

### 8.3 存储后端

- `MemorySaver` / `InMemorySaver`（内存，开发用；1.2.25 实测两者是**同一个类**，`MemorySaver is InMemorySaver == True`）
- `SqliteSaver` / `AsyncSqliteSaver`（单机持久化）——装 `langgraph-checkpoint-sqlite`（1.2.25 对应版本 3.1.3）
- `PostgresSaver`（生产）——装 `langgraph-checkpoint-postgres`（1.2.25 对应版本 3.2.1）
- 字段：`checkpoints` 表 + `writes` 表（增量写入，避免每次复制全量 state）

`SqliteSaver` 的建表语句（1.2.25 实测）：

```sql
CREATE TABLE IF NOT EXISTS checkpoints (
    thread_id TEXT NOT NULL,
    checkpoint_ns TEXT NOT NULL DEFAULT '',
    checkpoint_id TEXT NOT NULL,
    parent_checkpoint_id TEXT,
    type TEXT,
    checkpoint BLOB,     -- 序列化后的完整 checkpoint
    metadata BLOB,
    PRIMARY KEY (thread_id, checkpoint_ns, checkpoint_id)
);

CREATE TABLE IF NOT EXISTS writes (
    thread_id TEXT NOT NULL,
    checkpoint_ns TEXT NOT NULL DEFAULT '',
    checkpoint_id TEXT NOT NULL,
    task_id TEXT NOT NULL,
    task_path TEXT NOT NULL DEFAULT '',
    idx INTEGER NOT NULL,
    channel TEXT NOT NULL,
    ...
);
```

> **坑：后三个不是 `pip install langgraph` 就能用的**。1.2.25 实测：本机只装 `langgraph` 时 `from langgraph.checkpoint.sqlite import SqliteSaver` 直接 `ModuleNotFoundError`——它们在独立包 `langgraph-checkpoint-sqlite` / `langgraph-checkpoint-postgres` 里。

### 8.4 序列化

`libs/checkpoint/langgraph/checkpoint/serde/jsonplus.py`（**注意路径**：checkpoint 从 0.2 时代起就是独立包 `libs/checkpoint/`，不在 `libs/langgraph/langgraph/` 树下；导入路径仍是 `langgraph.checkpoint.serde.jsonplus`）：

基于 msgpack（1.2.25 实测底层用的是 **`ormsgpack`**，即 msgpack 的 Rust 实现，`import ormsgpack` + `ormsgpack.packb` / `ormsgpack.unpackb`），支持 datetime / set / Pydantic 等扩展。每个对象前缀类型 tag（`EXT_CONSTRUCTOR_*` 系列），解码时按 tag 还原。

如果你存了自定义类，没注册 serde → 反序列化失败 → 一定要看这块代码。

## 9. 流式实现

`Pregel.astream`（定义在 `pregel/main.py`），1.2.25 真实签名（节选）：

```python
async def astream(
    self,
    input: InputT | Command | None,
    config: RunnableConfig | None = None,
    *,
    context: ContextT | None = None,
    stream_mode: StreamMode | Sequence[StreamMode] | None = None,
    output_keys: str | Sequence[str] | None = None,
    interrupt_before: All | Sequence[str] | None = None,
    interrupt_after: All | Sequence[str] | None = None,
    durability: Durability | None = None,
    subgraphs: bool = False,
    version: Literal["v1", "v2"] = "v1",
    **kwargs,
) -> AsyncIterator[dict[str, Any] | Any]:
    ...
```

> **默认 stream_mode 不是 `"values"`**。1.2.25 实测：`stream_mode=None` 时取 `self.stream_mode`（构造 `Pregel` 时的默认值，**`StateGraph.compile()` 传的是 `"updates"`**）；只有当这个图被当作另一个图的子节点跑时（config 里有 `CONFIG_KEY_TASK_ID`）才强制回退成 `"values"`。

stream_mode 全部取值（1.2.25 `StreamMode` 类型实装）：

```python
StreamMode = Literal[
    "values", "updates", "checkpoints", "tasks",
    "debug", "messages", "custom", "tools",
]
```

常用的四种：

- `values`：每个 superstep 后输出完整 state
- `updates`：只输出本 step 的增量
- `messages`：输出 LLM token 级流式（基于 LangChain callback）
- `debug`：极详细，包含每个 task 的输入输出

另外 1.x 新增了 `custom`（节点内用 `get_stream_writer()` 推自定义事件）、`checkpoints`、`tasks`、`tools`。日常用上面四种就够。

底层用 Python 的 async generator + 协程，把 LLM 流式 token 也透传出来。

## 10. 阅读路线推荐

> 以下路径**全部按 1.2.25 的真实目录写**，每条都用 `raw.githubusercontent.com` 抓取验证过存在（方法见文末 §16 的核对命令）。0.2 时代的同名文件都**没有下划线**（`loop.py` / `algo.py` / `runner.py` / `retry.py`），按老路径找会全部落空。

按这个顺序读最好懂：

1. `graph/state.py` 的 `StateGraph` 类（30 分钟）
2. `pregel/__init__.py`（只有两行，只导出 `Pregel` / `NodeBuilder`）+ `pregel/main.py` 的 `Pregel` 类签名（10 分钟，先认识接口）
3. `pregel/_loop.py` 的 `tick`（重点，1 小时）——注意 1.x 拆成了 `tick()`（选任务）+ `after_tick()`（应用写入）
4. `pregel/_algo.py` 的 `prepare_next_tasks` 和 `apply_writes`（1 小时）
5. `channels/last_value.py` + `topic.py` + `binop.py`（30 分钟）
6. `libs/checkpoint/langgraph/checkpoint/base/__init__.py`（数据模型）+ `memory/__init__.py`（30 分钟）——**注意是独立包，不在 `libs/langgraph/` 下**
7. `libs/prebuilt/langgraph/prebuilt/chat_agent_executor.py`（看官方 ReAct 怎么写，0.5 小时）——**独立包**
8. `pregel/_runner.py`（最难，留到最后）+ `pregel/_retry.py`（重试语义，配套读）

### 关键 commit 推荐

- 加入 Pregel 模型的初版 commit（搜 commit message "pregel"）
- 引入 interrupt 的 commit
- v0.2 里 Send / Command 的引入
- **1.x 的目录重构 commit**（模块加下划线前缀、`prebuilt` / `checkpoint` 拆包）——想知道某个文件当年叫什么，用 `git log --follow` 看它的重命名历史

不必每行都懂，**先看主线，跳过细枝末节**。

## 11. 边读边记笔记

强烈建议用 Obsidian / 你的 vault：

- 每个核心类一篇笔记（StateGraph / Pregel / PregelLoop / Channel / Checkpoint）
- 每篇含：作用 / 关键方法 / 关键字段 / 我画的时序图 / 我的疑问
- 搭一个 graph view，看看依赖关系

笔记越啰嗦越好，三个月后回头你会感谢自己。

## 12. 实战：给 _runner.py 加中文注释 + 写博客

### 12.1 加注释

fork 一份 langgraph，在 `pregel/_runner.py` 的每个函数 / 关键分支加中文注释。例：

```python
async def arun_with_retry(
    task: PregelExecutableTask,
    retry_policy: Sequence[RetryPolicy] | None,
    stream: bool = False,
    configurable: dict[str, Any] | None = None,
) -> None:
    """
    带重试地跑一个 task。
    设计点：
    - 每次重试前 sleep 指数退避
    - 只对 retry_policy.retry_on 中的异常重试
    - GraphInterrupt 永远不重试（语义错误）
    """
    ...
```

> `arun_with_retry` 的**本体在 `pregel/_retry.py`**（1.2.25 实测第 706 行），`_runner.py` 只是从它 import 进来用（第 47 行 `from langgraph.pregel._retry import arun_with_retry, run_with_retry`）。想读重试逻辑本身，去 `_retry.py`。
>
> 「GraphInterrupt 永不重试」的机制：1.2.25 的 `_retry.py` 里是 `except GraphBubbleUp: raise`（第 652 / 786 行）——`GraphInterrupt` 是 `GraphBubbleUp` 的子类（实装 MRO：`GraphInterrupt → GraphBubbleUp → Exception`），所以直接原样抛出，不进重试循环。

PR 不一定能合并（项目语言为英文），但你的注释版可以放自己 GitHub 仓库。

### 12.2 写博客

主题建议（任选一）：

1. 《一图读懂 LangGraph 的 Pregel 模型》
2. 《我把 LangGraph checkpoint 表结构搞懂了》
3. 《LangGraph interrupt 是怎么实现的》
4. 《为什么 LangGraph 把 channel 抽象出来——和 Pregel 的关系》

每篇配 3-5 张时序图 / 流程图。这种博客在中文 AI 社群极少，很容易出圈。

## 13. 练习

1. 画 Pregel 一次 superstep 的时序图（含 prepare_next_tasks → run → apply_writes → checkpoint）
2. 给一个最小 demo（2 个节点，1 条边）打断点，单步看 PregelLoop 是怎么跑的
3. 自己实现一个最简版 LastValue Channel（10 行），跑通一个 toy 状态机
4. 用 SqliteSaver 跑同一个 graph，停下来，重启进程恢复 → 观察 thread / checkpoint 表的变化
5. 把你的注释版 fork push 到 GitHub，README 写阅读顺序

## 14. ✅ 本周 Checklist

- [ ] 能口述 Pregel 模型的三步循环
- [ ] 看过 `pregel/_loop.py` 的 tick 方法源码
- [ ] 理解 LastValue / Topic / BinaryOp 三种 channel 区别（并说清 `messages` 走的是 BinaryOperatorAggregate）
- [ ] 看过 checkpointer 的表结构 + 序列化
- [ ] 跑通 §13 练习 2 的单步调试（打断点看 PregelLoop 怎么跑）
- [ ] 完成 _runner.py 中文注释
- [ ] 写完一篇源码博客并发出去
- [ ] 用 `pip install -e .` 在本地源码上打断点跑通一次
- [ ] 读过 LangGraph 某个模块的单元测试（最精确的行为说明）
- [ ] 每读一个模块都产出了 200 字中文笔记 + 一张时序图

---

## 15. 🐛 常见错误

| 错误现象 | 原因 | 解决 |
|---|---|---|
| 读了三天源码没收获 | 上来就啃 Pregel 主循环 | 先跑最小 demo，再「在源码里走一遍」你那个 demo 的执行路径 |
| `git checkout v1.2.25` 报错 did not match | langgraph 的 tag **没有 `v` 前缀** | 写 `git checkout 1.2.25`；子包 tag 用 `==` 分隔（`sdk==0.2.15`），shell 里要加引号 |
| 找不到某段逻辑 | 按 0.2 时代老博客的路径找（1.x 目录重构过） | 本章路径按 1.2.25 写：`pregel/_loop.py` / `_algo.py` / `_runner.py` / `_retry.py`（**多一个下划线**），`checkpoint/` 和 `prebuilt/` 是**独立包**（在 `libs/checkpoint/`、`libs/prebuilt/` 下） |
| 看不懂 channel 抽象 | 把 channel 当普通 dict 用 | channel = 节点间通信抽象（LastValue / Topic / BinaryOpAggregate），先理解「写入如何被合并」 |
| 以为 `messages` 就是 Topic | 把「效果像追加」当成「实现是广播」 | `messages` 走 `BinaryOperatorAggregate`（reducer = `add_messages`）；Topic 是独立的 pub/sub 通道，默认每步清空 |
| 打断点不生效 | 装的是 PyPI 版本而不是本地 checkout | `pip install -e .` 装本地克隆，或把 `sys.path` 指向源码目录 |
| 源码和文档对不上 | 文档描述的是旧版本行为 | 以源码 + 单元测试为准，单测是最精确的行为说明 |
| 注释版 PR 被拒 | 直接往上游仓库提 PR | fork 后改自己仓库，README 写阅读顺序，上游只提 Issue 讨论 |
| 读完没有沉淀 | 只读不写 | 每读一个模块写 200 字中文笔记 + 一张时序图 |

---

## 16. 📚 参考与延伸阅读

- LangGraph 源码仓库（1.2.25 重点目录：`libs/langgraph/langgraph/graph/`、`pregel/`、`channels/`、`managed/`，以及独立包 `libs/checkpoint/langgraph/checkpoint/`、`libs/prebuilt/langgraph/prebuilt/`）：<https://github.com/langchain-ai/langgraph/tree/1.2.25>
- LangGraph 单元测试目录 `libs/langgraph/tests/` —— 行为的最精确说明
- Google 论文《Pregel: A System for Large-Scale Graph Processing》（OSDI 2010，LangGraph 的理论底座）：<https://research.google/pubs/pub37252/>
  > 这个链接就是 langgraph 仓库 README 里引用的那一个（原标题是 "Large-Scale Graph Processing"，不是 "Graph-Based Abstractions"——后者是网上流传的错误标题）。
- LangChain 官方博客（架构演进与版本变更说明）：<https://blog.langchain.com>
- 本路线第 03 篇 / 第 04 篇（先会用，再读源码）、第 12 篇（把读懂的东西写成自己的 SDK）

**核对源码路径的小技巧**（不想 clone 整个 repo 时，一条命令查文件在不在）：

```bash
# 200 = 存在，404 = 不存在
curl -s -o /dev/null -w "%{http_code}\n" \
  https://raw.githubusercontent.com/langchain-ai/langgraph/1.2.25/libs/langgraph/langgraph/pregel/_loop.py
```

下一周（第 12 篇）我们把这十一周所学融合，**亲手写一个 mini-agent-sdk**。
