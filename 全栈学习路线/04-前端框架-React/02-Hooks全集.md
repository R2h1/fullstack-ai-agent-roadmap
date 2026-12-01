---
title: Hooks 全集
type: weekly-tutorial
chapter: "04"
chapter_title: React 从使用到源码
order: 3
week: 2
duration: 7 天
daily_hours: 2-3
difficulty: ⭐⭐⭐
prerequisites:
  - 第 01 篇
goals:
  - 吃透 useState/useEffect/useRef/useMemo/useCallback 的机制与陷阱（闭包陷阱、竞态、依赖数组），能背出并解释 Hook 三铁律。
  - 掌握并发特性 useTransition/useDeferredValue 与 React 19 新增：use、useActionState、useOptimistic、useFormStatus、ref as prop。
  - 周末交付：防抖搜索框 + Modal——并知道 useMemo/useCallback「何时不该用」。
outputs:
  - 搜索框（防抖+transition）+ Modal
tags: [react, hooks, useState, useEffect, useMemo, useRef, useReducer, useContext]
prev: "[[01-React入门与JSX]]"
next: "[[03-自定义Hook与Context]]"
created: 2026-06-19
updated: 2026-11-28
---

# 第 02 篇 · Hooks 全集

## 0. 为什么有 Hooks

2018 年前，React 状态只能用 class 组件：

```tsx
// 下面这段：类组件写计数器的完整代价——bind this、生命周期三件套都要写
// 旧时代痛苦
class Counter extends React.Component {
  constructor(props) {
    super(props)
    this.state = { n: 0 }
    this.inc = this.inc.bind(this)   // 又要 bind this
  }
  inc() { this.setState({ n: this.state.n + 1 }) }
  componentDidMount() { /* 副作用 */ }
  componentDidUpdate() { /* 同样的副作用又要写一遍 */ }
  componentWillUnmount() { /* 还要清理 */ }
  render() { return <button onClick={this.inc}>{this.state.n}</button> }
}
```

两大痛：
1. **this 地狱**——每个方法都要 bind
2. **逻辑无法复用**——同一份"订阅 - 取消订阅"要在三个生命周期里写

Hook 把状态和副作用变成「**函数**」，可以像乐高一样自由组合：

```tsx
// 下面这段：同一个计数器改用函数组件写——状态和副作用都收进两个 Hook
function Counter() {
  const [n, setN] = useState(0)
  // 一个 useEffect 同时顶替了类组件的 componentDidMount + componentDidUpdate + componentWillUnmount：
  // 首次渲染跑"副作用"，return 的函数就是清理函数，而且 Hook 按固定顺序执行，没有 this 要绑
  useEffect(() => { /* 副作用 */ return () => { /* 清理 */ } }, [])
  return <button onClick={() => setN(n + 1)}>{n}</button>
}
```

---

## 1. Hook 三铁律

1. **必须在组件函数顶层调用**——不能写在 if/for/嵌套函数里
2. **只能在函数组件或自定义 Hook 里调用**——不能在普通函数里
3. **每次渲染顺序必须一致**——React 靠调用顺序识别哪个是哪个 state

类比：Hook 是「**抽屉编号**」，React 按顺序 1、2、3 取。如果有时跳过 2，就拿错抽屉里的东西。

错误示例：

```tsx
// 下面这段：Hook 三铁律的反面教材——把 useState 塞进 if 里，Hook 顺序就错位了
function Bad({ show }: { show: boolean }) {
  // ❌ 条件调用：show 为 false 时这个 Hook 根本不执行，本次渲染的 Hook 顺序就和上一次不一致了
  // React 按"调用顺序"给 Hook 编号，一旦错位，后面的 state 全被错认，这是最典型的翻车现场
  if (show) {
    const [n, setN] = useState(0)   // ❌ 条件调用
  }
}
```

正确：

```tsx
// 下面这段：铁律的正确写法——Hook 永远在顶层调用，条件判断放在 Hook 之后
function Good({ show }: { show: boolean }) {
  const [n, setN] = useState(0)   // ✅ 顶层
  if (!show) return null
  return <p>{n}</p>
}
```

