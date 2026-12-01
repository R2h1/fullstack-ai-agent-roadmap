---
title: 函数与 this
type: weekly-tutorial
chapter: "02"
chapter_title: JavaScript 从零到源码
order: 3
week: 2
duration: 7 天
daily_hours: 2-3
difficulty: ⭐⭐⭐
prerequisites:
  - 第 01 篇
  - 能在 Node 跑代码
goals:
  - 把 JS 函数玩明白。重点是 `this` 的 5 种绑定（这是 JS 区别于 Python 的最大坑），以及箭头函数为何不绑 this。结束时你应该能手写 `myCall / myApply / myBind`。
outputs:
  - 手写 bind
tags: [JavaScript, 函数, this, 箭头函数, 高阶函数]
prev: "[[01-语法与类型]]"
next: "[[03-闭包与作用域]]"
created: 2026-06-19
updated: 2026-11-25
---

# 第 02 篇 · 函数与 this

> 本周目标：把 JS 函数玩明白。重点是 `this` 的 5 种绑定（这是 JS 区别于 Python 的最大坑），以及箭头函数为何不绑 this。结束时你应该能手写 `myCall / myApply / myBind`。

## 1. 函数声明 vs 函数表达式

```javascript
// 下面这段：函数声明 vs 函数表达式的唯一区别就是"提不提升"——声明能提前调用，表达式只能先赋值后用
// 声明式：会被"提升"到顶部
function add(a, b) { return a + b; }
console.log(add(1, 2)); // 即使写在前面也能调用

// 表达式：不提升
const sub = function(a, b) { return a - b; };
// console.log(sub(1, 2)); 写在 const 前会报 ReferenceError
```

| 形式 | 提升 | 推荐场景 |
|------|------|---------|
| 声明 `function f(){}` | 整个提升 | 顶层工具函数 |
| 表达式 `const f = function(){}` | 不提升 | 大多数情况 |
| 箭头 `const f = () => {}` | 不提升 | 短小函数、回调 |

> **类比 Python**：Python 的 `def f():` 必须先定义后调用，类似 JS 的"表达式"。JS 的"声明式提升"是独有的小坑。

## 2. 箭头函数

```javascript
// 下面这段：箭头函数的简写阶梯——单表达式自动 return、单参数可省括号、无参必须写 ()
const add = (a, b) => a + b;            // 单表达式自动 return
const square = x => x * x;              // 单参数可省括号
const log = () => console.log('hi');    // 无参数必须写 ()
const make = x => ({ value: x });       // 返回对象字面量要套 ()
```

箭头函数 vs 普通函数 5 大区别：
1. **没有自己的 `this`**（继承外层）
2. **没有 `arguments`**（用 `...args` 替代）
3. **不能用作构造函数**（`new` 会报错）
4. **没有 `prototype`**
5. **不能 `yield`**（不能写 generator）

## 3. 默认参数 + 剩余参数

```javascript
// 下面这段：默认参数 + 剩余参数——传 undefined 会走默认值，但传 null 不会
function greet(name = '陌生人', greeting = '你好') {
  return `${greeting}, ${name}!`;
}
greet();                  // '你好, 陌生人!'
greet('Tom');             // '你好, Tom!'

// 剩余参数：把"剩下的"打包成数组
function sum(...nums) {
  return nums.reduce((a, b) => a + b, 0);
}
sum(1, 2, 3, 4);          // 10
```

> 类比 Python：`def greet(name='陌生人')` 一样，`*args` ↔ `...nums`。

## 4. 解构赋值

```javascript
// 下面这段：三种解构——数组按位置、对象按键名，函数参数也能直接解构
// 数组解构
const [a, b, c] = [1, 2, 3];
const [first, ...rest] = [1, 2, 3, 4];   // first=1, rest=[2,3,4]
const [x = 10] = [];                      // 默认值 x=10

// 对象解构
const { name, age } = { name: 'Tom', age: 18 };
const { name: n2 } = { name: 'Tom' };     // 重命名 n2='Tom'
const { city = '未知' } = {};              // 默认值

// 函数参数直接解构
function showUser({ name, age = 0 }) {
  console.log(name, age);
}
showUser({ name: 'Tom' });    // Tom 0
```

