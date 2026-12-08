---
title: Function Calling 与 Tool Use
type: weekly-tutorial
chapter: "07"
chapter_title: AI 基础 Prompt + LLM
order: 4
week: 3
duration: 7 天
prerequisites:
  - 第 01~02 篇
goals:
  - 让 LLM 不仅会说话，还会调用真实工具——查天气、算账、发邮件，并稳健处理失败、并行与依赖
outputs:
  - 工具调用 demo
tags: [tool-use, function-calling, anthropic, react]
prev: "[[02-Prompt工程进阶]]"
next: "[[04-RAG完整实现]]"
created: 2026-06-19
updated: 2026-12-03
---

# 第 03 篇 · Function Calling 与 Tool Use

> 这一周是**整章最重要的基础**：Agent 章节里几乎所有"自主行动"，都是 Tool Use 这个原语堆出来的。

---

## 0. 为什么 LLM 必须会用工具

LLM 是"读完就猜下一个词"的机器，它先天有几个弱点：

1. **不会算数**：`12345 × 6789` 它经常算错
2. **不知道今天日期**：知识截止某月
3. **拿不到实时数据**：天气、股价、订单状态
4. **不能写文件 / 发邮件 / 调 API**

工具 (tool) 就是一座桥：模型决定**调什么、传什么参数**，你的代码**真正去执行**，把结果告诉它，它再继续推理。

---

## 1. 类比：让一位顾问在客户面前操作 Excel

LLM = 顾问（嘴会说，手不能动）
工具 = 顾问能呼叫的助理（会查表、会算账、会发邮件）

顾问对你说"我需要查 6 月营收"，助理跑去查，回来递一张纸条，顾问继续讲下去。**关键：模型只输出"我要调谁、传什么"，真正执行的是你**。

---

## 2. Tool Use 原理（核心循环）

```
┌─────────────────────────────────────────────────┐
│ 1. 你给模型：messages + tools 定义              │
│ 2. 模型回：stop_reason="tool_use"，给出 tool_use 块 │
│ 3. 你的代码执行该工具，拿到结果                 │
│ 4. 你把 tool_result 块当作 user 消息追加进去    │
│ 5. 再调一次，模型可能再调工具或给最终答案       │
│ 6. 循环到 stop_reason="end_turn"                │
└─────────────────────────────────────────────────┘
```

**记住一句**：tool_use 是**预测下一个词的副作用**，模型并没"真的"调用，是它输出一段 JSON，由你执行。

---

## 3. Anthropic Tool Use 完整 API

### 3.1 工具 schema

```python
tools = [{
    "name": "get_weather",
    "description": "获取指定城市当前天气。仅在用户明确询问天气时使用。",
    "input_schema": {
        "type": "object",
        "properties": {
            "city": {"type": "string", "description": "中文城市名，如 北京"},
            "unit": {"type": "string", "enum": ["c", "f"], "default": "c"},
        },
        "required": ["city"],
    },
}]
```

复杂 / 嵌套的 schema 还可以加 `"input_examples"` 字段，给模型几个合法入参样例（官方 define-tools 文档的推荐做法；注意每个样例约消耗 100–200 token，别塞太多）。

### 3.2 第一次调用

```python
# 下面这段：messages 提成变量——§3.3 回填时要往这个列表里 append
messages = [{"role": "user", "content": "北京今天多少度？"}]
resp = client.messages.create(
    model="claude-sonnet-5-5", max_tokens=1024,
    tools=tools, messages=messages,
)
print(resp.stop_reason)   # "tool_use"
for block in resp.content:
    print(block.type, getattr(block, "name", ""), getattr(block, "input", ""))
```

可能拿到：

```
text
tool_use  get_weather  {"city": "北京"}
```

模型常先说一句话（"我帮你查一下"）再调工具，所以 content 往往是 `[text, tool_use]` 两个块——上面的循环会把两个都打出来。

