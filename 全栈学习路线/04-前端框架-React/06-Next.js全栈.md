---
title: Next.js 全栈
type: weekly-tutorial
chapter: "04"
chapter_title: React 从使用到源码
order: 7
week: 6
duration: 7 天
daily_hours: 2-3
difficulty: ⭐⭐⭐⭐
prerequisites:
  - 第 05 篇
goals:
  - 掌握 Next.js 16 App Router：RSC vs Client 边界、Server Actions、Streaming/Suspense、fetch 缓存语义（Next 15+ 默认 no-store）、proxy.ts 鉴权。
  - 能讲清五种渲染模式的取舍，并完成 Vercel 部署。
  - 周末交付：Markdown 博客 + SQLite 评论（即 T5），列表/详情页代码齐备可照跑。
outputs:
  - 全栈博客
tags: [react, nextjs, ssr, ssg, rsc, app-router, server-actions, vercel]
prev: "[[05-路由与表单]]"
next: "[[07-测试与质量]]"
created: 2026-06-19
updated: 2026-11-28
---

# 第 06 篇 · Next.js 全栈

> 上周你已经能用 Vite + React + Router + Zustand 写一个 SPA。
> 这周升级：**一个 Next.js 项目同时干掉 前端 + 后端 + 部署**。

---

## 一、为什么需要 Next.js（30 分钟读懂）

纯 React (CRA / Vite) 的痛点：

| 痛点          | 表现               | Next.js 怎么解决                |
| ----------- | ---------------- | --------------------------- |
| SEO 差       | 首屏空 HTML，爬虫抓不到   | SSR / SSG 直出 HTML           |
| 首屏慢         | JS 下载完才渲染        | 服务端预渲染                      |
| 路由要装库       | react-router 手动配 | 文件即路由                       |
| 图片优化要自己做    | `<img>` 没懒加载     | `<Image>` 自动 webp + lazy    |
| 字体闪烁 (FOUT) | 切字体时跳一下          | `next/font` 自托管             |
| 后端要另起       | 还得起 Express      | API Routes / Server Actions |
| 部署麻烦        | 配 Nginx / Docker | `git push` → Vercel 上线      |

**类比**：纯 React 像"自己买零件装 PC"，Next.js 像"开箱即用的 Mac"。

### 三种渲染模式
- **CSR**（Client Side Rendering）：浏览器 JS 渲染。Vite 默认。
- **SSR**（Server Side Rendering）：每次请求服务端渲染 HTML。新闻、个性化页面。
- **SSG**（Static Site Generation）：构建时生成 HTML。博客、文档、营销页。
- **ISR**（Incremental Static Regeneration）：SSG + 定时再生成。
- **RSC**（React Server Components）：组件本身就在服务端跑，不打包到 bundle。App Router 默认就是 RSC。

---

## 二、创建项目（5 分钟）

```bash
# 下面这段：创建 Next.js 项目——交互式选项全选推荐，src/ 不选、alias 选 @/*
pnpm create next-app@latest my-blog
# 全部按推荐：TypeScript ✅ ESLint ✅ Tailwind ✅ App Router ✅ src/ ❌ alias @/* ✅
cd my-blog
pnpm dev   # http://localhost:3000
```

目录结构：

```
my-blog/
├─ app/                # ← App Router（核心）
│  ├─ layout.tsx       # 根布局（必有）
│  ├─ page.tsx         # 首页 /
│  └─ globals.css
├─ public/             # 静态资源（直接 / 访问）
├─ next.config.ts
└─ package.json
```

---

## 三、文件路由约定（背下来）

App Router 用**约定文件名**生成路由：

| 文件 | 作用 | 类比 |
| --- | --- | --- |
| `page.tsx` | 这个 URL 的页面 | 网页 |
| `layout.tsx` | 包裹子页面的布局 | 相框 |
| `loading.tsx` | 加载中骨架 | "加载中…" |
| `error.tsx` | 错误边界 | 备胎 |
| `not-found.tsx` | 404 | 备用门 |
| `template.tsx` | 类似 layout 但每次重新 mount | 一次性相框 |
| `route.ts` | API 路由（GET/POST 函数） | Express handler |

