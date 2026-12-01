---
title: WebSocket 与 SSE
type: weekly-tutorial
chapter: "05"
chapter_title: 后端 FastAPI + Node
order: 5
week: 4
duration: 1 周
prerequisites:
  - 第 02~03 篇
goals:
  - 理解长连接选型与实现
  - 用 FastAPI 写 WebSocket 聊天（房间/私聊/在线列表）+ Redis 跨进程
  - 写 SSE 流式 AI 回复接口
  - 跑通 y-websocket 协作后端（承接 04 章白板 Phase 2）
outputs:
  - 实时通知
prev: "[[03-认证授权]]"
next: "[[05-Node与Hono]]"
created: 2026-06-19
updated: 2026-11-28
---

# 第 04 篇 · WebSocket 与 SSE：让服务端"主动说话"

> 类比：HTTP 请求像"敲门递条子"——你问一句我答一句；WebSocket 像"装好对讲机"——挂着随时双向喊话；SSE 像"广播电台"——只有我说你听，但持续地说。

## 1. 为什么要长连接

短轮询：每秒发一个 HTTP，浪费 + 实时性差。
长轮询：服务端 hang 住直到有事。改善但仍每事一连。
**WebSocket**：一次握手永久全双工。
**SSE**：一次握手永久服务端→客户端单向流。

选型口诀：
- 双向、低延迟、二进制 → **WebSocket**（聊天、协作、游戏）
- 服务端单向推、走 HTTP/HTTPS、自动重连 → **SSE**（行情、AI 流式回复）
- 偶尔一次推送 → 短轮询足够

## 2. WebSocket 协议

握手是一次特殊的 HTTP 请求：

```
GET /ws HTTP/1.1
Host: api.example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
```

服务端回 101：

```
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

之后 TCP 连接不再说 HTTP，改说 WebSocket 帧（opcode + mask + payload）。

## 3. FastAPI WebSocket 基础

```python
# 下面这段：最小 WebSocket echo 服务——accept 握手，循环收发，直到客户端断开
from fastapi import FastAPI, WebSocket, WebSocketDisconnect

app = FastAPI()

@app.websocket("/ws/echo")
async def echo(ws: WebSocket):
    # accept 之前不能发消息；握手不通过的话这里应该 close 而不是硬接
    await ws.accept()
    try:
        while True:
            text = await ws.receive_text()
            await ws.send_text(f"echo: {text}")
    except WebSocketDisconnect:
        # 客户端断开是正常事件，不是错误，记一笔就行
        print("bye")
```

浏览器测：

```js
// 浏览器侧最简单的 WS 客户端：连上后发一条，收到的都打印到控制台
const ws = new WebSocket("ws://localhost:8000/ws/echo");
ws.onmessage = e => console.log(e.data);
ws.onopen = () => ws.send("hi");
```

也能 `receive_json()` / `send_json()`。

## 4. ConnectionManager：管理多客户端

```python
# 下面这段：ConnectionManager——按房间管理连接集合，支持加入、离开、广播
from collections import defaultdict
from fastapi import WebSocket

class ConnectionManager:
    def __init__(self):
        # 房间名 → 该房间所有连接；defaultdict 让没见过的房间自动建空集合
        self.rooms: dict[str, set[WebSocket]] = defaultdict(set)

    async def join(self, room: str, ws: WebSocket):
        # accept 放这里，保证"进了房间"的连接一定是握手成功的
        await ws.accept()
        self.rooms[room].add(ws)

    def leave(self, room: str, ws: WebSocket):
        # discard 不报错：连接可能已经被别处移出过，重复移除要安全
        self.rooms[room].discard(ws)
        # 房间空了就把 key 删掉，不然 rooms 会一直涨（内存泄漏）
        if not self.rooms[room]:
            del self.rooms[room]

    async def broadcast(self, room: str, message: dict, exclude: WebSocket | None = None):
        # 先收齐死连接再统一清理：直接边遍历边删会改坏正在迭代的集合
        dead = []
        for ws in self.rooms.get(room, set()):
            # exclude 用来避免把消息回发给发送者
            if ws is exclude: continue
            try:
                await ws.send_json(message)
            except Exception:
                # 某个连接写失败（已断开）不能中断整个广播
                dead.append(ws)
        for ws in dead:
            self.leave(room, ws)

