---
title: Node 与 Hono
type: weekly-tutorial
chapter: "05"
chapter_title: 后端 FastAPI + Node
order: 6
week: 5
duration: 1 周
prerequisites:
  - JS / TS 基础
  - 第 02 篇
goals:
  - 理解 Node 事件循环与 libuv，知道 cluster 多进程与 worker_threads 的分工
  - 熟悉 Express / Fastify / Hono / Elysia 现代生态
  - 用 Hono + Drizzle 实现一份与 FastAPI 等价的 API（app.route 模块化 + vitest 测试）
outputs:
  - 同款 API
prev: "[[04-WebSocket与SSE]]"
next: "[[06-限流缓存日志]]"
created: 2026-06-19
updated: 2026-11-29
---

# 第 05 篇 · Node 与 Hono：另一种"母语"，同一种工艺

> 类比：FastAPI 是"普通话"，Node/TS 是"广东话"——都讲后端这件事，词不同，文法相通。会两种就能听懂大半个行业。

## 1. Node.js 是什么

- V8（Chrome 的 JS 引擎）+ libuv（异步 IO 库）+ 标准库
- **单线程执行 JS**，但 IO 由 libuv 线程池处理
- 事件循环六大阶段：timers → pending callbacks → idle/prepare → **poll** → check（setImmediate）→ close callbacks
- 微任务（`process.nextTick` 优先于 Promise）在**每个回调执行完**就清空——不只是"阶段之间"（Node ≥11 的行为；旧文档写"阶段之间"是过时口径）

与浏览器事件循环差异：浏览器只有宏/微任务两层；Node 多了几个内部阶段，所以 `setTimeout(0)` 与 `setImmediate` 顺序在不同阶段会变。

## 2. 三大基础模块

```js
// 下面这段：Node 三大基础模块——fs 读写文件、Buffer 处理二进制、Stream 流式过数据、EventEmitter 做事件通知
// fs：常规读写（ promise 版）
import { readFile, writeFile } from "node:fs/promises";
const text = await readFile("config.json", "utf8");
await writeFile("out.txt", "hello");

// Buffer：处理二进制
const buf = Buffer.from("hello", "utf8");  // <Buffer 68 65 6c 6c 6f>

// Stream：流式处理大数据
import { createReadStream, createWriteStream } from "node:fs";
import { pipeline } from "node:stream/promises";
import { createGzip } from "node:zlib";

// pipeline 把各流串起来并统一处理错误：中途出错会销毁所有流，不会漏写半截文件
await pipeline(createReadStream("big.log"), createGzip(), createWriteStream("big.log.gz"));

// EventEmitter：观察者模式
import { EventEmitter } from "node:events";
const bus = new EventEmitter();
bus.on("login", user => console.log("welcome", user));
bus.emit("login", { id: 1 });
```

Stream 四种：Readable / Writable / Duplex（双工，如 Socket）/ Transform（边读边变）。

## 2.5 cluster：单线程怎么吃满多核

Node 执行 JS 是单线程的，8 核机器上跑一个 node 进程只用一个核。两条路：**多进程（cluster）**
或 **worker_threads（共享内存场景）**。Web 服务用前者——§3 之后你部署的每个 Hono 服务都靠它：

```js
// 下面这段：cluster 多进程模型——主进程按 CPU 核数 fork worker，worker 挂掉自动补
// cluster.js
import cluster from "node:cluster";
import os from "node:os";
import process from "node:process";

if (cluster.isPrimary) {
  // 按核数定 worker 数量，超过核数只会互相抢 CPU
  const n = os.cpus().length;
  for (let i = 0; i < n; i++) cluster.fork();       // 每个核一个 worker
  cluster.on("exit", w => cluster.fork());          // 挂了自动补
} else {
  // 每个 worker 里起你的 HTTP 服务；同一端口由 OS 在进程间分发连接
  import("./server.js");
}
```

要点：worker 之间**不共享内存**，所以上一章 WebSocket 的内存 ConnectionManager 在多进程下各管各的——这正是第 04 篇 Redis Pub/Sub 存在的理由（两条知识在这里咬合）。生产上更常见的做法是让 **Nginx / Caddy / Fly 多 machine** 去分发，或者用 PM2 的 cluster 模式，
`node:cluster` 至少要知道原理。CPU 密集任务（图像、加解密）才用 `worker_threads`。

## 3. 现代 Node 项目脚手架

2026 主流：**pnpm + tsx + TypeScript**。

