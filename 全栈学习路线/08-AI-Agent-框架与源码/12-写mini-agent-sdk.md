---
title: 写 mini-agent-sdk + 章节收尾
type: weekly-tutorial
chapter: "08"
chapter_title: AI Agent 框架与源码
order: 13
week: 12
estimated_hours: 20
prerequisites:
  - 第 11 篇
outputs:
  - mini-agent-sdk
tags: [agent, sdk, project, capstone, opensource]
prev: "[[11-LangGraph源码导读]]"
next: "[[13-GitHub项目精选-Agent全景]]"
created: 2026-06-19
updated: 2026-12-09
---

# 第 12 篇 · 写 mini-agent-sdk + 章节收尾

## 0. 一句话开场

学了十二周，到了"自己做一个"的时候。这一周我们用不到 500 行代码，写一个能用、能扩、能开源的 mini-agent-sdk，把前面所学全部串起来——这是你简历上最硬的一笔。

## 1. 设计目标

打造一个 SDK，至少满足：

1. `@tool` 装饰器：自动从函数签名生成 JSON Schema
2. `Agent(name, system, tools, model)`：声明式定义 Agent
3. 同步 / 流式执行循环（`run` / `run_stream`）
4. 多 Agent **handoff**（Agent A 转交给 Agent B）
5. **持久化**：基于 SQLite 的 checkpoint，可恢复
6. **trace**：每步记录到 JSON（SQLite / Langfuse 留作练习）
7. **人工审批 hook**：危险工具调用前 callback

非目标（避免功能蔓延）：

- 不重写 LangChain
- 不做模型路由（直接调 OpenAI 兼容 API）
- 不做 RAG
- 不做训练

## 2. 项目结构

```
mini_agent/
├── pyproject.toml
├── README.md
├── mini_agent/
│   ├── __init__.py
│   ├── agent.py        # 核心 Agent 类 + 执行循环
│   ├── tool.py         # @tool 装饰器
│   ├── handoff.py      # Agent 间转交
│   ├── checkpoint.py   # SQLite 持久化
│   ├── trace.py        # 简易 trace
│   ├── approval.py     # 人工审批 hook
│   └── llm.py          # OpenAI 兼容 client
├── tests/
│   └── test_agent.py
└── examples/
    └── customer_service.py
```

### 2.1 pyproject.toml（12 行，装得上是开源的第一步）

```toml
[build-system]
requires = ["setuptools>=68"]
build-backend = "setuptools.build_meta"

[project]
name = "mini-agent"
version = "0.1.0"
description = "< 500 行的可读 Agent SDK，够用即可"
requires-python = ">=3.10"
dependencies = ["openai>=1.40"]

[tool.setuptools.packages.find]
include = ["mini_agent*"]
```

讲解：`pip install -e .` 靠的就是这份 `pyproject.toml`——`[build-system]` 说用哪个构建后端，`[project]` 是包元信息（名字、版本、依赖），`packages.find` 告诉 setuptools 收哪个包。少写 `[tool.setuptools.packages.find]`，`pip install -e .` 会装出一个「import 不到 mini_agent」的包，这是开源最常见的翻车点。

## 3. 完整代码（约 340 行）

下面给出每个模块，逐段讲解。

### 3.1 tool.py（约 45 行）

```python
import inspect
from typing import Callable, get_type_hints

def tool(fn: Callable):
    """装饰器：从函数签名自动生成 JSON Schema。"""
    sig = inspect.signature(fn)
    hints = get_type_hints(fn)
    props, required = {}, []
    type_map = {str: "string", int: "integer", float: "number",
                bool: "boolean", list: "array", dict: "object"}
    for name, p in sig.parameters.items():
        t = hints.get(name, str)
        props[name] = {"type": type_map.get(t, "string")}
        if p.default is inspect.Parameter.empty:
            required.append(name)
    fn._tool_schema = {
        "type": "function",
        "function": {
            "name": fn.__name__,
            "description": (fn.__doc__ or "").strip(),
            "parameters": {"type": "object", "properties": props, "required": required},
        },
    }
    fn._is_tool = True
    fn._dangerous = getattr(fn, "_dangerous", False)
    return fn

def dangerous(fn):
    """标记为危险工具，调用前会触发审批 hook。"""
    fn._dangerous = True
    return fn

class ToolRegistry:
    def __init__(self, tools=None):
        self.tools = {t.__name__: t for t in (tools or [])}
    def schemas(self):
        return [t._tool_schema for t in self.tools.values()]
    def call(self, name, args):
        if name not in self.tools:
            return {"error": f"unknown tool {name}"}
        try:
            return {"result": self.tools[name](**args)}
        except Exception as e:
            return {"error": str(e)}
```

讲解：

- 把工具元数据挂在函数对象上，避免引入额外的 class
- `dangerous` 是一个标记，配合 `approval.py` 的 hook
- ToolRegistry 把工具集中管理，便于多 Agent 共享

### 3.2 llm.py（约 50 行）

