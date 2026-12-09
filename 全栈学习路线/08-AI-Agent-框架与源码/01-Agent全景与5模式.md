---
title: Agent 全景与 5 大模式
type: weekly-tutorial
chapter: "08"
chapter_title: AI Agent 框架与源码
order: 2
week: 1
estimated_hours: 14
difficulty: ⭐⭐⭐
prerequisites:
  - "[[全栈学习路线/07-AI基础-Prompt与LLM/00-AI基础总纲]]"
outputs:
  - 5 个 demo
tags: [agent, anthropic, building-effective-agents, 全景]
prev: "[[00-Agent总纲]]"
next: "[[02-手写Agent不用框架]]"
created: 2026-06-19
updated: 2026-12-09
---

# 第 01 篇 · Agent 全景与 5 大模式

> 这一周不写多少代码，但**这是整本路线最关键的一周**。看不懂 Agent 的本质，后面框架学得越多越乱。

---

## 一、一句话搞懂 Agent

**Agent ＝ 一个会自己思考、会调工具、能循环到任务完成的 LLM。**

把它拆开：
- **会思考**：每一步都让 LLM 决定"下一步干什么"
- **会调工具**：可以执行代码、读文件、搜网页、调 API
- **会循环**：一次调不完就再调一次，直到自己说"完成了"

类比：
- **Workflow** 是**自动化流水线**——零件按固定顺序走，机器是哑巴。
- **Agent** 是**派出去的实习生**——你只说目标，他自己想办法，遇到问题自己解决。

---

## 二、Agent vs Workflow：核心区别

|  | Workflow | Agent |
|---|---|---|
| 流程控制 | **写在代码里** | **LLM 自主决定** |
| 步骤数 | **固定** | **不定** |
| 可预测性 | 高 | 低 |
| 灵活性 | 低 | 高 |
| 成本 | 低 | 高（多次 LLM 调用） |
| 调试难度 | 容易 | 难 |
| 适用场景 | 已知流程的任务 | 开放式任务 |

### 决策树：到底选哪个？

```
任务是什么？
├── 步骤完全已知，每次一样 → Workflow（甚至不用 LLM）
├── 步骤已知但内容靠 LLM 生成（写文章 → 翻译 → 校对）→ Workflow（Prompt Chaining）
├── 步骤分几条已知路径，靠 LLM 分流 → Workflow（Routing）
├── 多个独立子任务并行 → Workflow（Parallelization）
├── 有"评审-改进"环节 → Workflow（Evaluator-Optimizer）
├── 任务复杂、步骤数和顺序未知 → Agent
└── 任务可能失败需要自我纠正 → Agent
```

> Anthropic 的核心建议：**"先用 Workflow，扛不住再上 Agent"**。Agent 慢、贵、不稳定，Workflow 是更工程化的选择。

---

## 三、Agent 的兴起时间线

| 时间 | 节点 | 意义 |
|---|---|---|
| 2022.11 | ChatGPT 发布 | LLM 进入大众视野 |
| 2023.06 | OpenAI Function Calling | LLM 第一次能调工具 |
| 2023.10 | AutoGPT / BabyAGI 火爆 | 第一波"自主 Agent"，但很玩具 |
| 2024.04 | Claude Tool Use 正式版 | 工具调用成为基础能力 |
| 2024.10 | Anthropic 发布 Computer Use | Agent 能直接操作电脑 |
| 2024.11 | **MCP 协议发布** | 工具集成的统一标准 |
| 2025.03 | Claude Code、Cursor Agent、Devin | 编码 Agent 进入生产 |
| 2025.06 | OpenAI Agents SDK / Claude Agent SDK | 官方 Agent 抽象 |
| 2026.01 | 长任务自主 Agent（数小时连续工作）| 当前前沿 |

---

## 四、Anthropic 5 大模式（Building Effective Agents）

> 出自 Anthropic 官方博客《Building Effective Agents》，是工业界事实标准。

> ⚠️ **取文本的安全写法（下面所有示例通用）**
> 示例里简写的 `resp.content[0].text` 只是最顺的情况：一旦模型先返回 `thinking` 块、
> 或输出被截断后首块不是文本，就会直接抛 `AttributeError`。生产代码应过滤块类型再取：
> ```python
> def text_of(resp) -> str:
>     return next((b.text for b in resp.content if b.type == "text"), "")
> ```
> 为省篇幅，下文示例仍写 `content[0].text`，落地时请换成上面这个 `text_of(resp)`。

