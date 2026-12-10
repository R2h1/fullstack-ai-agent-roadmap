---
title: MVP 开发流程
type: stage-doc
chapter: "09"
chapter_title: 综合实战 · 毕业项目
order: 4
stage: 3
duration: 6 周（总纲 12 周路线的阶段 2：W3-W6）
prerequisites:
  - "[[全栈学习路线/09-综合实战-毕业项目/02-架构设计与技术选型]]"
  - 已有 RFC
outputs:
  - 可上线的 MVP（功能完整、有部署、有监控）
  - 6 周日报 / 周报
  - GitHub 仓库（commits + PR + Issues）
tags: [MVP, 项目管理, 工程实践]
prev: "[[02-架构设计与技术选型]]"
next: "[[04-发布与冷启动]]"
created: 2026-06-19
updated: 2026-12-10
---

# MVP 开发流程

> "MVP 不是一个不完整的产品，而是一个能跑通价值循环的最小完整产品。"

本章是动手最多的一章。如果前两章是设计，这一章就是 6 周里每天的"作战手册"。读完后你会有一份周计划 + 每日打卡模板，照着做就能避开 80% 的翻车点。

## 一、开发节奏：6 周 MVP（总纲阶段 2）

> 以下按总纲 12 周路线的阶段 2（W3-W6）展开：阶段 1（W1-W2 调研设计）在 01/02 篇，本篇是 W3-W6 的 MVP 开发，阶段 3（W7-W9 发布运营）在 04 篇。frontmatter `duration` 已从「4-6 周」统一为 6 周，与总纲「阶段 2：MVP（3-6 周）」对齐。

### 核心原则

- **每周必须有可见进展**：周末把当周成果发给 3 个朋友看，不能解释超过 1 句话。
- **每周一个 demo-able milestone**：能演示，不一定能上线。
- **超过 6 周还没 MVP，必须砍范围**，不是延期。

### 节奏配比（每周 5 个工作日）

- 周一：规划 + 高难度 deep work
- 周二/三/四：执行
- 周五：联调 + 部署 + 写日志
- 周末：1 天放松、1 天看反馈

> 注：学习契约口径为每周 27h（工作日每天 ≥3h + 周末每天 ≥6h），本篇占每周约 15-18h，其余时间留给 07/08 章复习与运营。

## 二、项目脚手架

### Monorepo vs 多仓

| | Monorepo | 多仓 |
|---|---------|------|
| 共享类型 | 容易 | 要发 npm 包 |
| CI 时间 | 长 | 短 |
| 心智负担 | 低 | 高 |
| 适合 MVP | ✅ | ❌ |

**推荐 MVP**：Monorepo（pnpm workspace 或 Turborepo）。

> 注：上表为经验判断，非绝对；跨仓共享类型也可改用 git submodule / 契约测试，但 MVP 阶段 Monorepo 的心智负担最低。

### 推荐目录结构

```
my-project/
├── apps/
│   ├── web/              # Next.js 前端
│   └── api/              # FastAPI 后端
├── packages/
│   ├── shared/           # 共享类型 (TS)
│   └── ui/               # 共享组件 (可选)
├── infra/
│   ├── docker/
│   └── fly.toml
├── docs/
│   ├── PRD.md
│   ├── RFC.md
│   └── runbook.md
├── .github/
│   └── workflows/        # CI
├── docker-compose.yml    # 本地开发
├── package.json          # 必须含 "packageManager": "pnpm@x.y.z"（turbo 靠它解析 workspace）
├── pnpm-workspace.yaml
├── turbo.json            # turbo 2.x 无 init 命令，此文件手写，缺了必崩
└── README.md
```

**初始化命令（turbo 2.x 没有 `turbo init`，配置全部手写）**——下面这段实测于 turbo 2.11.14：

```bash
# 根目录初始化
pnpm init
# 在根 package.json 里加 "packageManager": "pnpm@12.15.0"
# 为什么：turbo 靠 packageManager 字段解析 workspace，缺了报 "Could not resolve workspace"
cat > turbo.json <<'EOF'
{
  "tasks": {
    "build": {},
    "dev": { "cache": false, "persistent": true }
  }
}
EOF
# 为什么：turbo.json 是 turbo run 的入口，缺了报 "Could not find turbo.json or turbo.jsonc."

# 验证：有 web/api 两个带 build script 的包时，应输出 "Tasks: N successful"
npx turbo run build
```