```python
import os
from openai import OpenAI

def make_client():
    return OpenAI(
        api_key=os.environ.get("OPENAI_API_KEY"),
        base_url=os.environ.get("OPENAI_BASE_URL"),
    )

def chat(client, model, messages, tools=None, stream=False):
    return client.chat.completions.create(
        model=model, messages=messages,
        tools=tools or None, tool_choice="auto" if tools else None,
        stream=stream,
    )

def stream_chat(client, model, messages, tools=None):
    """流式对话：逐块 yield 文本增量，最后 yield 汇总好的 message。

    坑：流式响应里的 tool_calls 是「碎片」——id / name 只在第一块出现，
    arguments 会被拆成好几段字符串，必须自己按 index 拼起来。
    直接读 chunk.choices[0].message 会拿到空对象。
    """
    resp = chat(client, model, messages, tools=tools, stream=True)
    content, slots = "", {}
    for chunk in resp:
        if not getattr(chunk, "choices", None):
            continue
        delta = chunk.choices[0].delta
        text = getattr(delta, "content", None)
        if text:
            content += text
            yield {"type": "text", "delta": text}
        for tc in (getattr(delta, "tool_calls", None) or []):
            slot = slots.setdefault(tc.index, {"id": "", "name": "", "arguments": ""})
            if getattr(tc, "id", None):
                slot["id"] = tc.id
            fn = getattr(tc, "function", None)
            if fn is not None:
                if getattr(fn, "name", None):
                    slot["name"] = fn.name
                if getattr(fn, "arguments", None):
                    slot["arguments"] += fn.arguments
    tool_calls = [
        {"id": s["id"], "type": "function",
         "function": {"name": s["name"], "arguments": s["arguments"]}}
        for s in slots.values()
    ]
    yield {"type": "done", "message": {"content": content or None,
                                       "tool_calls": tool_calls}}
```

讲解：故意做薄，所有"模型差异"都靠 `OPENAI_BASE_URL` 切（兼容 DeepSeek / Moonshot / 自部署 vLLM）。`chat` 一条路径覆盖同步与流式——`stream=True` 时返回的是 chunk 迭代器，不是响应对象，这是 OpenAI SDK 的约定。

### 3.3 trace.py（约 45 行）

```python
import json, time, uuid, contextvars
from pathlib import Path

_current = contextvars.ContextVar("trace", default=None)

class Trace:
    def __init__(self, name, parent=None, attrs=None):
        self.id = str(uuid.uuid4())
        # 坑：只在构造时取 parent 是不够的 —— 绝大多数用法是 with 嵌套，
        # 构造那一刻 contextvar 还没切到父 span，只能在 __enter__ 里回补
        self.parent_id = parent.id if parent else None
        self.name, self.attrs = name, attrs or {}
        self.start = time.time(); self.end = None
        self.children, self.events = [], []
    def event(self, kind, **kw):
        # 坑：首参不能叫 name。调用方习惯写 st.event("tool", name=...)，
        # 首参叫 name 会直接 TypeError: got multiple values for argument 'name'
        self.events.append({"t": time.time(), "kind": kind, **kw})
    def __enter__(self):
        parent = _current.get()
        if parent:
            self.parent_id = parent.id      # 回补父子关系，jsonl 里 parent 才不是 null
            parent.children.append(self)
        self.tok = _current.set(self); return self
    def __exit__(self, *exc):
        self.end = time.time(); _current.reset(self.tok)
        # 只把 root 落盘（children 嵌在 root 里）—— 每个 span 只落一次，
        # 否则子 span 会既单独一行、又在 root 的 children 里出现一遍
        if self.parent_id is None:
            _writers.append(self.to_dict())
    def to_dict(self):
        return {"id": self.id, "parent": self.parent_id, "name": self.name,
                "ms": (self.end - self.start) * 1000, "attrs": self.attrs,
                "events": self.events, "children": [c.to_dict() for c in self.children]}

_writers = []  # 简单内存缓冲

def dump_traces(path="traces.jsonl"):
    p = Path(path)
    with p.open("a", encoding="utf-8") as f:
        for t in _writers:
            f.write(json.dumps(t, ensure_ascii=False) + "\n")
    _writers.clear()

def current_trace():
    return _current.get()
```

讲解：复刻第 10 篇的迷你 OTEL，足以喂给 Langfuse / 自家面板。落盘格式是「一次 run 一行 JSON，内含整棵 span 树」—— 想做面板的话，取 `children` 递归展开即可；每个 span 只出现一次，父子关系靠 `parent` 字段和嵌套结构同时表达。

### 3.4 checkpoint.py（约 25 行）

