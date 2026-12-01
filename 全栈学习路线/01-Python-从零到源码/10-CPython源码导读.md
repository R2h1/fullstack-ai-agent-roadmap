---
title: CPython 源码导读
type: weekly-tutorial
chapter: "01"
chapter_title: Python 从零到源码
order: 11
week: 10
duration: 7 天
daily_hours: 2
difficulty: ⭐⭐⭐⭐⭐
prerequisites:
  - 第 01~09 篇
  - 对 list / dict / 字节码有基本了解
  - 会一点 C
goals:
  - 打开 CPython 的"引擎盖"。理解 list 为什么扩容是 1.125 倍、dict 怎么保持插入顺序、GIL 的代码长什么样、引用计数 + 分代 GC 怎么协作。最终写一篇 2000 字博客，解释 list 扩容策略。
outputs:
  - 源码笔记
tags: [python, cpython, 源码, 字节码, 内存管理, gil]
prev: "[[09-工程化与发布]]"
next: "[[11-MRO与C3线性化]]"
created: 2026-06-19
updated: 2026-11-25
---

# 第 10 篇 · CPython 源码导读 🔬

> 本周目标：打开 CPython 的"引擎盖"。理解 list 为什么扩容是 1.125 倍、dict 怎么保持插入顺序、GIL 的代码长什么样、引用计数 + 分代 GC 怎么协作。最终写一篇 2000 字博客，解释 list 扩容策略。

---

## 1. CPython 是什么？🐍

你天天用的 `python`，其实是 **CPython** —— 用 C 语言写的 Python 解释器，由 Guido 等核心开发者维护。还有 PyPy（用 Python 写的、带 JIT）、Jython（跑在 JVM 上）、MicroPython 等等。本章只讲 CPython，因为它是事实标准。

> 💡 在终端敲：
> ```
> python3 -c "import platform; print(platform.python_implementation())"
> # CPython
> ```

---

## 2. 整体架构：从 .py 到机器执行 🛤️

```
你的 .py 源码
   │
   ▼
[Parser]  Parser/  把字符流切成 tokens、构建语法树
   │
   ▼
[AST]   抽象语法树（Abstract Syntax Tree）
   │
   ▼
[Compiler]  Python/compile.c  把 AST 编译成字节码
   │
   ▼
[Bytecode]  .pyc 文件里就是它
   │
   ▼
[Eval Loop]  Python/ceval.c  一条一条字节码执行（巨型 switch）
   │
   ▼
[C-level Object Ops]  PyListObject / PyDictObject / ...
```

**类比**：CPython 就是一台**专门为 Python 设计的虚拟机**。Java 有 JVM，Python 有 CPython VM。

---

## 3. 用 `dis` 看字节码：理解从这里开始 🔍

```python
# 下面这段：用 dis 反汇编一个函数 —— 看清每行源码编译成了哪几条字节码
import dis

def add(a, b):
    return a + b

dis.dis(add)
```

**输出**：
```
  2           0 RESUME                   0
  3           2 LOAD_FAST                0 (a)
              4 LOAD_FAST                1 (b)
              6 BINARY_OP                0 (+)
             10 RETURN_VALUE
```

| 字节码 | 含义 |
|-------|------|
| `RESUME` | 函数开始（3.11+ 引入） |
| `LOAD_FAST` | 把局部变量压入栈顶 |
| `BINARY_OP 0 (+)` | 弹出两个值、相加、压回栈 |
| `RETURN_VALUE` | 弹出栈顶作为返回值 |
| `CALL` | 调用函数 |
| `STORE_FAST` | 把栈顶存到局部变量 |
| `LOAD_GLOBAL` | 加载全局变量（比 LOAD_FAST 慢） |

> 💡 **划重点**：CPython 是**栈式虚拟机**——所有运算都在一个"操作数栈"上做：压栈、弹栈、运算、压栈。这是为什么 `LOAD_FAST` 比 `LOAD_GLOBAL` 快——前者直接数组下标，后者要查 dict。

