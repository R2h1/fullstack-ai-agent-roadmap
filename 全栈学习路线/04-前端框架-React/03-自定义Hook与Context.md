---
title: 自定义 Hook 与 Context
type: weekly-tutorial
chapter: "04"
chapter_title: React 从使用到源码
order: 4
week: 3
duration: 7 天
daily_hours: 2-3
difficulty: ⭐⭐⭐⭐
prerequisites:
  - 第 02 篇
goals:
  - 掌握自定义 Hook 设计原则（use* 命名、逻辑抽取判断公式），独立实现 T2 五件套：useDebounce / useLocalStorage / useFetch / useOnClickOutside / useMediaQuery。
  - 理解 Context 的性能陷阱与解法（useMemo value / 拆分 Context / use-context-selector），交付 Theme + i18n + Auth 三件套并拼装成 mini App。
outputs:
  - 主题/i18n/Auth Hook
tags: [react, custom-hook, context, theme, i18n, auth, dark-mode]
prev: "[[02-Hooks全集]]"
next: "[[04-状态管理与数据获取]]"
created: 2026-06-19
updated: 2026-11-28
---

# 第 03 篇 · 自定义 Hook 与 Context

## 0. 什么时候该写自定义 Hook

判断公式：**两个组件里有 ≥3 行 useEffect / useState 写得几乎一样** → 抽成 `useXxx`。

类比：自定义 Hook = 「**逻辑乐高块**」。组件不再为"怎么订阅 / 怎么发请求 / 怎么读 storage"操心，调用一句 `useFetch(url)` 即可。

**两条命名约定**：
1. 必须以 `use` 开头（让 ESLint 能识别 Hook 规则）
2. 返回值要么是数组（位置无歧义时，模仿 useState），要么是对象（多个值时，避免顺序错）

```tsx
// 下面这段：自定义 Hook 的两种返回值形态——值少用数组，值多用对象
// 推荐
// 返回值形态的选择：值少用数组（和 useState 风格一致，下标即含义），
// 值多用对象（用字段名访问，避免位置记错导致张冠李戴）
const [data, loading] = useFetch(url)        // 简单
const { data, loading, error, refetch } = useFetch(url)  // 字段多
```

---

## 1. useLocalStorage

把 `useState` 持久化到 localStorage。

```tsx
// src/hooks/useLocalStorage.ts
import { useState, useEffect } from 'react'

// 本块把 useState 升级为"刷新页面数据还在"：读、写都对接 localStorage，组件用法和普通 useState 完全一致。
export function useLocalStorage<T>(key: string, initial: T) {
  // 惰性初始化：只在首次渲染时读一次 localStorage。JSON.parse 可能因旧脏数据抛错，try/catch 兜底回默认值
  const [value, setValue] = useState<T>(() => {
    const raw = localStorage.getItem(key)
    if (raw === null) return initial
    try { return JSON.parse(raw) as T } catch { return initial }
  })

  // value 一变就把新值序列化写回 localStorage，实现"状态变 → 持久化"自动同步
  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value))
  }, [key, value])

  // 返回结构与 useState 一致（as const 锁定元组类型），调用方无学习成本
  return [value, setValue] as const
}
```

使用：

```tsx
// 下面这段：useLocalStorage 的调用方式——泛型定类型，第二个参数是初始值
const [theme, setTheme] = useLocalStorage<'light'|'dark'>('theme', 'light')
```

刷新后 theme 还在。

---

## 2. useDebounce

```tsx
// 下面这段：useDebounce 的实现——定时器 + 清理函数，安静 delay 毫秒后值才落定
// src/hooks/useDebounce.ts
import { useState, useEffect } from 'react'

// 核心机制就是"定时器 + 清理"：value 每次变化都重置定时器，只有安静 delay 毫秒后才把值"落定"为 debounced。
// 返回值仍是原始类型 T，对调用方来说和普通 state 没有区别。
export function useDebounce<T>(value: T, delay = 300): T {
  const [debounced, setDebounced] = useState(value)
  useEffect(() => {
    // 每次 value 变化都重设定时器（旧的还没到就先被清理掉），实现"防抖"而不是"节流"
    const id = setTimeout(() => setDebounced(value), delay)
    // 清理函数：value 快速连续变化时，上一次的定时器被作废，保证只有最后一次落定生效
    return () => clearTimeout(id)
  }, [value, delay])
  return debounced
}
```

