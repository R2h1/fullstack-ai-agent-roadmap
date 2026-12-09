---
title: MCP 协议详解
type: weekly-tutorial
chapter: "08"
chapter_title: AI Agent 框架与源码
order: 6
week: 5
estimated_hours: 16
difficulty: ⭐⭐⭐⭐
prerequisites:
  - 第 02 篇
outputs:
  - 自定义 MCP server
tags: [mcp, model-context-protocol, anthropic, tool-protocol, claude-desktop]
prev: "[[04-LangGraph进阶]]"
next: "[[06-Claude与OpenAI-Agent-SDK]]"
created: 2026-06-19
updated: 2026-12-09
---

# 第 05 篇 · MCP 协议详解

> MCP（Model Context Protocol）是 Anthropic 2024.11 开源、2025 年成为跨厂商标准的"AI 工具/数据连接协议"。学会它，你写的 server 能被 Claude Desktop、Cursor、Windsurf、自家 Agent 等任意客户端复用。

---

## 一、MCP 是什么？

**用一句话：USB-C 之于硬件，MCP 之于 LLM 工具。**

之前每个 AI 客户端都要自己定义一套"怎么接工具"的方式：
- Claude Desktop 一种
- Cursor 一种
- 自家 Agent 又一种

写一个"读 Notion"的工具要重复三遍。MCP 给出统一标准：**一个 server，所有 client 通用**。

---

## 二、为什么必须有 MCP？解决 N×M 集成爆炸

```
没有 MCP：N 个客户端 × M 个工具 = N×M 个适配
有 MCP：  N + M 个适配（每边只对接 MCP）
```

到 2026 年，主流 LLM 客户端（Claude Desktop、Cursor、Windsurf、ChatGPT、Cline、Continue 等）都已经原生支持 MCP。

---

## 三、三大原语（Primitives）

MCP server 可以暴露三类能力：

| 原语 | 类比 | 谁触发 | 例子 |
|---|---|---|---|
| **Tools** | 函数（写） | LLM 主动调 | `create_issue`、`run_sql` |
| **Resources** | 文件（读） | 客户端选择 / LLM 引用 | `file://README.md`、`db://users` |
| **Prompts** | 模板 | 用户从 UI 选 | `/summarize-pr`、`/code-review` |

简单记忆：
- **Tools = 动词**（做事）
- **Resources = 名词**（数据）
- **Prompts = 快捷方式**（给用户的）

---

## 四、协议层：JSON-RPC 2.0

底层就是 **JSON-RPC 2.0**——和 LSP（语言服务器协议）同款。

