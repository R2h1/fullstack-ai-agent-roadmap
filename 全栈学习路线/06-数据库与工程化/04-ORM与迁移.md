---
title: ORM 与迁移
type: weekly-tutorial
chapter: "06"
chapter_title: 数据库与工程化
order: 5
week: 4
duration: 1 周
estimated_hours: 20
difficulty: ⭐⭐⭐⭐
prerequisites:
  - 第 03 篇
goals:
  - 用 Mapped[] 新风格写全 6 种关系（含自引用与单表继承多态）
  - async 会话下正确规避 lazy load（selectinload / lazy=raise）
  - Alembic 迁移全流程，含 async env.py 与改名不丢数据
  - 把 05 章 Conduit（SQLModel+SQLite）重写成 SQLAlchemy 2.0 + PG + Alembic
outputs:
  - 重构 05 章项目
tags: [orm, sqlalchemy, alembic, migration, n+1, drizzle, prisma]
prev: "[[03-Redis全集]]"
next: "[[05-向量数据库与全文搜索]]"
created: 2026-06-19
updated: 2026-12-01
---

# 第 04 篇 · ORM 与迁移

## 一、ORM 是什么

**类比**：你在中国，对方在法国，ORM 是同声传译——你说 Python（对象），数据库听 SQL；它中间翻译。

```python
# 下面这段：同一段 ORM 代码与它被翻译成的 SQL 对照——对象操作 vs 关系型语句
# 你写：
user = await session.get(User, 1)
user.name = "alice"
await session.commit()

# ORM 翻译成：
SELECT * FROM users WHERE id = 1;
UPDATE users SET name = 'alice' WHERE id = 1;
```

**好处**：
- 代码层面对象化，IDE 补全、类型检查
- schema 改了，迁移工具自动生成 ALTER
- 切数据库（PG ↔ MySQL）改一行配置

**坏处**：
- 一不小心 N+1 查询，性能崩
- 复杂 SQL 用 ORM 写得比裸 SQL 还啰嗦
- 多一层抽象，调试时多一层堆栈

**结论**：日常 CRUD 用 ORM，复杂报表/性能瓶颈处用裸 SQL（ORM 都支持 `text()` 转写）。

---

## 二、SQLAlchemy 2.0 新风格

2.0 把 **`select()` + `execute()` 定为唯一推荐风格**（老 `Query` API 进入维护/弃用通道），
并引入 `Mapped[T]` 类型注解。

### 安装

```bash
# SQLAlchemy 2.0（带 asyncio 支持）+ asyncpg 驱动 + Alembic 迁移工具，一套装齐
pip install "sqlalchemy[asyncio]>=2.0" asyncpg alembic
```

### Engine + Session

```python
# db.py：Engine 是"连接池 + 引擎"（管怎么连库），Session 是"一次操作的会话"（管事务边界）
# db.py
from sqlalchemy.ext.asyncio import create_async_engine, async_sessionmaker, AsyncSession

DATABASE_URL = "postgresql+asyncpg://dev:devpass@localhost:5432/playground"

engine = create_async_engine(
    DATABASE_URL,
    echo=False,            # 调试改 True 看 SQL
    pool_size=20,
    max_overflow=10,
    pool_pre_ping=True,    # 防"已断开"连接
    pool_recycle=1800,
)

SessionLocal = async_sessionmaker(engine, expire_on_commit=False, class_=AsyncSession)
# expire_on_commit=False：commit 后对象不"过期"，后续还能直接读属性，不用重新查库

# FastAPI 依赖注入用的会话工厂：每个请求进来开一个 Session，用完自动关
async def get_session():
    async with SessionLocal() as s:
        yield s
```

### 模型定义

