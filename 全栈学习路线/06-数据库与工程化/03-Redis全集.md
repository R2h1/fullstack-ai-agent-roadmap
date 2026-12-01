---
title: Redis 全集
type: weekly-tutorial
chapter: "06"
chapter_title: 数据库与工程化
order: 4
week: 3
duration: 1 周
estimated_hours: 20
difficulty: ⭐⭐⭐⭐
prerequisites:
  - "[[全栈学习路线/05-后端开发-FastAPI-Node/06-限流缓存日志]]"
  - 第 02 篇
goals:
  - 五种基本类型 + Stream 消费组全部实操过
  - 讲清 RDB/AOF/混合、哨兵 quorum、Cluster hash tag
  - 时间线读写扩散两种模型能画图对比
  - 限流/锁/排行榜/延迟队列/时间线 5 个 demo 跑通
outputs:
  - Redis 实战项目
tags: [redis, cache, distributed-lock, rate-limit, leaderboard, queue]
prev: "[[02-索引事务锁]]"
next: "[[04-ORM与迁移]]"
created: 2026-06-19
updated: 2026-12-01
---

# 第 03 篇 · Redis 全集

## 一、Redis 的位置

**类比**：PostgreSQL 是仓库，又大又结构化但拿东西要走过去；Redis 是你桌上的便利贴，**速度极快但容量小**。99% 的高并发场景缺的不是数据库，是**缓存层**。

Redis 还能干别的：分布式锁、限流、排行榜、消息队列、地理位置、签到、计数器…… 是后端工程师的瑞士军刀。

---

## 二、安装

```bash
# Docker 起 Redis 8：-p 映射端口（6379 是 Redis 默认端口），-v 挂数据目录（持久化文件落这里），
# redis-server --appendonly yes 让容器以"开 AOF 持久化"模式启动
docker run -d --name redis -p 6379:6379 \
  -v redisdata:/data \
  redis:8-alpine redis-server --appendonly yes
```

```bash
# 进容器开交互式客户端：PING 是"探活"命令，返回 PONG 说明服务正常
docker exec -it redis redis-cli
127.0.0.1:6379> PING
PONG
```

带密码起：`redis-server --requirepass devpass`，连：`redis-cli -a devpass`。

---

## 三、5 种基本数据类型

### 1. String（万能选手）

```bash
# String 常用命令：存取值、做计数、带过期时间写——后面分布式锁和限流都建立在这几个之上
SET name "alice"
GET name
SET counter 0
INCR counter           # 原子 +1（Redis 单线程执行，不会读改写之间被插队）
INCRBY counter 5
SETEX session 60 "tk"  # 60 秒过期（EX 秒级过期是 String 最常用用法）
SET key val NX EX 30   # 不存在才设置 + 30s 过期（分布式锁基础）
```

**用途**：缓存对象（JSON 序列化存）、计数器、分布式锁、限流。

### 2. List（双端链表）

```bash
# List 是双端队列：可以从左/右推、从左/右弹，能当消息队列和"最近 N 条"的容器
LPUSH q "task1" "task2"   # 左推（新任务放队头）
RPUSH q "task3"            # 右推（新任务放队尾）
LRANGE q 0 -1             # 查看全部（0 起，-1 是最后一个，切片语法同 Python）
RPOP q                     # 右弹（取队尾，即最早入队的任务）
BLPOP q 5                  # 阻塞弹：没有数据就等 5 秒，比反复空转轮询省资源
LLEN q
```

**用途**：消息队列（粗糙版）、最近 N 条记录（LPUSH + LTRIM）、时间线。

### 3. Hash（对象）

```bash
# Hash = 对象的字段表：一个 key 存一个对象，字段增删改不用整串重写，比把对象存成 String 更省
HSET user:1 name alice age 30 city beijing   # 一次设多个字段
HGET user:1 name
HGETALL user:1                                # 取全部字段
HINCRBY user:1 age 1                          # 字段级原子自增
```

**用途**：用对象式缓存代替"整个 JSON 反复序列化"。

### 4. Set（无序集合）

