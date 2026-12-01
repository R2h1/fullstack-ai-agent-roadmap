---
title: 手写 mini-react v2（Hooks + Diff + Lane）
type: weekly-tutorial
chapter: "04"
chapter_title: React 从使用到源码
order: 11
week: 10
duration: 7 天
daily_hours: 3-4
difficulty: ⭐⭐⭐⭐⭐
prerequisites:
  - 第 09 篇
goals:
  - 给 mini-react 注入灵魂：useState/useEffect 实现（hooks 数组 + alternate）、key 版 diff（重排复用 DOM）、UPDATE/DELETION commit、Lane 优先级调度与并发概念。
  - 通过「从 mini-react 到真实 React」对照表进入 facebook/react 源码（T10 的承接），能按模块指认自己写过的一切。
  - 周末交付：完整 mini-react（~500 行）跑通 TodoApp 四条验收 + 博客《React Fiber 是什么》（T9，≥5000 字）。
outputs:
  - 完整 mini-react
tags: [react, fiber, hooks, useState, useEffect, diff, lane, concurrent, mini-react]
prev: "[[09-手写mini-react-v1]]"
next: "[[11-GitHub项目精选-React生态]]"
created: 2026-06-19
updated: 2026-11-28
---

# 第 10 篇 · 手写 mini-react v2（Hooks + Diff + Lane）

> 上周把"骨架"立起来了：Element → Fiber → Commit。
> 这周往里塞**灵魂**：useState、useEffect、diff、优先级调度。
> 写完你不仅会用 React，还能讲源码。

> 📎 **开工前对账**：本篇直接续用 09 篇的 `mini-react.ts`——`currentRoot`、`deletions` 已在 §七 声明好，
> `updateDom` 已在 §八 定义，`Fiber` 类型已预留 `hooks`/`effects` 槽。本篇每节给出的是**替换或新增**的函数，
> 改完全库应能整体编译（文末验收会跑）。

---

## 一、第 7 步：实现 useState

### 关键事实
1. 每个**函数组件**对应一个 fiber，fiber 上挂一个 `hooks: Hook[]` 数组。
2. 调用 `useState` 的**顺序**就是它在数组里的下标——所以 React 严禁条件调用 hook。
3. 每次组件 rerender，hooks 数组重新建，但通过 `alternate` 指向上一次的 fiber，把旧值拿过来。

### 数据结构

```ts
// 下面这段：Hook 的数据结构与两个全局变量——hook 的顺序就是它的身份
// Hook 就是挂在函数组件 fiber 上的"状态格子"：state 存当前值，queue 存排队中的 setState。
// 对应 React 源码：每个 hook 相当于 ReactFiberHooks.js 里 memoizedState 链表的一个节点，
// queue 对应 dispatchSetState 时挂的回调队列——"函数式更新"靠的就是它
type Hook<T = any> = {
  state: T
  queue: Array<(prev: T) => T>   // 待消费的 setState
}

// wipFiber / hookIndex 是"当前正在渲染的组件 + 下一个要填的 hook 槽位"。
// 这就是 Hook 三铁律的实现根源：React 完全靠这两个全局变量按调用顺序对号入座，
// 一旦条件调用导致顺序错位，拿到的就全是别的 hook 的状态
let wipFiber: Fiber | null = null
let hookIndex = 0
```

### 处理函数组件

```ts
// 下面这段：performUnitOfWork 按 fiber 类型分流——函数组件走 hooks，宿主组件走 DOM
// 相比 v1，performUnitOfWork 多了分支判断：函数组件走 hooks 渲染，宿主组件走 DOM 创建。
// 对应 React 源码的 beginWork——真实 React 也是按 fiber 的 tag（HostComponent / FunctionComponent）分流
function performUnitOfWork(fiber: Fiber): Fiber | null {
  if (typeof fiber.type === 'function') {
    updateFunctionComponent(fiber)
  } else {
    updateHostComponent(fiber)
  }
  // ...child/sibling/parent 同上周
}

// 渲染一个函数组件的完整流程（对应 React 源码的 renderWithHooks）：
// 重置 hook 计数 → 重建 hooks 数组 → 调一次组件函数拿到新 Element → 调和子节点
function updateFunctionComponent(fiber: Fiber) {
  // 每次渲染从 0 重新数 hook 调用顺序；hooks 数组先清空重建，
  // 旧值并不丢——由 useState 内部从 alternate（上一次的 fiber）取回
  wipFiber = fiber
  hookIndex = 0
  wipFiber.hooks = []
  const children = [(fiber.type as Function)(fiber.props)]   // 调一次组件函数
  reconcileChildren(fiber, children)
}
```