### 0. 基础原子：Augmented LLM

LLM ＋ **检索 ＋ 工具 ＋ 记忆**。这是后面所有模式的"原子"。

```python
from anthropic import Anthropic

client = Anthropic()

response = client.messages.create(
    model="claude-sonnet-5-5",
    max_tokens=1024,
    tools=[{
        "name": "search_docs",
        "description": "在知识库里搜索",
        "input_schema": {
            "type": "object",
            "properties": {"query": {"type": "string"}},
            "required": ["query"]
        }
    }],
    messages=[{"role": "user", "content": "公司退款政策是什么？"}]
)
print(response)
```

### 1. Prompt Chaining（顺序链）

把任务拆成有先后的几个 LLM 调用。

```python
def write_blog(topic: str) -> str:
    # Step 1: 大纲
    outline = client.messages.create(
        model="claude-sonnet-5-5", max_tokens=512,
        messages=[{"role": "user", "content": f"为「{topic}」写大纲"}]
    ).content[0].text  # 简写：生产代码用 §四 开头的 text_of()，下同

    # Step 2: 正文
    draft = client.messages.create(
        model="claude-sonnet-5-5", max_tokens=2048,
        messages=[{"role": "user", "content": f"按大纲写正文：\n{outline}"}]
    ).content[0].text  # 简写，见 §四 开头说明

    # Step 3: 校对
    final = client.messages.create(
        model="claude-sonnet-5-5", max_tokens=2048,
        messages=[{"role": "user", "content": f"校对并润色：\n{draft}"}]
    ).content[0].text  # 简写，见 §四 开头说明

    return final
```

**适合**：内容生成、翻译流水线、ETL 提示。
**注意**：每一步可以加"门控检查"（例如大纲不合格就打回）。

### 2. Routing（路由分诊）

先分类，再路由到不同的专门 prompt 或模型。

```python
def route(user_msg: str):
    cls = client.messages.create(
        model="claude-haiku-5-5",  # 用便宜的小模型分类
        max_tokens=20,
        messages=[{
            "role": "user",
            "content": f"分类：{user_msg}\n选项：[退款/技术/咨询]\n只输出标签。"
        }]
    ).content[0].text.strip()  # 简写，见 §四 开头说明

    if "退款" in cls:
        return refund_agent(user_msg)
    elif "技术" in cls:
        return tech_agent(user_msg)
    else:
        return faq_agent(user_msg)
```

**适合**：客服分诊、多模型成本优化（简单问题走小模型）。

### 3. Parallelization（并行）

两种玩法：
- **Sectioning**：任务切片，并行处理（翻译大文档 → 切段 → 并行）
- **Voting**：同一问题多次问，投票/取最优

```python
import asyncio
from anthropic import AsyncAnthropic
aclient = AsyncAnthropic()

async def review_one(code: str, aspect: str):
    r = await aclient.messages.create(
        model="claude-sonnet-5-5", max_tokens=512,
        messages=[{"role": "user", "content": f"从{aspect}角度审查代码：\n{code}"}]
    )
    return aspect, r.content[0].text  # 简写，见 §四 开头说明

async def parallel_review(code):
    aspects = ["安全性", "性能", "可读性"]
    results = await asyncio.gather(*[review_one(code, a) for a in aspects])
    return dict(results)
```

**适合**：大文档分片、多视角评审、自洽性投票。

### 4. Orchestrator-Workers（编排者-工人）

一个**大脑** LLM 拆任务 → 派给 N 个 worker LLM 并行执行 → 大脑汇总。

```python
def orchestrator(goal: str):
    # 大脑拆解
    plan = client.messages.create(
        model="claude-sonnet-5-5", max_tokens=512,
        messages=[{"role": "user", "content": f"把任务「{goal}」拆成 3-5 个独立子任务，输出 JSON 数组"}]
    ).content[0].text  # 简写，见 §四 开头说明
    subtasks = json.loads(plan)

    # 工人并行执行
    results = [worker(t) for t in subtasks]

    # 大脑汇总
    final = client.messages.create(
        model="claude-sonnet-5-5", max_tokens=2048,
        messages=[{"role": "user", "content": f"根据子结果汇总最终答案：\n{results}"}]
    ).content[0].text  # 简写，见 §四 开头说明
    return final
```