```
app/
├─ layout.tsx                # / 全局
├─ page.tsx                  # /
├─ blog/
│  ├─ layout.tsx             # /blog/* 共享侧边栏
│  ├─ page.tsx               # /blog
│  ├─ loading.tsx
│  └─ [slug]/                # 动态路由 /blog/abc
│     └─ page.tsx
├─ shop/
│  └─ [...slug]/             # 全捕获 /shop/a/b/c
│     └─ page.tsx
├─ (marketing)/              # Route Group：括号文件夹不进 URL
│  ├─ about/page.tsx         # /about
│  └─ pricing/page.tsx       # /pricing
└─ api/
   └─ hello/route.ts         # GET /api/hello
```

```tsx
// 下面这段：动态路由页面的标准写法——params 是 Promise，必须 await 后才能取到动态段
// app/blog/[slug]/page.tsx
// Next 15 起动态段的 params 是 Promise（Next 16 起同步访问被彻底移除），组件必须 await 后才能用。
// 这个"必须异步"的约定是 Next 16 最容易踩的坑，背下来
type Props = { params: Promise<{ slug: string }> }   // Next 15 起 params 是 Promise，Next 16 起必须 await
export default async function Page({ params }: Props) {
  const { slug } = await params
  return <h1>文章：{slug}</h1>
}
```

---

## 四、Server Components vs Client Components（重点）

**默认所有组件都是 Server Component**（在服务端渲染，不发 JS 到浏览器）。
要用 `useState` / `useEffect` / 浏览器 API，必须在文件**第一行**写：

```tsx
// 下面这段：客户端组件边界——"use client" 必须写在文件第一行，声明整棵子树都进 bundle
"use client"
// 这就是"客户端组件边界"：文件第一行的这行指令声明"本文件及其导入的子组件都要发到浏览器跑"。
// 没有这行 = 默认 Server Component：服务端渲染、不进 bundle、能直连数据库
```

| 能力 | Server Component | Client Component |
| --- | --- | --- |
| `useState` / `useEffect` | ❌ | ✅ |
| 直接访问数据库 / fs / env | ✅ | ❌ |
| `async` 函数组件 | ✅ | ❌ |
| 监听 DOM 事件 | ❌ | ✅ |
| 体积进 bundle | ❌ | ✅ |

**类比**：Server Component = 厨房（直连仓库），Client Component = 餐厅（招呼客人）。
`"use client"` 是**边界**：边界以内的子组件全部变 client。

```tsx
// 下面这段：RSC 与 Client Component 的对照——服务端直接查库，交互部分做成客户端"岛屿"
// app/page.tsx —— Server Component
// 服务端组件可以直接 await 数据源：这里同步查数据库（得益于 RSC，无需接口中转），
// 组件本身和它的 JS 都不会发给浏览器——这就是 RSC 省 bundle 体积的来源
import Counter from './Counter'
import { db } from '@/lib/db'
export default async function Home() {
  const posts = await db.post.findMany()      // 直接查数据库！（db 是示意数据层，实战见 §十三 的 lib/db.ts）
  return (
    <main>
      <h1>共 {posts.length} 篇</h1>
      // Server Component 里可以"嵌" Client Component：交互部分做成岛屿放进来，
      // 只有这个岛屿的代码会发给浏览器，其余仍是服务端直出
      <Counter />                              {/* 把交互"岛屿"嵌进来 */}
    </main>
  )
}

// app/Counter.tsx —— Client Component
// "use client" 放在文件第一行：从这一行开始，本文件及其子树都是客户端组件，
// 才能用 useState、事件监听这些浏览器能力
"use client"
import { useState } from 'react'
export default function Counter() {
  const [n, setN] = useState(0)
  return <button onClick={() => setN(n + 1)}>{n}</button>
}
```

---

## 五、数据获取（fetch 被增强了）

Next 给原生 `fetch` 加了**缓存语义**：

> ⚠️ **Next 15 起默认值变了**：`fetch` 默认**不缓存**（等价 `no-store`），每次请求都重取。
> Next 13/14 时代「默认 force-cache」的说法在旧教程里仍大量流传——别被带偏。
> 想要缓存必须**显式声明**（route 本身是纯静态、没用动态 API 时，仍会在构建期预渲染）。

```tsx
// 下面这段：fetch 的四种缓存语义——默认不缓存，其余三种都要显式声明
// 四种缓存语义各对应一种业务诉求，记住"默认不缓存"是 Next 15+ 的基准行为
// 1. 动态取数（Next 15+ 的默认行为）：每次请求都重取
const res = await fetch(url)                       // 等价 cache: 'no-store'

// 2. SSG 式缓存：构建时取一次，永远复用——要显式写
const res = await fetch('https://api.example.com/posts', { cache: 'force-cache' })

// 3. ISR：60 秒后重新生成
// 构建后按时间戳重新验证，适合半动态内容
const res = await fetch(url, { next: { revalidate: 60 } })

// 4. 带 tag，便于按标签精确刷新
// 配合 revalidateTag 手动失效
const res = await fetch(url, { next: { tags: ['posts'] } })
```