```tsx
// 下面这段：useDebounce 的调用方式——原始值照常留着，防抖值专门用来发请求
const [q, setQ] = useState('')
const dq = useDebounce(q, 400)
useEffect(() => { /* 用 dq 发请求 */ }, [dq])
```

---

## 3. useFetch（loading / error / abort）

```tsx
// src/hooks/useFetch.ts
import { useState, useEffect } from 'react'

interface State<T> { data: T | null; loading: boolean; error: Error | null }

// 本块是数据获取 Hook 的标准写法，三个要点：loading 初始态、AbortController 取消在途请求、竞态防护。
// 注意它只处理"请求生命周期"，缓存/重试交给第 04 篇的 TanStack Query。
export function useFetch<T>(url: string) {
  const [state, setState] = useState<State<T>>({
    data: null, loading: true, error: null,
  })

  useEffect(() => {
    // AbortController：本请求专属的"取消遥控器"，组件卸载或 url 变化时通过它掐断在途请求
    const ctrl = new AbortController()
    // 每次 url 变化先把 UI 切回 loading 态，避免显示上一次请求的陈旧数据
    setState({ data: null, loading: true, error: null })

    fetch(url, { signal: ctrl.signal })
      .then(r => {
        if (!r.ok) throw new Error(`HTTP ${r.status}`)
        return r.json() as Promise<T>
      })
      .then(data => setState({ data, loading: false, error: null }))
      .catch(error => {
        // 主动取消（卸载/换 url）产生的 AbortError 是预期行为，不当作错误状态展示
        if (error.name === 'AbortError') return
        setState({ data: null, loading: false, error })
      })

    // 清理函数：执行时机是"组件卸载或下次 effect 运行前"，abort 掉在途请求，
    // 配合上面的 AbortError 判断，双保险防止"对已卸载组件 setState"的警告
    return () => ctrl.abort()
  }, [url])

  return state
}
```

> 真实项目优先用第 04 篇的 **TanStack Query**，缓存、重试、并发都帮你处理了。这个 hook 是"懂原理"用的。

---

## 4. useEventListener

绑监听器、自动解绑：

```tsx
// src/hooks/useEventListener.ts
import { useEffect, useRef } from 'react'

// 本块演示一个进阶技巧：事件监听器"常驻绑定、handler 常换"。
// 难点在于 handler 是每次渲染都变的新函数——如果直接把它放进监听器，就得每次 handler 变都解绑重绑，很浪费。
export function useEventListener<K extends keyof WindowEventMap>(
  event: K,
  handler: (e: WindowEventMap[K]) => void,
  target: Window | HTMLElement = window,
) {
  // saved 是"最新 handler 的快照"：ref 更新不触发重渲染，所以监听器只绑一次，但始终调用最新的 handler
  const saved = useRef(handler)
  // 这个 effect 与监听无关，只负责把最新 handler 同步进 ref（闭包陷阱的标准解法之一）
  useEffect(() => { saved.current = handler }, [handler])

  // 监听器只在这里绑一次：依赖 [event, target] 而不是 handler，所以 handler 变化不会解绑重绑
  useEffect(() => {
    const listener = (e: any) => saved.current(e)
    target.addEventListener(event, listener)
    // 清理函数：组件卸载时解绑，这是监听器组件最容易漏的内存泄漏点
    return () => target.removeEventListener(event, listener)
  }, [event, target])
}
```

用 `useRef` 存 handler 是为了「**handler 变化不触发解绑**」。

```tsx
// 下面这段：useEventListener 的调用方式——事件名、回调、可选的挂载目标
useEventListener('keydown', e => { if (e.key === 'Escape') onClose() })
```

---

## 5. useMediaQuery

响应式断点：