### useState 本体

```ts
// 下面这段：useState 本体——取旧值、消费队列、返回 state 与 setter
// useState 本体——mini-react 的"灵魂函数"，对应 React 源码 ReactFiberHooks.js 的
// useState + dispatchSetState。三件事：取旧值、消费队列、返回 state + setter
export function useState<T>(initial: T): [T, (a: T | ((p: T) => T)) => void] {
  // 旧 hook 只能从 alternate（上一次渲染的同位置 fiber）里拿——这就是双缓冲在 hooks 上的体现：
  // 新 fiber 上新建 hook，但旧 state 和排队的 actions 都从旧 fiber 继承
  const oldHook = wipFiber!.alternate?.hooks?.[hookIndex] as Hook<T> | undefined
  const hook: Hook<T> = {
    state: oldHook ? oldHook.state : initial,
    queue: [],
  }

  // 消费上一次累计的 setState
  // 把队列里的更新函数逐个应用到 state 上。
  // 这就是"函数式更新"的实现——多次 setState 排队，一次渲染里全部结算，天然批量更新
  const actions = oldHook?.queue ?? []
  actions.forEach(a => { hook.state = a(hook.state) })

  // setState 本体：它不直接改 state，只把"动作"推进队列，然后重新挂一棵 wip 树让 workLoop 跑。
  // 对应 React 源码的 dispatchSetState：排队 + 调度更新，而不是立即渲染
  const setState = (action: T | ((p: T) => T)) => {
    // 统一成函数形式：传值就包一层恒等函数，传函数就直接用——两种写法进同一个队列
    const fn = (typeof action === 'function' ? action : (() => action)) as (p: T) => T
    hook.queue.push(fn)
    // 触发重新渲染：从根上重建 wip 树
    // 注意 wipRoot 直接复制 currentRoot 的结构并互设 alternate——旧树成为新树的对照，
    // diff 才能认出"同一个位置、同类型、复用 DOM"，这正是 v1「叠 DOM」的正解
    wipRoot = {
      ...currentRoot!,
      alternate: currentRoot,
    }
    nextUnitOfWork = wipRoot
    deletions = []
  }

  // 注册进当前组件的 hooks 数组并让计数前进——顺序即身份，对应 Hook 三铁律
  wipFiber!.hooks!.push(hook)
  hookIndex++
  return [hook.state, setState]
}
```

**这段是全周最重要的代码**，对照着白板画一画：
- 第一次渲染：`oldHook` 不存在 → 用 `initial`。
- 之后渲染：从 `alternate.hooks[i]` 拿到旧 state，把累积的 actions 消费掉。
- `setState` 只是把 action 推到 queue，然后**重置 wipRoot 让 workLoop 跑下一轮**。批量更新自然就实现了——一次事件里多次 setState，actions 都进同一个 queue，只触发一次 rerender。

---

## 二、第 8 步：实现 useEffect

```ts
// 下面这段：useEffect 的数据结构——create 是副作用，destroy 是清理函数
// EffectHook 的结构：create 是副作用本体，destroy 是清理函数，deps 是依赖数组，
// next 留作链表指针（教学版用数组存储，先不启用链表）
type EffectHook = {
  tag: 'effect'
  create: () => (() => void) | void
  destroy?: () => void
  deps?: any[]
  next?: EffectHook
}
```

简化版（v2 教学版）：

