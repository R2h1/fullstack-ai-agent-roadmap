---
title: LangGraph 进阶
type: weekly-tutorial
chapter: "08"
chapter_title: AI Agent 框架与源码
order: 5
week: 4
estimated_hours: 18
difficulty: ⭐⭐⭐⭐⭐
prerequisites:
  - 第 03 篇
goals:
  - 讲清子图嵌套（含持久化三模式）与 Send 动态 fan-out 的正确写法
  - 跑通 Checkpointer 时间旅行与 interrupt 人工审批
  - 落地可照做的客服 Agent（对齐总纲产出）
outputs:
  - 客服 Agent
tags: [langgraph, subgraph, checkpointer, human-in-the-loop, streaming, studio]
prev: "[[03-LangGraph入门]]"
next: "[[05-MCP协议详解]]"
created: 2026-06-19
updated: 2026-12-09
---

# 第 04 篇 · LangGraph 进阶

> 入门会画图，进阶才能上线。本周覆盖**子图、并行、Send、Checkpointer、人工审批、Streaming、Studio**，并落地一个完整的客服 Agent。

---

## 一、子图（Subgraph）：把图当节点

复杂 Agent 经常嵌套：主图里某一步本身就是另一张图。

```python
# 子图：研究小工
class ResearchState(TypedDict):
    question: str
    answer: str

rg = StateGraph(ResearchState)
rg.add_node("search", search_node)
rg.add_node("summarize", summarize_node)
rg.add_edge(START, "search")
rg.add_edge("search", "summarize")
rg.add_edge("summarize", END)
research_subgraph = rg.compile()

# 主图直接把子图当节点用
class MainState(TypedDict):
    question: str
    answer: str
    final: str

mg = StateGraph(MainState)
mg.add_node("research", research_subgraph)   # 子图作节点
mg.add_node("polish", polish_node)
mg.add_edge(START, "research")
mg.add_edge("research", "polish")
mg.add_edge("polish", END)
main_app = mg.compile()
```

**状态自动按字段名映射**——主图和子图共有的字段会传递。如果字段名不同，官方写法是**在节点函数里包一层**做转换（`add_node` 没有 `input_keys/output_keys` 这种参数，传了会被静默吞掉；`input_schema=` 只能收窄输入、不做键名映射）：

```python
# 下面这段：父子图字段名不同时的官方映射法（Call a subgraph inside a node）
def call_child(state):
    out = research_subgraph.invoke({"query": state["question"]})  # 父 state → 子输入
    return {"answer": out["response"]}                            # 子输出 → 父 state

mg.add_node("research", call_child)   # 挂的是函数，不是子图本体
```

### 子图的持久化三模式（进阶必懂：决定子图记不记得、能不能 interrupt）

子图 `.compile()` 时的 `checkpointer` 参数控制它的记忆行为（官方 use-subgraphs 页）：

| 模式 | `checkpointer=` | 行为 | interrupt | 跨调用记忆 |
|---|---|---|---|---|
| Per-invocation（默认） | `None`（不传） | 每次调用全新开始，但**继承父图 checkpointer** | ✅ | ❌ |
| Per-thread | `True` | 同一 thread 上跨调用累积状态 | ✅ | ✅ |
| Stateless | `False` | 纯函数式执行，不存任何 checkpoint | ❌ | ❌ |

**坑**：父图必须带 checkpointer，子图的 interrupt 才能冒泡、per-thread 记忆才生效。§九的 `tool_loop` 用的就是默认的 per-invocation——所以工具里的 `interrupt()` 能一路抛到顶层。

---

## 二、并行节点（fan-out / fan-in）

只要从一个节点连出**多条边到不同节点**，它们就并行执行。

```python
g.add_edge("split", "translate_en")
g.add_edge("split", "translate_jp")
g.add_edge("split", "translate_es")
# 三条边后再汇合
g.add_edge("translate_en", "merge")
g.add_edge("translate_jp", "merge")
g.add_edge("translate_es", "merge")
```

`merge` 节点只会**等三个都跑完**才执行（同步屏障）。

**坑**：并行分支如果写**同一个 state 键**，该键必须配 reducer（如 `Annotated[list, operator.add]`），否则实跑必炸 `InvalidUpdateError: At key 'out': Can receive only one value per step`——同一步多个节点写同键，没有合并规则就冲突。各写各的键才没事。

---

## 三、Send API：动态 fan-out

并行边数**写死**。如果运行时才知道要派多少个 worker，用 `Send`：

