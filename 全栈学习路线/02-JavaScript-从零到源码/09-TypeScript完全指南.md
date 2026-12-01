---
title: TypeScript 完全指南
type: weekly-tutorial
chapter: "02"
chapter_title: JavaScript 从零到源码
order: 10
week: 9
duration: 7 天
daily_hours: 2-3
difficulty: ⭐⭐⭐⭐⭐
prerequisites:
  - 第 08 篇
goals:
  - 从"会写 JS"升级到"写有类型的 JS"。掌握泛型、条件类型 + infer、模板字面量类型与工具类型手写，能把 mini-lodash 全量类型化，并通过 type-challenges 验收。
outputs:
  - 类型体操（easy 全部 + medium ≥10，见 T9）
tags: [TypeScript, 类型系统, 泛型, 类型体操]
prev: "[[08-模块系统与工程化]]"
next: "[[10-V8引擎与性能优化]]"
created: 2026-06-19
updated: 2026-11-26
---

# 第 09 篇 · TypeScript 完全指南 🛡️

> 💡 **本周目标**：从"会写 JS"升级到"写有类型的 JS"。让 IDE 当你的副驾驶，编译期发现 90% 的 bug。

---

## ❓ 一、为什么需要 TypeScript？

> 📖 **类比**：JS 像没有质检的小作坊——东西做出来才知道哪里不对。TS 是给生产线加传感器，每一道工序都帮你检查。

```javascript
// JS：运行时才崩
function getName(user) {
  return user.name.toUpperCase();
}
getName(null);  // 💥 TypeError
```

```typescript
// 下面这段：TS 的静态检查——参数类型直接写在函数签名里，null 这种非法输入在编译期就被拦住，不用等运行
function getName(user: { name: string } | null) {
  return user?.name.toUpperCase();  // 强制处理 null
}
```

**真实案例**：Airbnb 引入 TS 后，38% 的生产事故被编译器提前发现。

---

## ⚙️ 二、安装 + tsconfig.json

```bash
# add -D 装成开发依赖；--init 生成一份默认 tsconfig.json 再按需改
pnpm add -D typescript tsx
pnpm tsc --init   # 生成 tsconfig.json
```

### 关键字段

```json
{
  "compilerOptions": {
    "target": "ES2022",          // 编译到哪个 ES 版本
    "module": "ESNext",          // 模块格式
    "moduleResolution": "Bundler",
    "strict": true,              // ⭐ 严格模式（必开）
    "noUncheckedIndexedAccess": true,  // arr[0] 自动加 undefined
    "esModuleInterop": true,     // CJS/ESM 互操作
    "skipLibCheck": true,        // 跳过 .d.ts 检查（提速）
    "paths": {                   // 路径别名
      "@/*": ["./src/*"]
    },
    "outDir": "./dist",
    "declaration": true          // 输出 .d.ts
  },
  "include": ["src"]
}
```

> ⚠️ `strict: true` 一上来就开！否则后期改一遍工程量惊人。

---

## 🧱 三、基础类型

```typescript
// 下面这段：TS 基础类型全景——原始类型、数组、定长元组、带可选属性的对象，逐类过一遍
let s: string = '小明';
let n: number = 18;
let b: boolean = true;
let u: undefined = undefined;
let nl: null = null;
let v: void = undefined;       // 函数无返回
let nv: never = (() => { throw new Error(); })();  // 永远到不了
let any1: any = '什么都行';     // ❌ 等于关掉 TS
let unk: unknown = '更安全的 any'; // ✅ 必须收窄后才能用

// 数组
let arr1: number[] = [1, 2];
let arr2: Array<number> = [1, 2];

// 元组（定长 + 类型固定）
let tuple: [string, number] = ['张三', 18];

// 对象 / 字面量
let obj: { name: string; age?: number } = { name: '小明' };
```

### any vs unknown

```typescript
// 下面这段：any 与 unknown 的差别——any 随便用不出错，unknown 必须先收窄（typeof 判断）才能操作
let a: any = 1;
a.foo.bar();      // ✅ 能编译，运行可能炸

let u: unknown = 1;
u.foo;            // ❌ 编译错
if (typeof u === 'string') u.toUpperCase();  // ✅ 收窄后可用
```

> 💡 **能用 unknown 就别用 any**。`unknown` 强制你做类型判断，安全得多。

---

