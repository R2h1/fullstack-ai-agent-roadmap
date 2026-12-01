---
title: SQL 与 PostgreSQL
type: weekly-tutorial
chapter: "06"
chapter_title: 数据库与工程化
order: 2
week: 1
duration: 1 周
estimated_hours: 22
difficulty: ⭐⭐⭐⭐
prerequisites:
  - "[[全栈学习路线/05-后端开发-FastAPI-Node/06-限流缓存日志]]"
goals:
  - 独立写出 JOIN / CTE / 窗口函数的复杂查询
  - 会用 jsonb / 数组 / 物化视图这些 PG 特色
  - 用 generate_series 造百万级测试数据
  - 会 OFFSET 深翻的替代方案（keyset 分页）
outputs:
  - 50 道 SQL 题
tags: [database, sql, postgresql, psql, joins, jsonb, window-function]
prev: "[[00-数据库工程化总纲]]"
next: "[[02-索引事务锁]]"
created: 2026-06-19
updated: 2026-12-01
---

# 第 01 篇 · SQL 与 PostgreSQL

## 一、为什么这周很重要

前 5 章你写的接口，所有数据都存在内存里或者 JSON 文件里，重启就没。**真实项目离不开数据库**：用户、订单、文章、评论，都得有个稳的地方放。这一周把 SQL 这门"40 多年没过时的语言"学透，后面 5 周才有根基。

---

## 二、数据库到底是什么

**类比**：把数据库想成"加了安全员的超大版 Excel"。

| 普通 Excel | 数据库 |
|---|---|
| 双击打开，谁都能改 | 必须用账号密码连 |
| 改坏了 Ctrl+Z | 事务 + 备份 + 日志 |
| 几万行就卡 | 几亿行还能毫秒查（有索引 + 缓存的前提下） |
| 不能多人同时改 | 锁机制保证并发安全 |
| 没有"关系" | 表与表之间用外键关联 |

**关系型 vs NoSQL**：

| 维度 | 关系型 (PostgreSQL/MySQL) | NoSQL (MongoDB/Redis) |
|---|---|---|
| 数据模型 | 表 + 行 + 列，有 schema | 文档 / 键值 / 列族 / 图 |
| 一致性 | 强一致，事务 ACID | 大多最终一致 |
| 扩展 | 垂直为主，分库分表麻烦 | 天然横向扩展 |
| 查询 | SQL，表达力极强 | 各家自定，复杂查询难 |
| 适合 | 业务系统、报表、金融 | 日志、缓存、海量 KV |

**结论**：90% 的项目首选 PostgreSQL，必要时再加 Redis 缓存、Elasticsearch 搜索、MongoDB 存 schemaless 数据。

---

## 三、安装 PostgreSQL（Docker 方式）

```bash
# Docker 起一个 PostgreSQL 18 容器：-d 后台运行，-e 设置环境变量（账号/密码/库名），-p 映射端口，-v 挂数据卷（数据落在卷里，容器删了也不丢）
# POSTGRES_USER / POSTGRES_PASSWORD / POSTGRES_DB 是 postgres 官方镜像认的环境变量名，写错了镜像会直接拒绝启动
docker run -d --name pg \
  -e POSTGRES_PASSWORD=devpass \
  -e POSTGRES_USER=dev \
  -e POSTGRES_DB=playground \
  -p 5432:5432 \
  -v pgdata:/var/lib/postgresql/data \
  postgres:18
```

进容器执行 psql：

```bash
# 进容器跑 psql 客户端：-U 指定用户，-d 指定库，连上就能敲 SQL
# -i 保持标准输入（不然敲的 SQL 传不进去），-t 分配伪终端（不然 psql 的输出会带一堆回车符）
docker exec -it pg psql -U dev -d playground
```

**psql 必会命令**：

| 命令 | 作用 |
|---|---|
| `\l` | 列出所有库 |
| `\c playground` | 切到某库 |
| `\dt` | 列出表 |
| `\d users` | 看表结构 |
| `\df` | 列函数 |
| `\du` | 列用户 |
| `\timing on` | 显示耗时 |
| `\x` | 切换横竖显示 |
| `\q` | 退出 |

**图形客户端**：DBeaver（免费，全能）、TablePlus（颜值高，付费）、pgAdmin（官方）。

---