```bash
# 下面这段：初始化一个 TypeScript + tsx 的 Node 项目骨架
mkdir conduit && cd conduit
pnpm init
# -D = devDependencies，运行期不装进生产依赖
pnpm add -D typescript tsx @types/node
pnpm tsc --init  # 调到 "module": "ESNext", "moduleResolution": "Bundler"
```

`package.json`：

```json
{
  "type": "module",
  "scripts": {
    "dev": "tsx watch src/index.ts",
    "start": "node --import tsx src/index.ts"
  }
}
```

`tsx` 替代 `ts-node`：更快、零配置、原生 ESM。

## 4. 框架对比

| 框架        | 风格                | 性能  | 生态   | 推荐度            |
| --------- | ----------------- | --- | ---- | -------------- |
| Express 5 | 老牌、回调             | 中   | 海量插件 | 维护老项目用         |
| Fastify   | schema 驱动 + 插件    | 高   | 完整   | 企业级首选          |
| **Hono**  | 类 Web Standards、轻 | 极高  | 增长快  | **2026 新项目首选** |
| Elysia    | Bun 原生、类型炫技       | 极高  | 还在长  | Bun 项目用        |
| NestJS    | 企业级 IoC           | 中   | 完整   | 大团队、Java 风格    |

Hono 优势：
- API 像 Express 一样直观
- TS 类型推导一流（端点类型导出后前端可直接复用）
- 一份代码可跑 Node / Bun / Deno / Cloudflare Workers / AWS Lambda
- Bundle 极小（核心 ~12KB）

## 5. Hono 入门

```bash
# 下面这段：装 Hono 及 Node 适配器
pnpm add hono @hono/node-server
pnpm add -D @types/node
```

`src/index.ts`：

```ts
// 下面这段：Hono 最小可跑骨架——中间件、路径参数、JSON 响应、Node 适配器启动
import { Hono } from "hono";
import { serve } from "@hono/node-server";
import { logger } from "hono/logger";
import { cors } from "hono/cors";

const app = new Hono();
// 中间件在路由之前注册，先 logger 再 cors，顺序决定执行顺序
app.use(logger(), cors());

app.get("/", c => c.json({ hello: "world" }));

app.get("/users/:id", c => {
  const id = c.req.param("id");          // 类型自动是 string
  return c.json({ id, name: "Alice" });
});

app.post("/articles", async c => {
  const body = await c.req.json<{ title: string; body: string }>();
  return c.json({ id: 1, ...body }, 201);
});

serve({ fetch: app.fetch, port: 8000 }, info => {
  console.log(`http://localhost:${info.port}`);
});
```

跑：`pnpm dev`。

## 6. 类型化路由 + 校验

用 Zod + `@hono/zod-validator` 拿到端到端类型：

```bash
pnpm add zod @hono/zod-validator
```

```ts
// 下面这段：用 Zod 定义请求体 schema，校验通过后把强类型数据交给处理函数
import { zValidator } from "@hono/zod-validator";
import { z } from "zod";

const ArticleIn = z.object({
  // min(1) 同时挡住空串："" 能过 max 但过不了 min
  title: z.string().min(1).max(120),
  body: z.string(),
  // 缺省给个空数组，省得下游到处判空
  tags: z.array(z.string()).default([]),
});

const route = app.post(
  "/articles",
  zValidator("json", ArticleIn),
  c => {
    const data = c.req.valid("json");    // 类型 = z.infer<typeof ArticleIn>
    return c.json({ id: 1, ...data }, 201);
  }
);

// 导出端点类型，前端 npm 包共享
// ⚠️ 实际项目导出的是组装后的根 app（typeof app），不是单个 route——见 §8.5
export type AppType = typeof app;
```

前端：

```ts
// 下面这段：前端用 hc<AppType> 做类型化 RPC——端点类型直接从后端 import，不用生成 OpenAPI
import { hc } from "hono/client";
import type { AppType } from "../server/src/index";

const client = hc<AppType>("http://localhost:8000");
const res = await client.articles.$post({ json: { title: "Hi", body: "..." } });
```

完全类型化的 RPC，无需 OpenAPI 生成。FastAPI 对应能力要靠 `openapi-typescript-codegen` 后处理，Hono 直接共享 TS 类型，更轻。

## 7. JWT / 中间件 / 错误处理

```ts
// 下面这段：JWT 登录签发 + 中间件鉴权 + 全局错误处理
import { jwt, sign } from "hono/jwt";

