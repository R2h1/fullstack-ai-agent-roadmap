---
title: GitHub 项目精选 - 数据库 & DevOps
type: github-curation
chapter: "06"
chapter_title: 数据库与工程化
order: 8
duration: 3 天
difficulty: 🌱→🌲
prerequisites:
  - 第 06 篇
goals:
  - 建立"数据层 + DevOps 生态地图"：SQL/PG/Redis/ORM/向量库/搜索/K8s/监控各认得头部项目
  - 把 pgvector、Meilisearch、grafana/k6 作为 mini-twitter 章项目的对照教材精读
outputs:
  - 对照精读笔记（mini-twitter 的搜索层 + 压测脚本各一段）+ 周末 mini-Supabase 挑战完成
tags: [github, database, postgresql, redis, vector-db, docker, kubernetes, devops, observability]
prev: "[[06-K8s与监控]]"
next: "[[全栈学习路线/07-AI基础-Prompt与LLM/00-AI基础总纲]]"
created: 2026-06-19
updated: 2026-12-01
---

# 📦 GitHub 项目精选：数据库 & DevOps

> 数据库和基础设施这一章，**光看文档不够，得看真项目怎么用它**。
>
> 覆盖：SQL 学习 → PostgreSQL 生态 → Redis → ORM/迁移 → 向量库/搜索 → Docker/K8s → 可观测 → CI/CD → 全套 BaaS。
>
> 难度：🟢 入门 / 🟡 进阶 / 🔴 高阶 / ⚫ 源码级。
> Star 数标 **✦** 的为 **2026-12-01 经 GitHub API 实测**。

---

## 🌱 SQL 学习

### realworld-apps/realworld 🟢 🌍
- URL：https://github.com/realworld-apps/realworld（原 gothinkster/realworld，已迁移组织；API 规范在 `specs/api/`，测试用 Hurl/Bruno）
- Star：✦ 84k
- 难度：🟢 入门 → 🟡 进阶
- 学习要点：每种语言/框架都有 RealWorld 实现（Medium 克隆），对照看后端 SQL schema、ORM、迁移脚本即可。
- 推荐理由：把"读教程"变成"对照真实项目"，直接看 `gothinkster/node-express-realworld-example-app`（仍在原组织，✦ 3.8k，2024 年后停更但结构经典）或 django-rest-framework 实现的 SQL 部分。
- 中文：部分实现含中文 README。

### lerocha/chinook-database 🟢 🌍
- URL：https://github.com/lerocha/chinook-database
- Star：✦ 2.7k
- 难度：🟢 入门
- 学习要点：唱片店示例数据库（Artist/Album/Track/Customer/Invoice），8 张主表、约 50 个字段。SQLite/PostgreSQL/MySQL/SQL Server 全脚本都有。
- 推荐理由：练 JOIN、GROUP BY、窗口函数最佳数据集，比那些 employees 数据库更贴近"业务"。

### WebDevSimplified/Learn-SQL 🟢 🌍
- URL：https://github.com/WebDevSimplified/Learn-SQL
- Star：✦ 1.8k
- 难度：🟢 入门
- 学习要点：从 SELECT 到子查询的渐进练习（配套同名视频课）。
- 推荐理由：刷题型仓库，配合 SQLite 跑即可。（旧版推荐的 `lukas/learn-sql` 已确认不存在，2026-12 核实替换。）

### walmartlabs/lacinia 🟡 🌍
- URL：https://github.com/walmartlabs/lacinia
- Star：✦ 1.9k
- 难度：🟡 进阶
- 学习要点：Clojure 的 GraphQL 实现，看它如何把 GraphQL query 翻译成数据源调用，理解"声明式查询 ↔ SQL 边界"。
- 推荐理由：当 ORM 看腻了，看一眼另一种范式。（小众但设计干净，读 resolver 部分即可。）

---

## 🌿 PostgreSQL 生态