### 🎯 动手练习 10.1
看下面三段代码的字节码，比较谁更快：

```python
# 下面这段：列表推导 vs for 循环 —— 对比两者的字节码就能看出快慢的原因
def f1():
    return [x*2 for x in range(10)]

def f2():
    result = []
    for x in range(10):
        result.append(x*2)
    return result
```

<details>
<summary>👀 参考答案</summary>

```python
# 下面这段：把 f1 / f2 分别反汇编 —— 对比 LIST_APPEND 和 LOAD_METHOD + CALL
import dis
dis.dis(f1)
dis.dis(f2)
```

f1 用 `LIST_APPEND`（专门优化的字节码），f2 用 `LOAD_METHOD` + `CALL`。**f1 显著更快**，这是为什么列表推导比 for 循环快 30%。
</details>

---

## 4. 下载源码 + 目录速览 🗺️

```bash
# 下面这段：克隆 CPython 源码 —— --depth 1 只要最新一次提交，省时间和空间
git clone --depth 1 https://github.com/python/cpython.git
cd cpython
```

| 目录 | 内容 | 重要程度 |
|------|------|---------|
| `Include/` | 公开头文件 `.h`，定义 PyObject、PyListObject 等 | ⭐⭐⭐ |
| `Objects/` | 内置类型实现：list/dict/tuple/str/int 都在这里 | ⭐⭐⭐⭐⭐ |
| `Python/` | 解释器核心：ceval.c（执行循环）、import.c | ⭐⭐⭐⭐ |
| `Modules/` | 标准库 C 实现：os / itertools / _hashlib | ⭐⭐⭐ |
| `Lib/` | 纯 Python 写的标准库：collections / functools | ⭐⭐⭐⭐ |
| `Parser/` | 词法 + 语法分析 | ⭐⭐ |
| `Doc/` | 文档源码 | ⭐ |

> 💡 **入门最佳路线**：先读 `Objects/listobject.c` —— 里面没复杂宏，是最适合"第一次读 C 源码"的文件。

---

## 5. PyListObject：list 在 C 里长啥样 📚

`Include/cpython/listobject.h`：

```c
// 下面这段：list 在 C 里的内存布局 —— 三个字段各管一件事：
// 头部记录引用计数与类型，ob_item 指向真正的元素指针数组，allocated 记录数组容量。
// 看懂这个结构，后面「list 为什么这样扩容、为什么越占内存」的结论都从这里推出。
typedef struct {
    PyObject_VAR_HEAD          // 引用计数 + 类型指针 + 长度
    PyObject **ob_item;        // 实际元素指针数组（一组指向 PyObject 的指针）
    Py_ssize_t allocated;      // 已分配的空间（>= 实际长度）
} PyListObject;
```

**关键洞察**：list **不是**直接装值，而是装**指向 PyObject 的指针**。一个 `[1, "a", 3.14]` 在内存里是：

```
PyListObject
├── ob_size = 3
├── allocated = 4              ← 多分配 1 个空位，下次 append 不用扩容
└── ob_item ──► [ ptr1, ptr2, ptr3, _ ]
                  │     │     │
                  ▼     ▼     ▼
                PyLong "1"  PyUnicode "a"  PyFloat 3.14
```

这解释了：
- 为什么 list 能装混合类型？因为存的是**指针**。
- 为什么 list 越大越占内存？因为每个元素都要单独分配一个 PyObject。
- 为什么 NumPy 数组比 list 快？因为它是**连续的原始 double**，没指针、没 PyObject 头。

---

## 6. list 扩容策略：为什么是 1.125 倍 📈

`Objects/listobject.c` 的 `list_resize`：

```c
// 下面这段：list 扩容的核心公式 —— 在所需大小上加 1/8 的余量和固定值 6，
// 再向下对齐到 4 的倍数。这就是「每次扩容约 1.125 倍」的出处，
// 也是本周博客要讲透的那句话。
new_allocated = ((size_t)newsize + (newsize >> 3) + 6) & ~(size_t)3;
```