### 3.3 回填 tool_result

```python
# 下面这段：回填 tool_result 的最小闭环（messages 即 §3.2 提出来的那个列表）
tool_use_block = next(b for b in resp.content if b.type == "tool_use")
# result = real_get_weather(**tool_use_block.input)  # ← 换成你的真实实现（可参考 §10 的 get_weather）
result = {"temp_c": 3, "desc": "晴"}                  # demo 用假数据占位

messages.append({"role": "assistant", "content": resp.content})
messages.append({"role": "user", "content": [{
    "type": "tool_result",
    "tool_use_id": tool_use_block.id,
    "content": str(result),
}]})

resp2 = client.messages.create(
    model="claude-sonnet-5-5", max_tokens=1024,
    tools=tools, messages=messages,
)
text = next((b.text for b in resp2.content if b.type == "text"), "")
print(text)
```

### 3.4 通用循环

```python
def run(user_msg, tools, executors, max_steps=8):
    messages = [{"role": "user", "content": user_msg}]
    for _ in range(max_steps):
        resp = client.messages.create(
            model="claude-sonnet-5-5", max_tokens=1024,
            tools=tools, messages=messages)
        messages.append({"role": "assistant", "content": resp.content})
        if resp.stop_reason != "tool_use":
            return "".join(b.text for b in resp.content if b.type == "text")
        tool_results = []
        for block in resp.content:
            if block.type != "tool_use":
                continue
            try:
                out = executors[block.name](**block.input)
                tool_results.append({"type": "tool_result",
                    "tool_use_id": block.id, "content": str(out)})
            except Exception as e:
                tool_results.append({"type": "tool_result",
                    "tool_use_id": block.id, "content": f"ERROR: {e}",
                    "is_error": True})
        messages.append({"role": "user", "content": tool_results})
    return "(超过最大步数)"
```

---

## 4. 错误处理

模型可能：
- 传错参数（缺字段、类型不对）→ 返回 `is_error=True` 的 tool_result，模型会自行重试
- 死循环调同一个工具 → 设 `max_steps`
- 幻觉一个不存在的工具名 → `executors[block.name]` 直接 KeyError，回 `ERROR: 'unknown_tool'`（`str(KeyError)` 自带引号）

**经验**：tool_result 里**老老实实把错误写清楚**，模型很会自我修正。

### 回填格式三条硬规矩

官方对 tool_result 的消息格式有三条**硬性**要求，违反直接 400：

1. **每个 tool_use 必须有对应 tool_result**——少一个都会报错（§3.4 对失败也回填一条 `is_error` 就是这个原因）
2. **tool_result 块必须排在 user 消息 content 数组的首位**——想附带说明文字，只能放在所有 tool_result **之后**
3. **tool_result 消息必须紧邻 assistant 的工具消息**——中间不能插入任何其他消息

第 2 条的反例（这样写会 400）：

```json
{"role": "user", "content": [
  {"type": "text", "text": "Here are the results:"},
  {"type": "tool_result", "tool_use_id": "...", "content": "..."}
]}
```

文字块在前、tool_result 在后——顺序反了。本篇所有代码的 `tool_results` 列表都是纯 tool_result 块，正是为了避开这个坑。

> 本节及后续各节的 API 细节以 docs.claude.com 实时文档为准；Anthropic 迭代快，遇到 400 invalid_request_error 先查文档再怀疑自己。

---

## 5. 并行工具调用

当前旗舰模型（如 claude-sonnet-5-5）**默认支持并行**：一次回复里可以输出多个 tool_use 块，你**应该并发执行**：

```python
# 下面这段：把同一回合的多个 tool_use 丢进线程池并发执行
import asyncio
async def run_tools(blocks):
    # 同步函数必须用 to_thread 包成 awaitable 丢进线程池——
    # 直接把调用结果塞给 gather 会 TypeError，而且列表推导式会当场串行跑完，毫无并发
    tasks = [asyncio.to_thread(executors[b.name], **b.input)
             for b in blocks if b.type == "tool_use"]
    return await asyncio.gather(*tasks, return_exceptions=True)
```