### `generateStaticParams` —— 给动态路由预生成静态页

```tsx
// 下面这段：给动态路由预生成静态页——构建时跑一次，把所有 slug 变成 SSG 页面
// app/blog/[slug]/page.tsx
// generateStaticParams 是"预生成"的入口：构建时执行，返回所有可能的参数组合，
// Next 会为每组 slug 预先生成静态页面——动态路由也能拥有 SSG 的零成本访问
export async function generateStaticParams() {
  const posts = await getAllPosts()
  return posts.map(p => ({ slug: p.slug }))   // 构建时生成所有 /blog/xxx
}
```

---

## 六、Metadata API（SEO 一行搞定）

```tsx
// 下面这段：Metadata API——动态生成 title/description/OG 卡片，不用手写 <head>
// app/blog/[slug]/page.tsx
// generateMetadata 单独负责 SEO：构建/请求时动态生成 <title>、description、OG 卡片，
// 比手写 <head> 更符合 App Router 的约定，且数据同样可以直接查库
import type { Metadata } from 'next'
export async function generateMetadata({ params }): Promise<Metadata> {
  const { slug } = await params
  const post = await getPost(slug)
  return {
    title: post.title,
    description: post.excerpt,
    openGraph: { images: [post.cover] },
  }
}
```

---

## 七、Server Actions（最革命的特性）

**直接在组件里写一个标了 `"use server"` 的函数，前端可以当事件处理器调它**——Next 自动帮你做"前端 → API → 后端"那一段。

```tsx
// 下面这段：Server Action——标了 "use server" 的函数可以直接当表单 action 用
// app/blog/[slug]/Comment.tsx
// Server Action：标了 "use server" 的函数可以同时被 Server Component 和 Client Component 调用，
// Next 自动把它编译成安全的端点并完成"前端 → 服务端"的接线，开发者不用写接口、不用写 fetch
import { comment } from '@/lib/db'                    // §十三 实战实现的 better-sqlite3 封装
import { revalidatePath } from 'next/cache'

async function addComment(formData: FormData) {
  "use server"                                         // ← 关键
  const text = formData.get('text') as string
  // 在服务端函数里直接操作数据库（这里是同步 SQLite，所以不用 await）
  comment.create({ slug: formData.get('slug') as string, text })   // 同步库，不用 await
  // 数据变了要主动通知缓存系统：让这条路径的缓存失效，页面下次渲染读到新数据
  revalidatePath(`/blog/${formData.get('slug')}`)      // 失效缓存，页面立刻更新
}

// 客户端组件（有事件、有表单）：form 的 action 直接指向 Server Action，
// 提交时浏览器调用框架生成的端点，action 里的 FormData 自动收集
export default function CommentForm({ slug }: { slug: string }) {
  return (
    <form action={addComment}>
      // 隐藏字段把 slug 传给 action（action 拿不到组件的 prop，只能靠表单数据传参）
      <input type="hidden" name="slug" value={slug} />
      <textarea name="text" required />
      <button>提交</button>
    </form>
  )
}
```

无需写 `/api/comment` 接口，无需 `fetch`——接线由框架完成。提交态用 React 19 的 `useActionState` / `useFormStatus`（02 篇 §8.5/§8.7 教过）拿 `isPending`，不要手写 useState loading。

---

## 八、流式渲染 + Suspense

慢的部分**先返回骨架，数据好了再"流"过来**：

```tsx
// 下面这段：流式渲染——快的部分先发，慢的包在 Suspense 里等数据再流上来
// app/page.tsx
// 流式渲染：Server Component 返回时先把 Header 等快的部分发出去，
// 被 Suspense 包裹的慢部分（例如 await 数据库）等就绪后再流式追加，互不阻塞
import { Suspense } from 'react'
export default function Home() {
  return (
    <>
      <Header />
      <Suspense fallback={<Skeleton />}>
        // 慢数据放在 Suspense 里：加载期间只渲染 fallback 骨架，数据好了再替换成真实内容
        <SlowPostList />            {/* 这里 await db.query() 也不会卡住 Header */}
      </Suspense>
    </>
  )
}
```

---

## 九、Parallel / Intercepting Routes（高级）