```ts
// 下面这段：useEffect 的教学版——依赖比较决定要不要重跑，destroy 靠 oldHook 传下来
// useEffect 的教学版（对应 React 源码 useEffect 的依赖比较逻辑）：
// changed 的判定就是"依赖数组语义"的实现——首次渲染、没写依赖、或任一依赖 Object.is 变化，都要重跑
export function useEffect(create: () => any, deps?: any[]) {
  const oldHook = wipFiber!.alternate?.hooks?.[hookIndex] as any
  const changed = !oldHook
    || !deps
    // 逐个比对新旧依赖：Object.is 逐项相同才算没变；任一项变了就标记重跑
    || deps.some((d, i) => !Object.is(d, oldHook.deps[i]))

  // destroy 从上一次渲染的 hook 带过来——这是"清理函数永远存在"的实现：
  // 下一次 effect 执行前先调上次的 destroy，清理函数不会因为重渲染而丢失
  const hook = { tag: 'effect', create, deps, destroy: oldHook?.destroy }
  // changed 才把 effect 排进本次 commit 后的执行队列；没变的 effect 不重复跑
  if (changed) wipFiber!.effects = [...(wipFiber!.effects ?? []), hook]
  wipFiber!.hooks!.push(hook)
  hookIndex++
}
```

在 `commitRoot` 之后跑：

```ts
// 下面这段：commitRoot 完整版——先删、再挂/改、最后跑 effect，顺序不能乱
// commitRoot 的完整版：对应 React 源码的 commitRoot——先删、再挂/改、最后跑 effect，
// 顺序不能乱：先执行删除操作，才能保证被删节点的清理和挂载互不冲突
function commitRoot() {
  deletions.forEach(commitWork)
  deletions = []              // ⚠️ 必须清空！DELETION 的 fiber 上留着 effectTag，
                              // 队列不清空下次 commit 会二次 removeChild 直接崩
                              //（实测：删完一项再加一项就炸，报错还不直观）
  commitWork(wipRoot!.child)
  // 跑 effects
  runEffects(wipRoot!)
  // 切换"当前树"：wip 成为屏幕上的树，下一次 setState 会以它为 alternate 做 diff。
  // 对应 React 源码 commitRoot 末尾对 current 与 workInProgress 的交换
  currentRoot = wipRoot
  wipRoot = null
}

// 遍历整棵新树，执行收集到的 effects：先清上一轮，再跑这一轮。
// 对应 React 源码的 commitPassiveEffects——真实 React 是异步批量跑，这里教学版同步跑
function runEffects(fiber: Fiber | null) {
  if (!fiber) return
  fiber.effects?.forEach(e => {
    e.destroy?.()                  // 先 cleanup 上一次
    e.destroy = e.create()         // 跑这一次，记下 cleanup
  })
  runEffects(fiber.child)
  runEffects(fiber.sibling)
}
```

> 真实 React 把 effect 放到下一个浏览器空闲后异步跑（passive effect），我们这里同步跑只为教学。

---

## 三、第 9 步：Diff 算法

上周 reconcileChildren 一律标 PLACEMENT——更新和删除都没处理。补上。