把 `tool_results` 列表一次性回填，省一轮 RTT。注意：本节要真正生效，主循环也得 async 化——把 `run()` 改成 `async def`、`client.messages.create(...)` 前面加 `await`，否则 `run_tools` 没地方挂。

并行也有代价：依赖链上的工具不能并行（见 §7）。要关掉的话，在 `tool_choice` 里加 `"disable_parallel_tool_use": true`。

---

## 6. 工具定义最佳实践

1. **description 详细写**：包含"什么时候用 / 什么时候不要用 / 返回什么"。模型主要靠它选工具。
2. **参数类型严格**：用 enum 限定可选值；用 pattern 限定格式
3. **少而精**：工具过多、职责重叠会明显干扰选型（官方《Writing tools for agents》：more tools don't always lead to better outcomes）。首选**合并**——把 `create_pr` / `review_pr` / `merge_pr` 合成一个带 `action` 参数的工具；工具实在多时再考虑"工具路由 agent"
4. **命名一致**：动词_名词（`get_weather`、`send_email`、`search_docs`）
5. **幂等优先**：同样输入应得到同样结果；非幂等动作（转账）必须人工确认
6. **隐藏内部细节**：description 写给模型看，别把 SQL 表名暴露出来
7. **复杂 schema 补 `input_examples`**：给几个合法入参样例（见 §3.1；官方新特性，每个样例约 100–200 token）

**一条贯穿原则**：工具的入参来自**模型生成**，等同用户输入——工具实现必须自己当**不可信输入**处理（校验、白名单、限权），不要信任 `block.input` 的内容。

---

## 7. 工具间依赖

例：先 `search_user(name)` 拿到 user_id，再 `send_email(user_id, ...)`。

不需要你在 schema 里声明依赖，**让模型自己规划**。前提是 description 足够清楚（"send_email 需要先用 search_user 拿到 user_id"）。

但注意：§5 说了并行默认开启——模型很可能在**同一回合**同时发出 `search_user` 和 `send_email`，后者拿不到 user_id。两个解法：

1. **关掉并行**：调用时加 `tool_choice={"type": "auto", "disable_parallel_tool_use": true}`，模型每回合只发一个工具
2. **更推荐——合并工具**：官方《Writing tools for agents》的建议是把链式调用合并成一个工具（如 `search_and_email(name, subject, body)`，内部自己查 user_id），或干脆提供一个 `get_customer_context` 这类"一次打包全部上下文"的工具，比让模型分步规划更稳

---

## 8. 强制使用工具：tool_choice

`tool_choice` 是调用时传给 API 的参数（光定义变量不传进去是没用的）：

```python
# 下面这段：tool_choice 必须作为参数传给 messages.create 才生效
tool_choice_auto  = {"type": "auto"}   # 默认：模型自己决定调不调
tool_choice_none  = {"type": "none"}   # 禁止用工具，强制纯文本回答

resp = client.messages.create(
    model="claude-sonnet-5-5", max_tokens=1024,
    tools=tools,
    tool_choice=tool_choice_auto,      # 显式传入
    messages=messages,
)
```

还有两个取值——⚠️ **当前旗舰模型（如 claude-sonnet-5-5 / claude-opus-5-5）不支持，可能返回 400 invalid_request_error**：

```python
tool_choice = {"type": "any"}                          # 要求必须调某个工具
tool_choice = {"type": "tool", "name": "get_weather"}  # 要求必须调这一个
```

如果你的模型遇到 400，改用两种现役替代方案（官方推荐）：

1. **strict tool use**：工具定义加 `"strict": true`（见 §12），保证入参严格符合 schema；
2. **structured outputs**：用 `output_config={"format": {"type": "json_schema", ...}}` 让响应本身输出固定 JSON（见第 02 篇）。