> 类比 Python：`a, b, c = [1,2,3]` 类似数组解构。对象解构 Python 没有，是 JS 的便利之一。

## 5. 高阶函数三剑客

"高阶函数"= 接受函数为参数，或返回函数。

```javascript
// 下面这段：高阶函数三剑客——map 变换、filter 筛选、reduce 累积，最后用链式串起来
const nums = [1, 2, 3, 4, 5];

// map：一对一变换
nums.map(x => x * 2);                   // [2,4,6,8,10]

// filter：筛选
nums.filter(x => x % 2 === 0);          // [2,4]

// reduce：累积成单值
nums.reduce((acc, x) => acc + x, 0);    // 15

// 链式
const result = nums
  .filter(x => x > 2)        // [3,4,5]
  .map(x => x * 10)          // [30,40,50]
  .reduce((a, b) => a + b);  // 120
```

> 类比 Python：`map/filter/reduce` 概念一致，但 Python 更推荐列表推导 `[x*2 for x in nums]`。JS 没有列表推导，链式 API 是首选。

## 6. `this` 的 5 种绑定（JS 最大坑）

> Python 的 `self` 必须显式写在第一个参数；JS 的 `this` 是隐式的，调用方式决定 `this` 指向。

### 规则 1：默认绑定（普通调用）
```javascript
// 下面这段：默认绑定——普通调用时 this 指向哪，完全取决于当前是不是严格模式
function show() { console.log(this); }
show();
// 严格模式 → undefined
// 非严格 → window / global
```

### 规则 2：隐式绑定（作为方法调用）
```javascript
// 下面这段：同一个方法，作为 user.hi() 调用时 this 指向 user；把方法摘出来单独调用，this 就"丢"了
const user = {
  name: 'Tom',
  hi() { console.log(this.name); }
};
user.hi();        // 'Tom'   this = user
const fn = user.hi;
fn();             // undefined  this 丢了！
```

### 规则 3：显式绑定（call / apply / bind）
```javascript
// 下面这段：三种显式绑定的用法对比——call/apply 立即执行，bind 返回锁死 this 的新函数
function intro(city, hobby) {
  console.log(`${this.name} 来自 ${city}，喜欢 ${hobby}`);
}
const tom = { name: 'Tom' };

intro.call(tom, '北京', '写代码');         // 参数挨个传
intro.apply(tom, ['北京', '写代码']);      // 参数装数组
const bound = intro.bind(tom, '北京');     // 返回新函数，this 锁死
bound('写代码');                            // 后续可继续传参
```

| 方法 | 立即调用 | 参数形式 | 返回 |
|------|---------|---------|------|
| `call` | ✅ | 逐个 | 调用结果 |
| `apply` | ✅ | 数组 | 调用结果 |
| `bind` | ❌ | 逐个 | 新函数 |

### 规则 4：new 绑定
```javascript
// 下面这段：new 绑定——new 会自动造空对象、把 this 指过去、执行函数体
function User(name) { this.name = name; }
const u = new User('Tom');
// new 自动：1) 创建空对象  2) this 指向它  3) 执行函数体  4) 返回它
console.log(u.name); // 'Tom'
```

### 规则 5：箭头函数（继承外层）
```javascript
// 下面这段：箭头函数的 this 在"定义时"就固定了，不随调用方式变化——fn1 里嵌的箭头继承 fn1 的 this，fn2 的外层是全局对象
const obj = {
  name: 'Tom',
  fn1: function() { return () => this.name; },  // 箭头继承 fn1 的 this
  fn2: () => this.name,                          // 箭头继承"定义时"外层
};
obj.fn1()();    // 'Tom'  内层箭头继承外层 fn1 的 this（=obj）
obj.fn2();      // undefined  fn2 的外层是全局，没有 name
```

### 优先级：new > 显式 > 隐式 > 默认