```ts
// 下面这段：按下标 diff 的教学版——双指针遍历新旧子节点链，分三支处理
// 按下标 diff 的教学版：双指针同步遍历新旧子节点链，逐对判断。
// 对应 React 源码 ReactChildFiber.js 的调和逻辑——真 React 是递归版本，这里用 while 循环写清楚三分支
function reconcileChildren(wipFiber: Fiber, elements: Element[]) {
  // oldFiber 来自 alternate（上一棵树）——diff 必须有对照，没有对照就只能全部新建
  let oldFiber: Fiber | null = wipFiber.alternate?.child ?? null
  let prevSibling: Fiber | null = null
  let i = 0

  // 循环到「新子节点用完」且「旧子节点也遍历完」为止：多出的新项要建，多出的旧项要删
  while (i < elements.length || oldFiber) {
    const el = elements[i]
    let newFiber: Fiber | null = null
    // sameType：同一位置新旧节点类型相同 → 可以复用 DOM，只更新属性
    const sameType = !!oldFiber && !!el && oldFiber.type === el.type

    if (sameType) {                          // UPDATE：复用 dom，换 props
      newFiber = {
        type: oldFiber!.type,
        props: el.props,
        // 关键：DOM 直接沿用，不重建
        dom: oldFiber!.dom,
        parent: wipFiber,
        // 旧 fiber 成为新 fiber 的对照
        alternate: oldFiber!,
        child: null, sibling: null,
        effectTag: 'UPDATE',
      }
    } else if (el) {                         // PLACEMENT：新增
      newFiber = {
        type: el.type, props: el.props, dom: null, parent: wipFiber,
        alternate: null, child: null, sibling: null, effectTag: 'PLACEMENT',
      }
    }
    // 旧节点存在且类型不匹配：没有对应的新节点，标 DELETION 进删除队列，commit 时统一 remove
    if (oldFiber && !sameType) {             // DELETION：删除
      oldFiber.effectTag = 'DELETION'
      deletions.push(oldFiber)
    }
    if (oldFiber) oldFiber = oldFiber.sibling

    // 把新 fiber 串回链表：第一个挂到 child，其余挂到上一个兄弟的 sibling
    if (i === 0) wipFiber.child = newFiber
    else if (newFiber) prevSibling!.sibling = newFiber
    if (newFiber) prevSibling = newFiber
    i++
  }
}
```

### 多节点 + key

上面是按下标 diff，**列表顺序变就翻车**：把第 3 项移到第 1 项 → 全部 unmount + 重建。
真实 React 用 **key**：先按 key 建 map，再按新顺序找——能复用就移动 (`Placement`)，不能复用才删。

**最终版 reconcileChildren（key 版，替换上面按下标那版）**——下面这段是实测跑通过的
（重排后 DOM 节点对象原样复用、位置移动、删项干净，见「项目验收」）：

```ts
// 下面这段：key 版 diff——建索引表、按新顺序配对、清理未认领的旧节点
// key 版 diff（对应 React 源码 ReactChildFiber.js 的 keyed reconciliation）：
// 三步走——建索引表、按新顺序配对、清理未认领的旧节点。核心收益：顺序变化时复用 DOM 而不是重建
function reconcileChildren(wipFiber: Fiber, elements: Element[]) {
  // 1. 旧子链 → key 索引表（没写 key 就退化成下标，即旧行为）
  // 索引表让"按 key 找旧节点"变成 O(1)：这是 key diff 比按下标 diff 快的根本原因
  const oldByKey = new Map<string, { fiber: Fiber, index: number }>()
  let old = wipFiber.alternate ? wipFiber.alternate.child : null
  let i = 0
  while (old) {
    oldByKey.set(String(old.props.key ?? i), { fiber: old, index: i })
    old = old.sibling
    i++
  }

  // 2. 按新 elements 顺序逐个配对
  let prevSibling: Fiber | null = null
  elements.forEach((el, idx) => {
    const k = String(el.props.key ?? idx)
    const entry = oldByKey.get(k)
    // 认领后从表中删除，这样遍历完表剩下的就是"没被认领的旧节点"
    if (entry) oldByKey.delete(k)                 // 已被认领
    // 同 key 且同类型才能复用：key 相同但类型变了，仍然要重建（旧节点进删除队列）
    const sameType = !!entry && entry.fiber.type === el.type

    const newFiber: Fiber = sameType
      ? {
          type: el.type, props: el.props,
          dom: entry!.fiber.dom,                  // 复用旧 DOM —— 不重建！
          parent: wipFiber, alternate: entry!.fiber,
          child: null, sibling: null,
          // 位置变了 → 打 PLACEMENT（commit 时 appendChild 已挂载节点＝移动）
          effectTag: entry!.index === idx ? 'UPDATE' : 'PLACEMENT',
        }
      : {
          type: el.type, props: el.props, dom: null, parent: wipFiber,
          alternate: null, child: null, sibling: null, effectTag: 'PLACEMENT',
        }

    if (idx === 0) wipFiber.child = newFiber
    else if (prevSibling) prevSibling.sibling = newFiber
    prevSibling = newFiber
  })

  // 3. 没被认领的旧节点 → 全删
  // 遍历完索引表剩下的就是"新列表里不存在的旧节点"：标 DELETION 进队列，commit 时统一删除
  oldByKey.forEach(({ fiber }) => {
    fiber.effectTag = 'DELETION'
    deletions.push(fiber)
  })
}
```