ESLint 插件 `eslint-plugin-react-hooks` 会自动检查，**必装**。

---

## 2. useState

### 2.1 基础

```tsx
// 下面这段：useState 的基础形态——返回「当前值 + 修改函数」这一对
const [count, setCount] = useState(0)
const [user, setUser] = useState<User | null>(null)
```

`useState(initial)` 返回一对：当前值 + 修改函数。

### 2.2 函数式更新

```tsx
// 下面这段：闭包陷阱的正反对照——新值依赖旧值就必须用函数式更新
// ❌ 连点 3 次只 +1（闭包陷阱）
// 原因：三行里的 count 都是同一轮渲染里"冻结"的快照，setCount(count+1) 读的都是旧值，
// 三次写入都被最后的结果覆盖——这正是 React 推荐"函数式更新"的原因
const inc = () => {
  setCount(count + 1)
  setCount(count + 1)
  setCount(count + 1)
}

// ✅ 连点 3 次 +3
// 函数式更新把"怎么算新值"交给 React：每次都在最新状态上执行 c => c+1，排队结算，不丢更新
const inc = () => {
  setCount(c => c + 1)
  setCount(c => c + 1)
  setCount(c => c + 1)
}
```

**只要新值依赖旧值，就用函数式更新**——这是铁律。

### 2.3 惰性初始化

```tsx
// 下面这段：惰性初始化的正反对照——传值每次渲染都重算，传函数只算一次
// ❌ 每次渲染都跑一遍 expensiveCalc
// useState 的参数在每次渲染时都会被求值，所以把它写成函数调用的代价是每轮渲染都重算
const [data, setData] = useState(expensiveCalc())

// ✅ 只在第一次渲染跑一次
// 传"函数"给 useState，React 只在初始化时调用它一次，之后渲染直接复用结果——惰性初始化
const [data, setData] = useState(() => expensiveCalc())
```

### 2.4 对象/数组要"产生新引用"

```tsx
// 下面这段：对象/数组状态必须"产生新引用"——React 用 Object.is 判断有没有变
// ❌ 不会触发渲染！React 用 Object.is 比较，引用没变
user.name = 'Tom'
setUser(user)

// useState 的判等用的是 Object.is（引用比较）：原地改对象属性，React 根本不知道数据变了，UI 不会刷新
// ✅
// 记住一个总原则：setState 传的永远是"新值/新引用"，展开或 filter/map 造一个新对象/数组出来
setUser({ ...user, name: 'Tom' })
setList([...list, newItem])
setList(list.filter(x => x.id !== id))
```

### 🔧 动手 1：写一个 Stopwatch

要求：开始 / 暂停 / 重置，显示 ss.ms。

<details><summary>答案</summary>

```tsx
import { useState, useEffect, useRef } from 'react'
// 本块是 Stopwatch 完整实现，是"useEffect 依赖 + 清理函数 + useRef"的最佳综合示例。
// 关键设计：把"已经计时多少毫秒"记在 startRef（不触发渲染的可变值），
// 定时器每 16ms 只 setMs 一个数字，避免了用 setState 存起点导致的时间漂移。
export default function Stopwatch() {
  const [ms, setMs] = useState(0)
  const [running, setRunning] = useState(false)
  const startRef = useRef(0)

  // 依赖 [running]：只有"开始/暂停"这一种变化才需要重设定时器；
  // 每 16ms 的 setMs 更新不会重复执行这个 effect，否则定时器会被疯狂重建
  useEffect(() => {
    if (!running) return
    // 从"当前时刻倒推已经过了多少毫秒"确定计时起点，暂停再开始时接着算而不是从头计时
    startRef.current = Date.now() - ms
    const id = setInterval(() => setMs(Date.now() - startRef.current), 16)
    // 清理函数：running 变回 false（暂停）或组件卸载时执行，关掉定时器，否则定时器永远在跑
    return () => clearInterval(id)
  }, [running])

  return (
    <div>
      <h2>{(ms / 1000).toFixed(2)}s</h2>
      // 函数式更新：取反永远依赖上一个值，避免连点时状态丢失
      <button onClick={() => setRunning(r => !r)}>{running ? '暂停' : '开始'}</button>
      <button onClick={() => { setMs(0); setRunning(false) }}>重置</button>
    </div>
  )
}
```
</details>