## 7. 手写 `myBind` / `myCall` / `myApply`（面试高频）

### 7.1 先写 myCall / myApply（思路：把函数挂到 ctx 上调用，再删掉）

```javascript
// 下面这段：手写 myCall/myApply——核心技巧：把原函数临时挂到 ctx 上、以 ctx 的方式调用它，this 自然指向 ctx
Function.prototype.myCall = function(ctx, ...args) {
  ctx = ctx ?? globalThis;
  // ctx 传 null/undefined 时退回全局对象，和原生 call 的行为保持一致
  const key = Symbol();               // Symbol 防与 ctx 已有属性撞名
  ctx[key] = this;                    // this 就是被调用的那个函数
  const result = ctx[key](...args);   // 通过 ctx 调用 → this 自然指向 ctx
  delete ctx[key];                    // 用完擦掉，别在 ctx 上留垃圾
  return result;
};

// myApply 只差一行：参数是「数组」而不是逐个传
Function.prototype.myApply = function(ctx, argsArr = []) {
  ctx = ctx ?? globalThis;
  const key = Symbol();
  ctx[key] = this;
  const result = ctx[key](...argsArr);   // ← 唯一的区别：展开传入的数组
  delete ctx[key];
  return result;
};

// 测试：myCall / myApply 结果一致，区别只在传参形态
function sum(a, b) { return this.base + a + b; }
sum.myCall({ base: 100 }, 1, 2);      // 103
sum.myApply({ base: 100 }, [1, 2]);   // 103 —— 结果同，传参形态不同
```

### 7.2 myBind 基础版

```javascript
// 下面这段：手写 myBind 基础版——返回一个闭包，调用时把"预置参数 + 后续参数"拼起来交给原函数
Function.prototype.myBind = function(ctx, ...preArgs) {
  const fn = this;                       // this 是要 bind 的原函数
  return function(...laterArgs) {
    // 这个返回的函数是闭包：记住了 ctx 和 preArgs，之后每次调用再拼上 laterArgs
    return fn.apply(ctx, [...preArgs, ...laterArgs]);
  };
};

// 测试：bind 之后 this 被锁死，普通调用也能拿到 name
function intro(city, hobby) {
  return `${this.name}@${city}-${hobby}`;
}
const bound = intro.myBind({ name: 'Tom' }, '北京');
bound('写代码');   // 'Tom@北京-写代码'
```

### 7.3 ⚠️ 基础版过不了第 5 个测试：`new` 绑定优先级

原生 `bind` 有条规则：**bind 后的函数若被 `new` 调用，ctx 会被忽略，this 指向新实例**（这正是 §6 里 `new > 显式绑定` 优先级的体现）。上面的基础版做不到——它永远绑死 ctx。规范版要加判断分支：

```javascript
// 下面这段：myBind 规范版——先判断这次调用是不是被 new 触发的：是则 this 用新实例（忽略 ctx），否则才用 ctx
Function.prototype.myBind = function(ctx, ...preArgs) {
  const fn = this;
  function bound(...laterArgs) {
    // new bound() 时，函数里的 this 是新实例；普通调用时是 undefined/全局
    const wasNewCall = this instanceof bound;
    return fn.apply(wasNewCall ? this : ctx, [...preArgs, ...laterArgs]);
  }
  bound.prototype = Object.create(fn.prototype);  // 让 new bound() 继承原函数原型
  return bound;
};
```

### 🎯 T2 验收：5 个测试用例

写完拿这 5 条打勾（第 5 条是基础版的照妖镜）：