```python
import json, sqlite3, time

DDL = """
CREATE TABLE IF NOT EXISTS checkpoint (
  thread_id TEXT, ts TEXT, parent_ts TEXT,
  state TEXT, PRIMARY KEY (thread_id, ts));
"""

class SqliteCheckpoint:
    def __init__(self, path="agent.db"):
        self.con = sqlite3.connect(path); self.con.execute(DDL); self.con.commit()
    def put(self, thread_id, state, parent_ts=None):
        # 坑：ts 只用 time.time() 格式化，同一秒内两次写入会撞 PRIMARY KEY
        # 抛 IntegrityError。加个自增序号后缀，保证同一 thread 内 ts 单调唯一
        self._seq = getattr(self, "_seq", 0) + 1
        ts = f"{time.time():.6f}-{self._seq:04d}"
        self.con.execute("INSERT OR REPLACE INTO checkpoint VALUES (?,?,?,?)",
                         (thread_id, ts, parent_ts, json.dumps(state, ensure_ascii=False)))
        self.con.commit(); return ts
    def latest(self, thread_id):
        cur = self.con.execute(
            "SELECT ts, state FROM checkpoint WHERE thread_id=? ORDER BY ts DESC LIMIT 1",
            (thread_id,))
        row = cur.fetchone()
        return (row[0], json.loads(row[1])) if row else (None, None)
    def history(self, thread_id):
        return [(ts, json.loads(s)) for ts, s in self.con.execute(
            "SELECT ts, state FROM checkpoint WHERE thread_id=? ORDER BY ts", (thread_id,))]
```

讲解：极简版 LangGraph checkpointer。一条记录 = 一次 superstep 后的全量状态。生产环境建议增量写入。

### 3.5 approval.py（约 30 行）

```python
from typing import Callable

class ApprovalHook:
    """危险工具调用前调用，返回 True 通过，False 拒绝。"""
    def __init__(self, fn: Callable[[str, dict], bool] = None):
        self.fn = fn or self.default
    def default(self, tool_name, args):
        ans = input(f"[approval] 调用 {tool_name}({args})? (y/N): ")
        return ans.strip().lower() == "y"
    def __call__(self, name, args):
        return self.fn(name, args)
```

讲解：默认走命令行 yN，可注入自定义函数（飞书机器人 / 钉钉 webhook）。

### 3.6 handoff.py（约 30 行）

```python
from .tool import tool

def make_handoff_tool(target_agent_name: str):
    @tool
    def handoff(reason: str = ""):
        """把对话转交给指定 Agent。"""
        return {"__handoff__": target_agent_name, "reason": reason}
    handoff.__name__ = f"handoff_to_{target_agent_name}"
    handoff._tool_schema["function"]["name"] = handoff.__name__
    return handoff
```

讲解：handoff 不是真正"调函数"，而是返回一个特殊 dict，执行循环识别后切换 active agent。

### 3.7 agent.py（约 165 行，核心）