## 四、数据类型速查

| 类型 | 说明 | 示例 |
|---|---|---|
| `integer` / `int` | 32 位整数 | `42` |
| `bigint` | 64 位 | 大流水号 |
| `numeric(10,2)` | 精确小数（钱必须用） | `199.99` |
| `real` / `double precision` | 浮点（有精度问题） | 科学计算 |
| `text` | 不限长度字符串 | 文章正文 |
| `varchar(n)` | 限长字符串 | 用户名 |
| `boolean` | true / false | 是否激活 |
| `date` | 年月日 | `2026-06-19` |
| `timestamp` / `timestamptz` | 时间戳，**带时区版本**优先 | `now()` |
| `uuid` | 全局唯一 ID | `gen_random_uuid()` |
| `jsonb` | 二进制 JSON，可索引 | `{"a":1}` |
| `text[]` | 数组 | `ARRAY['a','b']` |

**json vs jsonb**：一律优先 `jsonb`——解析后二进制存储，支持索引（GIN）、运算符丰富；
`json` 只存原文文本，保键序、写入略快，唯一场景是"审计式原样保留"。默认选 jsonb 不会错。

**踩坑**：
- 钱**永远不用 float**，用 `numeric`
- 时间统一存 `timestamptz`，应用层显示再转时区
- 字符串别写死 `varchar(20)`，业务一改就崩，用 `text` 配 CHECK 约束

---

## 五、DDL：建表改表

```sql
-- 建表：把约束直接写在表定义里，由数据库替你把关——比只在应用层校验更可靠
CREATE TABLE users (
  id          uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  -- UUID 主键：全局唯一，分布式/多库环境下不会像自增 id 那样冲突
  email       text NOT NULL UNIQUE,
  -- UNIQUE 约束：全表唯一，重复插入直接报错
  username    text NOT NULL UNIQUE,
  -- 存哈希值不是明文，PG 管不了这个，得靠应用层遵守
  password    text NOT NULL,
  -- CHECK 约束：age 必须落在 0~150，不满足就拒绝写入
  age         integer CHECK (age >= 0 AND age < 150),
  is_active   boolean NOT NULL DEFAULT true,
  -- DEFAULT：插入时不填这个字段，自动补默认值
  metadata    jsonb NOT NULL DEFAULT '{}'::jsonb,
  tags        text[] NOT NULL DEFAULT '{}',
  created_at  timestamptz NOT NULL DEFAULT now()
);

-- 加列
ALTER TABLE users ADD COLUMN bio text;

-- 改列类型（注意：§四刚说"别写死 varchar"，这里演示语法用 varchar，实际列建议 text + CHECK）
ALTER TABLE users ALTER COLUMN bio TYPE text;
ALTER TABLE users ADD CONSTRAINT bio_len CHECK (length(bio) <= 500);

-- 加约束
ALTER TABLE users ADD CONSTRAINT email_lower CHECK (email = lower(email));

-- 删表
DROP TABLE IF EXISTS users CASCADE;
```

**主外键示例**：

```sql
-- 建表：帖子表，演示外键和 ON DELETE CASCADE——作者被删，帖子跟着一起删
CREATE TABLE posts (
  -- bigserial：自增主键，比 uuid 小得多，外键索引它更快
  id         bigserial PRIMARY KEY,
  -- 外键：author_id 必须对应 users 里真实存在的行；ON DELETE CASCADE 决定父行没了子行怎么办
  author_id  uuid NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  title      text NOT NULL,
  body       text NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now()
);
```

`ON DELETE CASCADE` 表示父记录删除时，子记录跟着删；可改为 `RESTRICT`（禁止删）或 `SET NULL`。

---

## 六、DML：增删改