```tsx
// 下面这段：useMediaQuery 的实现——把 CSS 媒体查询变成一个布尔 state
// src/hooks/useMediaQuery.ts
import { useState, useEffect } from 'react'

// 把 CSS 媒体查询变成 React 状态：match 变化（屏幕跨过断点）时自动触发重渲染。
// 初始值直接读取一次，首屏就能拿到正确结果，不用等 effect 再等一轮。
export function useMediaQuery(query: string) {
  const [match, setMatch] = useState(() => window.matchMedia(query).matches)
  useEffect(() => {
    // mql 是媒体查询的监听器对象，change 事件在屏幕尺寸跨过 query 时触发
    const mql = window.matchMedia(query)
    const onChange = () => setMatch(mql.matches)
    mql.addEventListener('change', onChange)
    // 清理函数：卸载或 query 变化时移除监听，避免"监听器泄漏 + 读到过期 query"
    return () => mql.removeEventListener('change', onChange)
  }, [query])
  return match
}
```

```tsx
// 下面这段：useMediaQuery 的调用方式——传媒体查询字符串，返回是否命中
const isMobile = useMediaQuery('(max-width: 768px)')
```

> ⚠️ 本篇是 Vite SPA，`window.matchMedia` 直接调没问题；到第 06 篇 Next.js（SSR）里这个初始值要改成
> `useState(false)` + effect 里再读，否则服务端渲染会炸（`window is not defined`）。

### 🔧 动手 1：写 `useToggle`

要求：返回 `[value, toggle, setTrue, setFalse]`。

<details>
<summary>答案</summary>

```tsx
// 下面这段：动手 1 的答案——useToggle，返回值和四个动作全是稳定引用
import { useState, useCallback } from 'react'
// 四件套都包成稳定引用：toggle 用函数式更新拿到最新值取反，三个 setter 是固定动作
export function useToggle(initial = false) {
  const [v, setV] = useState(initial)
  // 空依赖：这三个回调不依赖任何随渲染变化的数据，useCallback 保证引用恒定，
  // 直接传给被 memo 的子组件也不会引发额外渲染
  const toggle = useCallback(() => setV(x => !x), [])
  const setTrue = useCallback(() => setV(true), [])
  const setFalse = useCallback(() => setV(false), [])
  return [v, toggle, setTrue, setFalse] as const
}
```
</details>

---

## 6. useOnClickOutside（T2 点名要的，下拉菜单/Modal 全靠它）

```tsx
// 下面这段：useOnClickOutside 的实现——判断点击目标落在元素内还是外
// src/hooks/useOnClickOutside.ts
import { useEffect, type RefObject } from 'react'

// 逻辑就一条判断："点击目标在不在这个元素内部"。ref 指向的元素就是"要保护的区域"，
// 点区域外面就执行 handler（比如关闭下拉菜单）。
export function useOnClickOutside(
  ref: RefObject<HTMLElement | null>,   // React 19 类型：useRef<HTMLDivElement>(null) 的返回就是这个形状
  handler: () => void,
) {
  useEffect(() => {
    const listener = (e: MouseEvent | TouchEvent) => {
      // ref.current 为 null（尚未挂载）或点击落在元素内部时什么都不做；
      // contains 返回 true 说明点的是"里面"，false 才是"外面"，此时才触发关闭
      if (!ref.current || ref.current.contains(e.target as Node)) return
      handler()
    }
    document.addEventListener('mousedown', listener)
    document.addEventListener('touchstart', listener)
    // 清理函数：鼠标和触摸两套监听一起解绑，卸载组件时不留监听器
    return () => {
      document.removeEventListener('mousedown', listener)
      document.removeEventListener('touchstart', listener)
    }
  }, [ref, handler])
}
```

```tsx
// 下面这段：useOnClickOutside 的调用方式——ref 指向要保护的元素，handler 是"点到外面"时的动作
const menuRef = useRef<HTMLDivElement>(null)
useOnClickOutside(menuRef, () => setOpen(false))
return <div ref={menuRef}>…</div>
```

注意它和 02 篇动手 2 的 Modal 是互补的：Modal 处理「ESC 关闭」，这个处理「点外面关闭」。

---

## 7. Context = 跨层传值（再讲一次）

```tsx
// 下面这段：Context 的默认值 + 自定义 useCtx——把"必须在 Provider 内"的检查收进 Hook
// 默认值 null 是"没有 Provider"的信号，让 useCtx 可以统一抛错而不是把 null 当正常值用
const Ctx = createContext<Value | null>(null)

// 自定义 useCtx 是社区经典模式：把"必须在 Provider 内使用"的检查收进一个 Hook，
// 业务组件里直接 useCtx()，不用每次手动判断 v 是不是 null
function useCtx() {
  const v = useContext(Ctx)
  if (!v) throw new Error('必须在 Provider 内使用')
  return v
}
```