```python
import operator
from typing import Annotated, TypedDict
from langgraph.graph import StateGraph, START, END
from langgraph.types import Send

# 下面这段：Send 动态 fan-out 的完整可跑写法
class S(TypedDict):
    goal: str
    results: Annotated[list, operator.add]  # 坑：并行 worker 写同一个键，必须配 reducer 合并

def decompose(goal):
    return [f"{goal}-a", f"{goal}-b", f"{goal}-c"]  # 真实场景这里调 LLM 拆任务，N 不定

def orchestrator(state):
    return {}   # 节点返回 dict；派发动作在条件边上

def dispatch(state):
    # 关键：Send 列表从【条件边路由函数】返回，不是节点返回值
    return [Send("worker", {"task": t}) for t in decompose(state["goal"])]

def worker(payload):                # Send 的第二参就是该 worker 的输入 state
    return {"results": [payload["task"].upper()]}

def merge(state):
    return {"goal": "|".join(state["results"])}

g = StateGraph(S)
g.add_node("orchestrator", orchestrator)
g.add_node("worker", worker)
g.add_node("merge", merge)
g.add_edge(START, "orchestrator")
g.add_conditional_edges("orchestrator", dispatch)  # Send 派发就在这条条件边上
g.add_edge("worker", "merge")  # 所有 worker 都汇到 merge
g.add_edge("merge", END)

app = g.compile()
app.invoke({"goal": "task", "results": []})
# → {'goal': 'TASK-A|TASK-B|TASK-C', 'results': ['TASK-A', 'TASK-B', 'TASK-C']}
```

`Send(node_name, partial_state)` 表示"派一个 worker 实例，初始 state 是这个"。**这是 Orchestrator-Workers 模式的官方实现**。

**坑**：节点函数只能返回 dict 或 `Command`——直接 `return [Send(...)]` 实跑必崩 `InvalidUpdateError: Expected dict, got [Send(...)]`（错误码 INVALID_GRAPH_NODE_RETURN_VALUE）。想在节点内派发，用 `return Command(goto=[Send("worker", {...})], update={...})`（实测可跑，见 §十一）。

---

## 四、Checkpointer：持久化与时间旅行

默认 Graph 跑完 state 就丢。加 Checkpointer 后**每一步都存盘**，能恢复、能回放。

### InMemory（开发用）

```python
from langgraph.checkpoint.memory import MemorySaver  # 新文档写作 InMemorySaver，同一类
app = graph.compile(checkpointer=MemorySaver())

config = {"configurable": {"thread_id": "user-42"}}
app.invoke({"messages": [...]}, config=config)
# 同一 thread_id 再 invoke，会接着上次跑
```

### SQLite（本地持久化）

```python
from langgraph.checkpoint.sqlite import SqliteSaver
import sqlite3

saver = SqliteSaver(sqlite3.connect("agent.db", check_same_thread=False))
app = graph.compile(checkpointer=saver)
```

### Postgres（生产）

```python
from langgraph.checkpoint.postgres import PostgresSaver

# 坑：from_conn_string 是 @contextmanager，直接赋值拿到的是上下文管理器不是 saver，
# 对它 .setup() 会 AttributeError、塞给 compile() 会 TypeError——必须用 with
with PostgresSaver.from_conn_string("postgresql://user:pwd@host/db") as saver:
    saver.setup()  # 首次建表
    app = graph.compile(checkpointer=saver)
    # 在 with 块内跑你的 invoke/stream
# 或者不走上下文管理器，自己拿连接直构：
# saver = PostgresSaver(psycopg.Connection.connect("postgresql://..."))
```

### 时间旅行

```python
# 列出所有 checkpoint（按时间倒序，最新的在前）
for snap in app.get_state_history(config):
    print(snap.config["configurable"]["checkpoint_id"], snap.values)

# 回到任意一个：别硬索引 history[3]（线程步数不同就越界），按状态特征选取
history = list(app.get_state_history(config))
target = next(s for s in history if s.values.get("n") == 1)  # 或 s.next == ("refund",)
app.invoke(None, config=target.config)  # 从那一步重跑
```

**这是 Agent 调试神器**——bug 不用复现，直接回到出问题前一步重跑。

---

## 五、Human-in-the-Loop：interrupt

危险操作前暂停等人：