原第三种用法"把 Tool Use 当结构化输出"（定义假工具 `record_answer`、schema 即输出格式）思路仍然成立，但**别再靠 `tool_choice=tool` 强制**——用 `auto` + `strict: true` 达到同样效果：模型几乎必按 schema 填，且不会 400。

> 顺带一提：`auto` 下还能加 `"disable_parallel_tool_use": true` 关闭并行（§5 / §7 用到）。

---

## 9. 隐藏工具结果（防污染）

有时工具返回大段日志，会污染上下文。技巧：

- 在你的代码里**对结果做摘要**再回填
- 或截断到前 2000 字符 + "[truncated]"
- 永远不要把 API key、用户隐私原样回灌

---

## 10. 完整代码：4 工具助手

安装依赖（第 01 篇装过 anthropic 的话补 requests 即可；anthropic SDK 用较新版本，>=2.0.0）：

```bash
pip install anthropic requests
```

```python
# tools_assistant.py
import ast, math, datetime as dt
import requests
from anthropic import Anthropic

client = Anthropic()

# ---------- 真实函数 ----------
# 下面这段：get_weather——wttr.in 只有显式传 lang=zh 才返回 lang_zh 字段，缺失时兜底英文
def get_weather(city: str, unit: str = "c"):
    r = requests.get("https://wttr.in/" + city,
                     params={"format": "j1", "lang": "zh"}, timeout=5)
    cur = r.json()["current_condition"][0]
    desc = (cur.get("lang_zh") or cur.get("weatherDesc"))[0]["value"]
    t = float(cur["temp_C"])
    if unit == "f":
        t = t * 9 / 5 + 32          # unit 参数真正生效，不是摆设
    return {"temp": round(t, 1), "unit": "°C" if unit == "c" else "°F", "desc": desc}

# 下面这段：calculator——工具入参 = 模型生成 = 不可信输入，必须白名单求值
# 坑：eval 的 {"__builtins__": {}} 不是沙箱，能靠属性链找回真 builtins 执行任意代码
ALLOWED = (ast.Expression, ast.BinOp, ast.UnaryOp, ast.Constant, ast.Load,
           ast.Add, ast.Sub, ast.Mult, ast.Div, ast.Pow, ast.Mod,
           ast.USub, ast.UAdd)

def calculator(expr: str):
    node = ast.parse(expr, mode="eval")
    if not all(isinstance(n, ALLOWED) for n in ast.walk(node)):
        raise ValueError("只允许数字与 + - * / ** % 运算，不接受变量、函数调用、属性访问")
    return eval(compile(node, "<calc>", "eval"), {"__builtins__": {}}, vars(math))

def web_search(q: str, k: int = 3):
    # demo 用假数据：真实实现可接 Tavily / Bing 的 API
    return [{"title": f"结果{i}", "snippet": f"关于 {q} 的内容{i}"} for i in range(k)]

# 下面这段：send_email——非幂等的"对外动作"，代码里内置人工确认环（human-in-the-loop）
# description 里"必须经用户确认"必须真的有确认逻辑兜底，不能只是嘴上说说
def send_email(to: str, subject: str, body: str):
    # demo 不真发（所以不需要 smtplib）；真实实现见 smtplib.SMTP 或邮件服务商 SDK
    ans = input(f"确认发送邮件到 {to}? (y/N) ").strip().lower()
    if ans != "y":
        return {"status": "cancelled", "detail": "用户未确认，未发送"}
    with open("outbox.log", "a") as f:
        f.write(f"{dt.datetime.now()} -> {to}: {subject}\n{body}\n---\n")
    return {"status": "queued"}

executors = {"get_weather": get_weather, "calculator": calculator,
             "web_search": web_search, "send_email": send_email}

# ---------- schema ----------
# 下面这段：description 按 §6 规格写满——做什么 / 何时用 / 何时不用 / 返回什么
tools = [
    {"name": "get_weather",
     "description": "查询指定城市的当前天气，返回温度（摄氏或华氏）与天气描述。当用户询问某个城市现在的天气、气温时使用；不要用于查询历史天气或未来多日预报。一次调用只查一个城市，多个城市请多次调用。",
     "input_schema": {"type": "object", "required": ["city"],
        "properties": {"city": {"type": "string", "description": "城市名，如 北京"},
                       "unit": {"type": "string", "enum": ["c","f"], "description": "温度单位，c=摄氏 f=华氏"}}}},
    {"name": "calculator",
     "description": "计算加减乘除、乘方、取模的数学表达式，返回数值结果。需要精确算术（如大数乘法、多步四则运算）时使用；只接受数字和运算符，不接受变量、函数调用、属性访问。",
     "input_schema": {"type": "object", "required": ["expr"],
        "properties": {"expr": {"type": "string", "description": "数学表达式，如 23*7-15"}}}},
    {"name": "web_search",
     "description": "联网搜索关键词，返回前 k 条结果的标题与摘要。用户问题涉及模型不知道的实时信息（新闻、股价、赛事结果）时使用；不要用于常识问答或数学计算。",
     "input_schema": {"type": "object", "required": ["q"],
        "properties": {"q": {"type": "string"}, "k": {"type": "integer", "description": "返回条数，默认 3"}}}},
    {"name": "send_email",
     "description": "向指定邮箱发送一封邮件，返回发送状态。仅在用户明确要求发送邮件时调用；邮件是面向外部的动作，调用后代码会先请求用户确认，未经确认不会真正发送。不要用于内部记录或备忘。",
     "input_schema": {"type": "object", "required": ["to","subject","body"],
        "properties": {"to": {"type": "string"}, "subject": {"type": "string"},
                       "body": {"type": "string"}}}},
]

# ---------- 主循环（同 §3.4） ----------
def run(user_msg, max_steps=8):
    messages = [{"role": "user", "content": user_msg}]
    for _ in range(max_steps):
        resp = client.messages.create(model="claude-sonnet-5-5", max_tokens=1024,
            tools=tools, messages=messages)
        messages.append({"role":"assistant","content": resp.content})
        if resp.stop_reason != "tool_use":
            return "".join(b.text for b in resp.content if b.type=="text")
        tr = []
        for b in resp.content:
            if b.type != "tool_use": continue
            try:
                out = executors[b.name](**b.input)
                tr.append({"type":"tool_result","tool_use_id":b.id,"content":str(out)})
            except Exception as e:
                tr.append({"type":"tool_result","tool_use_id":b.id,
                           "content":f"ERROR: {e}","is_error":True})
        messages.append({"role":"user","content":tr})
    return "(超过最大步数)"   # 别隐式返回 None——打印出来是裸 None，排查半天

if __name__ == "__main__":
    print(run("帮我看看北京和上海的气温差几度，并把答案邮件发到 me@x.com"))
```