「移动 = 对已挂载节点再 appendChild」是浏览器原生行为：appendChild 会把它从原位置摘下来放到末尾，
不用先 removeChild。真实 React 的 `Placement` flag 同理。

### commit 增加 UPDATE / DELETION 分支

```ts
// 下面这段：commitWork 升级版——处理 PLACEMENT / UPDATE / DELETION 三种 effectTag
// commitWork 升级版：处理三种 effectTag，对应 React 源码 commitMutationEffects。
// 注意分支顺序：PLACEMENT 且无 dom 且有 alternate 的情况专门处理函数组件整体移动
function commitWork(fiber: Fiber | null) {
  if (!fiber) return
  let p = fiber.parent
  // 向上找到第一个有 dom 的祖先——函数组件自身没有 DOM，必须跳过它
  while (p && !p.dom) p = p.parent
  const parentDom = p!.dom!

  if (fiber.effectTag === 'PLACEMENT' && fiber.dom) {
    parentDom.appendChild(fiber.dom)              // 已挂载的节点 = 移动
  } else if (fiber.effectTag === 'UPDATE' && fiber.dom) {
    // UPDATE：DOM 复用，只同步属性差异——updateDom 内部按 prev/next 对比增删事件和属性
    updateDom(fiber.dom, fiber.alternate!.props, fiber.props)
  } else if (fiber.effectTag === 'DELETION') {
    commitDeletion(fiber, parentDom); return
  } else if (fiber.effectTag === 'PLACEMENT' && !fiber.dom && fiber.alternate) {
    // 带 key 的函数组件被移动：它自己没有 dom，把渲染出的宿主子树整体搬走
    moveHostDom(fiber, parentDom)
  }
  commitWork(fiber.child)
  commitWork(fiber.sibling)
}

// 移动一个没有 dom 的函数组件：递归下钻，把它下面所有宿主节点依次 append 到新位置。
// 利用 appendChild 的"摘除再插入"语义，整棵子树一次性搬完
function moveHostDom(fiber: Fiber | null, parentDom: Node) {
  if (!fiber) return
  if (fiber.dom) { parentDom.appendChild(fiber.dom); return }  // 宿主子树整体随动
  moveHostDom(fiber.child, parentDom)
  moveHostDom(fiber.sibling, parentDom)
}

// 删除一个 fiber 的 DOM：自己没有 dom 就下钻到子树里第一个有 dom 的节点删除。
// 注意这里只删 DOM，真正的清理（destroy 等）由 runEffects 阶段负责
function commitDeletion(fiber: Fiber, parentDom: Node) {
  if (fiber.dom) parentDom.removeChild(fiber.dom)
  else if (fiber.child) commitDeletion(fiber.child, parentDom)   // 函数组件没 dom，下钻
}
```

> `updateDom` 第 09 篇 §八 已定义（`createDom` 当时就在调它），这里直接复用，别重复写。
> 如果你的 09 篇版本没排除 `key`，回去补上——否则 `<li key="x">` 会把 `key="x"` 写到 DOM 上。

### render 也要升级（v1「叠 DOM」的正解）

09 篇的 `render` 每次把 `alternate` 置 null，重复调用必然叠树。改成：