---

## 3. useEffect

「**渲染后**」执行的副作用——发请求、订阅、改 document.title 等。

```tsx
// 下面这段：useEffect 的最小骨架——effect 体 + 依赖数组，依赖决定它什么时候重跑
useEffect(() => {
  document.title = `${count} 条消息`
// 依赖数组 [count]：count 变化才重跑 effect；如果写成 []，标题就会永远停在第一次渲染的值上。
// 依赖数组就是"告诉 React：哪些数据变了，这个 effect 才需要重做"
}, [count])
```

### 3.1 依赖数组三种写法

```tsx
// 下面这段：依赖数组的三种写法，一行一条——分别对应"每次跑""只跑一次""跟着谁跑"
useEffect(() => { ... })          // 每次渲染都跑（几乎不用）
useEffect(() => { ... }, [])      // 只在挂载时跑一次（StrictMode 会两次）
useEffect(() => { ... }, [a, b])  // a 或 b 变就跑
```

### 3.2 清理函数

```tsx
// 下面这段：清理函数的最小写法——订阅了什么，就要 return 一个取消的函数
useEffect(() => {
  const id = setInterval(tick, 1000)
  // 清理函数是"配对的收尾"：卸载组件、或下次 effect 执行之前，React 都会先调它。
  // 所以每个订阅/定时器/事件监听，都要在 return 里写对应的取消逻辑，否则就是泄漏
  return () => clearInterval(id)   // 卸载或下次执行前调用
}, [])
```

类比：`useEffect` 是「**布置任务**」，return 的函数是「**收拾善后**」。订阅了就要退订，setInterval 了就要 clear，监听了 window event 就要 remove。

### 3.3 闭包陷阱

```tsx
// 下面这段：闭包陷阱的典型现场——effect 里用到的变量必须写进依赖数组
function Chat({ roomId }: { roomId: string }) {
  // effect 执行时把当时的 roomId 捕获进闭包；依赖数组写 [roomId]，roomId 一变，React 就先清理旧连接、
  // 再带着"新 roomId"重跑这个 effect。漏写依赖 = 闭包里永远绑着第一次渲染的旧值
  useEffect(() => {
    const conn = connect(roomId)
    return () => conn.disconnect()
  }, [roomId])   // ⚠️ 必须把 roomId 写进依赖
}
```

如果忘写依赖，effect 里的 `roomId` 会**永远是第一次的值**——这是新人 80% bug 来源。

ESLint 插件 `react-hooks/exhaustive-deps` 会自动报警。

### 3.4 fetch 数据放 useEffect 的取舍

```tsx
// 下面这段：在 useEffect 里发请求的经典写法——cancelled 标记用来挡掉迟到的响应
useEffect(() => {
  // cancelled 是"作废标记"：组件卸载后请求才返回时，靠它拦住 setState，避免"对已卸载组件更新"的警告和内存泄漏
  let cancelled = false
  fetch('/api/users').then(r => r.json()).then(d => {
    if (!cancelled) setUsers(d)
  })
  // 组件卸载或下次执行前先跑清理：无论请求在不在途，都把 cancelled 置 true，让迟到的结果被丢弃
  return () => { cancelled = true }
}, [])
```

**坑**：竞态条件——快速切换 props 时，旧请求晚到会覆盖新数据。要么用 `cancelled` 标志，要么用 AbortController，要么直接上 **TanStack Query**（第 04 篇讲，强烈推荐）。

---

## 4. useRef

两大用途：

### 4.1 访问 DOM

```tsx
// 下面这段：useRef 的第一种用途——拿 DOM 节点，初值 null，渲染后才能读到
// DOM 引用：初值 null，渲染完成、DOM 挂上后 React 把真实节点填进 .current；
// 所以渲染期间直接读 ref.current 拿不到 DOM，必须在 useEffect 里用
const inputRef = useRef<HTMLInputElement>(null)
useEffect(() => { inputRef.current?.focus() }, [])
return <input ref={inputRef} />
```