跑一下：通常会看到模型在**同一回合**发出两次 `get_weather`（§5 讲的就是这个），拿到结果后同一回合调 `calculator` 算温差，最后调 `send_email`。注意两点：①本节的执行循环是**串行**的（`for b in resp.content:` 逐个跑）——想真正并发，参考 §5 把执行换成线程池；②先并行后串行的调用链不是必然行为，取决于模型当时的规划，可能与上面描述不同。

---

## 11. 与 OpenAI Function Calling 对比

| | Anthropic | OpenAI |
|---|---|---|
| 字段名 | `tools` / `tool_use` / `tool_result` | `tools` / `tool_calls` / `tool` role |
| schema | input_schema (JSON Schema) | parameters (JSON Schema) |
| 结果回填 | role=user + tool_result 块 | role=tool 单独消息 |
| 并行 | 默认支持 | 默认支持 |
| schema 硬约束 | `"strict": true` + `"disable_parallel_tool_use"` | `strict`（JSON schema 严格模式）等 |

迁移成本不大，主要是字段映射。

---

## 12. Pydantic 自动生成 schema（+ strict tool use）

```python
# 下面这段：Pydantic 生成 schema——记得补 additionalProperties: false，strict 模式要求它
from pydantic import BaseModel, Field
class WeatherArgs(BaseModel):
    city: str = Field(description="中文城市名")
    unit: str = Field("c", pattern="^[cf]$")

tool = {
    "name": "get_weather", "description": "...",
    "strict": True,                       # 保证入参严格符合 schema（grammar 约束采样）
    "input_schema": {
        **WeatherArgs.model_json_schema(),
        "additionalProperties": False,
    },
}
```