## 🏷️ 四、枚举 enum

```typescript
// 下面这段：枚举的三种写法——数字枚举自带反向映射，字符串枚举更稳，const enum 编译期直接替换成字面量
enum Role { Admin, User, Guest }   // 0, 1, 2
Role.Admin;     // 0
Role[0];        // 'Admin'（反向映射）

// 字符串枚举（推荐）
enum Status { Pending = 'PENDING', Done = 'DONE' }

// const enum：编译时被替换成字面量，0 运行时开销
const enum Color { Red, Blue }
const c = Color.Red;   // 编译为 const c = 0;
```

> 💡 现代项目更喜欢用**字面量联合**：`type Status = 'pending' | 'done'`，更轻量。

---

## ➕ 五、联合 | 与交叉 &

```typescript
// 下面这段：联合类型与交叉类型的区别——联合是「二选一」，交叉是「两者都要满足」
type ID = string | number;        // 联合：是其中之一
type Admin = User & { role: 'admin' };  // 交叉：两个都满足

function format(id: ID) {
  if (typeof id === 'string') return id.trim();
  return id.toFixed(2);
}
```

---

## 🔍 六、类型守卫（缩窄）

```typescript
// 下面这段：四种类型守卫——typeof / instanceof / in 都能自动缩窄，自定义守卫用 `a is Cat` 声明最强大
// 1. typeof
if (typeof x === 'string') { /* x: string */ }

// 2. instanceof
if (err instanceof Error) { err.message; }

// 3. in
if ('age' in user) { user.age; }

// 4. 自定义守卫（最强大）
function isCat(a: Cat | Dog): a is Cat {
  return (a as Cat).meow !== undefined;
}
```

---

## 📐 七、interface vs type

| 维度 | interface | type |
|---|---|---|
| 对象/类形状 | ✅ | ✅ |
| 联合/交叉/字面量 | ❌ | ✅ |
| 重复声明合并 | ✅ | ❌ |
| 继承 | extends | & |
| 性能（编译） | 略快 | 略慢 |

```typescript
// 下面这段：interface 的声明合并——同名 interface 会自动合并属性，type 做不到这点
interface User { name: string }
interface User { age: number }   // 自动合并
// 等价于 { name: string; age: number }

type Status = 'a' | 'b';         // type 才能写联合
```

**经验法则**：

- **库的公开 API** → interface（用户可扩展）
- **内部工具类型 / 联合 / 工具组合** → type

---

## 🧬 八、泛型 Generics（核心！）

```typescript
// 下面这段：泛型的几种用法——恒等函数、多参数、键约束（K extends keyof T）、泛型默认参数
function identity<T>(x: T): T { return x; }
identity<string>('hi');
identity(42);   // T 自动推导为 number

// 多参数
function pair<A, B>(a: A, b: B): [A, B] { return [a, b]; }

// 约束
// K extends keyof T 表示 K 必须是 T 的键之一；T[K] 是"索引访问类型"：用键的类型 K 去取 T 里对应属性的类型
function getKey<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

// 默认值
type ApiResp<T = unknown> = { code: number; data: T };
```

### 实战：类型安全 EventEmitter

```typescript
// 下面这段：泛型实战——把"事件名"和"事件参数"绑在一起：on/emit 的事件名必须真实存在于 Events，参数类型按事件名自动匹配
type Events = {
  login: { user: string };
  logout: void;
  error: Error;
};

class Emitter<E extends Record<string, any>> {
  private h: { [K in keyof E]?: ((p: E[K]) => void)[] } = {};
  on<K extends keyof E>(name: K, fn: (p: E[K]) => void) {
    (this.h[name] ??= []).push(fn);
  }
  emit<K extends keyof E>(name: K, p: E[K]) {
    this.h[name]?.forEach(fn => fn(p));
  }
}

const e = new Emitter<Events>();
e.on('login', p => p.user.toUpperCase());  // ✅
e.emit('login', { user: 'tom' });
e.emit('login', { user: 1 });              // ❌ 类型错
e.emit('xxx', null);                       // ❌ 不存在的事件
```

---

## 📞 九、函数重载

```typescript
// 下面这段：函数重载——先写多条"签名声明"告诉编译器按参数类型分发，最后写一个兼容所有签名的实现
function fn(x: string): string;
function fn(x: number): number;
function fn(x: any): any { return x; }

fn('hi');   // string
fn(42);     // number
```