```python
import json
from .tool import ToolRegistry
from .llm import make_client, chat, stream_chat
from .trace import Trace, current_trace
from .approval import ApprovalHook
from .checkpoint import SqliteCheckpoint

def _tc_parts(tc):
    """把 tool_call 统一成 (id, name, arguments)。

    同一个 tool_call 有三种长相：真 OpenAI SDK 的 pydantic 对象、
    流式里自己拼的 dict、测试替身。统一成元组后主循环只写一套。
    """
    if isinstance(tc, dict):
        fn = tc.get("function") or {}
        return tc.get("id"), fn.get("name"), fn.get("arguments") or "{}"
    fn = tc.function
    return tc.id, fn.name, fn.arguments or "{}"

def _as_dict(msg):
    """assistant message -> dict。

    坑：不是所有 OpenAI 兼容端点都返回 pydantic 对象，
    直接写 msg.model_dump() 会在「普通 dict / 自造流式消息」上 AttributeError。
    """
    if hasattr(msg, "model_dump"):
        return msg.model_dump(exclude_none=True)
    if isinstance(msg, dict):
        # 流式里自己拼的 message 是 dict，缺 role，得补上
        return {"role": "assistant", "content": msg.get("content"),
                "tool_calls": msg.get("tool_calls") or []}
    # 其它替身对象：没有 model_dump，但有 content / tool_calls
    tcs = getattr(msg, "tool_calls", None) or []
    return {"role": "assistant", "content": getattr(msg, "content", None),
            "tool_calls": [{"id": t.id, "type": "function",
                            "function": {"name": t.function.name,
                                         "arguments": t.function.arguments}}
                           for t in tcs]}

class Agent:
    def __init__(self, name, system, tools=None, model="claude-sonnet-5-5"):
        self.name, self.system, self.model = name, system, model
        self.registry = ToolRegistry(tools)
    def schema(self):
        return self.registry.schemas()

class Runtime:
    def __init__(self, agents, checkpointer: SqliteCheckpoint = None,
                 approval: ApprovalHook = None, max_steps=20):
        self.agents = {a.name: a for a in agents}
        self.client = make_client()
        self.checkpointer = checkpointer
        self.approval = approval
        self.max_steps = max_steps

    def _maybe_approve(self, agent, name, args):
        fn = agent.registry.tools.get(name)
        if fn and getattr(fn, "_dangerous", False) and self.approval:
            if not self.approval(name, args):
                return {"error": "user rejected"}
        return None

    def _restore(self, thread_id, start_agent):
        # 坑：有 checkpoint 时以存档里的 active agent 为准，start_agent 被忽略
        #（续跑必须是同一个 Agent 接着干）。想换入口就换一个 thread_id。
        ts, state = (None, None)
        if self.checkpointer:
            ts, state = self.checkpointer.latest(thread_id)
        if state is None:
            state = {"active": start_agent, "messages": []}
        return ts, state

    def _run_tools(self, agent, tool_calls, state, st):
        """执行一轮 tool_calls，逐条 yield 事件字典。

        坑：handoff 出现在同一响应里时，直接 break 会把同响应中其余 tool_calls
        丢掉 —— 它们永远没有对应的 role:"tool" 消息，下一轮请求会被判非法
        （每个 tool_call 必须配一条 tool 结果）。所以 break 之前先把剩下的补齐。
        """
        for i, (tc_id, name, raw_args) in enumerate(
                [_tc_parts(tc) for tc in tool_calls]):
            args = json.loads(raw_args or "{}")
            if name.startswith("handoff_to_"):
                target = name.replace("handoff_to_", "")
                if target not in self.agents:
                    # 坑：模型可能幻觉出不存在的 Agent 名，裸 KeyError 会崩掉整个 run
                    state["messages"].append({"role": "tool", "tool_call_id": tc_id,
                        "content": json.dumps({"error": f"unknown agent {target}"})})
                    yield {"type": "error", "message": f"unknown agent {target}"}
                    continue
                state["active"] = target
                state["messages"].append({
                    "role": "tool", "tool_call_id": tc_id,
                    "content": json.dumps({"handoff": target})})
                yield {"type": "handoff", "to": target}
                # 同一响应里剩下的 tool_call 也必须有应答，否则历史非法
                for rest in tool_calls[i+1:]:
                    rest_id, _, _ = _tc_parts(rest)
                    state["messages"].append({"role": "tool", "tool_call_id": rest_id,
                        "content": json.dumps({"error": "skipped: handoff in same turn"})})
                return
            rej = self._maybe_approve(agent, name, args)
            if rej:
                state["messages"].append({"role": "tool",
                    "tool_call_id": tc_id, "content": json.dumps(rej)})
                yield {"type": "tool", "name": name, "ok": False}
                continue
            out = agent.registry.call(name, args)
            st.event("tool", tool=name, ok="error" not in out)
            state["messages"].append({"role": "tool",
                "tool_call_id": tc_id, "content": json.dumps(out, ensure_ascii=False)})
            yield {"type": "tool", "name": name, "ok": "error" not in out}

    def run(self, thread_id: str, user_input: str, start_agent: str):
        ts, state = self._restore(thread_id, start_agent)
        agent = self.agents[state["active"]]
        state["messages"].append({"role": "user", "content": user_input})

        with Trace("agent.run", attrs={"thread": thread_id, "agent": agent.name}) as root:
            for step in range(self.max_steps):
                with Trace(f"step.{step}", attrs={"agent": agent.name}) as st:
                    msgs = [{"role": "system", "content": agent.system}] + state["messages"]
                    resp = chat(self.client, agent.model, msgs, tools=agent.schema())
                    msg = resp.choices[0].message
                    st.event("llm", model=agent.model,
                             tokens=getattr(resp.usage, "total_tokens", 0))
                    if not msg.tool_calls:
                        state["messages"].append({"role": "assistant", "content": msg.content})
                        if self.checkpointer:
                            self.checkpointer.put(thread_id, state, parent_ts=ts)
                        return msg.content
                    state["messages"].append(_as_dict(msg))
                    target = None
                    for ev in self._run_tools(agent, msg.tool_calls, state, st):
                        if ev["type"] == "handoff":
                            target = ev["to"]
                    if target:
                        agent = self.agents[target]
                        st.event("handoff", to=target)
                    if self.checkpointer:
                        ts = self.checkpointer.put(thread_id, state, parent_ts=ts)
            return "[max steps reached]"

    def run_stream(self, thread_id: str, user_input: str, start_agent: str):
        """流式执行循环：yield 事件字典，调用方边收边打。

        事件类型：
          {"type": "text",    "delta": "..."}   文本增量，可以直接 print
          {"type": "tool",    "name": ..., "ok": ...}
          {"type": "handoff", "to": "..."}
          {"type": "done",    "content": "..."}
          {"type": "error",   "message": "..."}
        """
        ts, state = self._restore(thread_id, start_agent)
        agent = self.agents[state["active"]]
        state["messages"].append({"role": "user", "content": user_input})

        with Trace("agent.run_stream", attrs={"thread": thread_id, "agent": agent.name}):
            for step in range(self.max_steps):
                with Trace(f"step.{step}", attrs={"agent": agent.name}) as st:
                    msgs = [{"role": "system", "content": agent.system}] + state["messages"]
                    msg = None
                    for ev in stream_chat(self.client, agent.model, msgs, tools=agent.schema()):
                        if ev["type"] == "text":
                            yield ev
                        else:
                            msg = ev["message"]
                    st.event("llm", model=agent.model, stream=True)
                    if not msg["tool_calls"]:
                        state["messages"].append({"role": "assistant", "content": msg["content"]})
                        if self.checkpointer:
                            self.checkpointer.put(thread_id, state, parent_ts=ts)
                        yield {"type": "done", "content": msg["content"]}
                        return
                    state["messages"].append(_as_dict(msg))
                    target = None
                    for ev in self._run_tools(agent, msg["tool_calls"], state, st):
                        if ev["type"] == "handoff":
                            target = ev["to"]
                        yield ev
                    if target:
                        agent = self.agents[target]
                        st.event("handoff", to=target)
                    if self.checkpointer:
                        ts = self.checkpointer.put(thread_id, state, parent_ts=ts)
            yield {"type": "error", "message": "[max steps reached]"}
```