翻译成 Python：

```python
# 与上面 C 公式逐项对应：>> 3 就是整除 8，~3 就是「抹掉低 2 位」= 向下对齐到 4 的倍数，
# 对齐让每次分配的大小保持规整，没有零头。
new_allocated = (newsize + newsize // 8 + 6) & ~3      # ~3 = 对齐到 4 的倍数
```

**展开**：每次扩容 `≈ newsize * 1.125 + 6`，再向上对齐到 4 的倍数。

| 当前长度 | 扩容后空间 |
|---------|----------|
| 0 → 1 | 4 |
| 4 → 5 | 8 |
| 8 → 9 | 16 |
| 16 → 17 | 24 |
| 32 → 33 | 40 |

**对比**：Java ArrayList 是 1.5 倍，C++ vector 是 2 倍。Python 选 1.125 倍是**省内存优先**——大量小列表加起来浪费空间会很可观。

> 💡 **均摊复杂度**：虽然单次扩容是 O(n)（要 memcpy），但每个元素被 copy 的总次数有上界，**均摊到每次 append 仍是 O(1)**。

### 实际测试

```python
# 下面这段：实测扩容行为 —— 用 sys.getsizeof 观察 list 的内存占用，
# 只在占用变化时打印，输出正好对应上面表格里「扩容后空间」的每一步。
import sys
lst = []
prev = sys.getsizeof(lst)
for i in range(40):
    lst.append(i)
    cur = sys.getsizeof(lst)
    if cur != prev:
        print(f"len={len(lst)} size={cur} bytes")
        prev = cur
```

---

## 7. PyDictObject：哈希表 + 保序 🔑

`Objects/dictobject.c` 是 CPython 最复杂、最优雅的代码之一。

### 哈希表基础回顾

| 冲突解决方式 | 例子 | CPython 用 |
|------------|------|-----------|
| **链地址法**（每个槽是个链表） | Java HashMap | ❌ |
| **开放寻址**（撞了就找下一个空位） | Python | ✅ |

CPython 用**伪随机探测**（`perturb` 变量），让冲突分布更均匀。

### PEP 468：dict 保持插入顺序

Python 3.7+ dict 默认有序。秘密在于**两层结构**：

```c
// 下面这段：dict 的双层结构 —— 索引层负责「快速查到 key」，entries 层按插入顺序存放数据。
// 两层各司其职，是 dict「查找快」和「插入保序」能同时成立的关键。
struct _dictkeysobject {
    Py_ssize_t dk_size;            // 哈希索引表
    Py_ssize_t dk_indices[];       // 紧凑索引：[0, 1, 2, ...]
    PyDictKeyEntry dk_entries[];   // 真正的 (key, hash, value) 数组，按插入顺序
};
```

**类比**：图书馆 = 书架 + 目录卡片。
- `dk_entries` = 书架（按入库时间摆放）
- `dk_indices` = 卡片（按字母索引指向书架位置）

冲突时只动卡片，不动书架，所以插入顺序保持。

### 性能关键：hash 函数

```python
# 下面这段：验证哪些对象可哈希 —— 可变对象哈希值会随内容变，不能当 key
print(hash("abc"))                # 整数
print(hash((1, 2, 3)))             # tuple 可哈希
# print(hash([1, 2]))              # 报错：list 不可哈希
```

> 💡 **划重点**：可变对象不可哈希——因为内容一改，hash 就变了，dict 就找不回来了。这是为什么 list 不能当 key、tuple 可以。

### 🎯 动手练习 10.2
解释为什么这段代码会出 bug：

```python
# 下面这段：key 内容变了哈希就变了 —— dict 里存的还是当年那个「快照」
key = [1, 2, 3]
d = {tuple(key): "v"}
key.append(4)
print(d.get(tuple(key)))   # None
```

<details>
<summary>👀 参考答案</summary>