```python
from langgraph.types import interrupt, Command

def refund_node(state):
    # 暂停，把待确认信息抛给上层
    decision = interrupt({"action": "refund",
                           "amount": state["amount"]})
    if decision == "approve":
        return {"result": "已退款"}
    return {"result": "已拒绝"}

g.add_node("refund", refund_node)
# ...
app = g.compile(checkpointer=MemorySaver())

# 跑到 interrupt 处暂停
config = {"configurable": {"thread_id": "t1"}}
result = app.invoke({"amount": 100}, config=config)
print(result)  # 看到 __interrupt__ 字段

# 拿到用户决定后恢复
app.invoke(Command(resume="approve"), config=config)
```

**没有 Checkpointer 就没有 interrupt**——状态必须存得下才能暂停。

---

## 六、Streaming：4 种模式

```python
for chunk in app.stream(input, config=cfg, stream_mode="values"):
    print(chunk)
```

| stream_mode | 输出 | 用途 |
|---|---|---|
| `values` | 每步后**完整 state** | 看整体演变 |
| `updates` | 每步**只输出新增字段** | 节省带宽 |
| `messages` | LLM **token 级**流式 + 工具调用 | 给前端打字效果 |
| `debug` | 详细执行事件（节点开始/结束/错误） | 调试 |

> 完整清单（langgraph 1.2 实测 `StreamMode`）共 8 种：`values / updates / messages / debug` 之外还有 `custom`（节点内 `get_stream_writer()` 推自定义事件）、`checkpoints`、`tasks`、`tools`。日常用上面四种就够。

**多模式同时**：

```python
for kind, chunk in app.stream(input, config=cfg,
                                stream_mode=["updates", "messages"]):
    print(kind, chunk)
```

---

## 七、LangGraph Studio：可视化调试

**Studio 即 LangSmith Studio，现在是 Web/云端形态**（`langgraph.ai/studio`，托管在 smith.langchain.com；独立桌面版已退役）。`langgraph dev` 起的是**本地 Agent Server 开发服务器**（默认端口 2024、无需 Docker），Studio 在浏览器里远程连它调试，把你的图渲染成可点击的流程图：

- 看每一步的 state 变化
- 改 state 后重跑
- 时间旅行（点任意 checkpoint）
- 直接编辑节点 prompt 试错

启动方式（写一个 `langgraph.json` 后）：

```bash
pip install -U "langgraph-cli[inmem]"   # 坑：只装 langgraph-cli 不带 inmem 扩展，
langgraph dev                           # 首跑就报 Required package 'langgraph-api' is not installed
```

`langgraph.json` 例子：

```json
{
  "dependencies": ["."],
  "graphs": { "agent": "./my_agent.py:app" },
  "env": ".env"
}
```

---

## 八、LangSmith Agent Server（原 LangGraph Cloud / Server，部署简介）

写完的 Graph 可以一键部署。官方现行产品名是 **LangSmith Agent Server**（"LangGraph Platform / LangGraph Cloud" 为旧称），有 Cloud（官方托管）/ 自托管 / Hybrid 三种形态：

- **Agent Server**：内置线程/checkpoint/调度/助手的运行时（`langgraph dev` 起的就是它的本地版）
- 部署后自动暴露 REST（鉴权走 `X-Api-Key` 头）：

```
POST /threads/{tid}/runs        # 在该线程上跑一次（thread-runs 组，官方 API ref 可查）
POST /runs/stream               # 无状态流式跑；带 thread 的流式走 thread-runs 的 stream 子路径
GET  /threads/{tid}/state       # 看线程状态
```

> 上面是示意（不含请求体/鉴权头）——完整契约以你部署实例的 `/docs`（Agent Server API reference）为准。

**这一段了解即可**——本周不需要部署。

---

## 九、本周实战：客服 Agent

把上面所有特性串起来：

### 需求

- 用户来消息 → Agent 识别意图 → 走不同分支
- 分支：FAQ / 工具调用 / 人工接管
- 接 RAG 知识库（07 章第 04 篇学的，先 mock）
- 工具：查订单 / 退款 / 升级 VIP
- 退款 > 500 元需要**人工审批**
- 对话历史**持久化**到 SQLite，下次接着聊

### 状态设计

```python
from typing import Annotated, TypedDict
from langgraph.graph.message import add_messages

class State(TypedDict):
    messages: Annotated[list, add_messages]
    intent: str          # faq/tool/human，由 classify 节点写入
    user_id: str
    pending_refund: dict # {"order_id": ..., "amount": ...}，tool_call 节点写入，人工接管分支读
```

### 图结构

```
START → classify → conditional:
                   ├─ "faq"   → rag_answer → END
                   ├─ "tool"  → tool_loop  → END
                   └─ "human" → handoff_human → END
```

### 可照做的完整实现