```bash
# Set 是无序且不重复的集合：成员唯一，集合运算（交/并/差）是它最大的价值
SADD tags "go" "rust" "python"
SISMEMBER tags "go"
SMEMBERS tags
SINTER tags1 tags2     # 交集（共同好友）
SUNION  tags1 tags2     # 并集
SDIFF   tags1 tags2     # 差集
```

**用途**：标签、共同好友、去重。

### 5. Sorted Set / ZSET（排行榜杀器）

```bash
# ZSET = 带分数的有序集合：按 score 排序，排行榜、延迟队列、时间窗查询全靠它
ZADD lb 100 alice 90 bob 95 carol   # 一次写入多个"成员:分数"
ZREVRANGE lb 0 9 WITHSCORES   # Top 10：0~9 是排名区间，WITHSCORES 把分数一起带出来
ZRANK   lb alice               # 名次（升序）
ZREVRANK lb alice              # 名次（降序，排行榜用这个）
ZINCRBY lb 5 alice             # 分数增量——点赞/扣分都这样加
ZRANGEBYSCORE lb 80 100        # 按分数区间取成员（80~100 分之间的）
```

**用途**：排行榜、延迟队列（用时间戳作 score）、按时间窗的最近 N 条。

---

## 四、高级类型

| 类型 | 命令前缀 | 典型场景 |
|---|---|---|
| **Stream** | XADD/XGROUP/XACK | Kafka 风格消息流，支持消费组（下面专节实操） |
| **HyperLogLog** | PFADD/PFCOUNT | 海量 UV 估算（标准误差 0.81%，单 key 固定约 12KB） |
| **Bitmap** | SETBIT/GETBIT | 签到、活跃标记（1 亿 offset ≈ 12MB，**单 key 单日**一张位图） |
| **Geo** | GEOADD/GEOSEARCH | "附近的人"、外卖派单 |
| **Bitfield** | BITFIELD | 多个紧凑整数共用 string |

```bash
# 签到 bitmap（offset 从 0 起：19 号是 offset 18）
SETBIT signin:202606:alice 18 1
GETBIT signin:202606:alice 18
BITCOUNT signin:202606:alice         # 当月签到天数

# Geo（GEORADIUS 自 6.2 起废弃，用 GEOSEARCH）
GEOADD bj 116.4 39.9 "tiananmen"
GEOSEARCH bj FROMLONLAT 116.4 39.9 BYRADIUS 5 km ASC COUNT 10 WITHCOORD WITHDIST
```

### Stream：消息队列的正解（T3 考点）

List 当队列只有"单消费者组"；要**多消费者分摊 + ACK + 重投 + 历史回溯**，用 Stream：

```bash
# 生产：XADD（* 让 Redis 生成 id）
XADD orders '*' user_id 42 action purchase item_id 7

# 建消费组（MKSTREAM 顺建流；从 0 开始收历史）
XGROUP CREATE orders grp1 $ MKSTREAM

# 消费：XREADGROUP 按组认领（block 5000ms = 长轮询）
XREADGROUP GROUP grp1 worker1 COUNT 10 BLOCK 5000 STREAMS orders '>'

# 处理完必须 ACK——不 ACK 的消息会留在 PEL（Pending List）等 XAUTOCLAIM 重投
XACK orders grp1 1699999999999-0

# 崩掉的 worker 的未 ACK 消息，别的 worker 接管
XAUTOCLAIM orders grp1 worker2 60000 0
```

语义 = **至少一次**（at-least-once）：worker 处理完但 ACK 前崩溃 → 重投 → 消费方要幂等
（用消息 id 去重）。这就是 Kafka 的核心模型，Redis 版够用中小项目。

```python
# redis-py asyncio 版（xreadgroup 返回 [(stream, [(id, fields), ...]), ...]，无新消息返回空）
# 下面这段：Stream 消费组的 asyncio 消费循环——长轮询取消息 → 处理 → ACK
async def consume():
    while True:
        # ">" 表示只取该组尚未投递过的新消息（不重投 PEL 里的），count 是单次条数上限
        resp = await redis.xreadgroup("grp1", "worker1", {"orders": ">"}, count=10, block=5000)
        # resp 为空说明 block 时间到了还没消息，继续下一轮循环即可
        for _stream, entries in resp or []:
            for msg_id, data in entries:
                await handle(data)
                await redis.xack("orders", "grp1", msg_id)   # 处理完必须 ACK
                # 至少一次语义：ACK 前崩溃会重投，handle 内部要靠 msg_id 做幂等去重
```