```sql
-- 下面这段：DML 三件套——INSERT 插入（含多行与 RETURNING）、UPDATE / DELETE 的 WHERE 必写、以及 UPSERT 的"有就改、没有就插"
-- 插入：一次插一行，列出要赋值的列，VALUES 给对应值
INSERT INTO users (email, username, password)
VALUES ('a@x.com', 'alice', 'hashed');

-- 一次插多行：VALUES 里每行逗号分隔，比多次 INSERT 省往返开销
INSERT INTO users (email, username, password) VALUES
  ('b@x.com', 'bob',   'h'),
  ('c@x.com', 'carol', 'h')
RETURNING id, username;   -- 返回插入后的字段（注意：它只返回本条 INSERT 的结果，不是全表）

-- 更新：SET 写"新值"，WHERE 圈定改哪些行——忘了 WHERE 就是全表改，生产事故
UPDATE users SET is_active = false WHERE email = 'a@x.com';

-- 删除：同样必须有 WHERE，这条删的是"一年前注册的用户"
DELETE FROM users WHERE created_at < now() - interval '1 year';

-- UPSERT（关键技能）：插入前先按 email 查重，冲突时转成更新，等价于"有就改、没有就插"
INSERT INTO users (email, username, password)
VALUES ('a@x.com', 'alice', 'h')
ON CONFLICT (email) DO UPDATE
  -- EXCLUDED 指"冲突时试图插入的那一行新值"，用它把新值写进已存在的行
  SET username = EXCLUDED.username,
      password = EXCLUDED.password;
```

`ON CONFLICT DO NOTHING` 是另一个常用变体，适合"有就跳过"。

### 批量造数：generate_series（后面所有性能实验的前提）

一行行 INSERT 造不出测试数据。PG 内置集合生成函数，秒级灌百万行：

```sql
-- 以下整块：批量造数的标准流程——建表 → 灌用户 → 灌帖子 → 灌评论 → 刷新统计，一个都不能少
-- 评论表（第 02 篇调优案例要用，先建好）
CREATE TABLE comments (
  id         bigserial PRIMARY KEY,
  post_id    bigint NOT NULL REFERENCES posts(id) ON DELETE CASCADE,
  author_id  uuid   NOT NULL REFERENCES users(id),
  body       text   NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now()
);

-- 500 个用户（uuid 直接生成，密码是假哈希）
-- generate_series(1, 500) 生成 1..500 的数字序列 i，配合 SELECT 一次性插入 500 行，不用写循环
INSERT INTO users (email, username, password)
SELECT 'u' || i || '@x.com', 'user' || i, 'fakehash'
FROM generate_series(1, 500) i;

-- 5 万篇推文：作者随机、时间随机散布在最近一年
-- (SELECT id FROM users ORDER BY random() LIMIT 1) 每次从 users 里随机挑一个作者；
-- make_interval(days => ...) 把随机天数转成时间间隔，从 now() 往回推，模拟真实时间分布
INSERT INTO posts (author_id, title, body, created_at)
SELECT (SELECT id FROM users ORDER BY random() LIMIT 1),
       'post ' || g.g, md5(g.g::text),
       now() - make_interval(days => (random() * 365)::int)
FROM generate_series(1, 50000) AS g(g);

-- 500 万评论：post_id 故意让分布不均（模拟热点文章）
-- 每条评论的作者、所属帖子、时间全部随机生成——分布不均才像真实数据，索引和 EXPLAIN 实验才有意义
INSERT INTO comments (post_id, author_id, body, created_at)
SELECT (SELECT id FROM posts ORDER BY random() LIMIT 1),
       (SELECT id FROM users ORDER BY random() LIMIT 1),
       'nice ' || g.g,
       now() - make_interval(hours => (random() * 8760)::int)
FROM generate_series(1, 5000000) AS g(g);

-- 造完必做：更新统计信息，否则优化器拿旧行数选错计划
ANALYZE;
```

> 💡 `ORDER BY random() LIMIT 1` 子查询在大表上很慢，造 500 万行前把 posts 换成
> `1 + (random() * 49999)::bigint` 直接取 id 更快——先跑通再优化，这也是本章的循环。

---

## 七、DQL：查询

```sql
-- 基础查询骨架：WHERE 过滤 → ORDER BY 排序 → LIMIT 限量。OFFSET 40 表示跳过前 40 行取 20 行（下节讲它的坑）
SELECT id, username, created_at
FROM users
WHERE is_active = true
  AND created_at > now() - interval '7 days'
  AND username ILIKE 'a%'
ORDER BY created_at DESC
LIMIT 20 OFFSET 40;
```

| 关键字 | 作用 |
|---|---|
| `WHERE` | 过滤 |
| `ILIKE` | 不区分大小写模糊匹配 |
| `IN (...)` | 列表 |
| `BETWEEN a AND b` | 范围（含两端） |
| `IS NULL` | 空判断（`= NULL` 是错的） |
| `ORDER BY x DESC NULLS LAST` | 排序 |
| `LIMIT / OFFSET` | 分页 |