```python
# models.py：三个模型类 + 多对多中间表。Mapped[T] 是类型注解，SQLAlchemy 据此生成表结构和类型检查
# models.py
from datetime import datetime
import uuid
from sqlalchemy import String, Integer, ForeignKey, Boolean, Text, UniqueConstraint, Index, DateTime, text
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column, relationship
from sqlalchemy.dialects.postgresql import UUID, JSONB

class Base(DeclarativeBase):
    pass

class User(Base):
    __tablename__ = "users"

    id:         Mapped[uuid.UUID] = mapped_column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    email:      Mapped[str]       = mapped_column(String(255), unique=True, index=True, nullable=False)
    username:   Mapped[str]       = mapped_column(String(50),  unique=True, nullable=False)
    password:   Mapped[str]       = mapped_column(String(200), nullable=False)
    is_active:  Mapped[bool]      = mapped_column(Boolean, default=True, nullable=False)
    created_at: Mapped[datetime]  = mapped_column(DateTime(timezone=True), server_default=text("now()"), nullable=False)
    # ⚠️ 别用 default=datetime.utcnow：3.12 起已弃用，且 naive 时间存 timestamptz 列是经典坑。
    #    交给数据库 now()（server_default）或写 default=lambda: datetime.now(UTC)

    posts: Mapped[list["Post"]] = relationship(back_populates="author", cascade="all, delete-orphan")
    # back_populates 是双向对称声明：User.posts ↔ Post.author 互指；
    # cascade="all, delete-orphan"：删用户时其文章跟着删（对应 SQL 的 ON DELETE CASCADE）

class Post(Base):
    __tablename__ = "posts"

    id:         Mapped[int]  = mapped_column(primary_key=True)
    author_id:  Mapped[uuid.UUID] = mapped_column(ForeignKey("users.id", ondelete="CASCADE"), index=True)
    title:      Mapped[str]  = mapped_column(String(200), nullable=False)
    body:       Mapped[str]  = mapped_column(Text, nullable=False)
    created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=text("now()"), index=True)

    author: Mapped["User"] = relationship(back_populates="posts")
    # secondary 指向多对多中间表：查 post.tags 时 SQLAlchemy 自动走 post_tags 表拼关系
    tags:   Mapped[list["Tag"]] = relationship(secondary="post_tags", back_populates="posts")

    # 表级附加约束：复合索引（覆盖"某作者按时间查文章"）+ 复合唯一（同一作者不能有重名文章）
    __table_args__ = (
        Index("ix_post_author_created", "author_id", "created_at"),
        UniqueConstraint("author_id", "title", name="uq_author_title"),
    )

class Tag(Base):
    __tablename__ = "tags"
    id:   Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(50), unique=True)
    posts: Mapped[list["Post"]] = relationship(secondary="post_tags", back_populates="tags")

class PostTag(Base):
    __tablename__ = "post_tags"
    post_id: Mapped[int] = mapped_column(ForeignKey("posts.id", ondelete="CASCADE"), primary_key=True)
    tag_id:  Mapped[int] = mapped_column(ForeignKey("tags.id",  ondelete="CASCADE"), primary_key=True)
```

### 关系类型

| 关系 | 模型写法 |
|---|---|
| **one-to-many** | parent: `relationship(...)`；child: `ForeignKey + back_populates` |
| **many-to-one** | 上面的反面 |
| **many-to-many** | 中间表 + `secondary=` |
| **one-to-one** | `relationship(uselist=False)` 或外键加 unique |
| **自引用**（关注表/评论树） | 同表外键 `ForeignKey("users.id")` + `remote_side` |
| **多态**（单表继承） | 一张表存多种子类型，`polymorphic_on` 判别列 |

> 两种多对多写法怎么选：中间表**只有两个外键** → `secondary="post_tags"` 字符串即可
> （`post.tags` 直接拿到 Tag 对象）；中间表**要带附加列**（权重、时间、谁加的）→
> 定义 PostTag 模型类，走 `Post.tags → via PostTag` 两段关系。Conduit 的 favorites
> 带 created_at，属于后者。

### 自引用多对多：Follow（Conduit / mini-twitter 都躲不开）