// 密钥从环境变量读，别写死进代码；`!` 是告诉 TS "我保证它有值"，实际漏配会在运行时炸
const SECRET = process.env.JWT_SECRET!;

app.post("/auth/login", async c => {
  const { email, password } = await c.req.json();
  const user = await authenticate(email, password);
  if (!user) return c.json({ error: "bad creds" }, 401);
  // exp 用秒级时间戳：加 1800 = 30 分钟后过期，密码类令牌别给太长
  const token = await sign({ sub: user.id, exp: Math.floor(Date.now()/1000) + 1800 }, SECRET);
  return c.json({ access_token: token });
});

const protect = jwt({ secret: SECRET });

// 只给 /me 这棵子树挂鉴权，其余路由不受影响
app.use("/me", protect);
app.get("/me", c => {
  // 校验通过后 payload 才会被塞进 context
  const payload = c.get("jwtPayload");
  return c.json({ id: payload.sub });
});

app.onError((err, c) => {
  console.error(err);
  return c.json({ error: { message: err.message } }, 500);
});
```

> 这里 `access_token` 顶层形状是通用示例；做 Conduit 时按规范返 `{"user": {"token": ...}}`，
> 错误体也换成 `{"errors": {...}}`——见 §8.5 的对齐写法。

## 8. Drizzle ORM

类型友好的 SQL builder + migration，比 Prisma 轻、比裸 SQL 安全。

```bash
# 下面这段：装 Drizzle ORM 与迁移工具
pnpm add drizzle-orm postgres
pnpm add -D drizzle-kit
```

`db/schema.ts`（注意关注 / 点赞是**多对多**，要中间表）：

```ts
// 下面这段：Drizzle schema 定义——两张一对多表 + 一张多对多中间表
import { pgTable, serial, text, timestamp, integer, boolean, primaryKey } from "drizzle-orm/pg-core";

export const users = pgTable("users", {
  id: serial("id").primaryKey(),
  // unique 建唯一索引，登录查重靠它
  email: text("email").notNull().unique(),
  // 只存哈希，别存明文
  passwordHash: text("password_hash").notNull(),
  createdAt: timestamp("created_at").defaultNow().notNull(),
});

export const articles = pgTable("articles", {
  id: serial("id").primaryKey(),
  title: text("title").notNull(),
  body: text("body").notNull(),
  // 默认草稿状态，发出去才置 true
  published: boolean("published").notNull().default(false),
  // 外键指向 users.id
  authorId: integer("author_id").references(() => users.id).notNull(),
  createdAt: timestamp("created_at").defaultNow().notNull(),
});

// 多对多：谁关注了谁 / 谁赞了哪篇 —— Conduit 的 follows & favorites 都是这形状
export const follows = pgTable("follows", {
  followerId: integer("follower_id").references(() => users.id).notNull(),
  followeeId: integer("followee_id").references(() => users.id).notNull(),
  // 复合主键防重复关注
}, (t) => [primaryKey({ columns: [t.followerId, t.followeeId] })]);
```

`db/client.ts`：

```ts
// 下面这段：把 postgres 客户端包成 drizzle 实例，schema 传进去才有关系查询能力
import { drizzle } from "drizzle-orm/postgres-js";
import postgres from "postgres";
import * as schema from "./schema";          // ← 别漏，传进 drizzle() 才有关系查询能力

// postgres.js 客户端自带连接池
const sql = postgres(process.env.DATABASE_URL!);
export const db = drizzle(sql, { schema });
```

`drizzle.config.ts`（没有它 drizzle-kit 不知道扫哪）：

```ts
// 下面这段：drizzle-kit 的配置——告诉它扫哪个 schema、迁移文件放哪、连哪个库
import { defineConfig } from "drizzle-kit";

export default defineConfig({
  schema: "./db/schema.ts",
  // 生成的 SQL 迁移文件放这
  out: "./drizzle",
  dialect: "postgresql",
  dbCredentials: { url: process.env.DATABASE_URL! },
});
```

查询（五种基本动作）：

```ts
// 下面这段：Drizzle 五种基本查询——查列表、查单条、多条件、插入、更新、删除
import { eq, desc, and } from "drizzle-orm";

const list = await db.select().from(articles).orderBy(desc(articles.createdAt)).limit(20);
const one  = await db.select().from(articles).where(eq(articles.id, 42));
const mine = await db.select().from(articles).where(
  and(eq(articles.authorId, uid), eq(articles.published, true)));   // 多条件