注意：`model_json_schema()` 会往 schema 里塞 `"title": "City"` 这类噪音键，能跑但不干净，可自行清理；嵌套模型还会生成 `$defs`。不想手写 schema 也不折腾清理的话，官方 cookbook 有现成的 `tool_use_with_pydantic.ipynb`（§13）。

Anthropic 现在有原生 structured outputs（`output_config.format` + Pydantic 模型 SDK 便捷写法），**优先用它**；`instructor` / `marvin` 主要是 OpenAI 生态的替代方案。

---

## 13. 跑一遍 Anthropic Cookbook

强烈建议至少把 `anthropics/claude-cookbooks` 的 `tool_use/` 目录下这几个 demo 跑一遍（至少跑完这 4 个 + 下面两篇进阶）：
- customer_service_agent.ipynb
- calculator_tool.ipynb
- parallel_tools.ipynb（配 §5）
- vision_with_tools.ipynb
- tool_choice.ipynb（配 §8；注意里面部分内容在旗舰模型上有版本差异）
- extracting_structured_json.ipynb（配 §12，strict / structured outputs）

并行工具的在线版：[platform.claude.com/cookbook/tool-use-parallel-tools](https://platform.claude.com/cookbook/tool-use-parallel-tools)。

每个 notebook 不长，能把官方推荐写法刻进肌肉。

---

## 14. 实战练习

1. 把第 10 节的助手扩充：加 `read_file`、`write_file`、`list_dir` 三个工具，做成"本地文件助手"
2. **A/B 对照**：同一批 30 个真实任务，分别用「好 description」和「故意写烂的 description」各跑一遍，把两组调对工具的成功率记进同一个 csv，对比差值——没有好基线，"反推清晰描述的重要性"只是感想
3. 给 `get_weather` 引入 30% 随机抛错，跑 20 次提问，验收：①模型收到 `is_error` 后的**重试次数分布**；②最终是否仍能给出答案（目标 ≥80%）；③把每次结果记入 `retries.csv`。同时观察模型是**换参数**（换城市）还是**原样重试**——原样重试说明 error 文案缺指导性，回到 §4 改写错误信息
4. 定义一个 `strict: true` 的假工具 `record_answer`（schema 即输出格式），从一段简历里抽 7 个字段，验证输出 100% 符合 schema——别用 `tool_choice=tool` 强制（旗舰模型不支持，见 §8）

---

## 15. Checklist

- [ ] 能口述 Tool Use 6 步循环
- [ ] 写过 schema，至少包含 enum / required
- [ ] 通用循环代码能默写
- [ ] 处理过 is_error 重试
- [ ] 并行工具用过
- [ ] tool_choice 的 auto / none 用过；理解 any / tool 在旗舰模型上的限制
- [ ] 4 工具助手跑通
- [ ] Pydantic 自动 schema 用过
- [ ] Cookbook 至少跑完 4 个 demo + tool_choice / extracting_structured_json 两篇进阶
- [ ] 知道幂等 / 危险动作走人工确认

下一周：把 Tool Use 与外部知识结合 — RAG。