---

## 五、过期与淘汰

```bash
# 下面这段：给 key 设过期时间、查剩余寿命、撤销过期
# EXPIRE 的单位是秒，要更细的粒度用 PEXPIRE（毫秒）
EXPIRE key 60
# TTL 返回剩余秒数：-1 表示永不过期，-2 表示 key 已经不存在了
TTL key
# PERSIST 撤掉过期设置，key 变成常驻内存
PERSIST key
```

**淘汰策略**（内存满时怎么挑出去）：

| 策略 | 说明 |
|---|---|
| `noeviction` | 内存满直接报错（默认） |
| `allkeys-lru` | 所有 key 中 LRU |
| `allkeys-lfu` | 访问频率低的优先逐出（推荐） |
| `volatile-lru/lfu` | 仅设了过期的 key |
| `volatile-ttl` | 快过期的 key 优先 |
| `allkeys-random` / `volatile-random` | 随机 |

`maxmemory 2gb` + `maxmemory-policy allkeys-lfu` 是常用缓存配置。

---

## 六、持久化

| 方式 | 原理 | 优点 | 缺点 |
|---|---|---|---|
| **RDB** | 周期性快照 dump.rdb | 文件小、恢复快 | 丢数据可能多 |
| **AOF** | 追加每条写命令到日志 | 几乎不丢 | 文件大、恢复慢 |
| **混合**（推荐） | RDB + 增量 AOF | 兼顾两者 | 7.0+ 默认 |

`appendonly yes` + `appendfsync everysec`：每秒 fsync，最多丢 1 秒数据。

---

## 七、高可用

- **主从复制**：`REPLICAOF master_ip 6379`。副本默认 `replica-read-only yes`（只读；写会报
  `READONLY You can't write against a read only replica`——可配置放开但没人这么用）
- **Sentinel**（哨兵）：监控 + 自动故障切换。**3 个哨兵起步**（quorum 过半数才算"多数派
  同意主挂了"，2 个哨兵各信一边就分裂了）；客户端连哨兵拿当前主地址，不直连
- **Cluster**：原生分片，16384 个 slot 哈希分配到 N 个节点（每节点再带副本），
  `CLUSTER MEET` 组网、`redis-cli --cluster create` 一行建群

**Cluster 最大的考点——跨 slot 限制**：多 key 命令（MSET、事务、Lua 多 KEYS）要求所有 key
落同一个 slot，否则报 `CROSSSLOT`。解法：**hash tag** —— `{user:42}:name` 和 `{user:42}:feed`
只对花括号部分哈希，强制同槽。设计 key 命名时就该想好这件事。

小项目主从够，中型加哨兵，大型上 Cluster。

---

## 八、事务、乐观锁、Lua

### MULTI / EXEC

```bash
# Redis 事务：MULTI 开启"命令排队"，期间输入的命令不执行只入队，EXEC 一次性按序执行
MULTI
INCR counter
INCR counter
EXEC
```

注意：Redis 事务**不是 ACID**！EXEC 期间命令打包发送但**不能回滚**，不能中途看结果再决定。

### WATCH 乐观锁

```bash
# WATCH 乐观锁：先"盯着"balance，EXEC 提交时若发现它被别的客户端改过，整组事务返回 nil、不执行
WATCH balance
GET balance        # 假设是 100
MULTI
DECRBY balance 50
EXEC               # 如果中间 balance 被别人改了，EXEC 返回 nil
```

### Lua（原子执行，工程首选）

```lua
-- 扣减前先判断余额：KEYS[1] 是传入的键名（balance），ARGV[1] 是传入的参数（要扣的金额 50）
-- Redis 脚本是原子执行的：读-判断-写之间不会插入其他命令，这是它比 MULTI 事务更可靠的原因
-- decr_if_enough.lua
local cur = tonumber(redis.call('GET', KEYS[1]))
if cur and cur >= tonumber(ARGV[1]) then
  redis.call('DECRBY', KEYS[1], ARGV[1])
  return 1
end
return 0
```