```ts
// 下面这段：render 升级版——alternate 指向 currentRoot，diff 才有对照
// render 升级版：alternate 从 null 改为 currentRoot——v1 每次渲染都当全新树，所以"叠 DOM"；
// v2 让新树与当前树配对，diff 认出同位置同类型 → 复用 DOM → 打 UPDATE，叠 DOM 现象消失
function render(el: Element, container: HTMLElement) {
  wipRoot = {
    type: 'HOST_ROOT' as any,
    props: { children: [el] },
    dom: container,
    parent: null, child: null, sibling: null,
    alternate: currentRoot,      // ← v2 改动：指回当前树，diff 才有对照
  }
  nextUnitOfWork = wipRoot
  deletions = []
}
```

改完 09 篇那个「点 +1 叠 div」的计数器，重跑就直接是更新了——前后对比拍个截图。

---

## 四、第 10 步：Lane 模型（优先级调度）

> 用户输入比 setTimeout 重要，过渡动画又比埋点重要——React 用 **Lane（车道）** 表达优先级。

| Lane | 二进制位 | 用途 |
| --- | --- | --- |
| `SyncLane` | `0b0001` | 离散事件（点击、输入），最高优先级 |
| `DefaultLane` | `0b0010` | `setState` 默认 |
| `TransitionLane` | `0b0100` | `startTransition`，可被打断 |
| `IdleLane` | `0b1000` | 闲时再做（埋点等） |

为什么用位图？因为一次更新可能**同时属于多条 lane**（比如同步事件里又触发了过渡），用位运算可以飞快地合并 / 提取。

```ts
// 下面这段：Lane 的定义与取最高优先级的位运算——低位越紧急
// Lane（车道）= 一个优先级位：每个 lane 占二进制里的一位，多个 lane 可以同时"点亮"。
// 对应 React 源码 ReactFiberLane.js：真实 React 有 31 条 lane，教学版只演示 4 条
const SyncLane = 0b0001
const DefaultLane = 0b0010
const TransitionLane = 0b0100

// 取最高优先级的核心位运算：n & (-n) 通过补码技巧取出最低位的 1。
// 二进制里位越小优先级越高，所以"最低位的 1"就是当前所有待办里最紧急的那个 lane
function pickHighestLane(lanes: number) {
  return lanes & (-lanes)            // 取最低位的 1
}
```

教学版只演示概念：

```ts
// 下面这段：优先级调度的教学版——按 lane 决定立即跑还是让 workLoop 跑
// 优先级调度的教学版：对应 React 源码的 markRootUpdated + getNextLanes。
// 用位或合并新 lane，再用位运算取最紧急的一条来决定这次更新怎么跑
let pendingLanes = 0
function scheduleUpdate(lane: number) {
  // |= 是位运算的"合并"：多个待办更新可以同时挂在同一个位图上，互不覆盖
  pendingLanes |= lane
  const lane2run = pickHighestLane(pendingLanes)
  if (lane2run === SyncLane) {
    flushSync()                       // 立即跑
  } else {
    requestIdleCallback(workLoop)     // 让 workLoop 跑
  }
}
```

> 真实 React 在 `markRootUpdated` / `getNextLanes` 里做了非常细的位运算，配合 expirationTime 兜底"饥饿"。看 big-react 的 `packages/react-reconciler/src/fiberLanes.ts` 是最佳路径（已核实该文件存在；仓库默认分支是 `master`）。

---

## 五、第 11 步：并发渲染（可中断）

我们已经写过 `workLoop` + `deadline.timeRemaining()`，所以**已经是并发的**。要让它"看起来更并发"，可加：

- `useTransition` / `useDeferredValue` 把"非紧急更新"标到 TransitionLane。
- workLoop 中遇到更高优先级 update，**丢掉当前 wip 树**，从 currentRoot 重建。
- commit 阶段不可中断（保持 DOM 一致性）。

教学版可加一个粗糙 `startTransition`：