- **Parallel Routes**：`@modal/page.tsx` 同时渲染多个槽（仪表盘场景）。
- **Intercepting Routes**：`(.)photo/[id]` 在当前页拦住一个跳转，把它弹成 Modal（Instagram 看图体验）。

---

## 十、中间件鉴权 `proxy.ts`（Next 16 已改名）

放在项目根目录，每个请求先过它一遍。

> ⚠️ **Next 16 破坏性变更**：`middleware.ts` 改名为 **`proxy.ts`**，导出的函数从 `middleware` 改名为 `proxy`。
> 旧名字在 Next 16 里不再生效；配置项 `skipMiddlewareUrlNormalize` 同步改为 `skipProxyUrlNormalize`。
> 另外 **proxy 只能用 Node.js runtime**（不再支持 Edge runtime）。

```ts
// 下面这段：Next 16 的 proxy.ts（旧的 middleware.ts）——每个请求进来先过一遍门卫
// proxy.ts（Next 16 新名字；Next 15 及以前叫 middleware.ts）
// 每个请求进入应用前先过 proxy：在这里做重定向/鉴权/改写请求头，是"全局门卫"
import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'

// req.nextUrl 是可以改写的副本，req.url 是原始地址——改 nextUrl 再返回才会生效
export function proxy(req: NextRequest) {
  const token = req.cookies.get('token')?.value
  // 访问 /admin 且未带登录 token：直接重定向到登录页，页面内容根本不会被渲染
  if (req.nextUrl.pathname.startsWith('/admin') && !token) {
    return NextResponse.redirect(new URL('/login', req.url))
  }
}

// matcher 限定 proxy 只作用于 /admin/ 开头的路径：不匹配的请求不经过门卫，省性能
export const config = { matcher: ['/admin/:path*'] }
```

---

## 十一、Next 16 升级要点（必读）

Next 16 是一次带强制升级的大版本。官方要求：**Node.js 20.9+ / TypeScript 5.1+ / Chrome·Edge·Firefox 111+ / Safari 16.4+**。

| 变化 | Next 15 及以前 | Next 16 |
|---|---|---|
| 中间件文件名 | `middleware.ts` | **`proxy.ts`**（导出函数 `proxy`） |
| 中间件运行时 | Edge（也支持 Node） | **只能用 Node.js runtime** |
| `params` / `searchParams` / `cookies` / `headers` | 可同步访问（有临时兼容） | **同步访问完全移除，必须 `await`** |
| 构建器 | Webpack 为主 | **Turbopack 成为 `next dev` / `next build` 默认** |
| `revalidateTag` | `revalidateTag('tag')` | **`revalidateTag('tag', profile)`，第二参数必填** |
| PPR | `experimental.ppr` | **顶层 `cacheComponents: true`** |
| `next lint` | 内置 lint 命令 | **已移除**，改用 ESLint / Biome CLI |
| `images.domains` | 可用 | **移除**，改用 `remotePatterns` |
| React Compiler | 实验特性 | **稳定**（`reactCompiler: true`） |

### 异步 Request API（最容易踩的坑）

```tsx
// 下面这段：Next 16 异步 Request API 的正反例——params 必须 await，同步访问直接报错
// ❌ Next 16 直接报错：同步访问被移除
// params 不再是普通对象而是 Promise，不 await 就拿不到里面的值
export default function Page({ params }: { params: { slug: string } }) {
  const { slug } = params
  return <h1>{slug}</h1>
}

// ✅ 必须 await
// params 先解包，cookies()/headers() 等请求级 API 同样要 await——它们返回 Promise
export default async function Page({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params
  const cookieStore = await cookies()          // cookies() / headers() / draftMode() 同样要 await
  return <h1>{slug}</h1>
}
```

跑 `npx next typegen` 可以拿到 `PageProps` / `LayoutProps` / `RouteContext` 这几个全局类型，不用手写 props 形状。

### 缓存 API

```ts
// 下面这段：Next 16 缓存 API 的新旧对照——revalidateTag 必须带 profile 参数
// ❌ Next 16 弃用单参数形式
// 缓存按"profile"分区，不指定分区的旧写法不再支持
revalidateTag('posts')

// ✅ 新签名：第二个参数是缓存 profile
// 决定该 tag 的失效范围与重建策略
revalidateTag('posts', 'max')

// read-your-writes：更新后立刻读到新数据
// 不等缓存刷新，写后即读场景必备
updateTag('posts')

// 手动刷新
// 开发/运维场景的强刷手段
refresh()
```