### postgres/postgres ⚫ 🌍
- URL：https://github.com/postgres/postgres
- Star：✦ 23k（mirror 仓库 star 偏低，实际全球用户量级最高）
- 难度：⚫ 源码级
- 学习要点：`src/backend/optimizer/`（优化器）、`src/backend/executor/`（执行器）、`src/backend/access/heap/`（行存）。
- 推荐理由：所有讲数据库内部的书最终都指向这份代码。第一次读不要全读，挑「一条 SELECT 1 怎么走完」追一遍。

### supabase/supabase 🟡 🇨🇳（中文社区活跃）
- URL：https://github.com/supabase/supabase
- Star：✦ 116k
- 难度：🟡 进阶
- 学习要点：PostgREST、GoTrue（Auth）、Realtime、Storage 如何拼起来；RLS（Row Level Security）的工程化用法。
- 推荐理由：看完你就懂"BaaS（Backend as a Service）= PG + 几个独立服务"，而不是黑魔法。

### citusdata/citus 🔴 🌍
- URL：https://github.com/citusdata/citus
- Star：✦ 12.9k
- 难度：🔴 高阶
- 学习要点：分布式分片扩展，看 `src/backend/distributed/planner/` 学分布式查询规划。
- 推荐理由：理解"PG 怎么从单机变成分布式"的最简路径。总纲进阶挑战项。

### timescale/timescaledb 🟡 🌍
- URL：https://github.com/timescale/timescaledb
- Star：✦ 23.9k
- 难度：🟡 进阶
- 学习要点：Hypertable 抽象、连续聚合（continuous aggregates）。
- 推荐理由：时序场景几乎首选；学会用就免去引入 InfluxDB/Druid 的成本。

### pgvector/pgvector 🟢 🌍 ⭐ 章项目直接用
- URL：https://github.com/pgvector/pgvector
- Star：✦ 23.9k
- 难度：🟢 入门
- 学习要点：README 就是最佳教材——索引类型、距离运算符、`halfvec`/bit 量化省内存的新特性。
- 推荐理由：第 05 篇 pgvector 一节的全部依据；mini-twitter 的语义搜索就建在它上面。**W7 开工前把 README 和 tests/ 目录的索引测试过一遍。**

### postgresml/postgresml 🟡 🌍
- URL：https://github.com/postgresml/postgresml
- Star：✦ 6.8k（2025-07 后停更，读架构即可）
- 难度：🟡 进阶
- 学习要点：在 PG 内部以扩展形式调用 transformers / xgboost；SQL 即 ML pipeline。
- 推荐理由：开眼界仓库——"数据放在哪儿，计算就放在哪儿"。

### prisma/prisma（已更名 prisma/orm）🟢 🌍
- URL：https://github.com/prisma/orm（旧 prisma/prisma 自动跳转；独立 migrate 仓库 2020 年已归档）
- Star：✦ 47.8k
- 难度：🟢 入门
- 学习要点：声明式 schema → 自动生成 SQL 迁移（shadow database 做 diff）；migrate 命令在 `packages/migrate`。
- 推荐理由：现代 Node 后端事实标准之一，和 Drizzle（05 章/06 章 04 篇）对照看两种迁移哲学。

---

## 🌲 Redis

### redis/redis ⚫ 🌍
- URL：https://github.com/redis/redis
- Star：✦ 77.8k
- 难度：⚫ 源码级
- 学习要点：`src/dict.c`（哈希表）、`src/t_string.c`、`src/networking.c`、`src/aof.c`/`src/rdb.c`。
- 推荐理由：教科书级 C 项目，单看 dict.c 就能学到 rehash 双桶策略。《Redis 设计与实现》讲的正是这些。

### DragonflyDB/dragonfly 🟡 🌍
- URL：https://github.com/dragonflydb/dragonfly
- Star：✦ 32k
- 难度：🟡 进阶
- 学习要点：单机多线程 + 共享无锁数据结构；与 Redis 协议兼容、官方 benchmark 数倍吞吐（以自测为准）。
- 推荐理由：学"现代 C++ + io_uring"如何重写一个老软件。

