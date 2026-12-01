---
title: Docker 与部署
type: weekly-tutorial
chapter: "05"
chapter_title: 后端 FastAPI + Node
order: 9
week: 8
duration: 1 周
prerequisites:
  - 第 02~07 篇
goals:
  - 写出生产级 Dockerfile（多阶段 + 缓存友好）
  - docker-compose 一键起整套服务
  - 把项目部署到 Fly.io（或 Railway），配域名 + HTTPS
outputs:
  - 生产部署
prev: "[[07-测试]]"
next: "[[09-GitHub项目精选-后端实战]]"
created: 2026-06-19
updated: 2026-11-29
---

# 第 08 篇 · Docker 与部署：让世界访问到你写的服务

> 类比：**集装箱**。古代船运每家货物形状不同，装卸要重新摆放，又慢又乱。集装箱标准化之后，码头机器一抓一放——管它是袜子还是冰箱。Docker 就是软件的集装箱：你的应用 + 依赖 + 系统库都打成一个标准包，谁的机器都能跑。

## 1. 镜像 vs 容器

- **镜像（Image）**：只读模板。"菜谱 + 食材"。
- **容器（Container）**：镜像运行起来的实例。"做出来的那盘菜"。
- 一镜多容器：从同一镜像可启 N 个容器，互不影响。

镜像是分层的：每条 Dockerfile 指令产生一层。多个镜像可共享底层（Linux base），所以拉镜像比看起来快。

## 2. Dockerfile 全语法

```dockerfile
# 下面这段：单阶段 Dockerfile——环境变量、系统依赖、依赖分层安装、健康检查、启动命令
FROM python:3.13-slim AS base

# 元数据
LABEL maintainer="you@example.com"

# 环境变量
ENV PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    PYTHONDONTWRITEBYTECODE=1

# 工作目录
WORKDIR /app

# 安装系统依赖
RUN apt-get update && apt-get install -y --no-install-recommends \
        build-essential libpq-dev curl \
    && rm -rf /var/lib/apt/lists/*

# 拷贝依赖清单（先拷依赖，提高缓存命中）
COPY pyproject.toml uv.lock ./
# --frozen 严格按 lock 装，--no-dev 不带开发依赖
RUN pip install uv && uv sync --frozen --no-dev

# 拷代码
# 代码放最后：改代码只会失效这一层，依赖层还能复用缓存
COPY . .

# 暴露端口（声明用，实际靠 -p 映射）
EXPOSE 8000

# 健康检查
# --start-period 给容器 10s 启动宽限，这段时间失败不计入 retries；--retries 是连续失败几次才算不健康
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD curl -f http://localhost:8000/health || exit 1

# 启动命令
# 用 exec 形式的数组：信号能直接透给 uvicorn，容器停得干净，不会有僵尸进程
CMD ["uv", "run", "uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

要点：
- `RUN`：构建时执行，产生一层。能合并就合并（`&&`），层少镜像小。
- `COPY` vs `ADD`：默认用 `COPY`，`ADD` 多了解压 + URL 拉取，反而易出问题。
- `CMD` vs `ENTRYPOINT`：`ENTRYPOINT ["python"]` + `CMD ["main.py"]` = `python main.py`，且参数可被 `docker run` 覆盖。简单场景只写 `CMD` 即可。
- `HEALTHCHECK`：Docker 自动探活，结合 compose 决定服务是否 ready。

## 3. 多阶段构建（必学）

构建期 vs 运行期分离，把编译产物拷出来，丢掉编译器：

```dockerfile
# 下面这段：多阶段构建——builder 装依赖和编译器，runtime 只留运行期需要的东西
# ----- Stage 1: 构建 -----
FROM python:3.13-slim AS builder