Python 后端独立用 `uv` 管理，不进 pnpm workspace。

## 三、开发优先级排序

### 三层金字塔

```
        ╱╲           v1.1+ 增强
       ╱  ╲          
      ╱────╲         核心增值（差异化）
     ╱      ╲        
    ╱────────╲       基础（鉴权、支付、监控）
```

**先做基础（撑得住），再做核心（留得下用户），最后增强（让用户爱上）。**

很多人反过来——先做酷炫 AI，最后才发现没鉴权，这时候已经晚了。

## 四、Week-by-Week 详细计划

以 AskMyDocs 类项目为例。

### Week 1: 脚手架 + CI/CD + 鉴权

**目标**：能注册、能登录、有部署，看起来"像一个产品"。

- [ ] 初始化 Monorepo（`pnpm init` + 手写 `turbo.json` + 根 package.json 加 `packageManager`，用 `npx turbo run build` 验证，命令见 §二）
- [ ] 前端 Next.js + Tailwind + shadcn 初始化
- [ ] 后端 FastAPI + uv 初始化
- [ ] docker-compose 起 `pgvector/pgvector:pg18` + Redis 本地（别用 `postgres:18-alpine`：不含 vector 扩展，W2 的 pgvector 入库会直接失败）
- [ ] Alembic 第一个迁移：users 表

**next-auth 邮箱魔法链接（最小配置）**

> 注：next-auth v5（Auth.js）截至 2026-12 仍为 beta（npm `latest` 仍是 4.24.x），装 `next-auth@beta` 并把版本号写进 package.json 锁死；邮箱魔法链接需额外装 `nodemailer` + 一个发信服务（Resend/SMTP），缺一不可。

```bash
# 下面这段：生成 AUTH_SECRET（v4 用 NEXTAUTH_SECRET，v5 起改名 AUTH_SECRET）
npx auth secret
```

```ts
// 下面这段：auth.ts 最小配置——NodemailerProvider 从 EMAIL_SERVER 读 SMTP 连接串
// 为什么：v5 的 EmailProvider 拆成了 nodemailer / resend 等具体 provider，NodemailerProvider 是最通用的
import NextAuth from "next-auth";
import Nodemailer from "next-auth/providers/nodemailer";

export const { handlers, auth, signIn, signOut } = NextAuth({
  providers: [
    Nodemailer({ server: process.env.EMAIL_SERVER, from: process.env.EMAIL_FROM }),
  ],
});
```

```tsx
// 下面这段：登录落地页 3 行——输入邮箱即触发魔法链接
const res = await signIn("nodemailer", { email, redirect: false });
if (res?.error) return setError("邮件已发送，请查收（5 分钟内有效）");

// 下面这段：回调页 3 行——邮件里的链接落到这里自动登录，失败回登录页
const { error } = await signIn("nodemailer");
if (error) return redirect("/login?error=link_expired");
redirect("/dashboard");
```

- [ ] 部署：Vercel 前端 + Fly.io 后端 + Supabase DB

**部署最小命令串（flyctl）**——完整流程见 [[05-后端开发-FastAPI-Node/08-Docker部署]] 的 §11「部署到 Fly.io（实战）」与 §12「蓝绿 / 金丝雀（概念）」（两节均经 grep 核实存在）。

```bash
# 下面这段：Fly.io 后端部署命令串（完整三段流水线见 05 章 §9「CI/CD：GitHub Actions」）
flyctl launch --no-deploy        # 建 app + 生成 fly.toml，先不部署
flyctl secrets set DATABASE_URL=... AUTH_SECRET=...   # 逐个写环境变量
flyctl postgres attach <app>-db   # 绑托管 Postgres（留空则改用 Supabase 连接串）
flyctl certs add <domain>         # HTTPS 证书
flyctl deploy --remote-only       # 远程构建 + 部署
```