### OFFSET 的坑与 keyset 分页（时间线翻页必学）

`OFFSET 100000` 的代价：数据库必须**先数过**前 10 万行再扔掉——翻得越深越慢，100 万推文的
时间线用 OFFSET 翻到 500 页就是灾难。社交产品全部用 **keyset（游标）分页**：记住上一页
最后一行的排序键，下一页从它继续：

```sql
-- 第一页：正常取最新 20 条（倒序：created_at 降序、id 降序做 tie-break，时间相同时顺序也稳定）
SELECT id, title, created_at FROM posts
ORDER BY created_at DESC, id DESC
LIMIT 20;

-- 下一页：把上一页最后一行的 (created_at, id) 传回来
-- 元组比较 (created_at, id) < ($1, $2)：两列按字典序整体比较，等价于"created_at 更小，或相等时 id 更小"，
-- 直接命中索引定位，数据库不用再"先数过前面所有行"
SELECT id, title, created_at FROM posts
WHERE (created_at, id) < ($1, $2)      -- 行比较，PG 支持元组 <
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

配合 `INDEX (created_at DESC, id DESC)`，每页都是索引定位，翻多深都是毫秒级。
API 上把 `$1,$2` 编码成不透明 `cursor` 返回给前端——04 篇 ORM 重写 Conduit 时列表接口就改成这个。

---

## 八、聚合与分组

```sql
-- 按天统计近 30 天发帖：date_trunc 把时间戳截断到天，count 聚合，HAVING 过滤"行数不够的天"
SELECT
  date_trunc('day', created_at) AS day,
  count(*)            AS total,
  count(DISTINCT author_id) AS authors,   -- DISTINCT：去重后再数作者数
  avg(length(body))   AS avg_len
FROM posts
WHERE created_at > now() - interval '30 days'
GROUP BY day
HAVING count(*) > 10   -- WHERE 先筛行、再分组，HAVING 在分组后按"组的结果"过滤
ORDER BY day;
```

**WHERE vs HAVING**：WHERE 在分组前过滤行，HAVING 在分组后过滤组。

---

## 九、JOIN：多表的灵魂

```
A = {1,2,3}     B = {2,3,4}

INNER JOIN  ：交集 → {2,3}
LEFT  JOIN  ：A 全留，B 没的填 NULL → {1,2,3} + B 填空
RIGHT JOIN  ：B 全留 → {2,3,4} + A 填空
FULL  JOIN  ：并集 → {1,2,3,4}
CROSS JOIN  ：笛卡儿积 → 9 行
SELF  JOIN  ：自己 join 自己（树形结构、上下级）
```

```sql
-- 下面三段示例用的辅助表，先建好造点数据（employees 自引用上级关系，categories 是树，exam 是成绩表）
CREATE TABLE employees (id int PRIMARY KEY, name text, manager_id int REFERENCES employees(id));
INSERT INTO employees VALUES (1,'ceo',NULL),(2,'cto',1),(3,'dev',2),(4,'dev',2);

CREATE TABLE categories (id int PRIMARY KEY, parent_id int REFERENCES categories(id), name text);
INSERT INTO categories VALUES (1,NULL,'前端'),(2,1,'React'),(3,2,'Hooks'),(4,NULL,'后端');

CREATE TABLE exam (username text, class int, score int, date date);
INSERT INTO exam VALUES ('a',1,90,'2026-01-01'),('b',1,90,'2026-01-02'),
                        ('c',1,80,'2026-01-03'),('d',2,70,'2026-01-01');
```

```sql
-- 下面这段：三种 JOIN 的对照——INNER 只留交集、LEFT 保留左表全部、LEFT + count 演示"没文章的人也能算进统计"
-- INNER：只要双方都有——用户有文章、文章有作者才出现在结果里
SELECT u.username, p.title
FROM users u
JOIN posts p ON p.author_id = u.id;

-- LEFT：用户即便没文章也保留，没文章的人 count(p.id) 得到 0（p.id 为 NULL，count 不计 NULL）
SELECT u.username, count(p.id) AS post_count
FROM users u
LEFT JOIN posts p ON p.author_id = u.id
GROUP BY u.id;