`tuple(key)` 第一次是 `(1,2,3)`，第二次是 `(1,2,3,4)`，hash 不同，自然找不到。**dict 的 key 在存进去那一刻就被"拍照"了，后续改 key 没用**。
</details>

---

## 8. ceval.c：字节码执行循环 🔄

`Python/ceval.c` 有 5000+ 行，核心是一个巨型 switch：

```c
// 下面这段：ceval.c 执行循环的简化版 —— 一条字节码对应 switch 里的一个 case：
// 取指令（NEXTOP）→ 在操作数栈上执行（PUSH/POP）→ DISPATCH 回到循环开头取下一条。
// 整个 Python 程序的运行，就是这个「取指-执行」循环周而复始。
// 简化版
for (;;) {
    opcode = NEXTOP();
    switch (opcode) {
        case LOAD_FAST: {
            value = GETLOCAL(oparg);
            PUSH(value);
            DISPATCH();
        }
        case BINARY_OP: {
            right = POP();
            left = POP();
            res = PyNumber_Add(left, right);
            PUSH(res);
            DISPATCH();
        }
        case RETURN_VALUE:
            return POP();
        // ... 100+ 种 opcode
    }
}
```

3.11 引入 **specializing adaptive interpreter**——遇到稳定的类型（比如总是 int + int），自动把 `BINARY_OP` 替换成更快的专用版本。这是 3.11 比 3.10 快 25% 的核心原因。

---

## 9. GIL：在源码里长这样 🔐

`Python/ceval_gil.c`：

```c
// 下面这段：GIL 的获取过程 —— 先锁互斥量，再检查锁是否已被别人持有：
// 被持有就「自旋 + 条件变量等待」，空出来后抢到锁并置位 locked。
// 这个等待发生在「线程要跑 Python 代码之前」，所以同一时刻只有一个线程在执行字节码。
static int
take_gil(PyThreadState *tstate)
{
    MUTEX_LOCK(gil->mutex);
    while (_Py_atomic_load_relaxed(&gil->locked)) {
        // 自旋 + 条件变量等
        COND_TIMED_WAIT(gil->cond, gil->mutex, INTERVAL);
    }
    _Py_atomic_store_relaxed(&gil->locked, 1);
    MUTEX_UNLOCK(gil->mutex);
    return 1;
}
```

每跑约 100 条字节码或遇到 IO，会调 `drop_gil` 让出。

> 🚀 **重大新闻**：PEP 703（3.13+ 实验性 `--without-gil` 编译选项）正在推进**移除 GIL**。未来几年 Python 多线程会真正能跑满多核。

---

## 10. 内存管理：引用计数 + 分代 GC 🧹

### 引用计数（主力）

每个 PyObject 都有 `ob_refcnt` 字段：

```c
// 下面这段：所有 Python 对象的公共头部 —— 每个对象都有引用计数和类型指针：
// 引用计数负责「及时回收内存」，类型指针负责「知道它是什么类型、能做什么」。
typedef struct _object {
    Py_ssize_t ob_refcnt;          // 引用计数
    PyTypeObject *ob_type;
} PyObject;
```

```python
# 下面这段：实测引用计数 —— 赋值让计数 +1、del 让计数 -1，归零那一刻对象才真正释放。
# 注意 getrefcount 自己传参也会占一个引用，所以看到的数字比「实际持有数」多 1。
import sys
a = []
print(sys.getrefcount(a))    # 2（a 自己 + getrefcount 临时引用）
b = a
print(sys.getrefcount(a))    # 3
del b
print(sys.getrefcount(a))    # 2
```

**原则**：refcnt = 0 立刻释放。

### 分代 GC（处理循环引用）

```python
# 下面这段：循环引用让引用计数失效 —— 只能靠分代 GC 兜底回收
a = []; b = []
a.append(b); b.append(a)     # a 和 b 互相引用，refcnt 永远 ≥ 1
del a, b                     # refcnt 降不到 0，永远不释放？
```