### redis-stack/redis-stack 🟢 🌍
- URL：https://github.com/redis-stack/redis-stack
- Star：✦ 0.2k（打包仓库 star 少，别当活跃度信号——真正的代码在各模块仓库）
- 难度：🟢 入门
- 学习要点：把 Redis + RediSearch + RedisJSON + RedisTimeSeries 一键打包。
- 推荐理由：一行 Docker 试遍 Redis 全家桶。

### redis/ioredis 🟢 🌍
- URL：https://github.com/redis/ioredis（原 luin/ioredis，已迁入 redis org）
- Star：✦ 15.4k
- 难度：🟢 入门
- 学习要点：Cluster/Sentinel/Pipeline/Lua 客户端封装。
- 推荐理由：Node 生态最好的 Redis 客户端，源码 ~1 万行可通读。

---

## 🎯 ORM / 数据迁移

### sqlalchemy/sqlalchemy 🟡 🌍
- URL：https://github.com/sqlalchemy/sqlalchemy
- Star：✦ 12.3k
- 难度：🟡 进阶
- 学习要点：Core（表达式语言）vs ORM 双层；`session.flush()` 与 `unit of work` 模式。
- 推荐理由：Python 后端绕不开，学会就能从"会用"到"懂为什么"。第 04 篇的主角。

### MagicStack/asyncpg 🟡 🌍
- URL：https://github.com/MagicStack/asyncpg
- Star：✦ 8.1k
- 难度：🟡 进阶
- 学习要点：自己写 PG wire protocol，绕过 libpq；`execute()` 返回状态字符串（02 篇 §八 踩过这个坑）。
- 推荐理由：想看 Python 异步 IO 实战的标准答案。

### sqlalchemy/alembic 🟢 🌍
- URL：https://github.com/sqlalchemy/alembic
- Star：✦ 4.5k
- 难度：🟢 入门
- 学习要点：autogenerate vs 手写迁移；分支合并；async env.py 模板（04 篇 §五 的坑）。
- 推荐理由：SQLAlchemy 官配迁移工具。⚠️ 注意 `alembic/alembic` 是另一个东西（Sony 的 3D 场景格式），搜仓库时认准 sqlalchemy org。

### prisma/prisma 🟢 🌍
- URL：https://github.com/prisma/orm
- Star：✦ 47.8k
- 难度：🟢 入门
- 学习要点：schema.prisma DSL、generate 出类型安全 client、migrate diff。
- 推荐理由：DX 天花板；与 Drizzle 对照读（下一条目）。

### drizzle-team/drizzle-orm 🟢 🌍
- URL：https://github.com/drizzle-team/drizzle-orm
- Star：✦ 36.5k
- 难度：🟢 入门
- 学习要点：relations() 关系查询、$inferSelect、drizzle-kit push/studio——04 篇 §七 进阶节全部对着它。
- 推荐理由：SQL-first TS ORM 的现在进行时，Hono 版 Conduit 的标配。

### typeorm/typeorm 🟢 🌍
- URL：https://github.com/typeorm/typeorm
- Star：✦ 36.7k
- 难度：🟢 入门
- 学习要点：装饰器 + Repository 模式的 TS 老牌；NestJS 默认搭配。
- 推荐理由：读它理解"Active Record vs Data Mapper"在 TS 世界的取舍，也明白为什么新项目更选 Drizzle/Prisma。

---

## 🔍 向量数据库 / 搜索

### qdrant/qdrant 🟡 🌍
- URL：https://github.com/qdrant/qdrant
- Star：✦ 35.8k
- 难度：🟡 进阶
- 学习要点：Rust 实现；Query API（1.10+ 统一入口，05 篇 §六 用的就是它）、payload 索引、量化压缩。
- 推荐理由：专业向量库里工程质量和文档最好的之一。

### lancedb/lancedb 🟡 🌍
- URL：https://github.com/lancedb/lancedb
- Star：✦ 12k
- 难度：🟡 进阶
- 学习要点：列式 + 文件级嵌入式向量库（"向量界的 SQLite"），版本化数据湖。
- 推荐理由：多模态/大规模本地检索的新势力，概念上理解"labeled data + vector index"怎么合体。