### 4.2 存可变值（不触发渲染）

```tsx
// 下面这段：useRef 的第二种用途——存"改了也不想触发渲染"的可变值
// 可变值：修改 ref.current 不会触发渲染，适合存"计数器"这类不想引起重渲染的数据
const renderCount = useRef(0)
useEffect(() => { renderCount.current += 1 })
```

类比：useState 是「**展柜里的展品**」（动了通知大家），useRef 是「**抽屉里的笔记**」（自己改自己看，不通知）。

⚠️ **不要在渲染期读 ref.current** 来决定 UI——它不会触发更新。

---

## 5. useMemo / useCallback

```tsx
// 下面这段：useMemo 缓存"计算结果"，useCallback 缓存"函数引用"——两者都靠依赖数组判断要不要重算
// useMemo：缓存计算结果
// 依赖 [items] 不变就复用上次结果；items 一变，新的 slowFn 结果才重新算
const expensive = useMemo(() => slowFn(items), [items])

// useCallback：缓存函数引用
// 依赖 [id] 不变时 handle 引用不变，传给被 memo 的子组件才不会白跑
const handle = useCallback(() => doThing(id), [id])
```

### 5.1 什么时候用？

**不要默认全包**！包裹本身有成本（要存依赖、对比依赖）。规则：

| 场景 | 用吗 |
|---|---|
| 普通的 onClick 处理 | ❌ 不用 |
| 计算 100ms+ 的值 | ✅ useMemo |
| 传给被 memo 包裹的子组件的 prop | ✅ useCallback / useMemo |
| 当 useEffect 依赖项 | ✅ useCallback |

### 5.2 React Compiler（已稳定）

React 19 配套的 **React Compiler**（2025-10 发布 v1.0 正式版）会**自动**给所有组件加 memo。注意它默认不开启——装上、接好之后，你**几乎不用再写 useMemo/useCallback**。

```bash
# 下面这段：装 React Compiler 插件——它会在编译期自动给组件加 memo
pnpm add babel-plugin-react-compiler
```

```ts
// 下面这段：在 Vite 里接上 React Compiler——react 插件的 babel.plugins 里加一行
// vite.config.ts
plugins: [react({ babel: { plugins: ['babel-plugin-react-compiler'] } })]
```

口诀：**"先把代码写清楚，性能交给 Compiler"**。

---

## 6. useReducer

state 多、转换复杂时，把"怎么变"集中到一个 reducer 里：

```tsx
// 下面这段：useReducer 的标准写法——action 用联合类型描述，reducer 是纯函数
type Action =
  | { type: 'add'; text: string }
  | { type: 'toggle'; id: number }
  | { type: 'remove'; id: number }

// reducer 是纯函数：拿到旧 state 和"动作描述"，返回新 state，绝不直接改旧数据。
// 每次 dispatch 都是一个完整可追踪的事件，这正是"状态机"的含义
function reducer(state: Todo[], action: Action): Todo[] {
  switch (action.type) {
    case 'add': return [...state, { id: Date.now(), text: action.text, done: false }]
    case 'toggle': return state.map(t => t.id === action.id ? { ...t, done: !t.done } : t)
    case 'remove': return state.filter(t => t.id !== action.id)
  }
}

// useReducer 把 reducer 接入组件：todos 是状态，dispatch 是"发动作"的唯一入口
function App() {
  const [todos, dispatch] = useReducer(reducer, [])
  return <button onClick={() => dispatch({ type: 'add', text: 'Hi' })}>+</button>
}
```

类比：useState 是「**散装变量**」，useReducer 是「**状态机**」——所有变更走 dispatch，可追溯可测试。

判断：**state 字段超过 3 个 + 转换逻辑复杂时**用 useReducer。

---

## 7. useContext

跨层传值，避免 props 钻孔：

