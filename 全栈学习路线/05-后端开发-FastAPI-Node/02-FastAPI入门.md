---
title: FastAPI 入门
type: weekly-tutorial
chapter: "05"
chapter_title: 后端 FastAPI + Node
order: 3
week: 2
duration: 1 周
prerequisites:
  - 第 01 篇
  - Python 类型注解
goals:
  - 能独立搭起一个生产可用的 FastAPI 项目
  - 掌握路由、Pydantic、依赖注入、中间件
  - 写完整 CRUD 并通过自动文档调试
outputs:
  - 完整路由模块
prev: "[[01-HTTP与REST]]"
next: "[[03-认证授权]]"
created: 2026-06-19
updated: 2026-11-29
---

# 第 02 篇 · FastAPI 入门：用类型把 API 写"自动"

> 类比：FastAPI 像"会自动给文件夹生成索引"的图书管理员。你只要把书（路由）放上架并贴上标签（Pydantic 类型），它就替你写好"目录"（OpenAPI 文档）、"借阅卡"（请求校验）、"归还单"（响应序列化）。

## 1. 为什么是 FastAPI

- **异步原生**：基于 ASGI（Starlette），单进程可扛上万并发连接（IO 密集场景，上限是内存和事件循环，不是魔法——CPU 密集照样堵死）
- **类型即合约**：Pydantic 模型一处定义，三处复用（校验 / 文档 / 序列化）
- **自动 OpenAPI**：访问 `/docs` 直接交互式调试
- **依赖注入**：清晰的可测试架构
- **生态**：SQLModel / SQLAlchemy / Tortoise / Beanie 任选

直接对比 Flask：Flask 你要自己写 Marshmallow / apispec / pytest fixtures，FastAPI 全部内置。

## 2. 安装与第一个 API

用第 01 章《Python 从零到源码》里学过的 `uv`：

```bash
uv init blog-api && cd blog-api
uv add fastapi "uvicorn[standard]" pydantic-settings "pydantic[email]"
```

> ⚠️ `pydantic[email]`（等价于装 `email-validator`）不是可选项：下面 §4 一用 `EmailStr`，
> 没装就直接 `ImportError: email-validator is not installed`。FastAPI 官方教程也踩过这个坑。

`main.py`：

```python
from fastapi import FastAPI

app = FastAPI(title="Blog API", version="0.1.0")

@app.get("/")
def root():
    return {"hello": "world"}
```

跑起来：

```bash
uv run uvicorn main:app --reload
```

打开 http://127.0.0.1:8000 看到 JSON，打开 /docs 看到交互文档。一行注解都没写，OpenAPI 就有了——这就是"类型驱动"的力量。

## 3. 路径参数 / 查询参数 / 请求体

```python
from fastapi import FastAPI, Query, Path
from pydantic import BaseModel, Field

app = FastAPI()

class ArticleIn(BaseModel):
    title: str = Field(min_length=1, max_length=120)
    body: str
    tags: list[str] = []

class ArticleOut(ArticleIn):
    id: int

@app.get("/articles/{article_id}")
def get_article(
    article_id: int = Path(ge=1),                   # 路径参数 + 校验
    include_comments: bool = Query(False),          # 查询参数
):
    return {"id": article_id, "title": "Hello", "body": "...", "tags": []}

@app.post("/articles", response_model=ArticleOut, status_code=201)
def create_article(payload: ArticleIn):             # 请求体（自动 422）
    return {"id": 1, **payload.model_dump()}
```

记住三条铁律：
1. 类型是 `int / float / bool / str / Enum / UUID / datetime` 等基础类型 → 路径或查询参数
2. 类型是 Pydantic `BaseModel` → 请求体
3. `response_model` 永远写上，它才是真正"出门检查"

## 4. Pydantic v2 关键技巧

```python
from pydantic import BaseModel, EmailStr, field_validator, ConfigDict
from datetime import datetime

class UserCreate(BaseModel):
    email: EmailStr
    password: str = Field(min_length=8)

    @field_validator("password")
    @classmethod
    def strong(cls, v: str) -> str:
        if not any(c.isdigit() for c in v):
            raise ValueError("password must contain a digit")
        return v

class UserOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)  # 可从 ORM 对象转

    id: int
    email: EmailStr
    created_at: datetime
```

`from_attributes=True`（旧名 `orm_mode`）让你能 `UserOut.model_validate(user_orm_obj)` 直接转换 SQLAlchemy 对象。

## 5. 模块化：APIRouter + 项目结构

