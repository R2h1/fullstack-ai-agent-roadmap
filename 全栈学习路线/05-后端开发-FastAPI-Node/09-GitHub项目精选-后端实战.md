---
title: GitHub 项目精选 · 后端实战（FastAPI / Node / SaaS 源码）
type: github-curation
chapter: "05"
chapter_title: 后端 FastAPI + Node
order: 10
duration: 3 天
difficulty: 🌱→🌲
goals:
  - 建立"后端生态地图"：模板 / 框架 / ORM / 实时 / 认证 / DevOps / 大型 SaaS 各认得头部项目
  - 把 n8n 或 outline 之一作为 8 周精读目标，作为章大项目 W9/W10 的参考教材
outputs:
  - fork 2 个仓库 + 对照精读笔记（Conduit vs 参考实现）
tags: [github, fastapi, hono, nestjs, postgres, prisma, supabase, n8n, 项目精选]
prev: "[[08-Docker部署]]"
next: "[[全栈学习路线/06-数据库与工程化/00-数据库工程化总纲]]"
created: 2026-06-19
updated: 2026-11-28
---

# 📦 GitHub 项目精选：后端实战

> 后端最大的学习障碍是：**真实工程比 demo 复杂 100 倍**。
> 但你完全可以通过读优秀开源项目，把"工程级别"的认知补回来。
>
> 这份清单覆盖：模板项目 → FastAPI 生态 → Node 生态 → 实时通信 → 认证 → DevOps → 真实大型 SaaS。
>
> 难度：🌱 入门 / 🌿 进阶 / 🌲 高阶。
> Star 数标 **✦** 的为 **2026-11-28 经 GitHub API 实测**，未标的是量级估计。

---

## 🌱 入门 / 模板项目

### `fastapi/full-stack-fastapi-template` · ✦ 46k ⭐ ⭐ ⭐ 官方模板
- **链接**：<https://github.com/fastapi/full-stack-fastapi-template>
- **是什么**：FastAPI 作者本人维护的全栈起手脚手架（FastAPI + SQLModel + PostgreSQL + React + Docker Compose + Playwright）。
- **必看**：`backend/app/api/deps.py`（依赖注入实战）、`backend/app/core/security.py`（JWT 一条龙）。

### `zhanymkanov/fastapi-best-practices` · ✦ 18k ⭐ ⭐ ⭐
- **链接**：<https://github.com/zhanymkanov/fastapi-best-practices>
- **是什么**：一份"血泪经验"型的生产 FastAPI 实践指南。
- **学什么**：项目结构、async 陷阱、Pydantic v2 用法、测试、CI 全套。
- **建议**：当书读，每条 tip 自己动手试一遍。第 02 篇的目录树就是照它来的。

### `goldbergyoni/nodebestpractices` · ✦ 106k ⭐ ⭐ ⭐
- **链接**：<https://github.com/goldbergyoni/nodebestpractices>
- **是什么**：Node.js 生产实践指南的事实标准。
- **学什么**：错误处理、安全、测试、部署的 80 条黄金规则。中文翻译版也很完整。

### `realworld-apps/realworld` · ✦ 84k ⭐ ⭐ ⭐ 章项目考卷
- **链接**：<https://github.com/realworld-apps/realworld>（原 `gothinkster/realworld`，已迁移）
- **是什么**：「Medium 克隆」规范 + 各框架实现。**你的 Conduit 就是按它做的**。
- **怎么用**：`specs/api/` 里 **Hurl 是 source of truth**（Bruno 集合由它生成，Postman 集合已退役）。
  本地跑 `HOST=http://localhost:8000/api ./run-api-tests-hurl.sh` 就是你的 W9 验收。
- **学什么**：同一个需求，FastAPI / Express / NestJS / Spring 各怎么写——横向比较的最佳教材。

### `nsidnev/fastapi-realworld-example-app` · ✦ 3.1k ⭐
- **链接**：<https://github.com/nsidnev/fastapi-realworld-example-app>
- RealWorld 的 FastAPI 参考实现（已停更，但结构经典）。
- **学什么**：领域驱动 + Repository 模式在 Python 下怎么落地。
- **W9 用法**：写完你的 Conduit 再打开它对照——diff 你的路由组织和它的 `app/` 分层，
  找出"它处理了你没处理的边界"（slug 生成、事务边界、错误形状）。