```tsx
// 下面这段：Context 的三件套——createContext 建频道、Provider 广播、useContext 订阅
// createContext：建一个"全局广播频道"，默认值 'light' 是 Provider 没包裹时组件读到的兜底值
const ThemeCtx = createContext<'light' | 'dark'>('light')

// Provider 是"广播站"：其 value 变化时，所有在它内部、调用了 useContext 的子组件都会重渲染
function App() {
  return <ThemeCtx.Provider value="dark"><Page/></ThemeCtx.Provider>
}

function Page() {
  return <Title/>
}

// useContext：订阅频道。Title 没有接任何 props，却能直接拿到暗色主题——这就是"避免 props 钻孔"
function Title() {
  const theme = useContext(ThemeCtx)
  return <h1 className={theme}>Hi</h1>
}
```

⚠️ **Provider 的 value 变 → 所有用 useContext 的子组件都重渲**。性能优化看第 03 篇。

---

## 8. 并发特性与新 Hook（18/19）

> 先正名：**useId / useTransition / useDeferredValue 是 React 18 引入的**，React 19 真正的新 hook
> 是下面的 `use` 和表单三件套（8.5~8.7）。面试别把年份说串。

### 8.1 useId（18）

生成稳定唯一 id（SSR 不冲突）：

```tsx
// 下面这段：useId 生成一个服务端客户端一致的 id，专治 label/input 配对
// useId 在服务端渲染和客户端渲染时生成一致的 id，专门用来给 label/input 这类需要互相配对的
// 无语义元素做关联，避免服务端和客户端拼出的 id 不一致导致警告
const id = useId()
return <><label htmlFor={id}>姓名</label><input id={id} /></>
```

### 8.2 useTransition（18）

把更新标记为"非紧急"，让浏览器先处理紧急的（比如打字）：

```tsx
// 下面这段：useTransition 的用法——把耗时的更新降级成"非紧急"，不阻塞输入
// useTransition：把一次"耗时的更新"标记为低优先级。isPending 是过渡进行中的标志，可用来做加载提示
const [isPending, startTransition] = useTransition()
const handleChange = (e) => {
  // 紧急更新：输入框的值必须立刻跟上手指，不能被任何慢操作拖住
  setQuery(e.target.value)              // 紧急（保证输入流畅）
  // 低优先级更新：搜索结果晚一点出来没关系，React 会先响应上面的紧急更新，再抽空执行这里的
  startTransition(() => {
    setResults(slowSearch(e.target.value))  // 非紧急（搜索结果可以慢一拍）
  })
}
```

### 8.3 useDeferredValue（18）

延迟一个值，让昂贵渲染滞后：

```tsx
// 下面这段：useDeferredValue 的用法——把昂贵渲染挂到"滞后一拍"的值上
// useDeferredValue：返回一个"滞后一拍的副本"。query 是最新的，deferredQuery 是过期的旧值，
// 把昂贵的渲染（<SlowList>）喂给滞后值，让紧急的输入渲染优先完成
const deferredQuery = useDeferredValue(query)
return <SlowList q={deferredQuery} />
```

### 8.4 use（React 19 新）

可以「**直接 await Promise**」，配合 Suspense：

```tsx
// 下面这段：React 19 的 use——在组件里直接 await 一个 Promise，配合 Suspense 用
// use 的核心能力：在组件里"消费"一个 Promise——promise 未完成时组件自动挂起，
// 由外层 Suspense 先显示 fallback，完成后再带着结果重新渲染
function User({ promise }: { promise: Promise<User> }) {
  const user = use(promise)   // 自动 throw promise → Suspense 接住
  return <div>{user.name}</div>
}

// Suspense 就是"等数据时的占位框"：promise resolve 后自动把 <User> 换成真实内容
<Suspense fallback="loading…">
  <User promise={fetchUser()} />
</Suspense>
```

`use` 还可以读 Context，且**能写在 if 里**（破例！）。

### 8.5 useActionState（19 新增，表单主力）

「受控输入 + 提交处理 + loading 态」三合一——action 第一参是上次状态，第二参是表单 FormData：