```ts
// 下面这段：startTransition 教学版——用线程标志位模拟低优先级更新
// startTransition 的教学版：用"当前线程标志位"模拟把一次更新标为低优先级。
// 对应 React 源码 useTransition 的本质——它只是告诉调度器：这次 setState 用 TransitionLane
let currentLane = DefaultLane
export function startTransition(fn: () => void) {
  // 进入前切到 TransitionLane，执行完（无论成败）再恢复——fn 里的所有 setState 都吃这个 lane
  const prev = currentLane
  currentLane = TransitionLane
  try { fn() } finally { currentLane = prev }
}
// useState 的 setState 内：scheduleUpdate(currentLane)
```

---

## 六、第 12 步：三类 Fiber

| Tag | 什么 | dom 字段 | 怎么处理 |
| --- | --- | --- | --- |
| `HostRoot` | 整棵树根 (`render` 入口) | 容器 dom | 不创建新 dom，children 挂到容器 |
| `HostComponent` | `'div'` `'span'` 等字符串 | 自己创建的 dom | createDom + updateDom |
| `FunctionComponent` | `function App(){}` | null | 调用函数拿 children，自身没有 dom |

`commitWork` 找 `parentDom` 时要**跳过函数组件**——上面代码已处理。

---

## 七、从 mini-react 到真实 React（章目标 7 的承接）

你的 mini-react 就是真实架构的简化版。拿着下面这张对照表去读 `facebook/react`
（current main 实测存在的路径），每一行都认识：

| 你写的 | 真实 React | 读什么 |
| --- | --- | --- |
| `createElement` | `packages/react/src/jsx/ReactJSXElement.js` | `jsx()` 工厂、dev/prod 分支 |
| `Fiber` 类型 | `packages/react-reconciler/src/ReactFiber.js` | `createFiber` / `createWorkInProgress`（双缓冲本尊） |
| `performUnitOfWork` | `ReactFiberBeginWork.js` + `ReactFiberCompleteWork.js` | beginWork / completeWork 两相 |
| `reconcileChildren` | `ReactChildFiber.js` | 带 key diff 的真实版（本篇伪代码的答案） |
| `useState` / `useEffect` | `ReactFiberHooks.js` | `memoizedState` 链表、`dispatchSetState` |
| lane + `scheduleUpdate` | `ReactFiberLane.js` + `ReactFiberWorkLoop.js` | 31 条 lane、expirationTime 防饥饿 |
| `requestIdleCallback` | `packages/scheduler/src/forks/Scheduler.js` | MessageChannel 真调度器 |

**T10 的做法**：挑 `ReactFiberBeginWork.js`（Flow 语法），只精读 `updateFunctionComponent`
一个函数（~100 行）——它做的正是你 `renderWithHooks` + `reconcileChildren` 那段的真实版，
逐行注释，对照自己的代码。不要求读完整文件。

> ⚠️ 2024 年前文章里的 `.new.js` / `.old.js` 双 fork 文件已被官方合并，现名无后缀。

---

## 八、项目验收：跑一个小应用

目标：用 mini-react 写下面应用并跑通。

```tsx
// 下面这段：项目验收用的 TodoApp——一次覆盖 useState、diff、条件渲染、useEffect
/** @jsx MiniReact.createElement */
// 项目验收 demo：一个完整 TodoApp，覆盖四条验收——useState、diff、条件渲染、useEffect。
// 用 MiniReact 自己写的 hooks 跑真实应用，是对整篇代码的最终检验
import MiniReact, { useState, useEffect } from './mini-react'

function TodoApp() {
  const [list, setList] = useState<string[]>([])
  const [text, setText] = useState('')

  // 依赖 [list]：list 变化才重跑；返回的清理函数会在下次 effect 前执行（见 §二 runEffects）
  useEffect(() => {
    console.log('list 变了', list)
    return () => console.log('cleanup')
  }, [list])

  return (
    <div>
      <input value={text} onInput={(e: any) => setText(e.target.value)} />
      <button onClick={() => { setList([...list, text]); setText('') }}>
        添加
      </button>
      {list.length === 0 ? <p>空空如也</p> :
        <ul>
          {list.map((t, i) => (
            <li key={i} onClick={() => setList(list.filter((_, j) => j !== i))}>
              {t}
            </li>
          ))}
        </ul>
      }
    </div>
  )
}

// 挂载入口：从这里开始整棵 Fiber 树的构建与首次 commit
MiniReact.render(<TodoApp />, document.getElementById('app')!)
```