### `asacristani/fastapi-rocket-boilerplate` · ✦ 0.5k ⭐
- 一个轻量 FastAPI 模板，带 Celery + Redis + Alembic（2024 年后停更，看结构即可）。
- **学什么**：怎么把异步任务集成进 FastAPI 项目。

---

## 🌿 FastAPI / Python 后端

### `fastapi/fastapi` · ✦ 105k ⭐
- **链接**：<https://github.com/fastapi/fastapi>
- 不用多说，把官方文档 + tutorial 全读完，你已经超过 70% 的 Python 后端开发。
- **必读源码**：`fastapi/dependencies/utils.py`（依赖注入怎么实现的）。

### `encode/starlette` · ✦ 12.8k ⭐
- FastAPI 的底层。读了 starlette 你才真懂 FastAPI 的"魔法"是怎么来的。

### `encode/httpx` · ✦ 15.9k ⭐
- requests 的现代继任者，async/sync 双 API。第 07 篇测试三件套之一。

### `sqlalchemy/sqlalchemy` · ✦ 12.3k ⭐
- Python 世界 ORM 的天花板。
- **学什么**：2.0 风格的 async ORM、关系定义、N+1 优化。系统教学在第 06 章。

### `redis/redis-py` · ✦ 13.7k ⭐
- Redis 官方 Python 客户端，读源码学 connection pool。

### `celery/celery` · ✦ 29k ⭐
- 老牌分布式任务队列，至今仍是大型项目首选。

### `python-arq/arq` · ✦ 3k ⭐
- Pydantic 作者写的轻量 async 任务队列，适合 FastAPI 小项目（原 `samuelcolvin/arq`，已迁移组织）。
- **学什么**：现代 async 视角下任务队列怎么写。第 06 篇 §6 用的就是它。

### `strawberry-graphql/strawberry` · ✦ 4.7k ⭐
- Python 现代 GraphQL 框架，类型纯 Python dataclass。总纲进阶挑战项。

---

## 🌲 Node.js / Hono 生态

### `honojs/hono` · ✦ 33k ⭐ ⭐ ⭐ 2024-2026 现象级
- **链接**：<https://github.com/honojs/hono>
- **是什么**：跑在所有 JS runtime（Node / Bun / Deno / Workers / Vercel Edge）的轻量框架。
- **学什么**：路由 trie + 中间件链路 + 类型推导，源码体量小但工程极规范。

### `honojs/examples` · ✦ 0.8k ⭐
- 官方示例集合，30+ 个一看就懂的小 demo。做 Hono 版 Conduit 卡壳时先来这搜。

### `expressjs/express` · ✦ 70k ⭐
- 仍是存量事实标准。读源码是 Node.js 后端入门礼。

### `fastify/fastify` · ✦ 37k ⭐
- 性能版 Express，schema 校验内置。
- **学什么**：高性能 HTTP server 的工程化设计。

### `nestjs/nest` · ✦ 77k ⭐
- TypeScript 后端的"Spring"。装饰器 + DI + Module 体系完整。
- **学什么**：企业级架构、CQRS、微服务、WebSocket 全模块化。

### `prisma/prisma` · ✦ 48k ⭐
- TypeScript 世界 ORM 的领先者，schema-first。

### `drizzle-team/drizzle-orm` · ✦ 36k ⭐
- 上升最快的 ORM，SQL-first，性能比 Prisma 强。
- **学什么**：什么叫"SQL builder + 类型安全"的最佳折中。第 05 篇 §8 用的就是它。

---

## 🎯 实时通信

### `socketio/socket.io` · ✦ 63k ⭐
- 老牌 WebSocket 抽象层，自动降级 + 房间机制成熟。
- **对照读**：它的 rooms / namespaces 设计 vs 你第 04 篇手写的 ConnectionManager——
  生产级房间管理多解决了哪些问题（重连、ack、降级轮询）。