```tsx
// 下面这段：useActionState 的完整表单例子——action 收表单数据，返回结果状态
import { useActionState } from 'react'

// action 是纯函数：prev 是上一次提交的结果状态（初值 null），formData 是浏览器自动收集的表单数据。
// 它把"提交处理 + 错误回显 + loading 态"打包成一次调用，替代了手写 useState 的样板代码
async function register(prev: { msg: string } | null, formData: FormData) {
  const email = formData.get('email')
  // ...调 API；throw / 返回错误对象都行
  return { msg: `已注册 ${email}` }
}

export function RegisterForm() {
  // 三元返回：[结果状态, 可直接挂给 <form action> 的函数, 是否提交中]
  const [state, formAction, isPending] = useActionState(register, null)
  return (
    // form 的 action 不再只是 URL，而是 React 函数——浏览器原生提交 + React 接管校验与渲染
    <form action={formAction}>
      <input name="email" />
      // isPending 由框架维护：提交期间自动禁用按钮并显示"提交中…"
      <button disabled={isPending}>{isPending ? '提交中…' : '注册'}</button>
      {state && <p>{state.msg}</p>}
    </form>
  )
}
```

### 8.6 useOptimistic（19 新增）

先上屏、后同步（点赞/发评论）：action 里 `addOptimistic(draft)` 立刻渲染乐观项，请求成功后框架自动丢弃乐观态、换回真实数据：

```tsx
// 下面这段：useOptimistic 的用法——先上屏一份假数据，服务器回来再换真的
// 乐观更新：第二个参数是 reducer——收到 draft 时立刻拼一条"sending: true"的假数据上屏，
// 等真实请求回来，React 自动丢弃乐观项、换回服务端数据，用户几乎感受不到等待
const [messages, addOptimistic] = useOptimistic(
  serverMessages,
  (state, draft: string) => [...state, { text: draft, sending: true }],
)
```

### 8.7 useFormStatus（19 新增）

子组件直接读父 `<form>` 的提交状态，不用逐层传 props：

```tsx
// 下面这段：useFormStatus 的用法——子组件直接读父 form 的提交状态
import { useFormStatus } from 'react-dom'

// 调用它的组件必须渲染在某个 <form> 内部：返回的 pending 反映"父表单正在提交中"，
// 这样提交按钮不用父组件逐层传 props 也能自己显示禁用态
function SubmitButton() {
  const { pending } = useFormStatus()
  return <button disabled={pending}>{pending ? '提交中…' : '提交'}</button>
}
```

> **ref as prop**（React 19）：`forwardRef` 基本退役——函数组件直接把 `ref` 当普通 prop 收：
> `<MyInput ref={r} />`，组件内解构 `props.ref` 即可。

---

## 9. 实战：搜索框（防抖 + transition）

```tsx
// src/components/Search.tsx
import { useState, useEffect, useTransition } from 'react'

// 假搜索：200ms 后返回过滤结果，模拟真实网络延迟
const fakeSearch = (q: string) =>
  new Promise<string[]>(r =>
    setTimeout(() => r(['apple', 'orange', 'banana'].filter(x => x.includes(q))), 200)
  )

// 本块是"防抖 + 竞态防护 + 并发渲染"三件套的合体，每一段都对应一个高频面试点：
// q 是输入框的实时值（必须流畅），debounced 是延迟 300ms 后的查询词，list 是最终展示结果。
export default function Search() {
  const [q, setQ] = useState('')
  const [debounced, setDebounced] = useState('')
  const [list, setList] = useState<string[]>([])
  const [pending, startTransition] = useTransition()

  // 防抖
  // q 每次变化先清掉上一个定时器再重设，只有"停止输入 300ms"才会把词同步给 debounced。
  // 清理函数保证快速连打时只触发一次真正的查询
  useEffect(() => {
    const id = setTimeout(() => setDebounced(q), 300)
    return () => clearTimeout(id)
  }, [q])

  // 真正的查询：debounced 变化时发起。cancelled 防竞态——请求在途又换了关键词时，旧结果回来直接丢弃
  useEffect(() => {
    if (!debounced) { setList([]); return }
    let cancelled = false
    fakeSearch(debounced).then(r => {
      // 用 startTransition 包裹 setList：结果更新是低优先级的，不阻塞输入框的紧急更新
      if (!cancelled) startTransition(() => setList(r))
    })
    return () => { cancelled = true }
  }, [debounced])

  return (
    <div>
      <input value={q} onChange={e => setQ(e.target.value)} placeholder="搜水果" />
      {pending && <span>搜索中…</span>}
      <ul>{list.map(x => <li key={x}>{x}</li>)}</ul>
    </div>
  )
}
```