`cacheLife` / `cacheTag` 已经去掉 `unstable_` 前缀变成稳定 API；`experimental.useCache` 和 `experimental.dynamicIO` 被移除，改用顶层 `cacheComponents`。

### 其他移除项

`next lint` 命令、AMP、runtime config（`serverRuntimeConfig` / `publicRuntimeConfig`）、`experimental_ppr`、`unstable_rootParams`、`next/legacy/image`、`images.domains` 都不再支持。

`next/image` 的默认值也变了：`minimumCacheTTL` 从 60s 变成 4h，`qualities` 只保留 `[75]`，`maximumRedirects` 变成 3，本地 IP 默认被拦截。

> 想退回 Webpack：`next dev --webpack` / `next build --webpack`。
> Turbopack 的开关从 `experimental.turbopack` 挪到了顶层 `turbopack` 选项。

---

## 十二、部署到 Vercel（5 分钟）

1. 把代码 push 到 GitHub。
2. 打开 https://vercel.com → New Project → 选你的仓库。
3. 点 Deploy。完。
4. 之后每次 `git push`，自动构建 + 上线。Pull Request 还会得到独立预览域名。

---

## 十三、实战：Markdown 博客 + 评论

**目标**：
- `/` 列出所有文章（SSG）
- `/blog/[slug]` 渲染 Markdown（SSG + ISR 60s）
- 文章底部有评论框（Server Action 写入 SQLite）

**关键依赖**：
```bash
# 下面这段：实战项目的四个依赖——解析 md（gray-matter/remark）和本地 SQLite
pnpm add gray-matter remark remark-html better-sqlite3
```

**目录**：
```
content/posts/hello.md   → frontmatter + markdown
lib/posts.ts             → 读 content/、解析 md
lib/db.ts                → better-sqlite3 单例
app/page.tsx             → 列表
app/blog/[slug]/page.tsx → 详情 + Comment 组件
```

`lib/posts.ts` 关键代码：

```ts
// 下面这段：lib/posts.ts——读 content/posts/*.md，拆出 frontmatter 和正文
// lib/posts.ts 关键代码：读取 content/posts/*.md，拆出 frontmatter 元数据和正文
// 注意：这是服务端模块（只用 node:fs），只能在 Server Component / Server Action 里调用
import fs from 'node:fs/promises'
import path from 'node:path'
import matter from 'gray-matter'
import { remark } from 'remark'
import html from 'remark-html'

const DIR = path.join(process.cwd(), 'content/posts')
// 列出目录下所有 md 文件，逐个读取并拆分：matter 返回 { data: frontmatter, content: 正文 }
export async function getAllPosts() {
  const files = await fs.readdir(DIR)
  return Promise.all(files.map(async f => {
    const raw = await fs.readFile(path.join(DIR, f), 'utf8')
    const { data, content } = matter(raw)
    // 文件名去掉 .md 后缀当 slug，frontmatter 展开成 title/date 等字段
    return { slug: f.replace(/\.md$/, ''), ...data, content } as any
  }))
}
// 渲染管线：remark 是 Markdown 解析器，remark-html 插件把 Markdown 转成 HTML 字符串，
// 组件里再用 dangerouslySetInnerHTML 注入（内容源自自己的 md 文件，可接受）
export async function renderMd(md: string) {
  return (await remark().use(html).process(md)).toString()
}
```

`lib/db.ts`（§七 Server Action 用的就是它）：

```ts
// 下面这段：lib/db.ts——better-sqlite3 单例封装，Server Action 只调 create / list 两个方法
// lib/db.ts（§七 Server Action 用的就是它）
// better-sqlite3 是同步 SQLite 驱动：服务端直接操作本地文件数据库，无需起后端服务
// 模块级单例：整个服务进程共享同一个连接，避免重复建库
import Database from 'better-sqlite3'

const db = new Database('blog.db')
// 建表 DDL 放在模块加载时执行：create table if not exists 保证重复启动不报错
db.exec(`create table if not exists comments (
  id integer primary key autoincrement,
  slug text not null,
  text text not null,
  created text default (datetime('now'))
)`)

// 把 SQL 操作封装成对象：create 写入、list 按 slug 查询，Server Action 只调这两个方法
export const comment = {
  create: ({ slug, text }: { slug: string; text: string }) =>
    db.prepare('insert into comments (slug, text) values (?, ?)').run(slug, text),
  list: (slug: string) =>
    db.prepare('select * from comments where slug = ? order by id').all(slug) as
      { id: number; slug: string; text: string }[],
}
```