### chroma-core/chroma 🟢 🌍
- URL：https://github.com/chroma-core/chroma
- Star：✦ 29.8k
- 难度：🟢 入门
- 学习要点：三行代码起一个向量库；collection/metadata 模型。
- 推荐理由：上手最快，原型首选；生产化能力弱于 pgvector/Qdrant。

### weaviate/weaviate 🟡 🌍
- URL：https://github.com/weaviate/weaviate
- Star：✦ 17k
- 难度：🟡 进阶
- 学习要点：模块化（自带向量化器）、混合搜索原语、GraphQL API。
- 推荐理由：看"向量库 + 推理模块"一体化的设计。

### milvus-io/milvus 🔴 🇨🇳
- URL：https://github.com/milvus-io/milvus
- Star：✦ 46.8k
- 难度：🔴 高阶
- 学习要点：存算分离架构、proxy/query node/data node 分工、K8s 原生部署。
- 推荐理由：超大规模向量检索的开源标杆；国内团队出品，中文资料多。

### typesense/typesense 🟡 🌍
- URL：https://github.com/typesense/typesense
- Star：✦ 27.2k
- 难度：🟡 进阶
- 学习要点：内存倒排 + typo 容错 + 分面搜索；API 设计干净。
- 推荐理由：Algolia 开源平替之一，和 Meilisearch 二选一。

### meilisearch/meilisearch 🟢 🌍 ⭐ 章项目直接用
- URL：https://github.com/meilisearch/meilisearch
- Star：✦ 60.1k
- 难度：🟢 入门
- 学习要点：Rust 写的轻量全文搜索；索引设置（stop words、typo、ranking rules）；当前主线 v1.5x（05 篇 §七 已对齐）。
- 推荐理由：mini-twitter 全文搜索就是它。**W7 时读它的 `milli` 子 crate 文档，理解 ranking rules 怎么打分。**

### elastic/elasticsearch 🔴 🌍
- URL：https://github.com/elastic/elasticsearch
- Star：✦ 78.9k
- 难度：🔴 高阶
- 学习要点：倒排索引、分片/副本、BM25、聚合框架；8.x 起并入向量能力（dense_vector + kNN）。
- 推荐理由：企业搜索/日志的事实标准；05 篇 §七 给了最小体感，深入是另一本书的事。

---

## 🐳 Docker / K8s

### moby/moby ⚫ 🌍
- URL：https://github.com/moby/moby（docker/docker 即跳转这里）
- Star：✦ 72.3k
- 难度：⚫ 源码级
- 学习要点：镜像分层（graphdriver）、containerd 拆分史、buildkit。
- 推荐理由：容器运行时源头。读 `docs/` + 追一次 `docker run` 的进程创建路径。

### kubernetes/kubernetes ⚫ 🌍
- URL：https://github.com/kubernetes/kubernetes
- Star：✦ 129.4k
- 难度：⚫ 源码级
- 学习要点：API server / etcd / scheduler / kubelet 四大件；controller reconcile loop 模式。
- 推荐理由：现代基础设施操作系统。第一次读挑一个 controller（如 deployment controller）看调和循环。

### helm/helm 🟡 🌍
- URL：https://github.com/helm/helm
- Star：✦ 30.5k
- 难度：🟡 进阶
- 学习要点：chart 结构、Go 模板渲染、release 历史与回滚。
- 推荐理由：K8s 包管理标准，06 篇 §七 的工具本体。

### kubernetes-sigs/kind 🟢 🌍
- URL：https://github.com/kubernetes-sigs/kind
- Star：✦ 15.7k
- 难度：🟢 入门
- 学习要点：Docker 里跑 K8s；CI 里起集群的标准做法。
- 推荐理由：秒级起集群练 06 篇的 YAML。