`useCtx` 自定义 hook 是经典模式——把"必须在 Provider 内"的检查塞进去，使用方不用每次写。

---

## 8. Context 性能陷阱

⚠️ **Provider 的 value 引用变 → 所有消费者都重渲染**。

错误：

```tsx
// 下面这段：Context 性能陷阱的反例——value 写成对象字面量，每次渲染都是新引用
// ❌ 陷阱：每次渲染都新写一个对象字面量 value，引用每轮都变——
// Context 比较 value 用的是引用，引用变了就通知所有消费者重渲染，Layout 白忙一场
// 每次 Layout 重渲染都生成新对象
<ThemeCtx.Provider value={{ theme, setTheme }}>
```

正确：

```tsx
// 下面这段：Context 性能陷阱的正解——用 useMemo 把 value 引用钉死
// ✅ 用 useMemo 把 value 的引用"钉死"：只有 theme 真正变化时才产生新引用，
// Layout 其他原因的重渲染不会误伤消费者——这就是 Context 性能优化的基本功
const value = useMemo(() => ({ theme, setTheme }), [theme])
return <ThemeCtx.Provider value={value}>...</ThemeCtx.Provider>
```

### 7.1 拆分 Context

读得多的"值"和读得少的"setter"分开：

```tsx
// 下面这段：拆分 Context——把"值"和"改值的动作"放进两条互不干扰的频道
// 拆分思路：读得多的"值"和读得少的"动作"放进两条不同的频道，互不干扰
// 订阅 Value 的组件（大部分）切主题时才会重渲染；订阅 Setter 的组件（就是切换按钮本身）不受影响
const ThemeValueCtx = createContext<'light'|'dark'>('light')
const ThemeSetterCtx = createContext<(t: 'light'|'dark') => void>(() => {})
```

只读组件订阅 Value，按钮组件订阅 Setter——切主题不会让按钮重渲。

### 7.2 use-context-selector

更精细：选 Context 中的某个字段，字段没变就不重渲：

```bash
# 下面这段：安装 use-context-selector——它能只订阅 Context 里的某个字段
pnpm add use-context-selector
```

```tsx
// 下面这段：useContextSelector 的用法——selector 决定只订阅哪个字段
import { useContextSelector } from 'use-context-selector'
// selector 就是一个"取字段的函数"：只订阅 v.theme 这一个字段，
// Context 里其他字段（如用户信息）变化时，这个组件不会收到重渲染通知
const theme = useContextSelector(Ctx, v => v.theme)   // 只订阅 theme
```

判断：**Context value 字段超过 3 个 + 字段更新频率不一样** → 用 selector 或 Zustand（第 04 篇）。

---

## 9. Theme Context 实战（暗黑模式）

```tsx
// 下面这段：Theme Context 的完整实现——持久化 + 写 DOM + 广播三件事
// src/context/ThemeContext.tsx
import { createContext, useContext, useMemo, useEffect } from 'react'
import { useLocalStorage } from '../hooks/useLocalStorage'

type Theme = 'light' | 'dark'
interface Ctx { theme: Theme; toggle: () => void }
// 类型是 Ctx | null：Provider 缺省值用 null，配合下面的 useTheme 做空值检查
const ThemeCtx = createContext<Ctx | null>(null)

// Provider 组装三件事：用 useLocalStorage 持久化主题、把主题写进 DOM、把 {theme, toggle} 通过 Context 广播
export function ThemeProvider({ children }: { children: React.ReactNode }) {
  const [theme, setTheme] = useLocalStorage<Theme>('theme', 'light')

  // 主题变化时写到 <html data-theme> 上，CSS 里的变量选择器读它切换配色（CSS 方案见下）
  useEffect(() => {
    document.documentElement.dataset.theme = theme
  }, [theme])

  // value 用 useMemo 钉住：只有 theme 变化才换引用，避免 Provider 重渲染拖累整个子树
  const value = useMemo<Ctx>(() => ({
    theme,
    // 函数式更新：基于最新 theme 取反，不依赖闭包里的旧值
    toggle: () => setTheme(t => t === 'light' ? 'dark' : 'light'),
  }), [theme, setTheme])

  return <ThemeCtx.Provider value={value}>{children}</ThemeCtx.Provider>
}

// 导出自定义 Hook 是 Context 的标配用法：业务方 useTheme() 即可，找不到 Provider 直接抛错，问题在开发期暴露
export function useTheme() {
  const v = useContext(ThemeCtx)
  if (!v) throw new Error('useTheme must be inside ThemeProvider')
  return v
}
```