> 坑：Fly.io 实例走 IPv6，Supabase 直连地址仅 IPv6 且常不通——从 Fly.io 连 Supabase 必须用 **shared pooler（transaction mode，IPv4-only）**，连接串端口用 **6543**，不能直连默认的 5432。

- [ ] GitHub Actions：lint + type-check + test

**CI 最小 workflow**——完整三段流水线（test → build-and-push → deploy）见 [[05-后端开发-FastAPI-Node/08-Docker部署]] 的 §9「CI/CD：GitHub Actions」。

```yaml
# 下面这段：.github/workflows/ci.yml——lint + type-check + test + docker build
# 为什么：cache-from/to: gha 复用 Actions 缓存，是 T8「commit→部署 <5 分钟」的关键（05 章 §9 实测 5 分钟→1 分钟）
name: ci
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
        with: { version: 12 }
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: pnpm }
      - run: pnpm install --frozen-lockfile
      - run: pnpm -r lint && pnpm -r type-check && pnpm -r test
      - uses: docker/build-push-action@v6
        with:
          context: ./apps/api
          push: false   # CI 只验证能构建，推送镜像是部署段的事
          cache-from: type=gha
          cache-to: type=gha,mode=max
```
- [ ] Sentry 接入
- [ ] 域名 + HTTPS

**周末 demo**：朋友能注册登录，看到一个空页面。

### Week 2: 后端核心 API + DB

**目标**：核心数据模型 + CRUD 跑通。

- [ ] documents / chunks / messages / conversations 表
- [ ] 文件上传 → R2/S3
- [ ] PDF 解析（pypdf / unstructured）
- [ ] chunk 切分策略（500 字 / 50 重叠）
- [ ] Embedding 接入（`voyage-4`，1024 维；中文/多语言用 `voyage-3` 或 `voyage-multilingual-2`）+ pgvector 入库
- [ ] `CREATE EXTENSION vector;` 执行成功才算环境就绪
- [ ] OpenAPI doc 生成
- [ ] 单元 + 集成测试覆盖核心 service，覆盖率 ≥70%（T7 前半；`pytest --cov` / `vitest --coverage`，门槛挂进 CI，测试目标见 [[05-后端开发-FastAPI-Node/07-测试]] §9「单元 vs 集成 vs E2E」与 §10「覆盖率」）

**周末 demo**：用 curl 上传 PDF，看到 chunks 入库。

### Week 3: 前端核心页面

**目标**：UI 跑通主路径。

- [ ] 上传页面（拖拽 + 进度条）
- [ ] 文档列表
- [ ] 对话页面骨架
- [ ] 用 mock 数据先跑通流程
- [ ] TanStack Query 接口对接
- [ ] 错误状态 / loading / 空状态

**周末 demo**：能上传、能看到列表，对话页是假的。

### Week 4: AI 接入 + RAG

**目标**：核心价值闭环。

- [ ] Claude Sonnet（API ID `claude-sonnet-5-5`）SSE 流式
- [ ] RAG pipeline：embed → 检索 → rerank → 组装 prompt（完整 RAG pipeline 与引用跳转见 [[07-AI基础-Prompt与LLM/04-RAG完整实现]] §18「实战：完整 RAG 系统」与 §13「第 10 步：生成 + 引用」）
- [ ] 引用原文渲染（点击跳到 PDF 那段）
- [ ] Langfuse 追踪（langfuse v3+：写 trace 用 `observe` / `@observe`；脚本批量拉取走 `lf.api.observations.get_many(...)`，不要用已废弃的 `fetch_traces()`）
- [ ] 限流（按用户 / 按全局）
- [ ] 成本日志写入

**周末 demo**：真的能问答了，有引用、有流式。

### Week 5: 联调 + Bug

**目标**：所有 P0/P1 bug 清零。