### kubernetes/minikube 🟢 🌍
- URL：https://github.com/kubernetes/minikube
- Star：✦ 32.3k
- 难度：🟢 入门
- 学习要点：addons 生态（ingress/metrics-server/dashboard 一条命令）。
- 推荐理由：本章练习推荐它（06 篇 §三 说了为什么）。

### k3s-io/k3s 🟡 🌍
- URL：https://github.com/k3s-io/k3s
- Star：✦ 34.6k
- 难度：🟡 进阶
- 学习要点：单二进制打包 K8s、SQLite 替代 etcd、边缘场景裁剪。
- 推荐理由：树莓派上跑 K8s 的答案；读它理解"K8s 最小可用集"。

### rancher/rancher 🟡 🌍
- URL：https://github.com/rancher/rancher
- Star：✦ 26.1k
- 难度：🟡 进阶
- 学习要点：多集群管理、RBAC 面板、下游集群代理架构。
- 推荐理由：想给团队上 K8s 平台时的参照系。

---

## 📊 监控 / 可观测

### prometheus/prometheus 🟡 🌍
- URL：https://github.com/prometheus/prometheus
- Star：✦ 68.1k
- 难度：🟡 进阶
- 学习要点：pull 模型与 SD（服务发现）、PromQL 引擎、TSDB 存储格式、remote write。
- 推荐理由：指标监控事实标准；06 篇 §八 的 stack 核心。

### grafana/grafana 🟡 🌍
- URL：https://github.com/grafana/grafana
- Star：✦ 78.4k
- 难度：🟡 进阶
- 学习要点：数据源插件模型、面板/变量/告警三层；dashboard JSON 即代码。
- 推荐理由：可视化标准。T7 大屏直接改社区 JSON 最快。

### grafana/loki 🟡 🌍
- URL：https://github.com/grafana/loki
- Star：✦ 29.3k
- 难度：🟡 进阶
- 学习要点：只索引 label 不索引全文（对比 ES）、LogQL、对象存储后端。
- 推荐理由：K8s 日志聚合性价比之王；注意 loki-stack chart 已弃维护（06 篇 §八 已改 loki + alloy）。

### grafana/tempo 🟡 🌍
- URL：https://github.com/grafana/tempo
- Star：✦ 5.6k
- 难度：🟡 进阶
- 学习要点：OTLP 接收、trace 存储压缩、与 Grafana/Jaeger UI 的关系。
- 推荐理由：Grafana 全家桶追踪侧；05 章 OTel 客户端代码直接对接。

### grafana/k6 🟢 🌍 ⭐ 章项目验收工具
- URL：https://github.com/grafana/k6
- Star：✦ 32.5k
- 难度：🟢 入门
- 学习要点：JS 写压测场景、executor 模型、thresholds 当断言、分布式执行。
- 推荐理由：mini-twitter 验收"1000 RPS P95<100ms"就靠它——**06 篇 §十二 的脚本就是入门，把 options 里每个字段改一遍看效果。**

### getsentry/sentry 🟡 🇨🇳（中文社区活跃）
- URL：https://github.com/getsentry/sentry
- Star：✦ 45.9k
- 难度：🟡 进阶
- 学习要点：错误聚合的 fingerprint 去重、release/issue 模型、事件管道（Kafka + Snuba）。
- 推荐理由：05 章 §10 接入的 Sentry，自托管版读一读架构。

### open-telemetry/opentelemetry-python 🟡 🌍
- URL：https://github.com/open-telemetry/opentelemetry-python
- Star：✦ 2.7k
- 难度：🟡 进阶
- 学习要点：API 与 SDK 分离的设计、instrumentation 生态、OTLP 协议。
- 推荐理由：三支柱统一标准的参考实现；05 章 §11 + 06 篇 §九 用的就是它。

### louislam/uptime-kuma 🟢 🇨🇳
- URL：https://github.com/louislam/uptime-kuma
- Star：✦ 95.1k
- 难度：🟢 入门
- 学习要点：自托管拨测（HTTP/TCP/DNS）、状态页；WebSocket 实时推送。
- 推荐理由：5 分钟装好"网站挂没挂"的第一道防线（05 章 §13 提过它，这里给源码入口）。