CSS：

```css
/* 下面这段：暗黑模式的 CSS 变量方案——JS 只改 data-theme，配色全交给 CSS 变量 */
/* 两个 data-theme 值各自定义一组同名变量，body 只认 var()，切换时不用重写样式 */
:root[data-theme='light'] { --bg: #fff; --fg: #111; }
:root[data-theme='dark']  { --bg: #111; --fg: #eee; }
/* body 用变量取色，所以换主题时只换变量值，body 这条规则一行都不用动 */
body { background: var(--bg); color: var(--fg); }
```

按钮：

```tsx
// 下面这段：切换主题的按钮——用 useTheme 拿状态和动作，不接触 Context 本体
function ThemeToggle() {
  const { theme, toggle } = useTheme()
  return <button onClick={toggle}>{theme === 'light' ? '🌙' : '☀️'}</button>
}
```

---

## 10. i18n Context 实战

```tsx
// 下面这段：i18n Context 的完整实现——词表 + 取词函数 t(k)
// src/context/I18nContext.tsx
import { createContext, useContext, useMemo } from 'react'
import { useLocalStorage } from '../hooks/useLocalStorage'

// 词表：每种语言一个对象，Key 用联合类型从 zh 的键推导，拼错 key 在编译期就报错
const dict = {
  zh: { hello: '你好', logout: '退出' },
  en: { hello: 'Hello', logout: 'Logout' },
}
type Lang = keyof typeof dict
type Key = keyof typeof dict['zh']

interface Ctx { lang: Lang; setLang: (l: Lang) => void; t: (k: Key) => string }
const I18nCtx = createContext<Ctx | null>(null)

// 和 Theme 模式完全同构：语言状态持久化 + value 用 useMemo 钉引用 + 导出 useI18n 供业务使用
export function I18nProvider({ children }: { children: React.ReactNode }) {
  const [lang, setLang] = useLocalStorage<Lang>('lang', 'zh')
  const value = useMemo<Ctx>(() => ({
    lang, setLang,
    // t(k) 是取词函数：根据当前语言从词表里查出文案，调用方只写 t('hello')
    t: (k) => dict[lang][k],
  }), [lang, setLang])
  return <I18nCtx.Provider value={value}>{children}</I18nCtx.Provider>
}

// 一行版 use 钩子：取不到 Context 就抛错，风格和 useTheme 保持一致
export const useI18n = () => {
  const v = useContext(I18nCtx); if (!v) throw new Error('I18nProvider missing')
  return v
}
```

正式项目用 **react-i18next** 或 **lingui**——这里只学原理。

---

## 11. Auth Context 实战

```tsx
// 下面这段：Auth Context 的完整实现——登录态存在 localStorage，刷新不掉登录
// src/context/AuthContext.tsx
import { createContext, useContext, useMemo, useState } from 'react'

interface User { id: string; name: string }
interface Ctx {
  user: User | null
  login: (name: string, pwd: string) => Promise<void>
  logout: () => void
}
const AuthCtx = createContext<Ctx | null>(null)

// 与 Theme 的区别：这里用 useState + 手动读写 localStorage 演示"登录态"，
// 主题和语言是"用户偏好"，登录态是"会话状态"——两者存储方式可以不同，但 Context 模式一致
export function AuthProvider({ children }: { children: React.ReactNode }) {
  // 惰性初始化：首屏直接从 localStorage 恢复登录态，刷新页面不会掉登录
  const [user, setUser] = useState<User | null>(() => {
    const raw = localStorage.getItem('user')
    return raw ? JSON.parse(raw) : null
  })

  const value = useMemo<Ctx>(() => ({
    user,
    login: async (name, pwd) => {
      // 真实项目走 API
      await new Promise(r => setTimeout(r, 500))
      const u = { id: '1', name }
      setUser(u)
      localStorage.setItem('user', JSON.stringify(u))
    },
    logout: () => {
      setUser(null)
      localStorage.removeItem('user')
    },
  }), [user])

  return <AuthCtx.Provider value={value}>{children}</AuthCtx.Provider>
}

export const useAuth = () => {
  const v = useContext(AuthCtx); if (!v) throw new Error('AuthProvider missing')
  return v
}
```