---

## 🤯 十、条件类型 + infer

```typescript
// 下面这段：条件类型 + infer——条件类型按"是否匹配"二选一，infer 则在匹配时从结构里"抓"出一个类型占位符
type IsString<T> = T extends string ? true : false;
type A = IsString<'hi'>;   // true
type B = IsString<42>;     // false

// infer：在条件类型里"抓"一个类型出来
type ReturnType<T> = T extends (...args: any[]) => infer R ? R : never;
type R = ReturnType<() => string>;   // string

// 提取数组元素
type ArrayElement<T> = T extends (infer U)[] ? U : never;
type N = ArrayElement<number[]>;     // number

// 提取 Promise 值
type Awaited<T> = T extends Promise<infer V> ? Awaited<V> : T;
```

### 分布式条件类型

```typescript
// 下面这段：分布式条件类型——联合类型会被逐个分发到 T 上，所以结果也是联合
type ToArray<T> = T extends any ? T[] : never;
type R = ToArray<string | number>;
// = string[] | number[]（联合类型逐个分发）
```

---

## 📝 十一、模板字面量类型

```typescript
// 下面这段：模板字面量类型的实战——用 infer 按 '/' 把路由字符串拆成段，再逐段筛出 ':xxx' 形式的参数名
type Greet = `Hello, ${string}!`;
const g: Greet = 'Hello, World!';

// 大小写转换
type Upper = Uppercase<'abc'>;       // 'ABC'

// 路由参数提取：先按 '/' 拆段，再过滤 ':' 前缀
type Split<S extends string, Sep extends string> =
  S extends `${infer H}${Sep}${infer R}` ? [H, ...Split<R, Sep>] : [S];

type ExtractParam<T extends string> =
  Split<T, '/'>[number] extends infer Seg
    ? Seg extends `:${infer P}` ? P : never
    : never;

type Params = ExtractParam<'/:userId/post/:postId'>;
// 'userId' | 'postId'   ✅（已用 tsc 断言验证）
```

> ⚠️ **一个真实的踩坑示范**：网上教程常见的递归写法
> ```typescript
> type Bad<T> = T extends `/:${infer P}/${infer R}` ? P | Bad<`/${R}`> : T extends `/:${infer P}` ? P : never;
> ```
> 对 `'/:userId/post/:postId'` 首轮抽出 `userId` 后，递归输入变成 `'/post/:postId'`——两个模板都不匹配，直接 `never`，**最终只得 `'userId'`**，第二个参数丢了。原因：`/${R}` 重新拼接后，剩余段不再以 `/:` 开头，而模式 `/:${infer P}/${infer R}` 只认"开头即参数"。分段版没有这个陷阱——**模板字面量做"多匹配收集"时，先 Split 再过滤比递归尾巴更稳**。

---

## 🔧 十二、Mapped Types + 内置工具类型

```typescript
// 下面这段：手写两个内置工具类型——MyPartial 用 ? 把每个键变可选，MyReadonly 用 readonly 锁住每个键
// 自己写一个 Partial
type MyPartial<T> = { [K in keyof T]?: T[K] };

// 自己写一个 Readonly
type MyReadonly<T> = { readonly [K in keyof T]: T[K] };
```

### 内置必背

| 工具 | 作用 |
|---|---|
| `Partial<T>` | 全部变可选 |
| `Required<T>` | 全部必填 |
| `Readonly<T>` | 全部只读 |
| `Pick<T, K>` | 挑出指定 key |
| `Omit<T, K>` | 排除指定 key |
| `Record<K, V>` | 字典 `{ [k: K]: V }` |
| `Exclude<T, U>` | 联合中去除 |
| `Extract<T, U>` | 联合中保留 |
| `NonNullable<T>` | 去掉 null/undefined |
| `ReturnType<T>` | 函数返回值类型 |
| `Parameters<T>` | 函数参数元组 |
| `Awaited<T>` | Promise 解包 |

```typescript
// 下面这段：内置工具类型的用法——从对象类型里挑属性、排除属性、构造字典类型
type User = { id: number; name: string; pwd: string };
type PublicUser = Omit<User, 'pwd'>;
type UserMap = Record<string, User>;
```

---

## 🎀 十三、装饰器（实验性 → Stage 3）