# uv 默认用 hardlink，跨 stage 拷不进去，改成 copy
ENV UV_LINK_MODE=copy
WORKDIR /app
RUN apt-get update && apt-get install -y --no-install-recommends build-essential libpq-dev \
    && rm -rf /var/lib/apt/lists/*
RUN pip install uv

COPY pyproject.toml uv.lock ./
RUN uv sync --frozen --no-dev

# ----- Stage 2: 运行 -----
FROM python:3.13-slim AS runtime

# 把 venv 的 bin 提到 PATH 最前面，直接写 uvicorn 就能命中 venv 里的版本
ENV PATH="/app/.venv/bin:$PATH" PYTHONUNBUFFERED=1
WORKDIR /app

# 只装运行时需要的系统库（不要 build-essential）
RUN apt-get update && apt-get install -y --no-install-recommends libpq5 curl \
    && rm -rf /var/lib/apt/lists/*

# 只把编译好的 venv 拷过来，编译器留在 builder 里
COPY --from=builder /app/.venv /app/.venv
COPY . .

USER 1000:1000   # 不用 root 跑业务进程
EXPOSE 8000
HEALTHCHECK CMD curl -f http://localhost:8000/health || exit 1
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

效果：单阶段镜像 ~600MB → 多阶段 ~150MB（示例量级，实际取决于依赖多少 C 扩展；自己 `docker images` 量一遍才算数）。

Node/Hono 同理：

```dockerfile
# 下面这段：Node/Hono 的多阶段构建——builder 装依赖并打包，runtime 只带产物和 node_modules
FROM node:26-alpine AS builder
WORKDIR /app
COPY package.json pnpm-lock.yaml ./
# corepack 启用 pnpm，--frozen-lockfile 保证 CI 装出的依赖一致
RUN corepack enable && pnpm install --frozen-lockfile
COPY . .
# 把 TS 编译成 dist
RUN pnpm build

FROM node:26-alpine AS runtime
WORKDIR /app
COPY --from=builder /app/dist ./dist
# 只拷生产依赖：dev 依赖（vitest/drizzle-kit 等）别带进镜像
COPY --from=builder /app/node_modules ./node_modules
# prune 掉 devDependencies，镜像小一圈
RUN corepack enable && pnpm prune --prod
COPY package.json .
# 官方镜像自带 node 用户，别用 root
USER node
CMD ["node", "dist/index.js"]
```

## 4. .dockerignore 必写

```
.git
.venv
__pycache__
*.pyc
.pytest_cache
htmlcov
.env
.env.*
node_modules
dist
.DS_Store
```

不写的话 `COPY . .` 会把上百兆文件塞进镜像 + context，构建巨慢。

## 5. 缓存层优化

Docker 按指令缓存：上面没变的层复用，下面失效。**把变得最少的放上面**：

1. base image
2. 系统 apt 安装
3. 依赖清单拷贝 + 安装
4. 代码拷贝
5. 启动命令

99% 改代码不会让前 3 步重跑，构建几秒搞定。

## 6. docker compose（多服务编排）

`compose.yml`：

```yaml
# 下面这段：compose 编排——api / worker / db / redis / caddy 五个服务
services:
  api:
    build: ./api
    image: conduit/api:dev
    # 变量从 .env 读，别把密钥写进 compose 里
    env_file: ./api/.env
    ports: ["8000:8000"]
    depends_on:
      # 等 db 健康检查通过再起 api，否则首次迁移会连不上
      db: { condition: service_healthy }
      redis: { condition: service_started }
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 10s
      retries: 5

  worker:
    build: ./api
    # 同一个镜像，换个入口跑队列 worker
    command: arq app.tasks.WorkerSettings
    env_file: ./api/.env
    depends_on: [redis]

  db:
    image: postgres:18-alpine
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: app
      POSTGRES_DB: conduit
    volumes:
      # 数据落在命名卷，容器删了数据还在
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "app"]
      interval: 5s

  redis:
    image: redis:8-alpine
    volumes: [redisdata:/data]

  caddy:
    image: caddy:2-alpine
    ports: ["80:80", "443:443"]
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
      # 证书存这，重启容器不会重复签发
      - caddydata:/data
    depends_on: [api]

volumes:
  pgdata:
  redisdata:
  caddydata:
```

操作：

```bash
# 下面这段：compose 常用命令——后台起服务、看日志、进数据库、停服务
# -d 后台跑，--build 顺便重新构建镜像
docker compose up -d --build
# -f 持续跟随输出，Ctrl+C 只是断开看，不是停服务
docker compose logs -f api
# exec 进容器执行命令，psql 连上名为 conduit 的库
docker compose exec db psql -U app conduit
docker compose down       # 保留卷
docker compose down -v    # 删卷（清数据）
```

## 7. Volumes / Networks / Env / Secrets

- **Volumes**：数据持久化（PG 数据、上传文件）。命名卷比 bind mount 更可控。
- **Networks**：默认 compose 建一个，服务之间用服务名互通（`http://api:8000`）。
- **Env**：`env_file:` 指 `.env`，**永远不要**把 `.env` 提交到 git。`.env.example` 留模板。
- **Secrets**：生产用 `docker secret` 或平台级（Fly secrets / GH Actions secrets），不要写在 compose 里。

## 8. 反向代理：Nginx vs Caddy

**Caddy** 更省事，自动 Let's Encrypt：

```caddy
api.example.com {
    # 代理到 compose 里的 api 服务
    reverse_proxy api:8000
    encode gzip zstd
    log {
        output file /data/access.log
    }
}

example.com, www.example.com {
    redir https://app.example.com{uri}
}

app.example.com {
    root * /srv/app
    # SPA 找不到文件就回 index.html，交给前端路由
    try_files {path} /index.html
    file_server
    encode gzip zstd
}
```

启动：`docker compose up -d caddy`，DNS A 记录指过来——HTTPS 自动签好。

Nginx 同样能做，但证书要 certbot 手动管、配置多几倍。新项目首选 Caddy；看懂 Nginx 仍值得——
线上存量服务一大半是它，面试和接手老项目都躲不开：

```nginx
# nginx.conf 最小可用版（对照上面 Caddyfile 的 reverse_proxy + HTTPS）
server {
    listen 80;
    server_name api.example.com;
    location /.well-known/acme-challenge/ { root /var/www/certbot; }  # certbot HTTP-01 验证
    location / { return 301 https://$host$request_uri; }
}
server {
    listen 443 ssl;
    server_name api.example.com;
    ssl_certificate     /etc/letsencrypt/live/api.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.example.com/privkey.pem;

    location / {
        proxy_pass http://api:8000;
        proxy_set_header Host $host;
        # 应用靠这个头判断原始协议，别再跳一次 https
        proxy_set_header X-Forwarded-Proto $scheme;
        # WebSocket 必须加这两行，否则 /ws 直接 400
        # 升级连接要用 HTTP/1.1
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        # 24 小时，不然长连接会被 nginx 掐断
        proxy_read_timeout 86400;
    }
}
```

签发 + 续期：`certbot certonly --webroot -w /var/www/certbot -d api.example.com`，
cron 里 `certbot renew`。对比一下就知道 Caddy 那三行香在哪。

## 9. CI/CD：GitHub Actions

`.github/workflows/deploy.yml`：

```yaml
# 下面这段：GitHub Actions 三段流水线——先跑测试，再构建推镜像，最后部署
name: build-and-deploy

on:
  push:
    # 只在 main 上触发，PR 分支走另一个流程
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-python@v7
        with: { python-version: "3.13" }
      - run: pip install uv && uv sync
      # 出一份 coverage.xml 给 codecov 用
      - run: uv run pytest --cov=app --cov-report=xml

  build-and-push:
    # 依赖 test job：测试不过就不该有镜像
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: docker/setup-buildx-action@v4
      - uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          # 内置 token 免额外配置，别把密码写死
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/build-push-action@v7
        with:
          context: ./api
          push: true
          tags: |
            ghcr.io/${{ github.repository }}/api:latest
            # 按 commit 留一份可回滚的版本
            ghcr.io/${{ github.repository }}/api:${{ github.sha }}
          cache-from: type=gha
          # 缓存带回来，下次构建少等几分钟
          cache-to: type=gha,mode=max

  deploy:
    needs: build-and-push
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: superfly/flyctl-actions/setup-flyctl@master
      - run: flyctl deploy --remote-only
        env:
          # 密钥走 secrets，仓库里看不到
          FLY_API_TOKEN: ${{ secrets.FLY_API_TOKEN }}
```

> 版本注（2026-11 按各官方 README 核实）：actions 系已全面切到 **node24 运行时**
> （checkout v4 时代的 node20 已从 runner 移除，旧 tag 会告警甚至失败）——
> 抄的时候认准各仓库 README 里的最新大版本。

`cache-from/to: gha` 让构建跨 PR 共享缓存，常见效果是 CI 时间砍到零头（例：5 分钟 → 1 分钟，以你的 Actions 实测为准）。

## 10. 部署平台对比

| 平台 | 类型 | 上手 | 适合 |
|---|---|---|---|
| Vercel | Serverless | 极易 | 前端 + Edge API |
| Cloudflare Workers / Pages | Edge | 易 | Hono、JAMstack、全球分发 |
| Fly.io | 容器 + 全球 | 易 | 全栈 + 实时（WebSocket 友好） |
| Railway | 容器 PaaS | 极易 | MVP / 个人项目 |
| Render | 容器 PaaS | 极易 | 类 Heroku 替代 |
| AWS ECS / Fargate | 容器 + 大全套 | 中 | 企业级 |
| GCP Cloud Run | 容器 Serverless | 中 | Google 生态 |
| 自建 VPS（Hetzner / DigitalOcean） | 裸 | 中 | 学习 / 极致省钱 |

教学路径：MVP 用 Fly/Railway，规模上来再考虑 AWS/GCP。

## 11. 部署到 Fly.io（实战）

```bash
# 下面这段：装 flyctl 并完成首次登录与项目初始化
# macOS
brew install flyctl
# Windows（PowerShell）—— 本仓库读者常用
winget install Fly-io.flyctl
# 或 PowerShell 官方脚本： iwr https://fly.io/install.ps1 -useb | iex
# Linux
curl -L https://fly.io/install.sh | sh

# 浏览器里注册并授权
flyctl auth signup
cd api
# --no-deploy：只生成配置不真部署，先看一眼 fly.toml 再发
flyctl launch --no-deploy   # 生成 fly.toml
```

`fly.toml` 关键：

```toml
# 应用名，全局唯一
app = "conduit-api"
# 东京区，国内访问通常比美区稳
primary_region = "nrt"

[build]
  dockerfile = "Dockerfile"

[env]
  PORT = "8000"

[http_service]
  # 容器里实际监听的端口
  internal_port = 8000
  # 强制 HTTPS
  force_https = true
  # 没流量就停机器，省钱
  auto_stop_machines = "stop"
  auto_start_machines = true
  # 常驻一台，避免冷启动
  min_machines_running = 1

[[services.tcp_checks]]
  # 探活间隔
  interval = "15s"
  timeout = "2s"
  # 启动宽限，这段时间内失败不判死
  grace_period = "10s"
```

```bash
# 下面这段：设置 secrets、建库挂库、部署、加域名
# 密钥写进平台，不进仓库
flyctl secrets set DATABASE_URL=... JWT_SECRET=... ANTHROPIC_API_KEY=...
flyctl postgres create --name conduit-db --region nrt
# 挂上后平台会自动注入 DATABASE_URL
flyctl postgres attach conduit-db
flyctl deploy
flyctl logs
flyctl certs add api.example.com    # 然后 DNS 加 CNAME
```

WebSocket、SSE 在 Fly 都原生支持。`min_machines_running=1` 防止冷启动。

## 11.5 Railway（三分钟版，接 04 章白板的账）

> [[全栈学习路线/04-前端框架-React/00-React总纲|04 章]]白板 Phase 2 写了「部署 Railway/Fly.io」——
> Fly 上面有了，Railway 这里给最短路径。Railway 比 Fly 更"傻瓜"：推镜像就起，不用写 toml。

```bash
# 下面这段：Railway 三步部署——装 CLI、登录、init 后直接 up
npm i -g @railway/cli        # 或 scoop install railway
railway login                # 浏览器授权
railway init                 # 建项目，生成 railway.json 链接
railway up                   # 直接部署当前目录（有 Dockerfile 就用它构建）
```

加 Postgres / Redis：

```bash
# 下面这段：给 Railway 项目加 Postgres / Redis，并注入变量
railway add --database postgres
railway add --database redis
# 平台内置变量用 ${{}} 引用
railway variables --set "JWT_SECRET=xxx" --set "DATABASE_URL=${{Postgres.DATABASE_URL}}"
```

`railway.json` 关键就两个字段：

```json
{
  "$schema": "https://railway.com/railway.schema.json",
  "build": { "builder": "DOCKERFILE", "dockerfilePath": "Dockerfile" },
  "deploy": { "startCommand": "uvicorn app.main:app --host 0.0.0.0 --port $PORT",
              "healthcheckPath": "/health", "restartPolicyType": "ALWAYS" }
}
```

注意：Railway 会把容器端口注入 `$PORT` 环境变量，**启动命令必须监听它**（上面已写）。
免费额度 2026 年收紧为一次性试用额度，个人长期跑服务还是 Fly 友好；但 MVP / 演示项目
用 Railway 起效最快——白板 Phase 2 的 y-websocket server 丢上去就能双人协作。

CI 里部署（接 §9 的 workflow，把 deploy job 换一种）：

```yaml
      # 下面这段：在 CI 里用 Railway 官方 action 部署，token 从 secrets 取
      - uses: railwayapp/composite-action@v1
        with:
          railway-environment: production
          command: railway up
        env:
          RAILWAY_TOKEN: ${{ secrets.RAILWAY_TOKEN }}
```

## 12. 蓝绿 / 金丝雀（概念）

- **蓝绿**：两套环境（蓝旧 / 绿新），切流量瞬时；要双倍资源
- **金丝雀**：先把 5% 流量打给新版本，盯指标 → 50% → 100%

云平台多内置（Fly machines、AWS CodeDeploy、Argo Rollouts）。新手上线知道有这玩意，先用平台默认滚动更新即可。

## 13. 监控与告警

- **可用性**：UptimeRobot / Better Stack 每分钟探活
- **错误率**：Sentry（第 06 篇）
- **指标**：Prometheus + Grafana（Fly 内置 metrics）
- **日志**：Loki / Better Stack
- **告警**：Slack / 邮件 / 飞书 webhook

入门最少装两个：UptimeRobot（免费）+ Sentry（已学）。

## 实战：把 Conduit + 聊天后端部署上线

里程碑：
1. `docker compose up -d` 本地一键起 api + worker + db + redis + caddy
2. 写好 `.dockerignore`，镜像 ≤ 200MB
3. GitHub Actions：push main → 跑测试 → 构建推 ghcr → 部署 Fly
4. Fly 上配置 secrets，挂 PG，加自定义域名 + HTTPS
5. 浏览器打开 https://api.<你域名>/docs 能用
6. UptimeRobot 加监控，故意停一下 Fly machine 看告警

## ✅ 本周 Checklist

- [ ] 写过多阶段 Dockerfile（API 镜像 ≤ 200MB）
- [ ] `.dockerignore` 完整
- [ ] compose 起 5 个服务一键跑通
- [ ] Caddy 自动 HTTPS
- [ ] GitHub Actions 跑通 test → build → deploy
- [ ] Fly.io 部署成功，自定义域名 HTTPS 可访问
- [ ] WebSocket 在线上能正常连
- [ ] Sentry / UptimeRobot 告警链路打通
- [ ] 写一份 README，新人 5 分钟能跑起本地环境

恭喜！你已具备独立交付一个生产级后端服务的能力。下一章建议：**数据库进阶**（索引 / 事务 / 复制 / 分库分表）和**系统设计**面试材料。