GC 模块定期扫描，找到这种**循环垃圾**回收掉。分**三代**（gen 0/1/2），新对象在 gen 0，活下来的升 gen。

```python
# 下面这段：查看分代 GC 的计数 —— get_count 返回三个代的当前对象数
import gc
print(gc.get_count())        # (gen0_count, gen1, gen2)
gc.collect()                  # 手动触发
```

---

## 10.5 Modules/ 速览：你早就算用过的两个 C 实现 🧩

章目标说"读 Objects/、**Modules/**"。Modules/ 存的是标准库的 C 实现——其中两个恰好是你第 06、07 篇天天用的：

**`Modules/itertoolsmodule.c`** —— 第 06 篇手写过的 `chain`/`islice` 的本尊。先看 Python 侧再对源码：

```bash
# 下面这段：验证 itertools.chain 其实是 C 定义的 type，不是 Python 函数
python -c "import itertools; print(itertools.chain)"
# <class 'itertools.chain'>  ← 不是函数，是 C 里定义的 type！
```

```c
// 下面这段：itertools.chain 的 C 实现骨架 —— 对象只存「正在吐值的迭代器」和
// 「还没轮到的迭代器」，没有 Python 栈帧开销，next 一次就是一次函数指针调用。
// 极度简化：chain 对象就两个字段——当前迭代器 + 后续迭代器元组
typedef struct {
    PyObject_HEAD
    PyObject *it;        /* 正在吐值的迭代器 */
    PyObject *active;    /* 还没轮到的迭代器元组 */
} chainobject;

// tp_iternext（即 next() 的底层）：从 it 拿值；
// it 耗尽 → 从 active 换下一个；全换完 → 抛 StopIteration
```

> 💡 第 06 篇你写的 `my_chain` 是双重 for + yield；C 版没有帧对象开销，**next 一次就是一次函数指针调用**——这就是 `itertools` 比手写生成器快数倍的原因：省掉的是"每次 yield 都要保存/恢复栈帧"的钱。

**`Modules/_asynciomodule.c`** —— 第 07 篇 `asyncio.Task`/`Future` 的状态机本体。验证给你看：

```bash
# 下面这段：确认 asyncio.Task 的默认实现是 C 版 —— 两条命令任选一条跑通即可
python -c "import asyncio, asyncio._asyncio_cimpl" 2>/dev/null || \
python -c "import asyncio.tasks; print(asyncio.tasks._PyTask)"
# <class 'asyncio.tasks._PyTask'>  ← 纯 Python 参照版；C 版是 Task 的默认实现
```

```c
// 下面这段：asyncio.Task 的 C 结构 —— 状态字段就是第 07 篇讲的事件循环状态机，
// 读源码时把字段和那幅状态图对照，C 代码瞬间变得好懂。
// Task 的核心字段（简化）—— 眼熟吗？就是第 07 篇事件循环课的图：
typedef struct {
    PyObject_HEAD
    PyObject *task_coro;   // 包着的协程
    PyObject *task_state;  // pending / running / done —— 状态机
    PyObject *task_weakreflist;  // done 回调走弱引用，防循环引用（§10 的 GC 呼应）
} asynciotask_object;
```

> 💡 读法建议：**别通读**（这俩文件各 5000+ 行）。带着一个问题去 grep——"chain 的 next 在哪？"（搜 `chain_next`）、"Task 状态有哪几种？"（搜 `TASK_PENDING`）——找到函数、读 30 行、回 Python 里验证行为。一次 20 分钟，Modules/ 就从"目录表里的一行"变成"读过的源码"。

---

## 11. 实战：写一篇博客《Python list 的扩容策略与时间复杂度》📝

**任务**：2000 字 + 内存布局图。