```bash
# 从命令行执行 Lua 脚本：--eval 后面跟脚本路径，再列 KEYS（balance），逗号后是 ARGV（50）
redis-cli --eval decr_if_enough.lua balance , 50
```

**原子保证**：脚本期间 Redis 单线程不会插其他命令。

---

## 九、Pub/Sub vs Stream

| | Pub/Sub | Stream |
|---|---|---|
| 离线消息 | ❌ 不在线就丢 | ✅ 存历史，随时消费 |
| ACK / 重投 | ❌ 无 | ✅ 消费组 + PEL（§四已实操） |
| 适合 | 在线广播（05 章 04 篇 WS 跨进程分发就是它） | 任务消息、事件流 |

新代码优先用 Stream；Pub/Sub 只在"丢一条无所谓"的实时广播场景用。

---

## 十、客户端

**Python (redis-py)**：

```python
# redis-py asyncio 版：decode_responses=True 让返回值自动解码成 str，省去手动 decode
import redis.asyncio as redis

r = redis.Redis(host="localhost", port=6379, decode_responses=True)
await r.set("k", "v", ex=60)   # ex 是秒级过期，对应命令行 SETEX
v = await r.get("k")
```

**Node (ioredis)**：

```ts
// ioredis：不传参数默认连 localhost:6379；命令与 redis-cli 一一对应，写"EX"和 redis-py 的 ex 等价
import Redis from "ioredis";
const r = new Redis();
await r.set("k", "v", "EX", 60);
const v = await r.get("k");
```

---

## 十一、应用模式（重点）

### 1. 分布式锁（SETNX + 过期 + Lua 释放）

```python
# 分布式锁完整套路：加锁带随机 token + 过期时间（防死锁），释放用 Lua 校验 token（防误删别人的锁）
import uuid

LOCK_KEY = "lock:order:1001"

# 加锁：token 是这把锁的"身份凭证"，nx=True 表示 key 不存在才设置（抢锁），ex 兜底防死锁
async def acquire(timeout=10):
    token = str(uuid.uuid4())
    ok = await r.set(LOCK_KEY, token, nx=True, ex=timeout)
    return token if ok else None

# 释放锁的 Lua：只有"锁的值还等于我的 token"时才删——判断和删除原子完成，避免删到别人刚拿到的锁
RELEASE = """
if redis.call('GET', KEYS[1]) == ARGV[1] then
  return redis.call('DEL', KEYS[1])
else
  return 0
end
"""

async def release(token):
    await r.eval(RELEASE, 1, LOCK_KEY, token)
```

**为什么 Lua**：避免"我以为还是我的锁，但 GET 后 DEL 之前别人拿了"。

**生产建议**：redis-py 自带 `redis.lock.Lock`（`r.lock(name, timeout=10, blocking=True)`，
就是这套 SET NX + Lua 的封装），直接用即可；跨多 Redis 节点的 Redlock 争议较大，
先看 05 章 06 篇 §5 的 Kleppmann 批判再决定。

### 1.5 缓存模式（05 章已教，这里只补深度）

cache-aside / 穿透 / 雪崩 / 击穿和 Lua 滑窗限流在
[[全栈学习路线/05-后端开发-FastAPI-Node/06-限流缓存日志|05 章第 06 篇]]全部讲过——
本篇不重复，只补三个 05 章没讲的进阶点：

1. **一致性**：先更新 DB 再删缓存（Cache-Aside 的 delete 顺序），极端并发下仍可能脏——
   加"延迟双删"（更新后 500ms 再删一次）或订阅 binlog 异步失效（canal / PG 逻辑复制）
2. **热 key**：单个爆款 key 打爆一个分片 → 本地进程内缓存（cache 层前面再垫一层 dict/TTL 3s）
   或多副本打散（`key#{rand(3)}`）