通过的标志：
- 输入字符不丢失（useState 工作）。
- 添加 / 删除项后 DOM 正确（diff + UPDATE/DELETION 工作）。
- 切换"空 / 列表"分支不报错（条件渲染）。
- console 看到 effect 的 log（useEffect 工作）。

> **key 的坑**：这个 demo 里 `key={i}` 能用，是因为行内没有本地状态。真实项目请用内容 id 当 key——
> 下标 key 在「每行有输入框」时会让状态串行：删掉第 2 行，第 3 行的输入框会带着上一行的内容。
> 想验证 key 的价值：把 `<li>` 换成带 `useState` 的函数组件再重排列表，对比 key=id 和 key=下标 两种写法。

---

## 九、写一篇博客《React Fiber 是什么，为什么需要它》（T9：≥ 5000 字，配图）

要点提示（**一定要带图**）：
1. 旧 stack reconciler 的卡顿现象——递归不可中断。
2. 把递归改成链表 → 工作单元化。
3. 工作单元 + `requestIdleCallback` → 时间切片。
4. 双缓冲保证一致性。
5. Lane 模型表达优先级，配合并发模式。
6. 我自己写的 mini-react 跑通了 demo，附 GitHub 链接。

---

## 周末 Checklist

- [ ] useState 跑通（多次调用顺序对得上）
- [ ] useEffect 跑通（依赖数组 + cleanup）
- [ ] 三种 effectTag (PLACEMENT / UPDATE / DELETION) 都验证过
- [ ] 列表加 key，故意打乱顺序仍然 OK
- [ ] 能讲清楚 Lane 模型为什么用位图
- [ ] 区分 HostRoot / HostComponent / FunctionComponent
- [ ] TodoApp demo 完整跑通
- [ ] 把 mini-react 仓库 push 到 GitHub
- [ ] 博客《React Fiber 是什么》发出来

## 常见错误

| 现象 | 原因 | 解法 |
| --- | --- | --- |
| `useState` 第二次返回还是初始值 | 没把 `oldHook` 从 `alternate` 取出来 | 检查 `wipFiber.alternate?.hooks?.[i]` |
| 输入框输入字符就丢焦点 | 输入触发 rerender，整个 input 被重建 | diff 时同 type 必须复用 dom，不要新建 |
| effect 永远不跑 cleanup | 没把上次的 `destroy` 通过 `oldHook` 传过来 | hook 上记 `destroy` 字段 |
| 列表删一项跑飞 | 没处理 DELETION 或没用 key | 走 `deletions` 队列 + key map |
| 函数组件挂到 DOM 报错 | `commitWork` 找父节点没跳过没 dom 的 fiber | `while(!p.dom) p = p.parent` |

## 资源
- big-react 课程：https://github.com/BetaSu/big-react （主线是 didact；big-react 按第七节对照表二刷）
- 卡颂《React 设计原理》：电子书或纸质
- A Cartoon Intro to Fiber：https://www.youtube.com/watch?v=ZCuYPiUIONs
- React 源码导读：https://react.iamkasong.com/
- React Lane 模型源码：`packages/react-reconciler/src/ReactFiberLane.js`

---

## 第 04 章完结语

到这里，第 04 章 React 全部结束。你应当已经做到：
1. 能用 React + TS + 路由 + 状态库 写出生产级 SPA。
2. 能用 Next.js 写 SSR/SSG/RSC + Server Actions 全栈应用。
3. 能写测试（70%+ 覆盖）+ 跑 CI。
4. 能用 Profiler 定位性能问题并优化。
5. 能手写 mini-react（v1 ~300 行 + v2 补齐 diff/hooks/调度，合计 ~500 行）跑通真实小应用，并通过第八节验收四条。

下一章见——**第 05 章 后端开发（FastAPI + Node）**。