```javascript
// 下面这段：5 条验收用例——重点看第 ⑤ 条，基础版 myBind 会在那里露馅
function intro(city, hobby) { return `${this.name}@${city}-${hobby}`; }
const obj = { name: 'Tom' };

// ① 预置参数 + 后续参数拼接
console.log(intro.myBind(obj, '北京')('写代码'));    // 'Tom@北京-写代码'
// ② 不预置，全在调用时给
console.log(intro.myBind(obj)('上海', '摸鱼'));      // 'Tom@上海-摸鱼'
// ③ 多次调用 this 稳定（bind 返回的函数共享 ctx）
const b = intro.myBind(obj);
console.log(b('广州', 'a') === 'Tom@广州-a');        // true
// ④ 原函数不受影响（bind 不改变 intro 本身）
console.log(intro.myCall({ name: 'Jerry' }, 'X', 'Y'));  // 'Jerry@X-Y'
// ⑤ new 调用时忽略 ctx，this 指向新实例（7.2 基础版会挂在这里）
function Foo() { this.tag = 'from-new'; }
const Bound = Foo.myBind({ name: 'ignored' });
const inst = new Bound();
console.log(inst.tag);                              // 'from-new'
```

> 💡 想彻底对齐规范，看冴羽《JavaScript 深入系列》的 bind 篇——`bind` 还涉及 `length`/`name` 透传、边界行为等，面试问到再说。

## 8. 立即执行函数 IIFE

// 下面这段：IIFE = 定义完函数不保存、直接加 () 立刻执行；外层括号只是把函数表达式包起来，避免被当成函数声明
```javascript
(function() {
  console.log('我立即执行');
})();

(() => console.log('箭头版 IIFE'))();
```

历史用途：模块化（在没有模块系统的时代，靠 IIFE 隔离作用域）。今天用 ES Module 就行。

## 9. 实战练习

### 练习 1：手写 EventEmitter（Node 同款）
// 下面这段：手写事件系统——on 把回调存进字典，emit 取出所有回调逐个执行，off 把指定回调从列表里删掉
```javascript
class EventEmitter {
  constructor() { this.events = {}; }
  on(name, fn) {
    // ??=：this.events[name] 为空时先初始化成空数组，再 push 回调
    (this.events[name] ??= []).push(fn);
  }
  emit(name, ...args) {
    (this.events[name] || []).forEach(fn => fn(...args));
  }
  off(name, fn) {
    if (!this.events[name]) return;
    this.events[name] = this.events[name].filter(f => f !== fn);
  }
}
const bus = new EventEmitter();
bus.on('msg', x => console.log('收到', x));
bus.emit('msg', 'hello');   // 收到 hello
```

### 练习 2：this 谜题
// 下面这段：同一对象里普通方法和箭头函数的 this 对比——普通方法看"怎么调"，箭头函数看"在哪定义"
```javascript
const obj = {
  x: 10,
  fn: function() { return this.x; },
  arrow: () => this.x,
};
console.log(obj.fn());                    // 10
console.log(obj.arrow());                 // undefined（this 指全局）
const f = obj.fn;
console.log(f());                          // undefined（默认绑定）
console.log(obj.fn.call({ x: 99 }));       // 99
```

### 练习 3：链式调用计算器
// 下面这段：链式调用的秘诀——每个运算方法做完计算后 return this（返回对象自己），下个方法才能接着往上链
```javascript
class Calc {
  constructor(v = 0) { this.v = v; }
  add(x) { this.v += x; return this; }
  sub(x) { this.v -= x; return this; }
  mul(x) { this.v *= x; return this; }
  result() { return this.v; }
}
new Calc(10).add(5).sub(3).mul(2).result(); // 24
```

## 周末 Checklist

- [ ] 能默写箭头函数 5 大特性
- [ ] 看到任意函数能立即说出 `this` 指向
- [ ] 手写过 `myBind` 至少一次（不看答案）
- [ ] 能用 `map/filter/reduce` 链式处理数据
- [ ] 理解解构 + 默认参数 + 剩余参数

## 常见错误

1. **回调里 this 丢失**：`btn.onclick = obj.handle` → 用 `obj.handle.bind(obj)` 或箭头包裹
2. **箭头函数当方法**：`obj = { fn: () => this.x }` 永远拿不到 obj
3. **箭头函数当构造器**：`new (() => {})()` 直接报错
4. **`forEach` 不能 break**：用 `for...of` 或 `some/every`

## 资源

- 你不知道的 JavaScript（上卷）第 2 部分 this
- MDN this：https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Operators/this