3. **命中率测量**：`INFO stats` 的 `keyspace_hits` / `keyspace_misses`——mini-twitter 验收
   "> 90%"就靠它，见 §十一.6

### 2. 限流（令牌桶 / 滑动窗口 Lua）

```lua
-- KEYS[1] = key, ARGV[1] = capacity, ARGV[2] = rate(per sec), ARGV[3] = now
local data = redis.call('HMGET', KEYS[1], 'tokens', 'ts')
local tokens = tonumber(data[1]) or tonumber(ARGV[1])  -- 桶里当前令牌：没有记录就用容量满桶起步
local last = tonumber(data[2]) or tonumber(ARGV[3])     -- 上次刷新时刻：没有记录就从当前时刻开始算
local delta = (tonumber(ARGV[3]) - last) * tonumber(ARGV[2])  -- 相隔秒数 × 每秒补充速率 = 应补的令牌
tokens = math.min(tonumber(ARGV[1]), tokens + delta)   -- 补令牌，但封顶在容量上限（桶不会溢出）
if tokens >= 1 then
  tokens = tokens - 1   -- 放行：取走 1 个令牌
  redis.call('HMSET', KEYS[1], 'tokens', tokens, 'ts', ARGV[3])  -- 把新状态写回
  redis.call('EXPIRE', KEYS[1], 60)   -- 闲置的桶 60 秒自动过期，不占内存
  return 1
else
  return 0   -- 令牌不足，限流拒绝
end
```

### 3. 排行榜

```python
# 排行榜三件套：加分、取 Top10、查我的名次
await r.zincrby("lb:202606", 1, "alice")     # 加分（点赞数 +1，分数即名次依据）
top10 = await r.zrevrange("lb:202606", 0, 9, withscores=True)
my_rank = await r.zrevrank("lb:202606", "alice")   # ⚠️ 返回 0-based，展示给用户要 +1
```

**热门榜要"每分钟更新 + 会降温"**，裸计数不够——用**时间衰减打分**：

```python
# 热度衰减打分：越老的推文分越低，让"热门榜"自然降温，而不是老爆款永远霸榜
import time
DECAY = 3600   # 热度半衰期尺度（秒），调大变小气

# 公式：(点赞×3 + 评论×5) 按年龄的 1.5 次方衰减——互动越多分越高，时间越久分越低
def score(likes, comments, created_ts, now=None):
    now = now or time.time()
    age_h = (now - created_ts) / 3600
    return (likes * 3 + comments * 5) / (age_h + 2) ** 1.5   # 经典 Hacker News 式衰减

# 每次互动都重算这条推的 score
await r.zadd("hot:timeline", {tweet_id: score(l, c, ts)})
top = await r.zrevrange("hot:timeline", 0, 49, withscores=True)
```

配合 05 章 06 篇 §7 的 ARQ cron 每分钟跑一次全量重算（或只对活跃推文增量算），就是
mini-twitter 的"热门排行榜（每分钟更新）"。

### 4. 延迟队列

```python
# 延迟队列 = ZSET 的 score 存"执行时间戳"：到期前任务安静躺着，worker 只捞 score 已到的
# 投递：score = 执行时间戳（60 秒后该执行）
await r.zadd("delayq", {payload: time.time() + 60})

# 消费 worker（轮询）：每秒扫一次"已到期"的任务
while True:
    now = time.time()
    items = await r.zrangebyscore("delayq", 0, now, start=0, num=10)
    for it in items:
        # 用 ZREM 抢占（多 worker 防重）：ZREM 返回 1 才说明是自己抢到的，再去处理
        if await r.zrem("delayq", it):
            await handle(it)
    await asyncio.sleep(1)
```

### 5. 短链

```python
# 短链生成：对原始 URL 取 md5 的前 6 字节，base64 编成短码当 key，映射存进 Redis
# 同一条 URL 永远得到同一个短码（幂等），碰撞概率在这个长度下可以忽略
import hashlib, base64

async def shorten(url):
    h = hashlib.md5(url.encode()).digest()[:6]
    code = base64.urlsafe_b64encode(h).decode().rstrip("=")
    await r.set(f"short:{code}", url)
    return code
```