请求示例：
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {"name": "search", "arguments": {"q": "MCP"}}
}
```

主要 method：
- `initialize` / `initialized`
- `tools/list` / `tools/call`
- `resources/list` / `resources/read`
- `prompts/list` / `prompts/get`
- `notifications/*`（双向通知）

---

## 五、三种通信方式

| 方式 | 场景 | 特点 |
|---|---|---|
| **stdio** | 本机进程（Claude Desktop ↔ 本地 server） | 最简单，最常用 |
| **HTTP + SSE** (旧) | 远程 server | 已被 Streamable 替代 |
| **Streamable HTTP** | 远程 server | 单 endpoint，双向流；2025-03 版引入，是当前标准（spec 最新稳定版 2026-07-28） |

---

## 六、安全模型

- 每个 server 启动需用户**显式授权**（在 client 配置里加）
- Tool 调用建议加**确认弹窗**（Claude Desktop 默认会问）
- Server 跑在用户机器/账号下，**不应**用 root
- Resources 只暴露必要数据，避免越权
- 远程 server 必须 HTTPS + 鉴权

---

## 七、Python SDK：写 MCP Server

安装：

```bash
pip install "mcp[cli]"   # 现在装到的是 2.x；[cli] 带上 mcp dev 调试命令
```

> ⚠️ **v1 → v2 更名说明（2026-07 起）**：Python SDK 主线 2.0.0（2026-07-28 发布）把 `FastMCP` 更名为 `MCPServer`，`mcp.server.fastmcp` 模块已删除。v1 时代的教程写作 `from mcp.server.fastmcp import FastMCP`——在新装的 2.x 下**第一行 import 就崩**（报错原文即提示「FastMCP was renamed to MCPServer… or pin 'mcp<2'」）。本篇正文已全部改为 v2 写法；只有当你 `pip install "mcp[cli]<2"`（1.x 最后版本 1.30.0）时才用旧的 FastMCP 导入。客户端侧代码（第九节）1.x/2.x 通用，不用改。

最小 server（MCPServer，v2）：

```python
# my_mcp.py
# 下面这段：v2（mcp>=2.0）官方「A server in 15 lines」形态，装 pip install "mcp[cli]" 即可跑
from mcp.server import MCPServer

mcp = MCPServer("demo-server")

@mcp.tool()
def add(a: int, b: int) -> int:
    """加法"""
    return a + b

@mcp.resource("note://{name}")   # 模板 URI 用 {} 参数化，函数参数 name 自动从 URI 取值（TS v1 的字符串 URI 不参数化，坑见第八节）
def read_note(name: str) -> str:
    """读笔记"""
    with open(f"notes/{name}.md") as f:
        return f.read()

@mcp.prompt()
def daily_summary(date: str) -> str:
    """生成日报模板"""
    return f"请总结 {date} 的工作要点"

if __name__ == "__main__":
    mcp.run()  # 默认 stdio；也可 mcp.run(transport="streamable-http")
```

启动并调试：

```bash
mcp dev my_mcp.py   # 启动 + 打开 inspector（2.x 下 dev/run/install 子命令仍在）
```

---

## 八、TypeScript SDK：写 MCP Server

> ⚠️ **v1 → v2（2026-07-27 起）**：官方主线已把 `@modelcontextprotocol/sdk` 拆为 `@modelcontextprotocol/server` + `@modelcontextprotocol/client`（实现 2026-07-28 spec）。旧包 `@modelcontextprotocol/sdk`（v1.x，latest 1.32.2）仍可安装，但只维护到约 2027-01；v1 里 `server.tool()` / 字符串 URI 的 `server.resource()` 均已标 `@deprecated`（且字符串 URI 重载**不做模板参数化**，`note://{name}` 里的 `name` 会是 undefined）。新项目按下面 v2 写法，细节以官方 docs（ts.sdk.modelcontextprotocol.io）为准。

```bash
npm i @modelcontextprotocol/server zod   # v1 旧项目才是 npm i @modelcontextprotocol/sdk
```

```ts
// server.ts（v2 写法；Node 20+，ESM）
import { McpServer, ResourceTemplate } from "@modelcontextprotocol/server";
import { StdioServerTransport } from "@modelcontextprotocol/server/stdio";
import * as z from "zod/v4";   // 坑：v2 用 zod/v4 子路径（Standard Schema），且 v2 是 ESM-only

const server = new McpServer({ name: "demo", version: "0.1.0" });

server.registerTool(
  "add",
  { description: "加法", inputSchema: z.object({ a: z.number(), b: z.number() }) },
  async ({ a, b }) => ({ content: [{ type: "text", text: String(a + b) }] })
);

// 模板 resource 必须传 ResourceTemplate 对象；字符串 URI = 静态资源（v1 的老写法在这会静默失效）
server.registerResource(
  "note",
  new ResourceTemplate("note://{name}", { list: undefined }),
  { description: "读笔记" },
  async (uri, { name }) => ({
    contents: [{ uri: uri.href, text: `内容 of ${name}` }]
  })
);

async function main() {
  const transport = new StdioServerTransport();
  await server.connect(transport);
}
main();
```

跑：`npx tsx server.ts`（已实跑验证：client 侧 `listTools` 见 `add`、`callTool add(2,3)` 返回 `5`、`readResource("note://todo")` 返回「内容 of todo」）。

---

## 九、Client 集成

### 1. Claude Desktop

编辑配置文件（macOS：`~/Library/Application Support/Claude/claude_desktop_config.json`；Windows：`%APPDATA%\Claude\claude_desktop_config.json`）：

```json
{
  "mcpServers": {
    "demo": {
      "command": "python",
      "args": ["/abs/path/to/my_mcp.py"]
    },
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem",
               "/Users/me/Documents"]
    }
  }
}
```

坑（Windows）：`"command": "python"` 常解析不到（pyenv/商店别名），用 `py` 或 venv 里 `python.exe` 的绝对路径；`npx` 要包一层 `"command": "cmd", "args": ["/c", "npx", "-y", ...]`；路径用 `C:/Users/me/Documents` 这种正斜杠写法最稳。

重启 Claude Desktop，在客户端的 MCP / Connectors 面板能看到 demo 的 tools / resources / prompts 即接通。

### 2. Cursor / Windsurf

类似 JSON 配置，路径分别是：
- Cursor: `~/.cursor/mcp.json`（全局，或项目里的 `.cursor/mcp.json`）
- Windsurf: `~/.codeium/windsurf/mcp_config.json`（路径随版本变过，以当前版 Settings → MCP 里显示的实际文件为准）

5 分钟验收（以 Cursor 为例）：在 `~/.cursor/mcp.json` 里加 `"demo": { "command": "python", "args": ["<绝对路径>/my_mcp.py"] }` → 打开 Settings → MCP，demo 应显示绿色且列出 `add` → 在对话框让 Cursor「用 add 工具算 1+2」，能看到它调 `tools/call` 并回答 3 即通过。

### 3. 在自家 Agent 里集成 MCP

Python：

```python
from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client

async def use_mcp():
    params = StdioServerParameters(
        command="python", args=["my_mcp.py"]
    )
    async with stdio_client(params) as (read, write):
        async with ClientSession(read, write) as sess:
            await sess.initialize()
            tools = await sess.list_tools()
            print(tools)
            r = await sess.call_tool("add", {"a": 1, "b": 2})
            print(r)
```

再把 MCP 工具**适配成 Anthropic API 的 tool 格式**，就接进了你第 02 篇的 mini-agent（适配层就这几行）：

```python
# mcp_bridge.py — 接在上面 use_mcp() 同一个文件里（ClientSession 已在上面导入）
# 下面这段：MCP tools/list → Anthropic tools 参数；tools/call → tool_result 回填
async def mcp_tools_to_anthropic(sess: ClientSession) -> list[dict]:
    tools = await sess.list_tools()
    return [
        {
            "name": t.name,
            "description": t.description or "",
            "input_schema": t.input_schema,   # 坑：v2 SDK 属性名是 input_schema（蛇形），v1 是 inputSchema；协议 JSON 里才是 camelCase
        }
        for t in tools.tools
    ]

async def run_mcp_tool(sess: ClientSession, name: str, input: dict) -> dict:
    res = await sess.call_tool(name, input)
    text = "\n".join(c.text for c in res.content if c.type == "text")
    # 拼成 Anthropic messages 里的一条 tool_result（is_error 同样注意 v2 蛇形命名）
    return {"role": "user", "content": [
        {"type": "tool_result", "tool_use_id": "<对应 tool_use 的 id>",
         "content": text, "is_error": bool(res.is_error)}
    ]}
```

用法：mini-agent 每轮把 `mcp_tools_to_anthropic(sess)` 的结果塞进 `messages.create(tools=...)`；模型回 `tool_use` block 时调 `run_mcp_tool`，把返回的 `tool_result` append 进 messages 再请求下一轮。（第 02 篇是 mini-agent 本体；MCP 接入就照本节这个 bridge 加。）

---

## 十、生态：现成的 MCP Server

awesome-mcp-servers 列表里已经有数千个，官方还起了 [MCP Registry](https://registry.modelcontextprotocol.io/)（找 server 的第一入口）。官方 servers 仓库现在只维护 7 个**参考实现**：Everything / Fetch / Filesystem / Git / Memory / Sequential Thinking / Time——**其余早先的参考 server 已整体归档**（npm 包带 deprecated 标记「Archived and unmaintained; no security guarantees」，源码移入 [servers-archived](https://github.com/modelcontextprotocol/servers-archived)，仓库已 archived）。常用：

| Server | 用途 | 状态（2026-12 npm/GitHub 核实） |
|---|---|---|
| `@modelcontextprotocol/server-filesystem` | 本地文件系统 | ✅ 现役（v2 SDK 重写，2.4.2） |
| `@modelcontextprotocol/server-github` | GitHub API | ⚠️ **已归档**（无人维护、无安全保证）→ 用社区/官方后继或 GitHub 官方 MCP |
| `@modelcontextprotocol/server-postgres` | Postgres 查询 | ⚠️ **已归档** → 自己写一个（本篇第十三节同构）或用数据库厂商的 server |
| `@modelcontextprotocol/server-slack` | Slack 消息 | ⚠️ **已归档** → 转由 Zencoder 维护（zencoderai/slack-mcp-server） |
| `@modelcontextprotocol/server-brave-search` | Brave 搜索 | ⚠️ **已归档** → 官方后继 `@brave/brave-search-mcp-server`（现役） |
| `@modelcontextprotocol/server-puppeteer` | 浏览器自动化 | ⚠️ **已归档** → 用 Playwright 官方 `@playwright/mcp` 或 browser-use 等 |
| `mcp-obsidian` | Obsidian Vault | ⚠️ npm 停在 1.0.0（2024-12，基于 SDK 0.5），需核实维护状态 → 建议照第十三节自建 |
| `@notionhq/notion-mcp-server` | Notion | ✅ 官方现役（2.6.1） |

> 教训：**「官方出的」≠「还在维护」**。给生产 Agent 选 server 先查 registry + 仓库 archived 标记，别直接 `npx -y` 归档包。

---

## 十一、写 MCP Server 最佳实践

1. **命名清晰**：`get_user` / `create_issue`，别用缩写。
2. **描述要好**：LLM 完全靠 description 决定是否调用。
3. **输入 schema 严格**：用 Pydantic / zod，别用 dict。
4. **错误用 isError**：出错时让结果带 `isError: true`，LLM 才会当失败处理。**v2 里最省事的写法是直接 `raise`**（`ToolError` = 业务失败，普通异常 = 意外崩溃），SDK 自动把 `isError` 置 true 并把消息填进 content；**手动 `return "ERROR: ..."` 是错的**——那只是普通文本，协议层 `isError=False`，模型会当成功结果读（实跑证实）。
5. **别返回上 G 的数据**：分页 / 截断。
6. **危险操作分两步**：先 `prepare`、再 `confirm`。
7. **资源用 URI**：`gh://issues/123` 比 string id 强。
8. **文档放仓库 README**：客户端的人要看怎么配。

---

## 十二、调试：MCP Inspector

```bash
mcp dev my_mcp.py
# 或者纯 inspector
npx @modelcontextprotocol/inspector python my_mcp.py
```

浏览器里能：
- 看到所有 tools / resources / prompts
- 手动调一次看输入输出
- 查看 JSON-RPC 报文

**写 MCP 必备调试器**。

---

## 十三、本周实战：Obsidian Vault MCP Server

目标：让 Claude Desktop 能读写你的笔记库。

### 设计

| 名称 | 类型 | 输入/URI | 描述 |
|---|---|---|---|
| `list_notes` | tool | folder?: str | 列所有 .md 路径 |
| `read_note` | tool | path | 读笔记内容 |
| `create_note` | tool | path, content | 新建笔记 |
| `append_note` | tool | path, content | 追加内容 |
| `search` | tool | query | 全文搜索（简易 grep） |
| `vault_config` | resource | `vault://config` | Vault 配置 |
| `daily_summary` | prompt | date | 日报模板 |

### 实现（核心片段）

```python
# obsidian_mcp.py
# 下面这段：v2 MCPServer 写法 + 路径越界校验（Checklist 最后一项靠它兑现）；装 pip install "mcp[cli]"
import os
from pathlib import Path
from mcp.server import MCPServer
from mcp.server.mcpserver.exceptions import ToolError

# macOS 示例 Path("/Users/me/Vault")；Windows 用 Path("C:/Users/me/Documents/Vault")（正斜杠即可）
VAULT = Path(os.environ.get("OBSIDIAN_VAULT", "C:/Users/me/Documents/Vault")).resolve()
mcp = MCPServer("obsidian-vault")

def safe_path(path: str) -> Path:
    """把用户传的相对路径钉死在 vault 内；越界 raise（SDK 会转成 isError=True 回给模型）"""
    p = (VAULT / path).resolve()   # 坑：必须 resolve() 先消掉 ../，否则 is_relative_to 判的是拼接前的形态
    if not p.is_relative_to(VAULT):
        raise ToolError(f"path escapes vault: {path}")
    return p

@mcp.tool()
def list_notes(folder: str = "") -> list[str]:
    """列出所有笔记路径"""
    base = safe_path(folder)
    return [str(p.relative_to(VAULT)) for p in base.rglob("*.md")]

@mcp.tool()
def read_note(path: str) -> str:
    """读笔记"""
    return safe_path(path).read_text()

@mcp.tool()
def create_note(path: str, content: str) -> str:
    """新建笔记（已存在会拒绝）"""
    p = safe_path(path)
    if p.exists():
        raise ToolError(f"{path} already exists")   # raise 而非 return "ERROR:..."：后者 isError=False，模型当成功读
    p.parent.mkdir(parents=True, exist_ok=True)
    p.write_text(content)
    return f"OK: created {path}"

@mcp.tool()
def append_note(path: str, content: str) -> str:
    """追加到笔记尾部"""
    p = safe_path(path)
    if not p.exists():
        raise ToolError(f"{path} not found")
    with p.open("a") as f:
        f.write("\n" + content)
    return f"OK: appended to {path}"

@mcp.tool()
def search(query: str) -> list[dict]:
    """简易全文搜索"""
    hits = []
    for p in VAULT.rglob("*.md"):
        text = p.read_text(errors="ignore")
        if query.lower() in text.lower():
            idx = text.lower().find(query.lower())
            hits.append({
                "path": str(p.relative_to(VAULT)),
                "snippet": text[max(0, idx - 40): idx + 80]
            })
    return hits[:20]

@mcp.resource("vault://config")   # 静态 URI 用字符串即可；带 {param} 的模板 URI v2 也支持参数化
def vault_config() -> str:
    return f"vault path: {VAULT}\nnotes count: {len(list(VAULT.rglob('*.md')))}"

@mcp.prompt()
def daily_summary(date: str) -> str:
    return f"请总结 {date} 这一天我新建/修改的笔记，并提炼 3 条 takeaway。"

if __name__ == "__main__":
    mcp.run()
```

> 越界校验已实跑验证：stdio 全流程下 `read_note("../outside.md")` 与绝对路径 `C:/Windows/win.ini` 均返回 `isError=True`（v2 的 MCPServer 还默认带 `reject_path_traversal` 资源安全层兜底，但自己写 safe_path 仍是必须——别把安全托付给默认值）。

### 接 Claude Desktop

```json
{
  "mcpServers": {
    "obsidian": {
      "command": "python",
      "args": ["/abs/path/to/obsidian_mcp.py"]
    }
  }
}
```

（Windows：`"command"` 用 venv 里 `python.exe` 的绝对路径或 `py`，`"args"` 里路径写 `C:/.../obsidian_mcp.py`；vault 路径通过 `"env": { "OBSIDIAN_VAULT": "D:/Notes" }` 传。）

重启 Claude Desktop，问："帮我列一下笔记库里 W 开头的文件"，Claude 会自动调 `list_notes` 然后筛选。

---

## 十四、✅ 本周 Checklist

- [ ] 能讲清 Tools / Resources / Prompts 区别
- [ ] 用 MCPServer（v2；v1 叫 FastMCP）写过最小 server
- [ ] mcp inspector 用过
- [ ] Claude Desktop 接过自定义 server
- [ ] Obsidian Vault MCP server 实战完成
- [ ] 自己 mini-agent 也能接 MCP（照第九节 3 的 mcp_bridge 适配）
- [ ] 能用 Inspector 看清一次 `tools/list` 与 `tools/call` 的报文
- [ ] 给工具描述写了「什么时候该用它」
- [ ] 给文件类工具加了路径越界校验（第十三节 `safe_path()`，并试过 `read_note("../outside.md")` 确实被拒）

---

## 十五、🐛 常见错误

| 错误现象 | 原因 | 解决 |
|---|---|---|
| Claude Desktop 里看不到自己的 server | `mcpServers` 路径写错或没重启客户端 | 配置用**绝对路径**，改完重启客户端；Desktop 侧看设置页/日志（macOS `~/Library/Logs/Claude/mcp*.log`，Windows `%APPDATA%\Claude\logs\`）。`claude mcp list` 是 **Claude Code CLI** 的命令，Desktop 里用不了 |
| `ModuleNotFoundError: No module named 'mcp.server.fastmcp'` | 装到了 mcp 2.x，v1 教程的 FastMCP 导入路径已删除 | 改 `from mcp.server import MCPServer`（v2 写法，见第七节），或 pin `pip install "mcp[cli]<2"` 继续跑旧代码 |
| Inspector 连不上 | server 一启动就崩 | 先手动 `python my_mcp.py` 看报错；stdio 传输时 stdout 只能写协议消息，日志一律走 stderr |
| 模型从来不调你的工具 | 工具名/描述太模糊 | description 写清「什么时候该用」，参数给 JSON Schema 并带 example |
| 工具返回了但模型看不到 | 返回值类型不是文本 | 返回字符串，或 `{"content":[{"type":"text","text":...}]}` |
| 工具报错但模型当成功读 | `return "ERROR: ..."` 只是普通文本，协议层 `isError=False` | 出错用 `raise ToolError(...)`（SDK 自动置 isError），别拼 ERROR 字符串返回 |
| 只能读不能写 | 只实现了 resources 没实现 tools | 三原语按需实现：tools（可执行）/ resources（只读）/ prompts（模板） |
| 能读写任意路径（安全洞） | 没有做路径校验 | 照第十三节 `safe_path()`：把 vault 根 resolve 后校验 `p.is_relative_to(root)`，越界直接 raise 拒绝 |
| 改了代码没生效 | server 进程还挂着旧的 | 每次改完重启 MCP 客户端里的 server 进程（stdio 模式不会热重载） |

---

## 十六、📚 参考与延伸阅读

- MCP 官方规范：<https://modelcontextprotocol.io>（当前最新稳定版 spec：**2026-07-28**；Streamable HTTP 自 2025-03-26 版引入，后续版本又加入 sampling / elicitation / completions / OAuth 2.1 / Registry，见 spec 版本目录）
- MCP Registry（找现成 server 的第一入口）：<https://registry.modelcontextprotocol.io/>
- Python SDK（v2 起主线类名 MCPServer）：<https://github.com/modelcontextprotocol/python-sdk>
- TypeScript SDK（v2 拆包 `@modelcontextprotocol/server` / `client`）：<https://github.com/modelcontextprotocol/typescript-sdk>
- 官方参考 server 合集（现役仅 7 个，其余在 servers-archived）：<https://github.com/modelcontextprotocol/servers>
- MCP Inspector（调试必备）：<https://github.com/modelcontextprotocol/inspector>
- 社区服务器合集：<https://github.com/punkpeye/awesome-mcp-servers>
- 本路线第 02 篇（mini-agent 本体——MCP 接入照本篇第九节 3 的 bridge 加）、第 06 篇（官方 SDK 内置 MCP 客户端）

下一周：**Claude Agent SDK + OpenAI Agents SDK**——官方抽象。