manager = ConnectionManager()
```

## 5. 鉴权 + 房间聊天

WebSocket 没法用普通 `Authorization` 头（浏览器原生 API 不让设），常见做法：
- 拼到查询参数 `?token=`（注意日志泄漏）
- 用 Cookie（同源情况下浏览器会带）
- 连上后第一条消息发 token 鉴权

```python
# 下面这段：WS 鉴权 + 房间聊天——先验 token，再 join，然后循环广播消息
from fastapi import Query, status

async def ws_user(ws: WebSocket, token: str = Query(...)):
    # Query(...) 表示必填：没传 token 会在握手阶段就报错，而不是等到第一条消息
    try:
        uid = parse_token(token)
    except Exception:
        # 1008 = Policy Violation，表示"策略不允许"，比 1000（正常关闭）语义更清楚
        await ws.close(code=status.WS_1008_POLICY_VIOLATION)
        return None
    return uid

@app.websocket("/ws/rooms/{room}")
async def chat(ws: WebSocket, room: str, token: str = Query(...)):
    uid = await ws_user(ws, token)
    # 鉴权没过，已经 close 了，直接结束
    if uid is None: return
    await manager.join(room, ws)
    # 广播"某人进房"，让房间里其他人刷新在线列表
    await manager.broadcast(room, {"type": "join", "user": uid})
    try:
        while True:
            msg = await ws.receive_json()
            # 消息体里带上 from（服务端认定的身份），别信客户端自己带的用户字段
            await manager.broadcast(room, {"type": "msg", "from": uid, "text": msg["text"]})
    except WebSocketDisconnect:
        # 断开要手动 leave，否则 rooms 里会留下死连接
        manager.leave(room, ws)
        await manager.broadcast(room, {"type": "leave", "user": uid})
```

## 6. 心跳保活

中间网关（Nginx / Cloudflare）默认 60s 没流量就断。两端都做 ping/pong：

```python
# 服务端：定期发 ping
# 下面这段：应用层心跳——每 20 秒给连接发一个 ping 帧，发不出去就结束循环
import asyncio
async def ping_loop(ws: WebSocket):
    while True:
        # 20 秒要小于网关的 60 秒空闲超时，否则连接先被网关掐了
        await asyncio.sleep(20)
        try: await ws.send_json({"type": "ping"})
        # 写失败说明连接已经死了，别再空转
        except: break
```

客户端收到 `ping` 回 `pong`。WebSocket 协议层也有 ping/pong 帧，但 FastAPI 暴露起来略麻烦，应用层自己发更直观。

## 7. Redis Pub/Sub：多机分发

部署多副本时，房间里的连接散落在不同进程。用 Redis 做"广播总线"：

```bash
# 下面这段：装 Redis 的 Python 客户端——hiredis 是 C 加速版，延迟更低
uv add "redis[hiredis]"
```

```python
# 下面这段：用 Redis Pub/Sub 当广播总线——多进程都能收到同一条消息
import asyncio, json
from redis.asyncio import Redis

redis = Redis.from_url("redis://localhost:6379")

async def fan_out(room: str, message: dict):
    # 频道名带 room 前缀，订阅端用 room:* 通配符一把收
    await redis.publish(f"room:{room}", json.dumps(message))

async def subscribe_loop():
    pubsub = redis.pubsub()
    # psubscribe 支持通配符，一次订阅所有房间
    await pubsub.psubscribe("room:*")
    async for msg in pubsub.listen():
        # listen() 会混入 subscribe/unsubscribe 这类控制消息，只处理 pmessage
        if msg["type"] != "pmessage": continue
        room = msg["channel"].decode().split(":", 1)[1]
        data = json.loads(msg["data"])
        # 给本进程内该房间的连接全推一份
        await manager.broadcast(room, data)