```python
# 自引用多对多：follows 表的两列都指向 users，靠 primaryjoin/secondaryjoin 区分"我关注的人"和"关注我的人"
class Follow(Base):
    __tablename__ = "follows"
    follower_id: Mapped[uuid.UUID] = mapped_column(
        ForeignKey("users.id", ondelete="CASCADE"), primary_key=True)
    followee_id: Mapped[uuid.UUID] = mapped_column(
        ForeignKey("users.id", ondelete="CASCADE"), primary_key=True)
    created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=text("now()"))

class User(Base):
    # ... 前面的字段不变，加两段关系：
    # following：从"我"出发，经 follows.follower_id 找到我关注的人
    following: Mapped[list["User"]] = relationship(
        secondary="follows",
        # primaryjoin：起点（User.id）连到中间表哪列（follower_id=我）；secondaryjoin：中间表哪列连到终点（followee_id=对方）
        primaryjoin="User.id == Follow.follower_id",
        secondaryjoin="User.id == Follow.followee_id",
        back_populates="followers",
    )
    # followers：方向反过来——从中间表 followee_id 连到"关注我的人"。两段 join 写反，关注和粉丝就互换了
    followers: Mapped[list["User"]] = relationship(
        secondary="follows",
        primaryjoin="User.id == Follow.followee_id",
        secondaryjoin="User.id == Follow.follower_id",
        back_populates="following",
    )

# 用法：我关注了谁 / 谁关注了我
from sqlalchemy.orm import selectinload
stmt = select(User).options(selectinload(User.following)).where(User.id == me)

# ⚠️ async 下别写 alice.following.append(bob)——集合未加载时触发 lazy load，
#    直接抛 MissingGreenlet。加关注的正确姿势是直接写关联表：
s.add(Follow(follower_id=alice.id, followee_id=bob.id))
```

自引用的坑全在 `primaryjoin / secondaryjoin` 的方向——写反了"关注"变"粉丝"。
跑通 `user.following.append(other)` 后查 `other.followers` 验证方向。

### 多态：单表继承（大纲承诺的"多态"）

通知系统经典题：站内信 / 推送 / 邮件三种通知，字段 80% 相同——一张 `notifications` 表 +
判别列，SQLAlchemy 原生支持：

```python
# 单表继承：一张 notifications 表存三种通知，子类只写自己多出来的字段；
# 判别列 type 上挂 polymorphic_on，查询时按它自动还原成对应子类
class Notification(Base):
    __tablename__ = "notifications"
    id: Mapped[int] = mapped_column(primary_key=True)
    user_id: Mapped[uuid.UUID] = mapped_column(ForeignKey("users.id"), index=True)
    created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=text("now()"))
    type: Mapped[str] = mapped_column(String(20))          # 判别列
    __mapper_args__ = {"polymorphic_on": type, "polymorphic_identity": "base"}

class InAppNotification(Notification):
    body: Mapped[str] = mapped_column(Text)
    read: Mapped[bool] = mapped_column(default=False)
    __mapper_args__ = {"polymorphic_identity": "inapp"}

class PushNotification(Notification):
    device_token: Mapped[str] = mapped_column(String(200))
    __mapper_args__ = {"polymorphic_identity": "push"}

# 查询自动分派子类：
# select(Notification) 查出来的行，SQLAlchemy 按判别列自动还原成 InAppNotification / PushNotification 实例
rows = (await session.execute(
    select(Notification).where(Notification.user_id == me)   # 拿到的是 InApp/Push 实例
)).scalars().all()
# 只查一种：with_polymorphic（判别列过滤，实测可用写法）
from sqlalchemy.orm import with_polymorphic
inapp = with_polymorphic(Notification, InAppNotification)
rows = (await session.execute(
    select(inapp).where(inapp.type == "inapp")
)).scalars().all()
```