### `websockets/ws` · ✦ 23k ⭐
- Node.js 最被广泛依赖的 WS 实现，Hono / Next.js 底层都用它。

### `uNetworking/uWebSockets.js` · ✦ 9.2k ⭐
- 基于 C++ 的极致性能 WS（注意：17k⭐ 的是 C++ 母库 uWebSockets，JS 版没那么多）。
- **学什么**：当 Node.js 也要榨性能时怎么做。

### `yjs/yjs` · ✦ 9k+ ⭐ CRDT 协作
- **第 04 篇 §11.5 的 y-websocket 后端就是它的官方配套**。读它的 API 设计：
  为什么 CRDT 文档能离线合并、awareness 为什么单独一条通道。04 章白板 Phase 2 的源头。

---

## 🔐 认证

### `fastapi-users/fastapi-users` · ✦ 6.3k ⭐
- FastAPI 生态最流行的 user/auth 套件（注意组织已从 `fastapi/` 迁到 `fastapi-users/`）。
- **学什么**：JWT / cookie / OAuth 全集成，Pydantic v2 适配。

### `nextauthjs/next-auth` (现 Auth.js) · ✦ 28k ⭐
- Next.js 生态默认 auth 方案（04 章 Next.js 篇会碰到）。

### `supabase/auth` (前 GoTrue) · ✦ 2.6k ⭐
- Supabase 的认证微服务，用 Go 写的。
- **学什么**：完整的 OAuth + magic link 后端怎么实现。