参考社区 [`fastapi-best-practices`](https://github.com/zhanymkanov/fastapi-best-practices)：

```
blog/
├── main.py
├── core/
│   ├── config.py          # pydantic-settings
│   ├── db.py              # 数据库连接
│   └── security.py
├── modules/
│   ├── users/
│   │   ├── router.py      # 路由
│   │   ├── schemas.py     # Pydantic
│   │   ├── service.py     # 业务
│   │   └── models.py      # ORM
│   └── articles/
│       └── ...
└── tests/
```

> 📌 这张树是**目标形态**：`config.py`（Settings 类）、`security.py`（哈希+JWT，第 03 篇）、
> `service.py`（业务层，把 router 里的逻辑挪出去便于测试）、各模块 `schemas.py` 本章只给
> 文件名不逐个展开——**本周动手任务之一就是把这些空壳填出来**，填不出来说明 §5~§8
> 没吃透。`db.py` 和 `articles/` 一套实战一节给全了，照搬改模块名即可。

`modules/users/router.py`：

```python
from fastapi import APIRouter, Depends
from .schemas import UserOut, UserCreate
from .service import UserService, get_user_service

router = APIRouter(prefix="/users", tags=["users"])

@router.post("", response_model=UserOut, status_code=201)
async def create(payload: UserCreate, svc: UserService = Depends(get_user_service)):
    return await svc.create(payload)
```

`main.py`：

```python
from fastapi import FastAPI
from modules.users.router import router as users_router
from modules.articles.router import router as articles_router

app = FastAPI()
app.include_router(users_router, prefix="/api")
app.include_router(articles_router, prefix="/api")
```

## 6. 依赖注入（核心！）

**Depends 是 FastAPI 的灵魂**。它做四件事：

- 把"如何获得一个东西"和"如何用它"分开
- 自动在文档里展示出来（如 OAuth2、Header 校验）
- 自动 cache 同一请求中重复依赖
- 测试时可一行替换（`app.dependency_overrides`）

```python
from fastapi import Depends, Header, HTTPException

def get_db():
    db = SessionLocal()          # core/db.py 里的 Session 工厂，实战一节给完整版
    try:
        yield db          # yield 之前是"建立"，之后是"清理"
    finally:
        db.close()

def get_current_user(token: str = Header(alias="Authorization"), db = Depends(get_db)):
    # decode_and_lookup：剥掉 "Bearer " 前缀 → 验签 → 查用户，第 03 篇实现
    user = decode_and_lookup(token.removeprefix("Bearer "), db)
    if not user:
        raise HTTPException(401)
    return user

def require_admin(user = Depends(get_current_user)):
    if not user.is_admin:
        raise HTTPException(403)
    return user

@router.delete("/articles/{id}")
def delete_article(id: int, _: None = Depends(require_admin)):
    ...
```

观察：`require_admin` 嵌套依赖了 `get_current_user`，后者又嵌套了 `get_db`。FastAPI 会按拓扑顺序执行，并把同一请求的 `get_db` 共享。

> ⚠️ 用 `Header` 取 token 有个副作用：它不是 security scheme，`/docs` 里**不会出现 Authorize 按钮**。
> 想让 Swagger UI 能填 token，要用 `OAuth2PasswordBearer`——第 03 篇 §5 的正规写法，别在这里纠结。

## 7. 中间件

```python
from fastapi.middleware.cors import CORSMiddleware
from fastapi.middleware.gzip import GZipMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://yourapp.com"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
app.add_middleware(GZipMiddleware, minimum_size=1000)
```

自定义中间件（请求 ID + 耗时）：

```python
import time, uuid
from starlette.middleware.base import BaseHTTPMiddleware

class RequestIDMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request, call_next):
        rid = request.headers.get("X-Request-ID", uuid.uuid4().hex)
        start = time.perf_counter()
        response = await call_next(request)
        response.headers["X-Request-ID"] = rid
        response.headers["X-Process-Time"] = f"{time.perf_counter() - start:.3f}"
        return response

app.add_middleware(RequestIDMiddleware)
```

## 8. 全局异常处理

```python
from fastapi import Request
from fastapi.responses import JSONResponse

class BizError(Exception):
    def __init__(self, code: str, message: str, status: int = 400):
        self.code, self.message, self.status = code, message, status

@app.exception_handler(BizError)
async def biz_error_handler(req: Request, exc: BizError):
    return JSONResponse(
        status_code=exc.status,
        content={"error": {"code": exc.code, "message": exc.message}},
    )
```

业务里直接 `raise BizError("EMAIL_TAKEN", "邮箱已注册", 409)`，前端拿到统一结构。

## 9. 后台任务

```python
from fastapi import BackgroundTasks

def send_welcome_email(email: str):
    ...  # 真正发邮件，可能耗时

@router.post("/users")
def register(payload: UserCreate, bg: BackgroundTasks, svc=Depends(get_user_service)):
    user = svc.create(payload)
    bg.add_task(send_welcome_email, user.email)   # 响应返回后才执行
    return user
```

注意：BackgroundTasks 是**同进程**任务，崩了就没。要可靠投递走第 06 篇的任务队列。

## 10. lifespan：启动 / 关闭

```python
from contextlib import asynccontextmanager

@asynccontextmanager
async def lifespan(app: FastAPI):
    # 启动：连数据库、连 Redis、预热模型
    app.state.redis = await create_redis_pool()
    yield
    # 关闭：优雅释放
    await app.state.redis.close()

app = FastAPI(lifespan=lifespan)
```

## 实战：CRUD（用户 / 文章 / 评论）

最小可用 SQLite + SQLModel：

```bash
uv add sqlmodel
```

```python
# core/db.py
from sqlmodel import SQLModel, create_engine, Session

engine = create_engine("sqlite:///app.db")

def init_db(): SQLModel.metadata.create_all(engine)
def get_session():
    with Session(engine) as s: yield s
```

```python
# modules/users/models.py —— Article 外键指向它，必须先定义
from sqlmodel import SQLModel, Field

class User(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    email: str = Field(index=True, unique=True)
    hashed_password: str
    is_admin: bool = False
```

```python
# modules/articles/models.py
from sqlmodel import SQLModel, Field
from datetime import datetime, UTC

class Article(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    title: str
    body: str
    author_id: int = Field(foreign_key="user.id")
    created_at: datetime = Field(default_factory=lambda: datetime.now(UTC))
    # utcnow() 在 Python 3.12+ 已弃用（返回 naive 时间），用 now(UTC)
```

```python
# main.py —— init_db 要在启动时真的被调用，否则首启没有表
from contextlib import asynccontextmanager
from fastapi import FastAPI
from core.db import init_db

@asynccontextmanager
async def lifespan(app: FastAPI):
    init_db()          # 建表；生产用 Alembic 迁移（第 06 章）
    yield

app = FastAPI(lifespan=lifespan)
```

```python
# modules/articles/router.py
from fastapi import APIRouter, Depends, HTTPException
from sqlmodel import Session, select
from core.db import get_session
from modules.users.dependencies import get_current_user   # §6 那个依赖，放进了 users 模块
from .models import Article
from .schemas import ArticleIn, ArticleOut

router = APIRouter(prefix="/articles", tags=["articles"])

@router.get("", response_model=list[ArticleOut])
def list_articles(skip: int = 0, limit: int = 20, db: Session = Depends(get_session)):
    return db.exec(select(Article).offset(skip).limit(limit)).all()

@router.post("", response_model=ArticleOut, status_code=201)
def create(payload: ArticleIn, db: Session = Depends(get_session), me=Depends(get_current_user)):
    article = Article(**payload.model_dump(), author_id=me.id)
    db.add(article); db.commit(); db.refresh(article)
    return article

@router.get("/{id}", response_model=ArticleOut)
def get(id: int, db: Session = Depends(get_session)):
    a = db.get(Article, id)
    if not a: raise HTTPException(404)
    return a

@router.put("/{id}", response_model=ArticleOut)
def update(id: int, payload: ArticleIn, db: Session = Depends(get_session), me=Depends(get_current_user)):
    a = db.get(Article, id)
    if not a: raise HTTPException(404)
    if a.author_id != me.id: raise HTTPException(403)
    for k, v in payload.model_dump().items(): setattr(a, k, v)
    db.add(a); db.commit(); db.refresh(a)
    return a

@router.delete("/{id}", status_code=204)
def delete(id: int, db: Session = Depends(get_session), me=Depends(get_current_user)):
    a = db.get(Article, id)
    if not a: raise HTTPException(404)
    if a.author_id != me.id: raise HTTPException(403)
    db.delete(a); db.commit()
```

文章 + 评论 + 用户三表自己照着扩（这是 T1；用户注册登录接口第 03 篇写）。

打开 `/docs`，逐个端点点 Try it out 跑通。注意：§6 的 `Header` 写法不会让 Swagger 出现
Authorize 按钮——先用「先调注册/登录拿 token，再在请求头里手填 Authorization」的方式测，
或者直接跳到第 03 篇换上 `OAuth2PasswordBearer` 再回来点 Authorize。

## ✅ 本周 Checklist

- [ ] 能默写最小 FastAPI 应用
- [ ] 路径参数 / 查询参数 / 请求体三种参数熟练
- [ ] Pydantic v2 校验、`response_model`、`from_attributes` 都用过
- [ ] 项目按 modules 拆分，至少 3 个模块
- [ ] Depends 嵌套至少 3 层（db → user → admin）
- [ ] CORS、GZip、自定义中间件各一个
- [ ] 全局异常处理输出统一结构
- [ ] BackgroundTasks 发了一封"邮件"（先 print 即可）
- [ ] CRUD 三资源全部跑通，/docs 可交互测试

下周：把"谁能进来"和"谁能干嘛"这两件事讲透。