```

发消息走 `fan_out`，启动时 `asyncio.create_task(subscribe_loop())`。每个进程自己只管本地连接，跨进程靠 Redis。

## 7.5 私聊与在线用户列表（项目 B 的两块拼图）

§4 的 ConnectionManager 只有 `room → set[ws]`，能广播但**没法定向发给某个人**——私聊、
@提醒、"TA 正在输入"都缺一张反向索引表。补上：

```python
# 下面这段：ChatManager——在房间表之外补一张"用户 → 连接"反查表，支持定向推送
class ChatManager:
    def __init__(self):
        self.rooms: dict[str, set[WebSocket]] = defaultdict(set)
        self.user_sockets: dict[int, set[WebSocket]] = defaultdict(set)  # uid → 连接（一人多端）

    async def join(self, room: str, ws: WebSocket, uid: int):
        await ws.accept()
        self.rooms[room].add(ws)
        # 同一 uid 可以有多个连接（手机 + 电脑），所以用 set 不用单值
        self.user_sockets[uid].add(ws)

    def leave(self, room: str, ws: WebSocket, uid: int):
        self.rooms[room].discard(ws)
        self.user_sockets[uid].discard(ws)
        # 两张表都空了才删 key，防止内存里攒一堆空集合
        if not self.user_sockets[uid]:
            del self.user_sockets[uid]

    async def send_to_user(self, uid: int, message: dict):
        # 先转成 list 副本：发送过程中可能要改字典，边遍历边改会 RuntimeError
        for ws in list(self.user_sockets.get(uid, ())):
            try:
                await ws.send_json(message)
            except Exception:
                # 某个端连不上就单独摘掉，别影响这个用户的其他端
                self.user_sockets[uid].discard(ws)

manager = ChatManager()
```

**私聊 = 两人专属房间**。约定房间名 `dm:{min_id}:{max_id}`（排序保证同一对人只有一个房间），
建房时校验成员恰好两人；或者干脆用 `send_to_user` 定向推 + 双方各自落库，更简单。

**在线列表（presence）用 Redis，不用内存**——多进程下内存表只看得见本进程的连接：

```python
import time   # 上面 §7 的 redis 段没引，这里补上

# 下面这段：在线状态用 Redis 有序集合做——分数存心跳时间，超时的就是掉线的
async def presence_heartbeat(uid: int):
    while True:
        # zadd 的分数是心跳时间戳，同一 uid 重复写会覆盖旧分数
        await redis.zadd("presence", {str(uid): time.time()})
        await asyncio.sleep(20)

async def online_users() -> list[int]:
    cutoff = time.time() - 60          # 60 秒没心跳视为掉线
    # 先把过期成员批量删掉，再取剩下的——这就是在线的定义
    await redis.zremrangebyscore("presence", 0, cutoff)
    return [int(u) for u in await redis.zrange("presence", 0, -1)]
```

连接建立时 `asyncio.create_task(presence_heartbeat(uid))`，断开时 `zrem`；
上下线变化 broadcast 一个 `{"type": "presence", "online": [...]}` 事件即可。
已读未读是纯数据层：消息表加 `seq`，用户-会话表记 `last_read_seq`，未读数 = `count(seq > last_read_seq)`——建表查询留给你（W10 任务书）。

## 8. SSE：服务端单向流

SSE = HTTP 响应永远不结束，每条事件一行 `data: ...\n\n`。浏览器原生 `EventSource` 自动重连。

```python
# 下面这段：SSE 端点——生成器不断 yield 事件，StreamingResponse 把它们当 chunk 推给浏览器
import time
from fastapi import APIRouter, HTTPException
from fastapi.responses import StreamingResponse
import asyncio, json