**适合**：研究报告、多文件代码改动、复杂调度。公开分享与工程博客显示，Claude Code、Cursor 这类编码 Agent 采用了相近的编排模式（非官方架构文档，需外部核实）。

### 5. Evaluator-Optimizer（生成-评判循环）

生成 → 让另一个 LLM 评分 → 不达标就改 → 循环。

```python
def write_with_review(prompt: str, max_rounds=3):
    draft = ""
    for i in range(max_rounds):
        # 生成/改进
        draft = client.messages.create(
            model="claude-sonnet-5-5", max_tokens=1024,
            messages=[{"role": "user",
                       "content": f"任务：{prompt}\n上一版：{draft}\n请生成或改进"}]
        ).content[0].text  # 简写，见 §四 开头说明

        # 评判
        verdict = client.messages.create(
            model="claude-sonnet-5-5", max_tokens=256,
            messages=[{"role": "user",
                       "content": f"评分（PASS/FAIL + 理由）：\n{draft}"}]
        ).content[0].text  # 简写，见 §四 开头说明

        if "PASS" in verdict:
            return draft
    return draft
```

**适合**：代码生成、文学润色、有"对错"标准的任务。

### 终极模式：真·Agent（自主循环）

不固定流程，让 LLM 自己看 tool_use 决定下一步：

```python
def agent_loop(user_msg, tools):
    messages = [{"role": "user", "content": user_msg}]
    while True:
        r = client.messages.create(
            model="claude-sonnet-5-5", max_tokens=2048,
            tools=tools, messages=messages
        )
        messages.append({"role": "assistant", "content": r.content})
        if r.stop_reason == "end_turn":
            return r
        # 执行工具
        tool_results = [run_tool(b) for b in r.content if b.type == "tool_use"]
        messages.append({"role": "user", "content": tool_results})
```

**这就是第 02 篇要展开手写的核心。**

> ⚠️ 注意上面这个循环**没有上限**：模型一直调工具就会一直转，死循环烧钱。
> 最小护栏版见 §八 末尾；完整的步数/成本预算类在第 02 篇 §十。

---

## 五、多 Agent 协作

不是只有"单 Agent + N 工具"，还有"**多个 Agent 互相协作**"。

| 拓扑 | 谁说话 | 例子 |
|---|---|---|
| Hierarchical | 主管 → 多个下级 | Claude Code 的子 Agent |
| Network | 任意 Agent → 任意 | AutoGen 群聊 |
| Sequential | A → B → C | LangGraph 多 Agent 链 |
| Handoff | A 把控制权交给 B | OpenAI Agents SDK 的 handoff |

> 警告：**多 Agent 复杂度爆炸**。先单 Agent，证明撑不住再加。

---

## 六、真实生产案例

| 产品 | 用什么 |
|---|---|
| **Cursor** | 自研 Orchestrator-Workers + Tool Use，外加多模型路由 |
| **Claude Code** | 单 Agent 主循环 + 子 Agent (Task tool) + 大量 tool |
| **Devin** | 长程规划 + 浏览器/编辑器 tool + 自我反思 |
| **Replit Agent** | 代码生成 + 沙箱执行 + Evaluator |
| **Perplexity** | RAG + Routing + 简单 Agent |
| **GitHub Copilot Workspace** | Workflow 主导（规划 → 实施 → PR）|
| **Zapier Central** | Routing + Tool Use（接 N 个 SaaS） |

---

## 七、Agent 设计黄金原则

1. **简单优先**：能一个 prompt 解决，别上 chain；能 chain，别上 agent。
2. **明确边界**：工具的输入/权限/副作用要清晰（写文件 vs 删文件分开）。
3. **流式可观察**：每步都要能看见 LLM 在想什么、调了什么工具。
4. **失败可恢复**：tool 错误不应让循环崩溃，要 catch + 反馈给 LLM。
5. **成本可控**：设 token / 步数 / 时间 / 美元上限，超了停。
6. **人在环上**：危险操作（删数据、付钱、发邮件）必须问人。
7. **可重放**：保存所有 messages，便于复现 bug。

---

## 八、本周实战：5 模式各做一个 Demo

每个 demo < 100 行，全部跑通：