### 推荐结构
1. **引子**（200 字）：从一段 `for i in range(N): lst.append(i)` 开始，问读者"这是 O(n) 还是 O(n²)？"
2. **list 内存布局**（400 字）：画 PyListObject 三字段图，说明指针数组。
3. **扩容公式与曲线**（500 字）：贴 `list_resize` 公式，给出 0→1→4→8→16…的表，画扩容曲线。
4. **均摊分析**（400 字）：证明每次 append 均摊 O(1)。
5. **对比 Java/C++**（300 字）：1.5 倍 / 2 倍 / 1.125 倍的取舍。
6. **实测代码**（200 字）：用 `sys.getsizeof` 实测画图。

### 内存布局图（ASCII 即可）

```
┌─────────────────────────────────────┐
│ PyListObject                        │
├─────────────────────────────────────┤
│ ob_refcnt = 1                       │
│ ob_type   = &PyList_Type            │
│ ob_size   = 3   (实际元素数)         │
│ allocated = 4   (已分配空间)         │
│ ob_item ─────► [p0, p1, p2, _ ]    │
└─────────────────────────────────────┘
                    │   │   │
                    ▼   ▼   ▼
                   42  "x" 3.14
                 (PyLong/PyUnicode/PyFloat)
```

### 🎯 验收清单
- [ ] 字数 ≥ 2000
- [ ] 至少 1 张内存布局图
- [ ] 至少 1 段 `sys.getsizeof` 实测代码 + 输出
- [ ] 引用了 `Objects/listobject.c` 的真实公式
- [ ] 解释了"为什么是 1.125 倍"

---

## ✅ 本周检查清单

- [ ] 能画出 CPython 的 5 阶段流程图
- [ ] 用 `dis` 读过至少 3 个函数的字节码
- [ ] 在本机克隆了 cpython 仓库
- [ ] 读完了 `Objects/listobject.c`（至少看懂 `list_resize`）
- [ ] 知道 dict 怎么保持插入顺序（双层结构）
- [ ] 能解释引用计数 vs 分代 GC 的分工
- [ ] 知道 GIL 在 `ceval_gil.c`
- [ ] 按 §10.5 带问题 grep 过 `itertoolsmodule.c` 或 `_asynciomodule.c` 各一次
- [ ] 写完了 list 扩容博客 ≥ 2000 字

## 🐛 常见误区

| 误区 | 真相 |
|------|------|
| "GIL 让多线程毫无用处" | IO 密集场景多线程仍然有用 |
| "dict 是 O(1) 永远成立" | 极端 hash 冲突会退化到 O(n) |
| "list 越大越慢插末尾" | 末尾 append 均摊 O(1)，跟大小无关 |
| "del x 立即释放内存" | 仅 refcnt-1，归 0 才释放 |
| "Python 没编译" | 有！.pyc 就是字节码，只是没编译到机器码 |

## 📚 延伸阅读

- 《CPython Internals》Anthony Shaw —— **强烈推荐**，系统讲源码
- 《Python 源码剖析》陈儒 —— 中文经典（基于 2.5，思想仍受用）
- CPython 官方开发文档：https://devguide.python.org/
- Brandt Bucher - "Specializing the Python Interpreter"：https://www.youtube.com/watch?v=shQtrn1v7sQ
- PEP 659（自适应解释器）：https://peps.python.org/pep-0659/
- PEP 703（无 GIL）：https://peps.python.org/pep-0703/

---

## 🎓 第 01 章总结（全章收官）

> 📌 第 05 篇末尾有一个"阶段小结"（第 01~05 篇）；这里是**全章 10 篇**的最终回顾。

恭喜你！你已经走过：

```
第 01 篇语法 → 第 02 篇数据结构 → 第 03 篇函数 → 第 04 篇 OOP → 第 05 篇装饰器
       → 第 06 篇生成器 → 第 07 篇并发 → 第 08 篇类型 → 第 09 篇工程化 → 第 10 篇源码
```

10 周下来，你不再是"用 Python 写脚本的人"，而是"理解 Python 怎么跑"的人。

> **下一站**：[[02-JavaScript-从零到源码/00-JavaScript总纲|02 JavaScript]] —— 把能力延伸到浏览器，让世界看到你写的东西。

🐍 **Python，到此为止。但你只是刚刚开始。**