router = APIRouter()   # §3 用 app.websocket 演示，本章实战统一挂 router（main.py include_router）

@router.get("/sse/clock")
async def clock():
    async def gen():
        while True:
            # 事件格式固定：data: <内容>\n\n（两个换行是必须的，浏览器靠它切分事件）
            yield f"data: {json.dumps({'now': time.time()})}\n\n"
            await asyncio.sleep(1)
    return StreamingResponse(
        gen(),
        # media_type 决定浏览器用 EventSource 而不是当普通 JSON 下载
        media_type="text/event-stream",
        # no-cache 防止代理缓存住流；X-Accel-Buffering 是给 Nginx 看的
        headers={"Cache-Control": "no-cache", "X-Accel-Buffering": "no"},
    )   # X-Accel-Buffering: no —— Nginx 默认缓冲响应体，不加这个头 SSE 会"攒一批再吐"
```

事件可命名 + id：

```
event: token
id: 42
data: {"text": "hello"}

```

客户端：

```js
// 浏览器侧用 EventSource 接 SSE：自动重连是它自带的，不用自己写重试
const es = new EventSource("/sse/clock");
es.onmessage = e => console.log(JSON.parse(e.data));
// 有名事件（event: token）要用 addEventListener 单独监听，onmessage 收不到
es.addEventListener("token", e => render(JSON.parse(e.data)));
```

## 9. 实战：AI 流式回复（SSE）

调 Anthropic / OpenAI 的流式接口，把 token 转推到前端。下面用 Anthropic SDK 演示：

```bash
# 下面这段：装 Anthropic 官方 SDK（异步版 AsyncAnthropic 在同一个包里）
uv add anthropic
```

```python
# 下面这段：把 Anthropic 的流式输出转成 SSE 事件推给前端——token 一个一个转发
from pydantic import BaseModel
from anthropic import AsyncAnthropic

class ChatIn(BaseModel):
    prompt: str

client = AsyncAnthropic()  # 读 ANTHROPIC_API_KEY

@router.post("/chat/stream")
async def chat_stream(body: ChatIn):
    async def gen():
        # async with 保证连接最终被关掉（客户端中途断开也不会泄漏）
        async with client.messages.stream(
            model="claude-sonnet-5-5",
            max_tokens=1024,
            # 上限，防止一次生成太长把连接占住
            messages=[{"role": "user", "content": body.prompt}],
        ) as stream:
            async for text in stream.text_stream:
                # 带 event 名，前端才能区分"正文 token"和"结束信号"
                yield f"event: token\ndata: {json.dumps({'text': text})}\n\n"
            # 流结束后补一条 done，把 token 用量带回去（做计费/限流要用）
            final = await stream.get_final_message()
            yield f"event: done\ndata: {json.dumps({'usage': final.usage.model_dump()})}\n\n"
    return StreamingResponse(gen(), media_type="text/event-stream")
```

前端用 `EventSource` 或 fetch + ReadableStream（POST 用后者）。

## 10. WebSocket vs SSE vs Long Polling

| 场景 | 选 | 理由 |
|---|---|---|
| 双向高频（聊天 / 游戏） | WebSocket | 全双工 |
| 服务端推为主（行情 / AI 流式） | SSE | 简单 + 自动重连 + HTTP 友好 |
| 偶尔有事（评论数刷新） | 短轮询 | 实现成本最低 |
| 浏览器不支持 WS（极少） | Long Polling | fallback |

SSE 优势常被低估：能复用 HTTP 中间件、CDN、鉴权；HTTP/2 下还能多路复用；Cloudflare / Nginx 默认放行。

## 11. 文件上传 + 静态文件

```python
# 下面这段：文件上传——校验大小、净化文件名、分块写入磁盘
from pathlib import Path
from uuid import uuid4
from fastapi import UploadFile, File

UPLOAD_DIR = Path("./uploads").resolve()