- [ ] Playwright E2E 覆盖「注册→上传→提问→看到引用」4 条主路径（T7 后半），自动化代替人工；E2E 全流程见 [[04-前端框架-React/07-测试与质量]] §6「Playwright E2E」，测试目标见 [[05-后端开发-FastAPI-Node/07-测试]] §9/§10；另人工把端到端流程再跑 50 遍观察稳定性
- [ ] CI 全流程（含 `cache-from/to: gha`）实测 commit→部署 < 5 分钟，把两次实测耗时贴进周报（T8）
- [ ] 找 5 个真实用户内测，收集 bug
- [ ] 边界 case：超长 PDF / 中英混排 / 扫描件
- [ ] 性能：首字延迟 / 并发
- [ ] 移动端适配
- [ ] 文案打磨（不要"系统繁忙"，要具体）

**周末 demo**：朋友用着不卡、不出错。

### Week 6: 内测 + 优化

**目标**：准备发布。

- [ ] 邀请 30 个种子用户（T4 要求 ≥100 真实用户注册：30 只是内测量级，发布后的拉新渠道与转化预期见 [[04-发布与冷启动]]）
- [ ] 关键页面埋点（PostHog）
- [ ] 漏斗分析：注册→上传→提问→留存（次日留存 = 次日回访人数 / 当日注册人数，T5 要求 ≥50%，用埋点字段跑一条查询 SQL 验证）
- [ ] SEO 基础（landing page、meta）
- [ ] 隐私政策 + ToS
- [ ] 备份策略验证（在 staging 或快照副本上演练：先建快照 → 副本上删 → 恢复到新实例 → 校验行数；严禁在生产主库上直接演练）
- [ ] 写 launch checklist
- [ ] 准备 ProductHunt 素材

**周末 demo**：可以发布了。

## 五、每日开发流程

### 标准一天（可独立可团队）

```
09:00  站会（独立开发版：写下来）
       - 昨天做了什么？
       - 今天目标 1-3 件
       - 有什么阻塞？
       
09:30  Deep Work 1（90 min）
11:00  休息 + 邮件
11:15  Deep Work 2（45 min）
12:00  午饭

14:00  Deep Work 3（90 min）
15:30  Code Review 自己 PR
16:00  联调 / 测试
17:00  写日报 + commit + push
       - 今日进度截图
       - 遇到什么问题
       - 明日 top 3
17:30  下班
```

### 日报模板

> 说明：本模板是**项目日报**（每天写）；**学习周报**用仓库既有模板 `_我的进度追踪/周报模板.md`（每周日晚写，含学习总时长 / 卡点 / 顿悟 / 自评）。两套都要交：日报记项目进度，周报记学习复盘，不要混写。

```markdown
## 2026-06-19 (W3 D2)
### 完成
- [x] 实现 PDF 解析 service
- [x] 写了 unit test，覆盖率 78%
### 未完成
- [ ] chunk 切分（明天继续）
### 阻塞
- 中文 PDF 编码问题，明天问 GPT
### 学到
- pypdf 对扫描件无效，要 fallback 到 OCR
```

## 六、GitHub Issues + Projects 管理

### Issue 模板

```markdown
**作为** [角色]
**我想** [目标]
**这样** [价值]

### 验收
- [ ] 条件 1
- [ ] 条件 2

### 技术备注
- 涉及表：X、Y
```

### Projects 看板列

`Backlog → This Week → In Progress → Review → Done`

每周一从 Backlog 拉 5-7 个进 This Week，超出就要砍。

## 七、Git 分支策略

**MVP 阶段只有一条长期分支 main（永远可部署），但不允许直推 main**：

```
main          ─●─●─●─●─ (永远可部署)
feature/xxx       ●─●─┘
```

- main 直接锁保护：必须 PR + CI 通过
- feature 分支生命周期 ≤ 3 天，长了说明拆得不够细
- 每个 PR ≤ 400 行（含测试），更长就再拆

## 八、代码 Review 自我清单

提交前自查：

- [ ] 删掉了所有 console.log / print
- [ ] 没有写死的 API key
- [ ] 边界：null / 空数组 / 超长输入
- [ ] 错误处理：每个 await 都包了 try-catch 或 .catch
- [ ] 性能：N+1 查询？
- [ ] 测试：新增逻辑有对应测试
- [ ] 文档：API 改了 → OpenAPI 更新；表改了 → ERD 更新