讲解：

- 单循环既处理工具又处理 handoff，handoff 通过特殊命名识别
- `_run_tools` 是生成器：同步的 `run` 消费它拿 handoff 目标，流式的 `run_stream` 顺手把事件 yield 出去，两条路径共用一套工具执行逻辑
- 每步存一次 checkpoint，进程崩溃后 `latest` 即可恢复（注意恢复时以存档里的 active agent 为准）
- trace 用 `with` 嵌套，自然形成树
- max_steps 兜底，防死循环

### 3.8 \_\_init\_\_.py（约 10 行）

```python
from .agent import Agent, Runtime
from .tool import tool, dangerous, ToolRegistry
from .handoff import make_handoff_tool
from .checkpoint import SqliteCheckpoint
from .approval import ApprovalHook
from .trace import Trace, dump_traces, current_trace
```

### 3.9 examples/customer_service.py（约 50 行）

```python
from mini_agent import (Agent, Runtime, tool, dangerous,
                        make_handoff_tool, SqliteCheckpoint, ApprovalHook, dump_traces)

@tool
def search_order(order_id: str):
    "查订单"
    return {"order_id": order_id, "status": "shipped", "amount": 199}

@tool
@dangerous
def refund(order_id: str, amount: float):
    "退款（危险操作）"
    return {"order_id": order_id, "refunded": amount}

to_refund = make_handoff_tool("refund_agent")
to_general = make_handoff_tool("general_agent")

general = Agent(
    name="general_agent",
    system="你是客服总台，遇到退款相关请调用 handoff_to_refund_agent。",
    tools=[search_order, to_refund],
)
refund_agent = Agent(
    name="refund_agent",
    system="你是退款专员，确认订单后用 refund 工具操作，结束后用 handoff_to_general_agent 交回。",
    tools=[search_order, refund, to_general],
)

rt = Runtime([general, refund_agent],
             checkpointer=SqliteCheckpoint("demo.db"),
             approval=ApprovalHook())

if __name__ == "__main__":
    print(rt.run("t1", "我要退订单 A123 的款", start_agent="general_agent"))
    dump_traces()
```

跑一次，控制台会问你是否批准 refund，输入 y 后看到完整流程结束。

流式版本（同一套 Runtime，换个入口）：

```python
if __name__ == "__main__":
    for ev in rt.run_stream("t2", "我要退订单 A123 的款", start_agent="general_agent"):
        if ev["type"] == "text":
            print(ev["delta"], end="", flush=True)   # 边收边打
        elif ev["type"] == "tool":
            print(f"\n[tool] {ev['name']} ok={ev['ok']}")
        elif ev["type"] == "handoff":
            print(f"\n[handoff] -> {ev['to']}")
        elif ev["type"] == "done":
            print(f"\n[done] {ev['content']}")
```

注意 `rt.run` 和 `rt.run_stream` 用**不同的 thread_id**（`t1` / `t2`）—— 同一个 thread 会从 checkpoint 恢复上一次的 active agent，第二次跑会直接接在退款专员身上，不会从总台重新开始。

## 4. 测试（pytest）

`tests/test_agent.py`：

```python
from mini_agent import Agent, Runtime, tool

@tool
def add(a: int, b: int):
    "相加"
    return a + b

class FakeMsg:
    """assistant message 替身。

    坑：内核要把 assistant 消息写进历史，用的是 msg.model_dump()。
    假的 message 对象必须补上 model_dump，否则 AttributeError。
    """
    def __init__(self, content=None, tool_calls=None):
        self.content = content
        self.tool_calls = tool_calls or []
    def model_dump(self, **kw):
        return {"role": "assistant", "content": self.content,
                "tool_calls": [{"id": t.id, "type": "function",
                                "function": {"name": t.function.name,
                                             "arguments": t.function.arguments}}
                               for t in self.tool_calls]}

def _resp(message, tokens=10):
    return type("R", (), {"choices": [type("C", (), {"message": message})()],
                          "usage": type("U", (), {"total_tokens": tokens})})

def test_basic_tool(monkeypatch):
    class FakeChat:
        def __init__(self): self.i = 0
        def __call__(self, *_, **__):
            self.i += 1
            if self.i == 1:
                tc = type("T", (), {"id": "1", "function": type("F", (), {
                    "name": "add", "arguments": '{"a":1,"b":2}'})})
                return _resp(FakeMsg(None, [tc]))
            return _resp(FakeMsg("3", []), 5)

    from mini_agent import agent as agent_mod
    monkeypatch.setattr(agent_mod, "chat", FakeChat())
    # 坑：Runtime 构造时就会 make_client()，没有 OPENAI_API_KEY 时
    # openai SDK 直接抛 OpenAIError: Missing credentials —— 必须先把它 stub 掉
    monkeypatch.setattr(agent_mod, "make_client", lambda: None)
    rt = Runtime([Agent("calc", "你会算数", tools=[add])])
    out = rt.run("t", "1+2", start_agent="calc")
    assert "3" in out
```