继承策略三选一：**单表**（上面这种，无 NULL 稀疏、查得快，字段重叠多时首选）/
**联结表**（每子类一张表 + 基类表 JOIN，子类字段差异大时用，SQLAlchemy 同样原生支持）/
**具体表**（每个子类独立整表，无基类表，少用）。对照：Django 没有内建多态，
Prisma 干脆不支持——这是 SQLAlchemy 表达力的卖点之一。

---

## 三、查询

```python
# 下面这段：SQLAlchemy 2.0 六大查询写法——主键取对象、条件排序分页、JOIN、聚合、分组、原生 SQL
from sqlalchemy import select, func
from sqlalchemy.orm import selectinload, joinedload

# 1. 主键拿对象
user = await session.get(User, user_id)

# 2. select where order limit
stmt = (select(Post)
        .where(Post.author_id == author_id)
        .order_by(Post.created_at.desc())
        .limit(20))
posts = (await session.execute(stmt)).scalars().all()

# 3. JOIN：select(Post, User) 联合查，join 指定连接条件，结果每行是 (post, user) 元组
stmt = (select(Post, User)
        .join(User, Post.author_id == User.id)
        .where(User.is_active == True))
rows = (await session.execute(stmt)).all()
for post, user in rows: ...

# 4. 聚合
stmt = select(func.count()).select_from(Post).where(Post.author_id == author_id)
total = (await session.execute(stmt)).scalar_one()

# 5. group by
stmt = (select(User.id, func.count(Post.id))
        .join(Post, isouter=True)
        .group_by(User.id))

# 6. 原生 SQL
from sqlalchemy import text
rows = await session.execute(text("SELECT * FROM users WHERE email = :e"), {"e": "a@x.com"})
```

---

## 四、N+1 问题诊断与解决

**问题模式**：

```python
# 下面这段：N+1 的典型现场——查出 20 个用户后逐个访问关系属性，每次访问都发一条 SQL
users = (await session.execute(select(User).limit(20))).scalars().all()
for u in users:
    print(u.username, len(u.posts))   # u.posts 是未加载的集合 → 触发 lazy load
```

同步 Session 下这是经典的 **1 + 20 次 SQL**；**async 下更狠——直接抛
`MissingGreenlet: greenlet_spawn has not been called`**（惰性加载要在同步上下文做 IO，
async 不允许）。实测过的两种应对：

```python
# 下面这段：async 下用 selectinload 显式预加载关系，把 N+1 的 21 条 SQL 压成 2 条
# async 正解：查询时显式预加载，集合已在内存
stmt = select(User).options(selectinload(User.posts)).limit(20)
users = (await session.execute(stmt)).scalars().all()
for u in users:
    print(u.username, len(u.posts))   # 2 条 SQL 搞定
```

> 结论记牢：**async 项目里 lazy="select" 等于禁用**——所有关系访问都必须显式
> `selectinload / joinedload`，或者干脆 `lazy="raise"` 让漏写预加载的地方立刻炸给你看
> （推荐全局配置，比线上 MissingGreenlet 友好）。

**加载策略**：

| 策略 | 行为 | 适合 |
|---|---|---|
| **lazy**（默认） | 用到才查；**async 下访问即抛 MissingGreenlet** | 只在同步代码里可用 |
| **select** | 同上 | 不推荐 |
| **joined** | LEFT JOIN 一次拉到 | one-to-one 或子集小（一对多会乘行数） |
| **subquery** | 子查询 | 较老方案 |
| **selectin** | `IN (id, id, ...)` 二次查询 | **one-to-many 推荐** |

```python
# 下面这段：单查询加载策略 joinedload——一次 JOIN 拉完，但 one-to-many 会把行数乘开
# 或单查询 joinedload（注意 one-to-many 会乘行数，集合结果要 .unique()）
stmt = select(User).options(joinedload(User.posts)).limit(20)
```

`echo=True` 启动看实际 SQL 是定位 N+1 的最快方法。

---

## 五、Alembic 迁移