**列表页 / 详情页（T5 的最后一公里，照抄即可跑）**：

```tsx
// 下面这段：博客列表页——纯静态内容，构建时一次性渲染成 HTML
// app/page.tsx —— 列表（SSG）
// 列表页是纯静态内容：构建时一次性取数渲染成 HTML，之后访问零成本，
// 这就是 SSG 对博客/文档类站点的意义
import Link from 'next/link'
import { getAllPosts } from '@/lib/posts'

export default async function Home() {
  // Server Component 里直接 await 数据层，无需任何接口
  const posts = await getAllPosts()
  return (
    <ul>
      // next/link 是 Next 的导航组件：点击不刷新整页，只做客户端跳转（和 05 篇的 Link 同理）
      {posts.map(p => (
        <li key={p.slug}><Link href={`/blog/${p.slug}`}>{p.title}</Link></li>
      ))}
    </ul>
  )
}
```

```tsx
// 下面这段：文章详情页——SSG + ISR 60s，服务端直接渲染 Markdown 和评论列表
// app/blog/[slug]/page.tsx —— 详情（SSG + ISR 60s）+ 评论
import { notFound } from 'next/navigation'
import { getAllPosts, renderMd } from '@/lib/posts'
import { comment } from '@/lib/db'
import CommentForm from './Comment'

// 预生成所有文章的静态页（配合上面的列表页，访问任意 /blog/xxx 都是秒开）
export async function generateStaticParams() {
  return (await getAllPosts()).map(p => ({ slug: p.slug }))
}
// ISR：页面缓存 60 秒，过期后下一次访问重新生成——内容更新不用重新部署
export const revalidate = 60

export default async function Page({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params
  const post = (await getAllPosts()).find(p => p.slug === slug)
  // 文章不存在时触发 Next 的 404 流程（渲染 not-found.tsx），而不是渲染空页面
  if (!post) notFound()
  return (
    <article>
      <h1>{post.title}</h1>
      {/* md 已转成 HTML 字符串，这里直接注入 DOM（危险API，仅用于自己生成的内容） */}
      <div dangerouslySetInnerHTML={{ __html: await renderMd(post.content) }} />
      <hr />
      {/* 服务端直接查库渲染评论列表：读评论不经过任何客户端 JS */}
      {comment.list(slug).map(c => <p key={c.id}>💬 {c.text}</p>)}
      // 评论框是客户端组件（有表单交互），内嵌在服务端渲染的页面里
      <CommentForm slug={slug} />
    </article>
  )
}
```

`Comment.tsx` 就是 §七 那个 `CommentForm`（Server Action 版）。跑通标志：`pnpm build` 后
`out/` 里能看到预渲染的 `/blog/hello/index.html`，dev 模式发条评论立刻上屏。

---

## 周末 Checklist

- [ ] 跑通 `pnpm create next-app` 并理解每个目录
- [ ] 能解释 RSC / Client Component / `"use client"` 边界
- [ ] 写一个动态路由 `[slug]` 并用 `generateStaticParams`
- [ ] 用 `fetch` 三种缓存策略做对比实验
- [ ] 写一个 Server Action 向 SQLite 写数据 + `revalidatePath`
- [ ] 用 `Suspense` 做流式渲染
- [ ] `proxy.ts`（Next 16，原 `middleware.ts`）做一个 `/admin` 鉴权
- [ ] 部署到 Vercel，把链接发给朋友看
- [ ] 实战：Markdown 博客 + 评论功能上线

## 常见错误

| 报错 | 原因 | 解法 |
| --- | --- | --- |
| `useState only works in client component` | 漏写 `"use client"` | 文件首行加 |
| `Functions cannot be passed directly to Client Components` | 把 server 函数当 prop 传给 client | 包成 Server Action 或挪到 client |
| `Hydration failed` | 服务端 HTML ≠ 客户端首渲染 | 检查 `Date.now()`、随机数、`window` |
| `params should be awaited` | Next 15 起 params 是 Promise，Next 16 起同步访问被移除 | `const { slug } = await params` |
| `fetch 每次都重发` | Next 15+ 默认就是 no-store（旧教程说默认 force-cache 已过时） | 要缓存就显式 `cache: 'force-cache'` 或 `next: { revalidate }` |

## 资源
- 官方教程：https://nextjs.org/learn （强烈建议从头打一遍）
- App Router 文档：https://nextjs.org/docs/app
- RSC 解释：https://github.com/reactwg/server-components/discussions/4
- Vercel 部署：https://vercel.com/docs