下面是一个完整可跑的 `cs_agent.py`（langgraph 1.2.25 + langchain 1.5 实跑验证：FAQ 分支、interrupt 审批、同 thread 续聊、SQLite 持久化全部通过）。`tool_loop` 是子图（ReAct 模式，呼应 §一），里面挂三个工具：

```python
import sqlite3
from langchain.chat_models import init_chat_model
from langchain_core.messages import AIMessage
from langchain_core.tools import tool
from langgraph.checkpoint.sqlite import SqliteSaver
from langgraph.graph import StateGraph, START, END
from langgraph.prebuilt import ToolNode
from langgraph.types import Command, interrupt

# 统一模型名口径（全书 CANONICAL）；没有 API key 想先跑通结构，
# 可以把 llm 换成一个 invoke() 返回固定 tool_calls 的假对象
llm = init_chat_model("anthropic:claude-sonnet-5-5", temperature=0)

# ---- 工具：docstring 必须写，bind_tools 靠它做选型 ----
@tool
def get_order(order_id: str) -> str:
    """查询订单状态。"""
    return f"订单 {order_id}: 已发货"

@tool
def refund(order_id: str, amount: float) -> str:
    """给指定订单退款。金额超过 500 元需要人工审批。"""
    if amount > 500:
        # 审批逻辑跟着工具走：interrupt 从子图一路冒泡到顶层（见 §五）
        decision = interrupt({"action": "refund_high",
                                "order_id": order_id,
                                "amount": amount})
        if decision != "approve":
            return "审批被拒绝，未退款"
    return f"已退款 {amount} 元"

@tool
def upgrade_vip(user_id: str) -> str:
    """给用户升级 VIP。"""
    return f"{user_id} 已升级 VIP"

TOOLS = [get_order, refund, upgrade_vip]

# ---- mock 检索（RAG 分支，07 章 04 篇的简化替身） ----
def retrieve(query: str) -> list[str]:
    return [f"[知识库] 关于「{query}」：退款政策为 7 天内可退，超期联系客服。"]

# ---- 四个节点 ----
def classify(state) -> dict:
    """意图识别：真实项目用 LLM 结构化输出；这里关键词 mock。"""
    text = state["messages"][-1].content
    if "转人工" in text or "投诉" in text:
        intent = "human"
    elif any(k in text for k in ("我要退款", "帮我查", "升级 VIP", "开通 VIP")):
        intent = "tool"
    else:
        intent = "faq"
    return {"intent": intent}

def route_intent(state):
    return {"faq": "rag_answer", "tool": "tool_loop",
            "human": "handoff_human"}[state["intent"]]

def rag_answer(state) -> dict:
    docs = retrieve(state["messages"][-1].content)
    return {"messages": [AIMessage(content="FAQ 回答：" + docs[0])]}

def handoff_human(state) -> dict:
    pr = state.get("pending_refund") or {}
    return {"messages": [AIMessage(
        content=f"已转人工客服（工单已建，待处理退款：{pr.get('amount', '无')} 元）。")]}

# tool_loop 子图：LLM ↔ ToolNode 的 ReAct 环（复用 03 篇 §十二 的图式）
def tool_call(state):
    msg = llm.bind_tools(TOOLS).invoke(state["messages"])
    update = {"messages": [msg]}
    for tc in (msg.tool_calls or []):
        if tc["name"] == "refund":   # 把待审批退款记进 state，供 handoff 分支读
            update["pending_refund"] = {"order_id": tc["args"]["order_id"],
                                        "amount": tc["args"]["amount"]}
    return update

def should_continue(state):
    last = state["messages"][-1]
    return "tools" if getattr(last, "tool_calls", None) else END

tl = StateGraph(State)
tl.add_node("tool_call", tool_call)
tl.add_node("tools", ToolNode(TOOLS))
tl.add_edge(START, "tool_call")
tl.add_conditional_edges("tool_call", should_continue, ["tools", END])
tl.add_edge("tools", "tool_call")
tool_loop = tl.compile()   # 不传 checkpointer = per-invocation，继承父图 → 工具内 interrupt 可冒泡（§一三模式）

# ---- 主图 ----
def build_graph():
    g = StateGraph(State)
    g.add_node("classify", classify)
    g.add_node("rag_answer", rag_answer)
    g.add_node("tool_loop", tool_loop)     # 子图作节点（共享 messages 键）
    g.add_node("handoff_human", handoff_human)
    g.add_edge(START, "classify")
    g.add_conditional_edges("classify", route_intent,
                            ["rag_answer", "tool_loop", "handoff_human"])
    g.add_edge("rag_answer", END)
    g.add_edge("tool_loop", END)
    g.add_edge("handoff_human", END)
    return g

graph = build_graph()
```