## 九、文档同步

每个 PR 要同步：
- API 改 → OpenAPI 自动生成 + 提交
- README：环境变量列表
- CHANGELOG：用户能感知的变化
- runbook.md：上线/回滚步骤

## 十、联调技巧

### 前后端契约先行

1. 后端先发 OpenAPI（哪怕 mock）
2. 前端用 `openapi-typescript` 生成 TS 类型：`npx openapi-typescript ./schema.yaml -o ./schema.d.ts`；FastAPI 自带 `/openapi.json`，也可直接 `npx openapi-typescript http://localhost:8000/openapi.json -o src/types/api.d.ts`
3. 前端基于 mock 写 UI
4. 后端实现，前端无缝切换

### Mock 工具
- MSW（前端拦截 fetch）
- json-server（5 分钟起一个 REST mock）。版本注意：npm `latest` 已是 `1.0.0-beta.15`（v0.17.4 为最后稳定版），v1 是 beta 且有 breaking change——CLI 只剩 `-p/--port`、`-h/--host`、`-s/--static`（`--routes` 已移除），分页返回体从数组变成 `{first,prev,next,last,pages,items,data}` 对象，不要照抄 2023 年教程；求稳就钉 `json-server@0.17.4`。Windows 坑：PowerShell `Set-Content -Encoding utf8` 写出的 db.json 带 BOM，json-server 解析直接崩（`SyntaxError: Unexpected token`），改用 `-Encoding utf8NoBOM` 或在 VSCode 右下角把编码切成「UTF-8（无 BOM）」

### 联调日志清单
- 前端：Network tab 截图 + payload
- 后端：request_id 全链路
- 出错时拼 `request_id` 定位

## 十一、何时重构？

> **MVP 期间禁止边写边重构。** 写丑没关系，跑通才是命。

- 每周五留 2 小时"小重构"：删死代码、统一命名。
- MVP 完成后留 1 周"大重构"：抽象、性能。
- 重构必须有 PR + 必须有测试。

## 十二、6 周 MVP 失败常见原因

> 按经验排序（非统计占比，无来源，勿当精确数据引用）：

| 失败原因 | 经验排序 | 应对 |
|----------|----------|------|
| 功能蔓延 | 最常见 | 砍范围红线 |
| 技术债爆雷 | 常见 | 每周小重构 |
| 卡 bug 出不来 | 常见 | 卡超过 2 小时就求助 |
| 状态崩溃 | 中等 | 每周休 1.5 天 |
| 选型错误 | 中等 | RFC 阶段 review |
| 联调地狱 | 较少 | 契约先行 |

## 十三、本章实战清单

- [ ] 按目录结构初始化项目（commit 1）
- [ ] CI 跑通绿（含 §一 的 workflow 与 gha 缓存）
- [ ] 测试覆盖率 ≥70%（单元 + 集成 + E2E 三层，对齐总纲 T7）
- [ ] 写 W1-W6 周计划，钉到墙上
- [ ] 每日填日报模板（哪怕 5 行）
- [ ] 每周五给 3 位朋友发 demo（不超过 1 句话解释）
- [ ] 每个 PR ≤ 400 行
- [ ] 第 6 周末完成可发布版本

## 十四、案例：学员小 L 的 6 周

W1-2 节奏正常。W3 卡在"AI 引用渲染"3 天 → 改方案：先返回纯文本，引用做成 v1.1。W4 准时进 RAG。W5 测试发现中文 embedding 召回差 → 换 `voyage-multilingual-2`（或 `voyage-3` + `input_type="query"`；Voyage 没有"中文模型"这个产品，多语言能力在这两个上）。换 embedding 模型要同步改 pgvector 列宽 + 重建索引（voyage-3 / voyage-multilingual-2 均 1024 维，与 07 章 pgvector 契约一致）。W6 内测拿到 12 个种子用户、留存 50%。

关键决策：W3 卡住时果断砍功能，没有硬刚。

---
**上一篇 ←** [[02-架构设计与技术选型]]
**下一篇 →** [[04-发布与冷启动]]