跑 `pytest -q`，绿了你就成了。

上面这个版本是**能真跑绿**的：两个坑都堵上了（`make_client` 被 stub 掉、假 message 补了 `model_dump`）。如果你的测试报 `OpenAIError: Missing credentials` 或 `'M' object has no attribute 'model_dump'`，就是漏了这两处。

顺带把「危险工具要审批」也测了（这是审批 hook 唯一的自动化验证点）：

```python
from mini_agent import dangerous, ApprovalHook

def test_dangerous_tool_requires_approval(monkeypatch):
    executed = []

    @tool
    @dangerous
    def wipe(path: str):
        "删文件"
        executed.append(path)
        return {"ok": True}

    class FakeChat:
        def __init__(self): self.i = 0
        def __call__(self, *_, **__):
            self.i += 1
            if self.i == 1:
                tc = type("T", (), {"id": "9", "function": type("F", (), {
                    "name": "wipe", "arguments": '{"path":"/etc/x"}'})})
                return _resp(FakeMsg(None, [tc]))
            return _resp(FakeMsg("已拒绝", []), 5)

    from mini_agent import agent as agent_mod
    monkeypatch.setattr(agent_mod, "chat", FakeChat())
    monkeypatch.setattr(agent_mod, "make_client", lambda: None)

    asked = []
    def fake_approve(name, args):
        asked.append((name, args))
        return False   # 拒绝

    rt = Runtime([Agent("ops", "运维", tools=[wipe])],
                 approval=ApprovalHook(fake_approve))
    out = rt.run("t2", "删掉 /etc/x", start_agent="ops")
    assert asked == [("wipe", {"path": "/etc/x"})]   # 审批确实被调用了
    assert executed == []                            # 被拒的工具没有真的执行
    assert "已拒绝" in out
```

这个测试守住的核心不变量是：**审批挂在工具执行入口**——危险工具在拿到「同意」之前不许执行。这条规则一旦被改坏（审批挪到执行之后），`executed == []` 立刻挂。

## 5. 源码阅读：Claude Agent SDK（动手写之前先看官方怎么写）

总纲给本篇的定位是「源码级 2：Claude Agent SDK / Code 源码 + 写 mini 版」。所以在写上面这 340 行之前，先花 2 小时翻一遍官方实现——**你写的每个模块，官方都有一版「工业级」答案，读完再写会发现自己少考虑了 80% 的边界情况**。

仓库：<https://github.com/anthropics/claude-agent-sdk-python>（PyPI 包名 `claude-agent-sdk`）。先看目录结构：

```bash
git clone --depth 1 https://github.com/anthropics/claude-agent-sdk-python
cd claude-agent-sdk-python && find src/claude_agent_sdk -name "*.py" | head -30
```

### 5.1 主循环在哪：`src/claude_agent_sdk/_internal/query.py`

这是全仓库最该读的文件（1300 行左右）。它是 SDK 的心脏——`Query` 类负责「一边收 CLI 的消息，一边响应 CLI 发来的控制请求」的双向协议：

| 看什么 | 在哪 | 为什么重要 |
|---|---|---|
| `Query.initialize()` | `_internal/query.py` 约 343 行 | 握手：SDK 与 Claude Code CLI 交换能力协商 |
| `Query._read_messages()` | 约 446 行 | **主循环**：不断读 CLI 吐出来的消息帧，解析成 `AssistantMessage` / `UserMessage` / `ResultMessage` |
| `Query._handle_control_request()` | 约 635 行 | CLI 反过来向 SDK 发请求的地方：**权限审批**和**hook 回调**都从这里进 |
| `Query.receive_messages()` | 约 1214 行 | 对外的流式读取接口 |
| `Query.close()` | 约 1228 行 | 收尾：中断子进程、清理资源 |

对应关系：我们的 `Runtime.run` 循环 ≈ 官方的 `Query._read_messages`；我们的 `ApprovalHook` ≈ 官方 `can_use_tool` 回调。

### 5.2 入口在哪：`src/claude_agent_sdk/query.py` 与 `client.py`

- `src/claude_agent_sdk/query.py`（130 行）：公开的 `async def query(...)`——**一次性、无状态**的用法（fire-and-forget）。
- `src/claude_agent_sdk/client.py`（630 行）：`ClaudeSDKClient`——**有状态、可交互**的用法（能 interrupt、能追问、能改模型）。`receive_response()` 是它的流式出口。
- `src/claude_agent_sdk/_internal/client.py`（210 行）：`InternalClient.process_query()` 是两者共用的内部骨架，负责起 transport、解析 options、清理临时目录。

一句话：**要写服务就用 `ClaudeSDKClient`，要写脚本/批处理就用 `query()`**。这是所有 Agent SDK 的共同分岔。

### 5.3 hook 在哪：`src/claude_agent_sdk/types.py`

hook 的事件类型和输入输出结构全在 `types.py`（3000 行左右，是全仓库的类型字典）：