### netdata/netdata 🟢 🌍
- URL：https://github.com/netdata/netdata
- Star：✦ 81.7k
- 难度：🟢 入门
- 学习要点：1 秒粒度自动发现几百个指标；C agent + Go/Python plugins 架构。
- 推荐理由：装一台机器，瞬间出几百张图——理解"好的默认观测"长什么样。

---

## ⚙️ CI/CD / Infra

### sdras/awesome-actions 🟢 🌍
- URL：https://github.com/sdras/awesome-actions
- Star：✦ 28.5k（⚠️ 最后提交 2024-09，目录性质受 GitHub Marketplace 冲击已停更——查 action 优先去各官方仓库）
- 难度：🟢 入门
- 学习要点：Actions 生态地图。
- 推荐理由：翻旧账式浏览仍有价值，别当实时目录。

### kubernetes-sigs/headlamp 🟢 🌍
- URL：https://github.com/kubernetes-sigs/headlamp
- Star：✦ 7.7k
- 难度：🟢 入门
- 学习要点：官方 dashboard 归档后的继任者（kubernetes/dashboard 已于 2026-01 归档）；插件系统。
- 推荐理由：肉眼看 K8s 状态，现在选它（或 k9s TUI，06 篇 §三）。

### argoproj/argo-cd 🔴 🌍
- URL：https://github.com/argoproj/argo-cd
- Star：✦ 24.7k
- 难度：🔴 高阶
- 学习要点：GitOps 模型；Application CRD；自动 sync；与 Helm/Kustomize 的接缝。
- 推荐理由：现代 CD 标杆。W8 之后想深入再碰。

### hashicorp/terraform 🟡 🌍
- URL：https://github.com/hashicorp/terraform
- Star：✦ 50.4k
- 难度：🟡 进阶
- 学习要点：HCL 语法；plan/apply 二阶段；provider 插件；state 存储。
- 推荐理由：IaC 事实标准，云资源声明式管理。

---

## 🏆 Easy-vibe / 全套生产级

### supabase/supabase 🌟 🇨🇳
- URL：https://github.com/supabase/supabase（详解见上方 PostgreSQL 生态一节）
- Star：✦ 116k
- 难度：🟢 入门
- 学习要点：一套 CLI 起本地全栈：PG + Auth + Storage + Realtime + Edge Functions。
- 推荐理由：周末就能搭出一个生产级后端——下面的 mini-Supabase 挑战先用它对照。

### pocketbase/pocketbase 🌟 🌍
- URL：https://github.com/pocketbase/pocketbase
- Star：✦ 61.6k
- ⚠️ **GitHub 仓库已于 2026-10-26 归档**，项目迁至作者独立站（ganigeorgiev.com/pocketbase）继续维护——读代码走镜像，选型前确认维护现状。
- 难度：🟢 入门
- 学习要点：单 Go 二进制 + SQLite + 内嵌管理 UI。
- 推荐理由："2020s 版的 Firebase 替代"，部署一条命令。

### directus/directus 🌟 🌍
- URL：https://github.com/directus/directus
- Star：✦ 38.8k
- 难度：🟡 进阶
- 学习要点：把任何 SQL 数据库瞬间包装成 REST + GraphQL + 后台管理。
- 推荐理由：内容驱动型项目（CMS-like）首选。

### appwrite/appwrite 🌟 🌍
- URL：https://github.com/appwrite/appwrite
- Star：✦ 58.7k
- 难度：🟡 进阶
- 学习要点：BaaS 方案，多语言 SDK 全。
- 推荐理由：Supabase 的 PHP/MariaDB 路线替代。

---

## 🚀 周末挑战：自建一个 mini-Supabase

> 把上面的开源积木拼一个"75 分版 Supabase"——这是这一章最值得花一个周末的练习。

**目标架构：**