```bash
# 生成 alembic 目录骨架（alembic.ini 配置 + versions/ 存迁移脚本 + env.py 迁移运行时）
alembic init alembic
```

改 `alembic.ini` 的 `sqlalchemy.url`，改 `env.py` 把 `target_metadata = Base.metadata`。

> ⚠️ **async 必踩坑**：项目用 `postgresql+asyncpg://` URL，默认 env.py 模板是同步引擎，
> `alembic revision --autogenerate` 直接报错。把 env.py 的 run_migrations 改成异步版：

```python
# alembic/env.py（异步模板核心两段）：项目用 asyncpg 驱动，迁移引擎也必须是异步的，否则 autogenerate 直接报错
# alembic/env.py（异步模板核心两段）
from sqlalchemy.ext.asyncio import async_engine_from_config
from sqlalchemy import pool

def run_migrations_offline(): ...   # offline 模式不变（生成 SQL 不连库）

async def run_async_migrations():
    connectable = async_engine_from_config(
        config.get_section(config.config_ini_section, {}),
        prefix="sqlalchemy.",          # 从 ini 里读 sqlalchemy.url 等配置
        poolclass=pool.NullPool,       # 迁移是短任务，用空池：用完即断，不保留常驻连接
    )
    async with connectable.connect() as connection:
        await connection.run_sync(do_run_migrations)   # 迁移本体是同步 API，run_sync 包一层
    await connectable.dispose()

def run_migrations_online():
    asyncio.run(run_async_migrations())   # 同步入口里用 asyncio.run 起异步迁移
```

（完整模板见 Alembic 官方 docs 的 async 例程；`sqlalchemy.url` 写在 alembic.ini 或用
`env.py` 里从环境变量读——生产从环境变量读，别把连接串提交进 git。）

### 自动生成

```bash
# 迁移全流程五连：autogenerate 生成迁移 → upgrade 应用到最新 → downgrade 回退一步 → 查当前版本 → 看历史
alembic revision --autogenerate -m "create users and posts"
alembic upgrade head
alembic downgrade -1
alembic current
alembic history
```

**重要**：autogenerate **不是万能**：
- 改列类型：可能漏，要手工补
- 列改名：会被识别成 drop + add，**数据会丢**！手动改成 `op.alter_column(...)`
- 自定义类型 / 枚举：要手工处理

### 数据迁移

```python
# 下面这段：迁移脚本里的数据迁移套路——加列 → 回填历史数据 → 收紧约束，三步走
# 迁移脚本里不只是改结构，还能顺手改数据：先加列 → 回填历史数据 → 再收紧为非空
def upgrade():
    op.add_column("users", sa.Column("display_name", sa.String(50)))
    # 数据迁移
    # op.execute 直接跑裸 SQL 回填：先加列是空的，得靠这条 UPDATE 把老数据填进去
    op.execute("UPDATE users SET display_name = username")
    # 回填完才能加 NOT NULL，否则存量行是 NULL 会直接报错
    op.alter_column("users", "display_name", nullable=False)
```

---

## 六、连接池与读写分离

```python
# 读写分离：主库负责写、只读副本负责读，两套路子分开建。pool_size 按"压力来源"给：读多所以读库给更大池
# 主库
write_engine = create_async_engine(DATABASE_URL_WRITE, pool_size=20)
# 只读库（多个）
read_engine  = create_async_engine(DATABASE_URL_READ,  pool_size=40)

WriteSession = async_sessionmaker(write_engine, expire_on_commit=False)
ReadSession  = async_sessionmaker(read_engine,  expire_on_commit=False)

# 推荐：应用层显式路由——语义清楚，不会和 autobegin 打架
# 读接口拿 ReadSession（查副本，省主库压力）；写接口拿 WriteSession（必须走主库）
async def list_articles(...):
    async with ReadSession() as s:      # 只读接口拿 ReadSession
        return (await s.execute(stmt)).scalars().all()

async def create_article(...):
    async with WriteSession() as s:     # 写接口拿 WriteSession
        ...
```