- `HookEvent`（约 324 行）：`PreToolUse` / `PostToolUse` / `PostToolUseFailure` / `UserPromptSubmit` / `Stop` / `SubagentStop` / `PreCompact` / `Notification` / `SubagentStart` / `PermissionRequest`。
- `PreToolUseHookInput` / `PostToolUseHookInput`（约 388 / 397 行）：每个事件有自己的输入结构。
- `HookMatcher`（约 880 行）：把回调绑定到「工具名 + 正则」上——这就是「按工具粒度挂审批」的官方写法，比我们 `getattr(fn, "_dangerous", False)` 打在函数对象上更灵活（官方能匹配任意工具名，不要求注册时标记）。
- `ClaudeAgentOptions.hooks`（约 2430 行）：hook 列表挂在这里。

**对比我们自己的设计**：`ApprovalHook` 是「一类工具一个布尔标记」，官方的 hook 是「事件 × 匹配器 → 回调」的两层结构，能挂到工具执行前后、会话开始/结束、压缩前等等。读完你应该能画出这个升级路线。

### 5.4 权限模型在哪：`types.py` + `_internal/query.py`

- `PermissionMode`（`types.py` 约 25 行）：`default` / `acceptEdits` / `plan` / `bypassPermissions` / `dontAsk` / `auto`——**六档模式**，比我们的「批 / 不批」二元决策细得多。
- `ToolPermissionContext`（约 260 行）：审批时拿到的上下文（工具入参、blocked_path、decision_reason、建议的权限更新）。
- `PermissionResultAllow` / `PermissionResultDeny`（约 296 / 308 行）：审批返回值是**结构体**而不是 bool——allow 还能带 `updated_input`（改写入参再放行）和 `updated_permissions`（顺带记住这条规则）。
- `SDKControlPermissionRequest`（约 2925 行）：CLI → SDK 的权限请求帧。
- 处理逻辑在 `Query._handle_control_request()` 的 `subtype == "can_use_tool"` 分支（约 644 行）。

**关键设计差异**：官方把审批建模成「**CLI 请求 → SDK 决定 → 决定回传 CLI**」的双向握手，不是我们这种「SDK 自己问自己」。前者才能做「把审批弹到另一个进程/另一台机器上」。

### 5.5 值得顺带看的三个文件

- `src/claude_agent_sdk/_internal/transport/subprocess_cli.py`（1300 行）：SDK 怎么把 Claude Code CLI 当子进程拉起来、怎么用 stdio 传 JSONL 帧。**这是「Agent SDK 本质是进程间协议」的直接证据**。
- `src/claude_agent_sdk/_internal/message_parser.py`（400 行）：CLI 的原始 JSON 帧 → SDK 类型对象的转换层。你会看到真实世界的协议解析有多脏。
- `src/claude_agent_sdk/_internal/sdk_mcp_bridge.py`（380 行）：SDK 内置的 MCP server 怎么注册进 `ClaudeAgentOptions(mcp_servers=...)`。

### 5.6 读源码的三个问题（带着问题读，别通读）

1. **主循环怎么终止？** 找出它判断「这一轮结束了」的依据（我们的版本靠 `msg.tool_calls` 为空，官方靠消息类型和 `result` 帧）。
2. **一次 tool call 的完整生命周期经过几个文件？** 从「模型决定调工具」到「结果回到模型」中间的每一跳都在哪。
3. **权限被拒绝时，错误怎么回到模型？** 我们的版本塞一条 `role:"tool"` 的错误消息，官方呢？

读完把这三条答案写进你的 `README.md` 的「与官方 SDK 的差异」一节——这是面试官真正会问的问题。

## 6. 开源到 GitHub

```bash
cd mini_agent
git init && git add . && git commit -m "init"
gh repo create mini-agent --public --source=. --push
```

`README.md` 至少包含：

- 一句话定位（"< 500 行的可读 Agent SDK，够用即可"）
- 安装：`pip install -e .`
- 30 秒 demo（最小代码）
- 核心概念图（Agent / Tool / Handoff / Runtime）
- FAQ：和 LangGraph、AutoGen 的区别
- License: MIT

文档站建议：

- **Mintlify**（最美，免费）：写 mdx，五分钟一个站
- **Docusaurus**（Meta）：开源、可控
- **VitePress**：极简、纯 markdown

## 7. 第 08 章总结

### 7.1 你现在掌握了什么

- 写过单 Agent + 多 Agent + 浏览器 Agent
- 用过 CrewAI / AutoGen / LangGraph 三大主流
- 自建 eval、接 observability、读过 LangGraph 源码 + Claude Agent SDK 源码
- 自己造了一个 SDK 并开源

### 7.2 你和市场上 90% Agent 工程师的差距在哪

会跑 demo 的人不少，但你会发现工作里真正卡人的从来不是技术，而是：

- **产品视角**：用户真实路径是什么？哪一步会怎么放弃？什么时候不该用 AI？
- **业务理解**：能不能听完业务方 30 分钟描述，就拆出该用单 / 多 Agent，哪些可以纯规则
- **优化经验**：看到 trace 能秒定位"上下文太长 / 工具描述模糊 / 模型选型不当"
- **工程素养**：日志 / 监控 / 回滚 / 灰度，不靠 AI 也得会