```
┌─────────────┐
│  Next.js    │  ← prisma 类型安全访问
└──────┬──────┘
       │ HTTP
┌──────▼──────┐    ┌──────────────┐
│  PostgREST  │ ←  │ Postgres 18  │ ← pgvector 扩展
└─────────────┘    │  + RLS       │
                   └──────────────┘
       ▲                  ▲
       │                  │
┌──────┴──────┐    ┌──────┴──────┐
│  GoTrue     │    │ MinIO (S3)  │
│  (Auth)     │    │  Storage    │
└─────────────┘    └─────────────┘

       ▲
       │  全部用 docker-compose 起
       │
┌──────┴──────┐
│ Prometheus  │ + Grafana + Loki  ← 监控
└─────────────┘
```

**两天计划：**

- **D1 上午**：docker-compose 起 PG 18 + pgvector + PostgREST，跑通 `GET /todo` 自动生成的 REST。
- **D1 下午**：加 GoTrue，在 PG 里开 RLS，验证未登录用户读不到他人 todo。
- **D2 上午**：MinIO 当 S3，写一个上传图片 → 存 pgvector embedding 的小 demo（顺带练 ANN 搜索）。
- **D2 下午**：Grafana + Prometheus 监控容器；Loki 收日志。截图发朋友圈收赞。

完成它，你就把这一章 80% 的概念都摸过一遍——比读 10 篇博客都强。

---

## 🎯 与 mini-twitter 章项目对照精读（W7/W8 开工前读这段）

| 项目环节 | 先读这个 | 带着什么问题去读 |
|---|---|---|
| W7 语义搜索 | pgvector README + tests/ | `halfvec` 量化能省多少内存？HNSW 参数默认值是什么？ |
| W7 全文搜索 | meilisearch 的 ranking rules 文档 | 它的打分和 BM25 差在哪？typo 容错怎么配？ |
| W7 时间线 | redis/redis 的 `t_zset.c` 不用读，读跳表资料 | ZREVRANGEBYSCORE 为什么快？收件箱 1000 条上限怎么裁？ |
| W8 压测 | grafana/k6 的 executor 文档 | arrival-rate 和 vus 两种执行器的区别？thresholds 挂了 CI 会怎样？ |
| W8 监控 | kube-prometheus-stack 的 values.yaml | 哪些组件吃内存最多？ServiceMonitor 是怎么被发现自动抓取的？ |
| W8 部署 | kubernetes-sigs/kind 的 quickstart | 为什么 kind 里没有 metrics-server？ |

**工时登记**：本篇通读 + 挑 2 个仓库对照精读 ≈ **3 天 × 1-2 小时**，排在 W7 开工前；
周末 mini-Supabase 挑战另计一个周末（约 16h），选做但强烈推荐——它把 01~06 篇全串一遍。

---

## 📌 学习路径推荐（课余节奏，与 6+2 周主线并行）

> 主线 6 周教学 + W7/W8 项目周是必修；下面这条 **W1~W10 是"生态深入"课余线**——
> 每周从本章+05 章已学内容往外扩一步，学有余力再走，别挤掉项目周。

| 课余周 | 主题 | 推荐仓库 |
|----|------|----------|
| E1 | SQL 深挖 | chinook-database + WebDevSimplified/Learn-SQL |
| E2 | PG 生态 | supabase + pgvector |
| E3 | ORM | prisma 或 sqlalchemy（按语言挑）|
| E4 | Redis | redis/redis 文档 + ioredis 上手 |
| E5 | 向量库 | qdrant 或 chroma 二选一 |
| E6 | Docker | moby + 写 5 个 Dockerfile |
| E7 | K8s | kind + 跟着官方 tutorial |
| E8 | 可观测 | Prometheus + Grafana + Loki + k6 全套 |
| E9 | mini-Supabase 挑战 | 见上方 |
| E10 | 选定一项深入 | 任选一个 ⚫ 源码级仓库通读 |

---

> 本文配套：第 06 章「数据库与工程化」 · 后续章节：07 AI 基础、08 Agent。