> 网上常见的"覆写 `Session.get_bind()` 自动分流"写法在 2.0 有个坑：**session autobegin**
> 使得执行 SELECT 时 `in_transaction()` 已为 True，按"是否在事务内"判读写的路由
> 永远走主库。真要自动路由得靠 `bind_arguments` 传标记，复杂度不值——
> **显式两个 sessionmaker 是工程上更稳的答案**。读写分离本身是"读副本延迟"换来的，
> 注册完立刻查自己资料这种场景要强制走主库，别忘了。

**连接池配置起点**（经验值，以压测为准）：
- `pool_size`：常驻连接数，CPU 核数 × 2 起步
- `max_overflow`：突发额外连接，pool_size 的 50%
- `pool_pre_ping=True`：防"中间网络断了"
- `pool_recycle=1800`：30 分钟回收一次

---

## 七、Drizzle 进阶（基础在 05 章第 05 篇 §8，这里只讲增量）

05 章已经教过 schema / 五种查询 / drizzle.config / migrate——本节直接上 Hono 版
Conduit 会用到、但 05 章没讲的四个进阶点。

### 1. relations()：声明式关系查询（Drizzle 的招牌）

```ts
// schema.ts 续：relations() 声明"这个表能顺带查出哪些关联表"，many/one 标注方向（一对多 / 多对一）
// schema.ts 续
import { relations } from "drizzle-orm";

// 用户侧：一个用户有多个 post、多条 follow
export const usersRelations = relations(users, ({ many }) => ({
  posts: many(posts),
  // relationName：follows 表两列都指 users，用这个名字区分"我是 follower"和"我是 followee"
  follows: many(follows, { relationName: "follower" }),
}));

// 文章侧：一篇文章对应一个作者（one）、多条评论（many）
export const postsRelations = relations(posts, ({ one, many }) => ({
  author: one(users, { fields: [posts.authorId], references: [users.id] }),
  comments: many(comments),
}));
```

```ts
// 查询：一次拿"用户 + TA 的前 5 篇推"，Drizzle 自动拼 JOIN/子查询
const data = await db.query.users.findMany({
  with: { posts: { limit: 5 } },          // 嵌套加载，替代手写 JOIN
  where: eq(users.email, "a@x.com"),
});
// data[0].posts —— 类型自动是 Post[]，无需 .unique() 之类后处理
```

### 2. $inferSelect / $inferInsert：表类型白送

```ts
// 从表定义直接推导 TS 类型，不用手写 interface：$inferSelect 是"查出来有的字段"（含 id），
// $inferInsert 是"插入时能给的字段"（id 由数据库生成，可缺省）
type User    = typeof users.$inferSelect;   // 带 id（查出来的行）
type NewUser = typeof users.$inferInsert;   // id 可缺省（插入用）
```

FastAPI 侧对应 Pydantic 的 UserOut / UserCreate 双模型——Drizzle 从表定义直接推导，零重复。

### 3. 动态条件拼装（列表接口的过滤参数）

```ts
// 列表接口的动态过滤：把可选条件收集进数组，有值才加，最后 and(...) 拼成一个 WHERE
import { type SQL, and, eq, gte, ilike } from "drizzle-orm";

const conds: SQL[] = [];
if (q.author)   conds.push(eq(posts.authorId, q.author));        // 精确匹配作者
if (q.since)    conds.push(gte(posts.createdAt, new Date(q.since)));  // 时间下界
if (q.search)   conds.push(ilike(posts.title, `%${q.search}%`));      // 标题模糊匹配

const rows = await db.select().from(posts)
  .where(conds.length ? and(...conds) : undefined)   // 一个条件都没有就不过滤
  .limit(20);
```

### 4. 事务 + push/studio 两个工作流命令