### 编译

```python
saver = SqliteSaver(sqlite3.connect("cs.db", check_same_thread=False))
app = graph.compile(checkpointer=saver)   # 开发期换 InMemorySaver() 也行
```

### 调用

```python
config = {"configurable": {"thread_id": "user-42"}}

# 第一轮
for c in app.stream(
    {"messages": [{"role": "user", "content": "订单 A-100 我要退款 800 元"}],
     "user_id": "u42"},
    config=config, stream_mode="updates"
):
    print(c)
# 跑到 refund 工具的 interrupt() 处暂停，返回里出现 __interrupt__ 字段

# 拿到审批决定后恢复（必须同一个 config）
app.invoke(Command(resume="approve"), config=config)
# → 工具重放，返回「已退款 800.0 元」；pending_refund 此时才写进父 state
```

### 用 Studio 调试

`langgraph dev` 启动后，浏览器里点开图，能看到：
- classify 节点为啥判成 "tool"
- refund 节点 interrupt 时的 state
- 时间旅行回到 classify 改 prompt 重跑

---

## 十、✅ 本周 Checklist

- [ ] 子图嵌套跑通
- [ ] Send API 派动态 worker 数
- [ ] Checkpointer + 时间旅行实操过一次
- [ ] interrupt + Command(resume=...) 走通
- [ ] 4 种 stream_mode 都见过输出
- [ ] LangGraph Studio 在本地起来过
- [ ] 客服 Agent 可以连续对话、能持久化、能审批
- [ ] 同一个 `thread_id` 能续上上次的会话
- [ ] 能讲清 interrupt 前后 state 发生了什么变化
- [ ] 用 Studio 定位过一次「为什么走了这条边」

---

## 十一、🐛 常见错误

| 错误现象 | 原因 | 解决 |
|---|---|---|
| 子图里的字段莫名丢了 | 子图 state 与父图 state 不一致 | 子图用 TypedDict 显式声明入参；共享 key 由父图 reducer 合并 |
| 第二次 invoke 记不住上次 | 没传 `thread_id` | `config={"configurable":{"thread_id":"u42"}}`，且每次都要传同一个 |
| interrupt 之后恢复失败 | 恢复时换了 config 或 thread_id | 恢复必须用**同一个** config：`app.invoke(Command(resume=...), config=config)` |
| 时间旅行回放查不到历史 | 进程重启了 / 换了 thread_id | InMemory 时间旅行**进程内完全可用**（实测），它的限制只是重启丢数据；要跨进程回放用 Sqlite/Postgres saver |
| Send API 没生效 | Send 只能从条件边返回 | 在 `add_conditional_edges` 的路由函数里 `return [Send("worker", {...})]`；节点内派发用 `return Command(goto=[Send(...)])` |
| 并行分支汇合报 InvalidUpdateError | 多个分支写同一个键、没配 reducer | 汇合键写 `Annotated[list, operator.add]`（见 §二、§三） |
| 流式拿不到 token | `stream_mode` 写错 | token 级用 `messages` 模式；完整清单见 §六（values/updates/messages/debug 常用，另有 custom/checkpoints/tasks/tools） |
| Studio 连不上 | 图没有按约定导出 | `langgraph dev` 启动时图要从模块顶层导出（`app = graph.compile()`） |

---

## 十二、📚 参考与延伸阅读

- LangGraph 文档 · Persistence（thread / checkpoint / time travel）：<https://docs.langchain.com/oss/python/langgraph/persistence>
- LangGraph 文档 · Human-in-the-loop（`interrupt` / `Command`）：<https://docs.langchain.com/oss/python/langgraph/interrupts>
- LangGraph 文档 · Streaming：<https://docs.langchain.com/oss/python/langgraph/streaming>
- LangGraph 文档 · Subgraphs（含持久化三模式）：<https://docs.langchain.com/oss/python/langgraph/use-subgraphs>
- LangGraph 文档 · Graph API · Send：<https://docs.langchain.com/oss/python/langgraph/graph-api#send>
- LangSmith Studio CLI（`langgraph dev`）：<https://docs.langchain.com/langsmith/cli>
- LangSmith Studio 指南：<https://docs.langchain.com/langsmith/studio>
- 本路线第 03 篇（入门）、第 05 篇（MCP 接入）

下一周：**MCP 协议**——比 LangGraph 更底层、跨厂商的工具/资源标准。