```typescript
// 下面这段：旧版方法装饰器的写法——三个参数分别是"类原型、方法名、方法描述符"，改的是描述符里的 value 来包装原方法
function log(target: any, key: string, desc: PropertyDescriptor) {
  const orig = desc.value;
  desc.value = function (...args: any[]) {
    console.log(`call ${key}`, args);
    return orig.apply(this, args);
  };
}

class Api {
  @log
  get(id: number) { return { id }; }
}
```

> ⚠️ 旧装饰器需要 `experimentalDecorators: true`；TS 5+ 的新版规范不需要，但语法略有差异。

### 装饰器的黄金搭档：reflect-metadata（一行体验）

NestJS / TypeORM 的依赖注入全靠"装饰器 + 元数据"：装饰器负责标记，元数据负责把标记**存起来供运行时查询**：

```typescript
// 下面这段：装饰器写元数据、运行时读元数据——@Injectable 往类上打标记，启动时用 Reflect.getMetadata 查标记，这就是框架 DI 的原理
import 'reflect-metadata';

function Injectable(): ClassDecorator {
  return (target) => Reflect.defineMetadata('injectable', true, target);
}

@Injectable()
class UserService {}

console.log(Reflect.getMetadata('injectable', UserService));  // true
// NestJS 的容器启动时就是这样扫：谁带 'injectable' 标记 → 能进 DI 容器
```

> 💡 一句话理解：**装饰器写元数据，Reflect API 读元数据**——框架的"约定优于配置"就是这两句。装包 `npm i reflect-metadata`，顶部 import 一次即可。

---

## 🏋️ 十四、综合实战

1. 完成 [type-challenges](https://github.com/type-challenges/type-challenges) **easy 全部（13 题）+ medium 至少 10 题**（与总纲 T9 同口径；题数截至 2026-11，easy 实测 13、medium 104）
2. 把第 08 篇的 mini-lodash 全量类型化（10 个函数都要类型安全）
3. 写一个类型安全的 `pick(obj, ['a','b'])` —— 只能传 obj 里存在的 key

```typescript
// 下面这段：类型安全的 pick——K 被约束为 T 的键，传入不存在的 key 会直接编译报错
function pick<T, K extends keyof T>(obj: T, keys: K[]): Pick<T, K> {
  const out = {} as Pick<T, K>;
  keys.forEach(k => out[k] = obj[k]);
  return out;
}
const u = { id: 1, name: 'a', age: 18 };
pick(u, ['id', 'name']);   // ✅
pick(u, ['xxx']);          // ❌
```

---

## 📝 本周练习

1. 写 `DeepReadonly<T>` 让对象嵌套全部 readonly
2. 写 `DeepPartial<T>`
3. 写 `Get<O, P>`：`Get<{a:{b:1}}, 'a.b'>` = `1`
4. 用模板字面量实现一个 SQL 类型解析器（极简）

### 参考：DeepReadonly

```typescript
// 下面这段：DeepReadonly 的递归写法——属性值若是对象就继续递归 readonly，否则原样保留
type DeepReadonly<T> = {
  readonly [K in keyof T]: T[K] extends object ? DeepReadonly<T[K]> : T[K];
};
```

---

## ✅ 自测 Checklist

- [ ] tsconfig 关键字段全懂
- [ ] 知道 any/unknown/never 区别
- [ ] 写得出泛型函数 + 约束
- [ ] 用 infer 抓返回值类型
- [ ] 解释分布式条件类型
- [ ] 至少做完 type-challenges easy 全部（13 题）+ medium 10 题（T9）

---

## 🐛 常见错误

| 现象 | 原因 |
|---|---|
| `Object is possibly 'null'` | 必须 `?.` 或类型守卫 |
| `xx is of type 'unknown'` | 收窄后再用 |
| 类型死循环 | 递归没有终止条件 |
| as 强转后运行时崩 | as 只骗编译器，不改值 |
| 泛型推导不对 | 加约束 `<T extends ...>` |

---

## 📚 资源

- [TS 中文手册](https://www.typescriptlang.org/zh/docs/)
- [Total TypeScript](https://www.totaltypescript.com/)（Matt Pocock）
- [type-challenges](https://github.com/type-challenges/type-challenges)
- 《Effective TypeScript》62 条建议

> 🎯 **下周预告**：第 10 篇 V8 引擎与性能优化——揭秘 JS 是怎么被"跑快"的。第 02 章压轴！