```ts
// 事务：db.transaction 回调里拿到 tx（绑定同一个事务的连接），任一条失败整体回滚
await db.transaction(async (tx) => {
  const [p] = await tx.insert(posts).values({ title, body, authorId }).returning();
  await tx.insert(follows).values({ followerId: me, followeeId: p.authorId });
});   // 任一失败整体回滚，对照 SQLAlchemy 的 session 事务语义
```

```bash
# drizzle-kit 两个工作流命令：push 是开发期草稿，studio 是可视化查看
# push：把 schema 直接推到数据库，不生成迁移文件，开发期迭代最快，但没法回滚、也不适合上生产
pnpm drizzle-kit push    # 开发期：schema 直推数据库，不生成迁移文件（快糙猛）
# studio：起一个本地网页看表和改数据，像 DataGrip 一样翻表
pnpm drizzle-kit studio  # 浏览器打开你的库，像 DataGrip 一样翻表
```

工作流：开发用 push 迭代，**上生产前 `generate` 出正式迁移**——和 Alembic 的
"autogenerate 要人审"同理。

---

## 八、ORM 对比表

| 工具 | 语言 | 特点 |
|---|---|---|
| **SQLAlchemy 2.0** | Python | 业界天花板，复杂查询表达力强 |
| **Django ORM** | Python | 跟 Django 强绑定，写 web 极快 |
| **Tortoise / SQLModel** | Python | 轻量，async 友好，复杂查询弱 |
| **Prisma** | TS | schema → 自动生成类型 + client，DX 高 |
| **Drizzle** | TS | SQL-like，性能好，无运行时反射 |
| **TypeORM** | TS | 老牌，问题不少 |
| **GORM** | Go | 生态最全 |
| **sqlx / sqlc** | Go/Rust | 写 SQL + 生成类型，反 ORM 派 |

---

## 九、本周实战：用 SQLAlchemy 2.0 + Alembic 重写 Conduit 模型层

你在第 05 章做的 Conduit 用的是 **SQLModel + SQLite**（第 02 篇 §实战）。SQLModel 底层
本来就是 SQLAlchemy——这次把它"降级"回原生 SQLAlchemy 2.0，换来三样东西：
真正的 Alembic 迁移、完整的关系语义（自引用 Follow）、async 加载策略的掌控。

1. 模型：`User / Article / Comment / Tag / PostTag / Follow / Favorite`
   （Follow 用 §二 的自引用写法；Favorite 带 created_at 所以建实体中间表）
2. 换库 SQLite → PostgreSQL：连接串 `postgresql+asyncpg://...`，compose 起 PG（05 章 08 篇现成的）
3. Alembic 初始化：§五 的 **async env.py 模板**（不用它首跑必挂）→ 初始迁移 + 一次"加列"迁移
4. 接口改造：列表接口全部显式 `selectinload`（§四，async 下没有选择）
5. 用 05 章第 07 篇的 pytest 套件回归（conftest 里把 `dependency_overrides[get_session]`
   换成新的 sessionmaker；TestContainers 的 pg_url fixture 直接能用）
6. 用 `echo=True` 抓出每个接口实际 SQL，写一份"SQL 审计报告"附 README
   （格式：接口 → SQL 条数 → 有无 N+1 → 修复方案）

---

## 十、Checklist

- [ ] 用 `Mapped[]` 写得出 6 种关系（含自引用 Follow、单表继承多态）
- [ ] 说清 async 下 lazy load 为什么抛 MissingGreenlet、怎么防
- [ ] 知道 selectinload vs joinedload 何时选哪个
- [ ] N+1 问题能现场演示并修复
- [ ] Alembic 自动迁移用过（async env.py 跑通）、改名场景手动改过
- [ ] 连接池 4 个参数知道怎么调，读写分离知道 autobegin 坑
- [ ] Drizzle 的 relations() / $inferSelect / 事务各用过一次
- [ ] Conduit 模型层用 ORM 重写跑通（pytest 套件全绿）

下一周走出关系型，进入**向量与全文搜索**——AI 时代的检索基础。