// returning 把插入后的行拿回来
const inserted = await db.insert(articles).values({ title, body, authorId }).returning();
// 忘了 where 就是全表改
await db.update(articles).set({ title: "new" }).where(eq(articles.id, 42));
await db.delete(articles).where(eq(articles.id, 42));
```

迁移：`pnpm drizzle-kit generate` → `pnpm drizzle-kit migrate`。

## 8.5 模块化：app.route() 拆出 Conduit 的形状

§5~§8 的示例都挂在扁平 `app` 上——demo 可以，RealWorld 十几个端点必须拆。
Hono 的模块化和 Express Router 同思路，且**类型可合并**：

```ts
// 下面这段：用 app.route() 把端点拆成模块，再用 typeof app 导出合并后的类型
// routes/auth.ts
import { Hono } from "hono";
export const auth = new Hono()
  .post("/login", async c => c.json({ user: { token: await makeJwt(c) } }))
  .post("/register", async c => c.json({ user: {} }, 201));

// routes/articles.ts
import { Hono } from "hono";
export const articles = new Hono()
  .get("/", c => c.json({ articles: await listArticles() }))
  .get("/slug/:slug", c => c.json({ article: await bySlug(c.req.param("slug")) }))
  .use("/:slug", authGuard)                      // 子树挂守卫
  // 204 不能带 body
  .delete("/:slug", c => c.body(null, 204));

// index.ts —— 组装 + 导出合并后的类型给前端 hc
import { Hono } from "hono";
import { auth } from "./routes/auth";
import { articles } from "./routes/articles";

export const app = new Hono()
  .route("/api/users", auth)
  .route("/api/articles", articles);

export type AppType = typeof app;   // 前端 hc<AppType> 能看到全部端点
```

> ⚠️ 前端 RPC 类型要拿 **`typeof app`（组装后的根）**，不是单个 route——只导出
> `typeof route` 前端只能看到一个模块的端点。

**错误响应对齐 Conduit 规范**：RealWorld 要求 `{"errors": {"body": ["can't be blank"]}}` +
422/401/403/404，和 FastAPI 默认的 `{"detail": [...]}` 形状不同。在 `onError` 里统一转换，
否则官方 Hurl 测试集过不了（第 07 篇辨析框有对照表）：

```ts
// 下面这段：全局错误处理统一转成 Conduit 规范的 {"errors": {"body": [...]}} 形状
app.onError((err, c) => {
  if (err instanceof ZodError)
    // 校验失败回 422，把每条 issue 的 message 摊成数组
    return c.json({ errors: { body: err.issues.map(i => i.message) } }, 422);
  console.error(err);
  return c.json({ errors: { body: ["internal error"] } }, 500);
});
```

密码哈希（§实战要求 bcryptjs）：

```ts
// 下面这段：bcryptjs 密码哈希——加盐哈希 + 比对
import bcrypt from "bcryptjs";
// 10 是 cost，越大越慢越安全
const hash = await bcrypt.hash(password, 10);
// 比对别自己写相等判断，salt 每次都不同
const ok = await bcrypt.compare(password, hash);
```

## 8.8 Hono 测试：vitest + app.request()（不用起服务器）

Hono 的 `app` 本身就是 fetch handler，测试**无需 listen 端口**，直接喂 Request——
这是第 07 篇 pytest 那套的 TS 对应物（章验收要求 Hono 版也能工作，测试是它的一部分）：

```bash
# 下面这段：装 vitest 测试框架
pnpm add -D vitest
```

```ts
// 下面这段：vitest 直接调 app.request() 测 Hono，不用起端口监听
// tests/conduit.test.ts
import { describe, expect, it } from "vitest";
import { app } from "../index";

describe("conduit shape", () => {
  it("login returns user.token（注意是规范形状，不是顶层 access_token）", async () => {
    // request() 直接构造一个 Request 交给 app.fetch，参数跟 fetch 一样
    const res = await app.request("/api/users/login", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ user: { email: "a@b.c", password: "Passw0rd!" } }),
    });
    expect(res.status).toBe(200);
    const data = await res.json();
    expect(typeof data.user.token).toBe("string");
  });

  it("delete 返回 204 空 body", async () => {
    const res = await app.request("/api/articles/foo", {
      method: "DELETE",
      headers: { Authorization: "Bearer <token>" },
    });
    expect(res.status).toBe(204);
    expect(await res.text()).toBe("");
  });
});
```

跑：`pnpm exec vitest run`（文件要命名 `*.test.ts`，vitest 默认只收 `.test/.spec`）。
带 DB 的用例把 `DATABASE_URL` 指到 Docker 里的 Postgres，每个测试文件 `beforeAll` 建表
`drizzle-kit push` 即可——对应第 07 篇 TestContainers 的轻量版。

## 9. WebSocket / SSE in Hono
Node adapter 下 WebSocket：

```ts
// 下面这段：在 Node adapter 里挂 WebSocket——先 createNodeWebSocket，再 injectWebSocket 到 server
import { createNodeWebSocket } from "@hono/node-ws";