> ⚠️ **lucia 已退役**：官方 2025-03 宣布弃用（作者转向 better-auth）。别在新项目里选它，
> 旧认知里"极简 TS session auth"的位置现在是 [better-auth](https://github.com/better-auth/better-auth)。

---

## 🛠️ 工程化 / DevOps

### `encode/uvicorn` · ✦ 11k ⭐
- FastAPI 默认 ASGI server，现代 async 入门必读。

### `benoitc/gunicorn` · ✦ 10.7k ⭐
- 经典 WSGI server，至今生产大量使用，常和 uvicorn worker 组合。

### `caddyserver/caddy` · ✦ 80k ⭐ ⭐ ⭐
- **链接**：<https://github.com/caddyserver/caddy>
- **是什么**：自动 HTTPS 的现代 Web Server，配置文件比 Nginx 简洁 10 倍。
- **学什么**：现代反向代理工程怎么做（ACME 全自动化）。
- **国内强烈推荐**：替换掉你 Nginx + certbot 那一套。第 08 篇 §8 用的就是它。

### `traefik/traefik` · ✦ 66k ⭐
- 容器原生反向代理，与 Docker / K8s 自动联动。官方全栈模板（本文第一个）带的就是它。

### `docker/awesome-compose` · ✦ 47k ⭐
- 官方维护的 docker-compose 模板集。
- **学什么**：怎么用 5 行 yaml 起一套 FastAPI + Postgres + Redis。

---

## 🏆 小而完整（读源码友好）

### `fastapi/sqlmodel` · ✦ 18.7k ⭐
- FastAPI 作者写的 ORM，融合 SQLAlchemy + Pydantic（原 `tiangolo/sqlmodel`，已迁移组织）。
- **学什么**：怎么用类型系统让 ORM 体验提升一档。第 02 篇实战用的就是它。

### `vercel/edge-runtime` · ✦ 0.9k ⭐
- Vercel Edge 的 runtime 模拟器。
- **学什么**：什么叫"V8 isolate 不是 Node.js"。

---

## 💼 真实大型后端学习

### `supabase/supabase` · ✦ 116k ⭐ ⭐ ⭐
- **链接**：<https://github.com/supabase/supabase>
- **是什么**：Firebase 开源替代，完整 BaaS 平台。
- **栈**：Postgres + PostgREST + GoTrue + Realtime（Elixir）+ Storage + Edge Functions（Deno）。
- **学什么**：现代 SaaS 后端的"组合式"哲学，每个能力一个微服务。

### `appwrite/appwrite` · ✦ 59k ⭐
- 同类的开源 BaaS，PHP 写。
- **学什么**：另一种实现路径（单体 + worker）。

### `discourse/discourse` · ✦ 48k ⭐
- 论坛系统，Ruby on Rails 的工程范本。
- **学什么**：长寿大型 Web 应用的演化史。

### `mastodon/mastodon` · ✦ 51k ⭐
- 联邦化社交网络（Twitter 替代）。
- **学什么**：ActivityPub 协议、Sidekiq 异步、Postgres + Redis 大规模部署。

### `n8n-io/n8n` · ✦ 212k ⭐ ⭐ ⭐ 增长最猛
- 工作流自动化平台（Zapier 替代）。
- **学什么**：可视化编排引擎、节点系统、Worker 池、Webhook 路由。
- **国内强烈推荐**：你完全可以基于 n8n 做副业产品。

---

## 📚 学习资源

### `ramnes/awesome-mongodb` · ✦ 2.7k ⭐
- 想学 NoSQL 时第一个翻的索引页。

### `mtdvio/every-programmer-should-know` · ✦ 101k ⭐
- 每个程序员都该懂的 things，编年史式资源汇编。

### `donnemartin/system-design-primer` · ✦ 380k ⭐ ⭐ ⭐
- **链接**：<https://github.com/donnemartin/system-design-primer>
- 系统设计的事实圣经。中文翻译版完整。
- **学什么**：缓存、CAP、消息队列、负载均衡、微服务等所有名词的"30 秒讲明白"。

### MIT 6.824 分布式系统
- 全球最受欢迎的分布式系统课（官方站 pdos.csail.mit.edu/6.824）。
- 中文学习者常参考 `chaozh/MIT-6.824`（✦ 3.3k ⭐，讲义翻译 + Go 实验）。
- **学什么**：MapReduce / Raft / 容错存储的从 0 实现。

---

## 🛣 终极建议：选 1 个开源 SaaS 后端，从 0 读到尾

> 看 100 个仓库，不如**啃完 1 个真实 SaaS**。

### 推荐目标（按学习难度排序）：

| 项目 | 栈 | 难度 | 适合谁 |
|---|---|---|---|
| **n8n** | Node.js + Vue + Postgres | 🌿 | 想做 SaaS 的独立开发者 |
| **outline** | Node.js + React + Postgres | 🌿 | 想学协作软件后端（接住 04 章白板的 Yjs！） |
| **supabase** | 多语言（Go + Elixir + TS） | 🌲 | 想做平台型产品 |
| **mastodon** | Ruby on Rails + Postgres | 🌲 | 想学百万用户级架构 |

### 8 周「读完一个 SaaS」节奏

- **W1**：跑起来，用一遍所有功能
- **W2**：读 README + 架构图 + 主要 PR commit
- **W3**：读数据模型（migrations / schema）
- **W4**：读 API 层（路由 + controller）
- **W5**：读核心 domain（业务逻辑）
- **W6**：读异步任务 / 队列 / 定时
- **W7**：读认证 / 权限 / 多租户
- **W8**：本地改一个小需求，提一个 PR

走完一遍，你就具备**"独立架构一个 SaaS 后端"**的能力。

> 💡 这个 8 周节奏与本章 W9/W10 项目周**并行不冲突**：每天 3 小时里拿 30-40 分钟读 SaaS，
> 主线仍是把 Conduit + 聊天后端做完。精读对象优先选 **outline**——它同时覆盖
> 你在 04 篇搭的 y-websocket 协作栈，一份时间还两章的债。

---

## 🧭 总结：按你目前阶段挑

- **刚学完 FastAPI 教程** → full-stack-fastapi-template + zhanymkanov 实践
- **正在做 W9 Conduit** → realworld 规范（specs/api）+ nsidnev 参考实现对照精读
- **想做 Node.js 后端** → Hono + nodebestpractices + Drizzle
- **想懂分布式** → system-design-primer + MIT 6.824
- **想做副业 SaaS** → n8n + supabase 是黄金参考

> 记住：后端的水平上限，**不是你写过多少 CRUD，而是你看过多少真·生产代码**。