---

## 12. 综合实战：mini App

把三个 Context 套起来。

```tsx
// 下面这段：入口的 Provider 嵌套——三个 Context 一层层套住整棵 App
// src/main.tsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import { ThemeProvider } from './context/ThemeContext'
import { I18nProvider } from './context/I18nContext'
import { AuthProvider } from './context/AuthContext'
import App from './App'
import './index.css'

// Provider 嵌套顺序就是"作用域范围"：内层 Provider 覆盖外层，这里的顺序让三个 Context 都覆盖整个 App
// 想要"某块区域用不同的主题"，在该区域里再套一层 ThemeProvider 即可
createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <ThemeProvider>
      <I18nProvider>
        <AuthProvider>
          <App />
        </AuthProvider>
      </I18nProvider>
    </ThemeProvider>
  </StrictMode>,
)
```

```tsx
// 下面这段：业务组件 App——三个自定义 Hook 各取所需，页面里没有一行 Context 样板
// src/App.tsx
import { useState } from 'react'
import { useTheme } from './context/ThemeContext'
import { useI18n } from './context/I18nContext'
import { useAuth } from './context/AuthContext'

// 业务组件里不再出现 createContext/useContext 样板：三个自定义 Hook 各取所需，这就是抽 Hook 的收益
export default function App() {
  const { theme, toggle } = useTheme()
  const { lang, setLang, t } = useI18n()
  const { user, login, logout } = useAuth()
  const [name, setName] = useState('')

  return (
    <div style={{ padding: 24 }}>
      <header style={{ display: 'flex', gap: 12 }}>
        <button onClick={toggle}>{theme === 'light' ? '🌙' : '☀️'}</button>
        <select value={lang} onChange={e => setLang(e.target.value as any)}>
          <option value="zh">中</option>
          <option value="en">EN</option>
        </select>
        {user
          // 条件渲染：登录了就显示欢迎语 + 登出按钮，没登录就显示名字输入框 + 登录按钮
          ? <><span>{t('hello')}, {user.name}</span><button onClick={logout}>{t('logout')}</button></>
          : (
            <>
              <input value={name} onChange={e => setName(e.target.value)} placeholder="name" />
              <button onClick={() => login(name, '')}>Login</button>
            </>
          )}
      </header>
      <main><h1>{t('hello')}</h1></main>
    </div>
  )
}
```

🎉 一个能切换主题、切换语言、登录登出的 mini App 就完工了——刷新页面状态都还在。

### 🔧 动手 2

加一个 `<RequireAuth>{children}</RequireAuth>` 组件：未登录时显示 "请先登录"。

<details>
<summary>答案</summary>

```tsx
// 下面这段：动手 2 的答案——路由守卫组件，未登录时不渲染子树
import { useAuth } from './context/AuthContext'
// 路由守卫组件：靠 useAuth 拿到登录态，未登录提前 return 一个提示页，逻辑和权限拦截完全分离
export function RequireAuth({ children }: { children: React.ReactNode }) {
  const { user } = useAuth()
  if (!user) return <p>请先登录</p>
  return <>{children}</>
}
```
</details>


---

## 周末检查

### ✅ Checklist
- [ ] 写过 ≥3 个自定义 Hook
- [ ] 知道 Context value 必须用 useMemo
- [ ] 会拆分 Context 优化性能
- [ ] 跑通 Theme + i18n + Auth 三件套
- [ ] 理解"什么逻辑该抽 Hook，什么不该"

### 🐛 错误清单
- "Cannot find Context" → 忘记用 Provider 包，或者 Provider 在子树外
- 切主题时整个页面闪烁重渲 → value 没 useMemo
- 自定义 Hook 不工作 → 没以 use 开头，或写在条件里
- 自定义 Hook 死循环 → 依赖数组里放了"每次新引用"的对象

### 📚 资源
- usehooks-ts：<https://usehooks-ts.com/> 现成 hook 仓库（学过原理后可以直接用）
- react-i18next：<https://react.i18next.com/>
- use-context-selector：<https://github.com/dai-shi/use-context-selector>