### 🔧 动手 2：模态框

写一个 `<Modal open onClose>{children}</Modal>`，要求：
1. open=false 不渲染
2. 点击遮罩关闭
3. ESC 关闭
4. 打开时禁止 body 滚动

<details><summary>答案</summary>

```tsx
import { useEffect } from 'react'
import { createPortal } from 'react-dom'

interface Props { open: boolean; onClose: () => void; children: React.ReactNode }

// 本块是 Modal 的标准实现：副作用（ESC 监听 + 锁滚动）只在 open 变化时进出，清理函数负责还原。
// 遮罩点击关闭、内容区 stopPropagation，是弹窗交互的两个基本功。
export function Modal({ open, onClose, children }: Props) {
  // 依赖 [open, onClose]：open 从 false 变 true 时挂监听、锁滚动；关闭或卸载时清理函数全部还原，
  // 否则会留下"关不掉的 ESC 监听"和"永远无法滚动的页面"
  useEffect(() => {
    if (!open) return
    const handler = (e: KeyboardEvent) => e.key === 'Escape' && onClose()
    document.addEventListener('keydown', handler)
    document.body.style.overflow = 'hidden'
    return () => {
      document.removeEventListener('keydown', handler)
      document.body.style.overflow = ''
    }
  }, [open, onClose])

  if (!open) return null
  // createPortal：把弹窗 DOM 挂到 document.body，脱离父容器的 overflow/定位限制，避免被父级裁切
  return createPortal(
    // 外层遮罩：点击任意空白处触发 onClose
    <div onClick={onClose}
         style={{ position: 'fixed', inset: 0, background: 'rgba(0,0,0,.5)',
                  display: 'flex', alignItems: 'center', justifyContent: 'center' }}>
      // 内容区：stopPropagation 拦截点击冒泡，点弹窗内部不会误触发遮罩的 onClose
      <div onClick={e => e.stopPropagation()}
           style={{ background: '#fff', padding: 20, borderRadius: 8 }}>
        {children}
      </div>
    </div>,
    document.body
  )
}
```
</details>

---

## 周末检查

### ✅ Checklist
- [ ] 会用 useState 函数式更新避坑
- [ ] 知道 useEffect 依赖数组规则
- [ ] 写过带清理函数的 useEffect
- [ ] 会用 useRef 取 DOM 和存值
- [ ] 知道 useMemo/useCallback **何时不该用**
- [ ] useReducer 写过 Todo
- [ ] useContext 跨层传过值
- [ ] 试过 useTransition / useDeferredValue
- [ ] 装了 React Compiler 体验自动 memo
- [ ] 用 useActionState 写过表单（对比手写 useState 少了多少代码）
- [ ] 用过 useFormStatus 的 pending 态

### 🐛 错误清单
- "useState 不更新" → 直接改了对象/数组的属性，没产生新引用
- "Maximum update depth exceeded" → useEffect 里 setState 又触发 effect 又 set
- "react-hooks/exhaustive-deps 警告" → 别简单加 // eslint-disable，先想清楚是不是闭包问题
- "Cannot read properties of null (reading 'focus')" → ref 在第一次渲染时还是 null

### 📚 资源
- React 文档"You Might Not Need an Effect"：<https://react.dev/learn/you-might-not-need-an-effect>
- React 文档"Synchronizing with Effects"：<https://react.dev/learn/synchronizing-with-effects>
- Dan Abramov《useEffect 完全指南》（中文版可搜）