| Demo | 模式 | 目标 |
|---|---|---|
| 1 | Prompt Chaining | "主题 → 大纲 → 文章 → 校对" 写博客 |
| 2 | Routing | 客服分诊（退款/技术/咨询） |
| 3 | Parallelization | 并行翻译 5 段文字 |
| 4 | Orchestrator-Workers | 写一份"X 公司调研报告"（拆 5 个子题并行查） |
| 5 | Evaluator-Optimizer | 生成代码 → 评判 → 改 → 直到 PASS |

把代码放到 `demos/` 目录下，每个一个文件夹，附 README。

### 必做：给 Agent 循环加护栏（对应 checklist「设过步数上限」）

§四 末尾那个裸 `while True` 不能直接上生产。最小护栏版——只数步数，超了返回「未完成」交人工：

```python
def agent_loop_guarded(user_msg, tools, max_steps=10):
    # 下面这段：给自主循环加步数上限，防死循环烧钱
    messages = [{"role": "user", "content": user_msg}]
    for step in range(max_steps):          # 坑：不设上限时，模型反复调工具会无限烧钱
        r = client.messages.create(
            model="claude-sonnet-5-5", max_tokens=2048,
            tools=tools, messages=messages
        )
        messages.append({"role": "assistant", "content": r.content})
        if r.stop_reason == "end_turn":
            return r                       # 正常完成
        tool_results = [run_tool(b) for b in r.content if b.type == "tool_use"]
        messages.append({"role": "user", "content": tool_results})
    return {"status": "未完成", "reason": f"达到步数上限 {max_steps}，交人工"}
```

跑通后**真的触发一次**：故意给一个 10 步做不完的任务，确认返回「未完成」而不是继续烧钱。完整的步数 + 美元成本预算类（`Budget`）见第 02 篇 §十。

---

## 九、✅ 本周 Checklist

- [ ] 能用一句话讲清 Agent vs Workflow 区别
- [ ] 5 大模式各能说出适用场景
- [ ] 5 个 demo 都跑通
- [ ] 读完 Anthropic《Building Effective Agents》原文
- [ ] 看过至少 2 个生产 Agent（Claude Code / Cursor）的工作流截图
- [ ] 能为自己的场景在「workflow / 单 Agent / 多 Agent」三者间说出选型理由
- [ ] 给 Agent 设过步数上限与成本上限（并真的触发过一次）
- [ ] 知道「人在环上」应该插在哪一步、拦什么动作

---

## 十、🐛 常见错误

| 错误现象 | 原因 | 解决 |
|---|---|---|
| 什么都上 Agent，成本暴涨 | 没区分 workflow 与 agent | 能用一个 prompt 解决的不要上 agent；按 §二 决策树先判形态 |
| 并行化反而更慢更贵 | 三个分支各调一次大模型 | 只在「子任务互不依赖且都慢」时并行，否则串行 |
| Evaluator-Optimizer 无限循环 | 评判标准（rubric）不明确 | 写死可判定的 rubric（必须含/禁止含/字数/格式），并设最大迭代次数 |
| Agent 死循环烧钱 | 没有步数与成本上限 | 每轮记录 token 与步数，超阈值就返回「未完成」并交人工 |
| 拆了一堆子任务但没人合并 | 图里少了 synthesize/aggregator 节点 | Orchestrator-Workers 必须有汇总节点，否则 worker 输出没人用 |
| Routing 分支后不知道干什么 | 只做了「分类」，没定义各分支的职责 | 每条分支都要有明确的输入输出契约 |

---

## 十一、📚 参考与延伸阅读

- Anthropic《Building Effective Agents》—— 5 大模式原文：<https://www.anthropic.com/engineering/building-effective-agents>
- Anthropic Cookbook · Agents / Prompt Engineering 章：<https://github.com/anthropics/claude-cookbooks>
- Anthropic《How we built our multi-agent research system》—— 多 Agent 的真实工程与成本数据：<https://www.anthropic.com/engineering/multi-agent-research-system>
- LangChain 文档 · Multi-agent：<https://docs.langchain.com/oss/python/langchain/multi-agent>
- 本路线第 02 篇（同一批模式的手写版对照）、第 07 篇（多 Agent 深化）

下一周：**抛开所有框架，纯手写一个 300 行的 mini Agent**。