@router.post("/upload")
async def upload(file: UploadFile = File(...)):
    # 先看大小挡掉超大文件：别等写完磁盘才发现超限
    if file.size and file.size > 10 * 1024 * 1024:
        raise HTTPException(413, "too large")
    # ⚠️ filename 是用户输入：Path(...).name 剥掉目录成分，防 "../../etc/passwd" 路径穿越
    safe_name = Path(file.filename or "file").name
    # 加随机前缀：同名文件会互相覆盖，uuid 前缀保证唯一
    dest = UPLOAD_DIR / f"{uuid4().hex}-{safe_name}"
    dest.parent.mkdir(parents=True, exist_ok=True)
    with dest.open("wb") as f:
        # 1MB 一块读，内存占用可控；别一次性 read() 整个文件
        while chunk := await file.read(1024 * 1024):
            f.write(chunk)
    # 只返回相对路径，别把服务器绝对路径暴露出去
    return {"path": str(dest.relative_to(UPLOAD_DIR)), "size": file.size}
```

静态目录：

```python
# 下面这段：把静态目录挂到 /static 上，目录里的文件直接可访问
from fastapi.staticfiles import StaticFiles
# directory 指向磁盘目录；目录不存在会在启动时报错，先 mkdir 也行
app.mount("/static", StaticFiles(directory="static"), name="static")
```

大文件分片：前端切块（5MB / 块）+ 各自带 `chunk_index / total / upload_id`，全收到后合并。或直接走 S3 兼容的 Multipart Upload（`CreateMultipartUpload` → 逐块 presigned PUT → `CompleteMultipartUpload`）让客户端直传，后端只签 URL——MinIO / R2 / OSS 都是这套 API。

## 11.5 承接 04 章：y-websocket 协作后端

> 📌 **还债点**：[[全栈学习路线/04-前端框架-React/00-React总纲|04 章总纲]]的白板项目 Phase 2 写了
> 「多人实时同步（Yjs + y-websocket）」，并注明**依赖本章后端**。这一节就是那笔账——
> 好消息是：**官方 y-websocket server 开箱即用，你本章学的 WS / Redis 知识足够把它跑起来并讲明白**。

Yjs 是 CRDT 库：客户端各持一份文档状态，本地改完自动合并，**不需要中心服务器裁决冲突**。
服务器只做两件事：转发更新（update）、按需存快照（snapshot）。

```bash
# 下面这段：建 y-websocket 服务端目录并装依赖
mkdir yjs-server && cd yjs-server
npm i y y-websocket            # 稳定线：Yjs v13 + y-websocket
npm i @y/websocket-server      # 服务端（从 y-websocket 拆出来的可 fork 后端）
```

```bash
# 一行起内存版 server（默认 1234 端口；README 实测口径 2026-11）
# HOST=0.0.0.0 是监听所有网卡（容器里必须），PORT 改端口；两个都是环境变量，前缀写法
HOST=0.0.0.0 PORT=1234 npx y-websocket
```

持久化：旧版 `y-websocket@1.5` 的 demo server 用 `PERSIST=1` / `PERSIST_TO_REDIS` 环境变量；
服务端拆到 `@y/websocket-server` 后改成**编程式钩子**：

```js
// server.mjs —— 给 server 挂持久化钩子
// 下面这段：用 setPersistence 把文档快照存起来——存内存只是教学版，生产换 Redis/PG
import * as Y from "yjs";
import { setPersistence } from "@y/websocket-server/utils";