-- SELF JOIN：同一张表起两个别名，把"每个员工"和"他的上级"拼到一行（自引用表查询的标准姿势）
SELECT e.name, m.name AS manager
FROM employees e
LEFT JOIN employees m ON m.id = e.manager_id;
```

---

## 十、子查询、CTE、窗口函数

**子查询 + EXISTS**：

```sql
-- EXISTS：外层每取一个用户，就去子查询里判断"有没有他一天内发的文章"，有则保留该用户
-- 子查询里 SELECT 1 是惯例——只关心"有没有行"，不关心内容，写 1 最省
SELECT username FROM users u
WHERE EXISTS (
  SELECT 1 FROM posts p
  WHERE p.author_id = u.id AND p.created_at > now() - interval '1 day'
);
```

**CTE（推荐替代多层子查询，可读性飞起）**：

```sql
-- CTE：先用 WITH 给中间结果起名（active_users / recent_posts），主查询像引用普通表一样引用它们
-- 等价于把多层子查询拆成"写下来、再拼装"，可读性远好于嵌套
WITH active_users AS (
  SELECT id FROM users WHERE is_active
),
recent_posts AS (
  SELECT * FROM posts WHERE created_at > now() - interval '7 days'
)
-- 主查询：活跃用户 LEFT JOIN 近 7 天文章，统计每人发帖数（没发帖的活跃用户也会保留）
SELECT u.id, count(p.id)
FROM active_users u
LEFT JOIN recent_posts p ON p.author_id = u.id
GROUP BY u.id;
```

**递归 CTE**（树/图结构）：

```sql
-- 递归 CTE 两段式：锚点选"根节点"，递归体每轮把上轮结果的子节点接进来，直到没有子节点
WITH RECURSIVE tree AS (
  -- 锚点：parent_id IS NULL 的就是树的根，深度记 1
  SELECT id, parent_id, name, 1 AS depth FROM categories WHERE parent_id IS NULL
  UNION ALL
  -- 递归体：拿上一轮的树节点 tree，去 categories 里找它的子节点（c.parent_id = t.id），深度 +1
  SELECT c.id, c.parent_id, c.name, t.depth + 1
  FROM categories c JOIN tree t ON c.parent_id = t.id
)
SELECT * FROM tree ORDER BY depth, name;   -- 按深度逐层展开，就是整棵树的层级结构
```

**窗口函数**（"分组但不合并行"）：

```sql
-- 窗口函数：OVER 里定义"窗口"（按班级分区、按分数/日期排序），行本身全部保留，只是每行多算一个值
SELECT
  username,
  score,
  -- ROW_NUMBER：每个班级内按分数降序编号，1,2,3,4——同分也强行错开，适合做唯一排序键
  ROW_NUMBER()  OVER (PARTITION BY class ORDER BY score DESC) AS rn,
  -- RANK：同分同名次，但下一名跳号（1,2,2,4）
  RANK()        OVER (PARTITION BY class ORDER BY score DESC) AS rk,
  -- DENSE_RANK：同分同名次但不跳号（1,2,2,3）
  DENSE_RANK()  OVER (PARTITION BY class ORDER BY score DESC) AS drk,
  -- LAG/LEAD：取本行之前/之后第 1 行的分数，做"环比"用；PARTITION+ORDER 决定"前后"是按什么排的
  LAG(score, 1) OVER (PARTITION BY class ORDER BY date)       AS prev,
  LEAD(score,1) OVER (PARTITION BY class ORDER BY date)       AS next,
  -- 无 ORDER 的 OVER：对整个班级求总分，每行都带上自己班级的总分（行不合并）
  SUM(score)    OVER (PARTITION BY class)                     AS class_total
FROM exam;
```

| 函数 | 区别 |
|---|---|
| ROW_NUMBER | 1,2,3,4 永不重 |
| RANK | 1,2,2,4 同分跳号 |
| DENSE_RANK | 1,2,2,3 同分不跳号 |
| LAG/LEAD | 取前/后 N 行 |
| SUM/AVG OVER | 累计/分组聚合保留行 |

---

## 十一、jsonb 与数组

```sql
-- jsonb 查询三件套：@> 包含判断、-> 取字段、路径查询
-- @>：metadata 里是否"包含"指定的键值对，能走 GIN 索引，是 jsonb 过滤的主力
-- 包含
SELECT * FROM users WHERE metadata @> '{"vip": true}';