补这块的方法：去做真实业务（哪怕是公司内部小工具），跑通"上线 → 收反馈 → 迭代"完整循环。技术之外的东西，只能在战场上学。

### 7.3 怎么继续提升

- 持续读论文：每周 1 篇 Agent 顶会（NeurIPS / ICML / ICLR / ACL workshop）
- 持续看源码：LangGraph / AutoGen / OpenAI Agents SDK / smolagents 轮流读
- 持续做评测：建立你自己的"Agent 健康度"看板
- 写作输出：博客 / 视频 / 公众号，逼自己讲清楚等于真的懂

## 8. 进入毕业项目（第 09 章）的准备清单

- [ ] 选题：选一个你**真的会自己用**的方向（不要想象别人会用什么）
- [ ] 用户：至少能找到 5 个真实用户（朋友、同事、自己）
- [ ] 数据：先收 50 条真实使用样本作为 eval 集
- [ ] 技术栈：固化你最熟的（建议 LangGraph + Langfuse + 自家 mini SDK 的混合）
- [ ] 部署：选好云（Railway / Fly.io / 自有服务器）
- [ ] 时间：留出至少 6 周专注开发
- [ ] 文档：从第一天起写 changelog
- [ ] 推广：上线后准备好 Twitter / 即刻 / 小红书的发文

## 9. 练习（章节级）

1. 给 mini-agent-sdk 加一个 `astream` 异步流式接口（`run_stream` 已经是同步流式，异步版要处理 `await` 与 contextvar 的跨协程传递）
2. 把审批 hook 改成飞书机器人审批
3. 把 SqliteCheckpoint 替换成 PostgresCheckpoint，验证多机部署
4. 加一个 `LangfuseTraceWriter`，把 trace 推到 Langfuse
5. 写一篇博客《我用 500 行写了一个 Agent SDK》并发到掘金 / 知乎
6. 对照第 5 节读的官方实现，把 `ApprovalHook` 升级成官方的「事件 × 匹配器」两层 hook 模型

## 10. ✅ 本周 Checklist

- [ ] mini-agent-sdk 完整跑通 + 测试通过（`pytest -q` 绿）
- [ ] 已 push 到 GitHub 并写 README
- [ ] 写了一篇配套博客
- [ ] 第 08 章笔记整理进 vault
- [ ] 第 09 章选题已定
- [ ] 至少 5 个真实用户排队等你交付
- [ ] 仓库装到干净环境能 `pip install -e .` 跑起来
- [ ] 每个工具都有 3 个单测：正常 / 抛错 / 非法入参
- [ ] README 含 30 行快速开始 + 一张真实 demo 截图
- [ ] 读完了 Claude Agent SDK 的主循环 / hook / 权限模型三处源码，笔记 ≥ 100 行

---

## 11. 🐛 常见错误

| 错误现象 | 原因 | 解决 |
|---|---|---|
| SDK 写成一坨大文件 | 没有分层 | 至少拆成 tool / llm / trace / checkpoint / approval / handoff 六层，单文件控制在 200 行内 |
| 想支持 10 种模型，结果一个都没跑好 | 抽象过度 | 先支持 1 家 + 1 个具体模型，把接口留出来就行 |
| 进程崩了状态全丢 | 没做 checkpointer | 至少实现 `save` / `load`，SQLite 起步再换 Postgres |
| 审批在异步路径上被绕过 | 只在同步调用里加了 hook | 审批挂在工具执行入口，同步 / 异步共用一条路径 |
| `RuntimeError: event loop is closed` | 同步与异步混用 | 全链路统一 async，入口用 `asyncio.run`，别在同步侧手动跑 loop |
| 测试只覆盖 happy path | 没测工具失败、超时、非法参数 | 每个工具 3 个单测：正常 / 抛错 / 非法入参 |
| 别人装上跑不起来 | 依赖没锁 | `pyproject.toml` 固定依赖版本 + 锁文件，README 写清安装命令 |
| 仓库没人用 | README 只有一句话 | README 写清：它是什么 / 30 行快速开始 / 真实 demo 截图 / 与官方 SDK 的差异 |

---

## 12. 📚 参考与延伸阅读

- `anthropics/claude-agent-sdk-python` —— 对标实现（工具、Handoff、hook、权限），第 5 节已给出阅读路线：<https://github.com/anthropics/claude-agent-sdk-python>
- `openai/openai-agents-python` —— 另一套官方抽象（handoff / guardrail / tracing）：<https://github.com/openai/openai-agents-python>
- `huggingface/smolagents` —— 极简 Agent 库，代码量小，适合对照读：<https://github.com/huggingface/smolagents>
- `pydantic/pydantic-ai` —— 类型优先的 Agent 框架：<https://github.com/pydantic/pydantic-ai>
- HumanLayer《12-Factor Agents》—— 把 Agent 当「提示词 + 工具」，不要把控制流写死：<https://github.com/humanlayer/12-factor-agents>
- 本路线第 02 篇（手写 mini-agent）、第 10 篇（trace 的实现参考）、第 11 篇（checkpointer 源码）。

第 08 章正文到此结束，第 13 篇是本章附录性质的项目精选；之后进入第 09 章毕业项目——把所学的一切，凝结成你简历上最响亮的一行。