const store = new Map();   // 教学用内存版；真实场景换 SQLite/Redis/PG
setPersistence({
  // fetch：客户端连上时调用，把已存的更新灌进这个 ydoc
  fetch: async (docName, ydoc) => {
    const saved = store.get(docName);
    if (saved) ydoc.applyUpdate(saved);
  },
  // storeUpdate：文档有变更时调用，把最新状态存下来
  storeUpdate: async (docName, update) => {
    const ydoc = store.get(docName) ?? new Y.Doc();
    ydoc.applyUpdate(update);
    // encodeStateAsUpdate 导出整个文档的当前状态（不是增量），可以直接持久化
    store.set(docName, Buffer.from(ydoc.encodeStateAsUpdate()));
  },
});
```

生产要持久化 + 鉴权 + 水平扩展，官方推荐直接用 **Hocuspocus**（`@hocuspocus/server`，
带 SQLite/Redis 适配器）或 **YHub**——别自己造。

前端（04 章白板 Phase 1 的画布状态）接入：

```js
// 下面这段：前端把 04 章白板的画布状态接进 Yjs 文档
import * as Y from "yjs";
import { WebsocketProvider } from "y-websocket";

const ydoc = new Y.Doc();
// 第三个参数是房间名——同一房间名的人共享同一份文档
const provider = new WebsocketProvider("ws://localhost:1234", "whiteboard-room-1", ydoc);

// 把笔画存进 Y.Array —— 每个 push 自动同步给房间内所有人
const strokes = ydoc.getArray("strokes");
strokes.observe(event => redraw(event));   // 远端改动 → 重绘画布

function addStroke(points) {
  strokes.push([points]);                   // 本地写，无需自己发 WS 消息
}
```

要理解的四件事（都能用本章知识解释）：

1. **协议不同**：y-websocket 在 WS 帧上跑 Yjs 自己的二进制 sync/awareness 协议——这就是 §1 说的"双向 + 二进制 → WebSocket"的实例，JSON 房间广播那套（§5）做不了 CRDT 同步
2. **awareness**：多人光标/选区是 ephemeral 状态，走 awareness 通道，不进文档历史
3. **持久化**：上面 `setPersistence` 钩子（或旧版 `PERSIST=1` 落 leveldb）；跨进程分发靠服务端的 PubSub 适配器（§7 的 Redis 思路，Hocuspocus 已实现）
4. **鉴权**：`y-websocket` 支持自定义 `params`（如 `?token=`），或自己包一层 `WebSocketServer` 在 connection 里验 JWT（§5 的做法）

**别手写 CRDT**——那是 08 章读源码的级别。本章验收：两个浏览器开同一房间，A 画一笔 B 立刻看到、
刷新后还在（持久化生效）、断网重连后状态自动对齐。跑通了，04 章白板 Phase 2 的前端也就有了后端。

## 实战：实时聊天 + AI 流式问答

最少两端点：
1. `WS /ws/rooms/{room}?token=` — 房间聊天，跨进程靠 Redis Pub/Sub
2. `POST /chat/stream` — SSE 流式 AI 回复

bonus：
- WS 收到的消息持久化：先用第 02 篇的 SQLite + SQLModel 建消息表（PostgreSQL 到第 07 篇 TestContainers 才真正碰到，原理 06 章细讲）
- 上线时拉最近 50 条历史
- "正在输入..." 提示（broadcast typing 事件，走 §5 的房间广播）

跑两个 uvicorn 进程（端口 8000 / 8001），前端连 8000，后端用 Redis 转发，两边都收到——这才叫"过了横向扩展这一关"。

## ✅ 本周 Checklist

- [ ] 看懂 WebSocket 握手报文
- [ ] FastAPI 写 echo / 房间聊天
- [ ] ConnectionManager 处理掉队连接
- [ ] 私聊：uid→连接反查表 + 两人房间建模
- [ ] 在线列表：Redis presence 心跳 + 掉线剔除
- [ ] WebSocket 鉴权（query / first message 任选）
- [ ] 心跳保活逻辑两端都有
- [ ] 跨两个进程跑 Redis Pub/Sub 广播
- [ ] SSE clock 端点正常自动重连（带 X-Accel-Buffering 头）
- [ ] AI 流式接口跑通，前端 token 一字一字出
- [ ] y-websocket server 跑起来，两浏览器同房间协作同步（04 章白板 Phase 2 验收）
- [ ] 三种长连接选型能口述

下周：去 Node 那边走一遭，看看同样的事 Hono 怎么做。