-- 取值：-> 返回 jsonb（还是 JSON），->> 返回 text（真正的字符串值，比较/拼接用 ->>）
-- 取值
SELECT metadata->'addr'->>'city' FROM users;

-- 路径查询：SQL/JSON 路径表达式，$.tags[*] 取出所有 tags 元素（返回多个行，要配合 unnest 处理）
-- 路径查询
SELECT jsonb_path_query(metadata, '$.tags[*]') FROM users;

-- 数组：ANY 判断"元素是否在数组里"，&& 判断"两个数组交集是否非空"
-- 数组
SELECT * FROM users WHERE 'admin' = ANY(tags);
SELECT * FROM users WHERE tags && ARRAY['admin','vip'];   -- 交集非空
```

**unnest：把数组炸成行**——话题热榜、标签统计全靠它：

```sql
-- posts 加个标签数组列，给部分文章打上不同标签（模拟真实数据的标签分布）
ALTER TABLE posts ADD COLUMN tags text[] DEFAULT '{}';
UPDATE posts SET tags = ARRAY['python','ai'] WHERE id % 7 = 0;
UPDATE posts SET tags = ARRAY['js','react']  WHERE id % 5 = 0;

-- 话题排行：一行多标签 → 用 unnest 炸开成多行（每个标签一行）→ 再 GROUP BY 统计
SELECT t.tag, count(*) AS cnt
FROM posts p, unnest(p.tags) AS t(tag)
GROUP BY t.tag
ORDER BY cnt DESC
LIMIT 10;
```

mini-twitter 的 #话题榜 就是这个查询加时间窗（`WHERE created_at > now() - interval '1 hour'`）。

---

## 十二、视图与物化视图

```sql
-- 视图：每次查都实时重算，看到的永远是源表最新数据；适合复用一段固定查询
-- 视图：每次查实时计算
CREATE VIEW v_active_user_post AS
SELECT u.id, u.username, count(p.id) AS posts
FROM users u LEFT JOIN posts p ON p.author_id = u.id
WHERE u.is_active GROUP BY u.id;

-- 物化视图：结果实际存盘，查它不重算（快），但数据会过时，要手动 REFRESH 才更新
-- 物化视图：结果存盘，要手动 REFRESH，适合慢报表
CREATE MATERIALIZED VIEW mv_daily_stats AS
SELECT date_trunc('day', created_at) AS d, count(*) FROM posts GROUP BY 1;

-- CONCURRENTLY 允许刷新时继续查询，但官方要求 MV 上必须有"无 WHERE 的 UNIQUE 索引"，先建：
CREATE UNIQUE INDEX ON mv_daily_stats (d);

REFRESH MATERIALIZED VIEW CONCURRENTLY mv_daily_stats;
```

---

## 十三、本周练习

1. **LeetCode SQL 50 题**（题单：官方「Top Interview 150」的 SQL 段 + 「76 道精选」里
   Easy/Medium 各挑一半，凑 50 道，从 175 组合两种表 / 176 第二高工资 开始按编号刷）
2. **SQLZoo** 主教程全过（SELECT basics → JOIN → More JOIN operations 等 12 个 track，
   重点把 JOIN 系列的 9 步做完）
3. 设计博客系统 schema：`users / posts / comments / tags / post_tags`，写出建表 SQL，
   用 §六 的 generate_series 造 100 条假数据，写 10 条业务 SQL（最热文章、近 7 天活跃作者…）
4. 用 jsonb 设计一个"动态表单提交"表，写 5 条查询

## 十四、Checklist

- [ ] 能在 5 分钟内用 Docker 起一个 PG，并用 psql 连上
- [ ] 默写 8 种数据类型适用场景
- [ ] 写得出 4 种 JOIN 并讲清差异
- [ ] CTE 替换嵌套子查询无压力
- [ ] 窗口函数能解决"组内 Top N"
- [ ] jsonb 至少会 3 种查询写法
- [ ] LeetCode SQL 通过 ≥ 50 道（与 outputs / T1 同口径）

下一周进入索引、事务、锁——把"会写 SQL"升级成"会写**快**的 SQL"。