const { injectWebSocket, upgradeWebSocket } = createNodeWebSocket({ app });

app.get(
  "/ws/echo",
  upgradeWebSocket(c => ({
    onMessage(evt, ws) { ws.send(`echo: ${evt.data}`); },
    onClose() { console.log("bye"); },
  }))
);

const server = serve({ fetch: app.fetch, port: 8000 });
// 少了这行，/ws 路由就只是普通 HTTP，不会升级连接
injectWebSocket(server);
```

SSE 用 `streamSSE`：

```ts
// 下面这段：用 streamSSE 做服务端推送，每秒推一个 tick
import { streamSSE } from "hono/streaming";

app.get("/sse/clock", c =>
  streamSSE(c, async stream => {
    let i = 0;
    while (true) {
      await stream.writeSSE({ event: "tick", data: String(i++) });
      // 必须让出事件循环，不然这个死循环会把整个进程占死
      await stream.sleep(1000);
    }
  })
);
```

## 10. Edge runtime（Cloudflare Workers）

Hono 同一份代码可部署到 CF Workers——免费、全球节点、冷启动 0ms。注意：CF Workers 没 Node API（没 `fs`），数据库走 D1 / Hyperdrive / Neon serverless driver。

```bash
# 下面这段：装 wrangler 并把同一份 Hono 代码部署到 Cloudflare Workers
pnpm add -D wrangler
pnpm wrangler init          # 生成 wrangler.toml，main 指向 src/index.ts
pnpm wrangler deploy        # 入口以 wrangler.toml 的 main 为准
```

适合 API gateway / 鉴权 / SSR 边缘渲染；重数据/长连接用回 Node。

## 11. Bun runtime（可选）

Bun 是 JS 运行时 + 包管理 + bundler。官方 benchmark 里启动和 HTTP 吞吐显著快于 Node（不同负载下 2 倍到数倍不等，第三方复测差距往往更小——别信单一口径，拿你自己的服务压一遍）。原生 TS、原生 fetch、内置 SQLite。但生态成熟度仍落后 Node 一截，2026 更适合工具型脚本与 Edge。

```bash
# 下面这段：用 Bun 当运行时——init 建项目、加依赖、watch 模式跑起来
bun init
bun add hono
bun --watch src/index.ts
```

## 实战：用 Hono 重做第 02 篇的 Conduit API

要求：
- Drizzle + PostgreSQL（用 Docker 起）
- 三资源 CRUD（users / articles / comments）
- JWT 登录 + bcrypt（用 `bcryptjs`）
- Zod 校验请求
- 端到端类型导出，前端用 `hc` 调用
- 跑通 /docs 等价物（`@hono/zod-openapi` 自动生成 OpenAPI）

完成后对比：
1. 同样的接口，Python vs TS 写起来分别需要哪些样板？
2. 类型推导在两边的体验差异
3. 部署体积（典型量级：FastAPI slim 镜像 ~150MB；Hono Node 镜像 ~80-150MB 取决于依赖；CF Workers 按 bundle 算几乎为零——自己 build 一遍用 `docker images` 量，别抄数字）

## ✅ 本周 Checklist

- [ ] 能口述 Node 事件循环六大阶段
- [ ] 用 Stream + pipeline 处理过一个大文件
- [ ] 说清 cluster 和 worker_threads 各治什么问题
- [ ] 用 Hono + Zod 写过 5+ 端点
- [ ] 端到端类型 `hc<AppType>` 跑通
- [ ] Drizzle 完成 schema + migrate + 5 种查询（含 update / delete / and 条件）
- [ ] app.route() 拆出 users/articles 两个模块，类型合并导出
- [ ] vitest + app.request() 至少 3 个用例全绿
- [ ] WebSocket / SSE 在 Hono 中各跑过一个
- [ ] 把 Conduit API 用 Hono 重写完成
- [ ] 部署一次到 Cloudflare Workers（hello world 也行）

下周：把任何后端都需要的"基础设施"——限流 / 缓存 / 日志 / 队列 — 装齐。