### 6. 时间线：读扩散 vs 写扩散（mini-twitter 的灵魂问题）

"我发一条推，关注我的 10 万粉丝首页都要看到它"——怎么实现？这是社交产品后端的第一架构题：

| | 读扩散（拉模型） | 写扩散（推模型 / fanout-on-write） |
|---|---|---|
| 做法 | 时间线只存自己的推；刷首页时现查"我+关注的人"的推合并排序 | 发推时立刻把推文 id 写进**每个粉丝**的收件箱 ZSET |
| 读成本 | 高（关注 1000 人 = 1000 路查询 + 归并） | **O(1)**（读自己的收件箱一个 ZREVRANGEBYSCORE） |
| 写成本 | 低（插一条就完） | 高（10 万粉丝 = 10 万次写，大 V 发推卡死） |
| 适合 | 关注多、发得少 | 发得少、粉丝中等 |

**生产答案是混合（推拉结合）**：

```python
# 混合推拉的时间线实现：普通用户走写扩散（发推时进粉丝收件箱），大 V 走读扩散（读时现拉）
# 普通用户：写扩散，推给粉丝收件箱
async def fanout(tweet_id, ts):
    # sscan_iter 增量遍历粉丝集合（粉丝量大时比 SMEMBERS 一次性拉完省内存）
    async for uid in r.sscan_iter(f"followers:{author_id}"):
        await r.zadd(f"inbox:{uid.decode()}", {str(tweet_id): ts})
        await r.zremrangebyrank(f"inbox:{uid.decode()}", 0, -1001)  # 收件箱只留最近 1000 条

# 大 V（粉丝 > 10 万）：不推，读时现拉（读扩散兜底）
async def get_timeline(uid):
    inbox = await r.zrevrange(f"inbox:{uid}", 0, 20)          # 推的部分：自己收件箱的最新 20 条
    bigv  = await r.smembers(f"following_bigv:{uid}")         # 拉的部分：我关注的大 V 名单
    live  = await merge_and_sort(inbox, fetch_posts(bigv))    # 合并按时间倒序
    return live
```

**命中率 > 90% 怎么量**：`INFO stats` 里 `keyspace_hits / (keyspace_hits + keyspaces_misses)`
——验收时把这条算进 README。冷粉丝（三天没来）的收件箱过期后走读扩散重建，是常见的第三层优化。

> 这道题没有标准答案，只有权衡——面试问"设计 Twitter 时间线"，能讲清这张表 + 混合方案就赢了 90% 的候选人。

---

## 十二、本周实战

写一个 `redis-toolbox` 项目，包含 5 个子模块：

1. **限流器**：FastAPI 中间件，令牌桶 Lua，QPS 限 10
2. **分布式锁**：上面那段，写单测验证 100 并发只有 1 个拿到
3. **排行榜**：CLI 程序，加分 + 查询 Top10 + 查我名次（记得 +1）
4. **延迟队列**：`enqueue(payload, delay_sec)` + worker，验证 60 秒后消费到
5. **时间线**：§十一.6 的混合推拉——100 个假用户造收件箱，验证大 V 发推不卡、普通关注读 O(1)

加 README，附性能测试结果（locust 跑限流接口，脚本见 05 章第 06 篇实战）。

---

## 十三、Checklist

- [ ] 5 种基本类型每种说出 2 个真实业务用法
- [ ] Stream 消费组跑通：XADD → XREADGROUP → XACK，杀掉 worker 验证 XAUTOCLAIM 接管
- [ ] 写得出"加锁、释放锁"完整 Lua
- [ ] 知道 Pub/Sub 和 Stream 何时选哪个
- [ ] 说清 Cluster 的 CROSSSLOT 限制和 hash tag 解法
- [ ] RDB / AOF / 混合 区别清晰
- [ ] 哨兵和 Cluster 区别讲得清
- [ ] 限流、锁、排行榜、延迟队列、时间线 5 个 demo 跑通
- [ ] 读扩散 vs 写扩散能画两张图讲给同事听

下一周回到关系型数据库，但用 **ORM** 让代码层不再写裸 SQL。
