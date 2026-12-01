---
title: CSS 进阶与动画
type: weekly-tutorial
chapter: "03"
chapter_title: HTML / CSS 现代 Web
order: 4
week: 3
duration: 7 天
daily_hours: 2
difficulty: ⭐⭐⭐
prerequisites:
  - 第 02 篇
goals:
  - 让网页"会动"。掌握主题切换、过渡、关键帧动画、滚动驱动动画，并交付纯 CSS 组件四件套（T3）。
outputs:
  - 纯 CSS 组件四件套（模态框/手风琴/开关/步骤条，T3）
tags: [CSS变量, 暗黑模式, 动画, transform, transition, 容器查询]
prev: "[[02-CSS基础与Flex-Grid]]"
next: "[[04-Tailwind与渲染原理]]"
created: 2026-06-19
updated: 2026-11-28
---

# 第 03 篇 · CSS 进阶与动画

> 学习目标：让网页"会动"。掌握主题切换、过渡、关键帧动画、滚动驱动动画。

---

## 一、CSS 变量 var(--name)

### 1.1 基础语法

```css
/* 在 :root（≈ <html>）上定义全局变量：-- 前缀是变量名，改一处全站生效 */
:root {
  --primary: #2563eb;
  --radius: 8px;
  --gap: 16px;
}

/* 用 var(--名) 引用变量；以后想换主题颜色，只改上面的 --primary，这里不用动 */
.button {
  background: var(--primary);
  border-radius: var(--radius);
  padding: var(--gap);
}
```

`:root` ≈ `<html>`，**全局变量**写在这里。

### 1.2 局部变量

```css
/* 局部变量：在组件自身上定义，只对内部生效，适合"每个卡片各配一套"的场景 */
.card {
  --card-padding: 24px;
  padding: var(--card-padding);
}
/* 加 .compact 后同名变量被覆盖，卡片自动变紧凑，不用复制一份规则 */
.card.compact {
  --card-padding: 12px;   /* 覆盖 */
}
```

### 1.3 与 JS 交互

```js
// documentElement 就是 <html> 元素；setProperty 直接改它的 CSS 变量，全站引用该变量的地方立刻变色
document.documentElement.style.setProperty('--primary', '#ff0000');
```

变量可被 JS 动态改变，**整个网站颜色立即换肤**。

---

## 二、主题切换（暗黑模式）

### 2.1 系统偏好探测

```css
/* 媒体查询检测系统配色偏好：用户系统开的是深色，就给整页套深色配色 */
@media (prefers-color-scheme: dark) {
  body { background: #0a0a0a; color: #f5f5f5; }
}
```

### 2.2 现代写法 light-dark()

```css
/* light-dark(浅色值, 深色值)：CSS 按 color-scheme 声明自动选一个，省去手写媒体查询 */
:root {
  color-scheme: light dark;
}
body {
  background: light-dark(#fff, #0a0a0a);
  color: light-dark(#0a0a0a, #fff);
}
```

一行解决浅色/深色，不用写媒体查询！

### 2.3 完整切换实战

```html
<!-- 暗黑模式完整方案：HTML 上的 data-theme 属性是"开关"，CSS 用属性选择器按值换变量，JS 负责切换这个属性 -->
<!DOCTYPE html>
<html lang="zh-CN" data-theme="light">
<head>
<meta charset="UTF-8">
<style>
  /* 浅色主题的变量值（默认） */
  :root {
    --bg: #ffffff;
    --text: #0a0a0a;
    --card: #f5f5f5;
  }
  /* 深色主题的变量值：只要 <html> 的 data-theme="dark"，这组变量整体替换上面的 */
  [data-theme="dark"] {
    --bg: #0a0a0a;
    --text: #f5f5f5;
    --card: #1a1a1a;
  }
  /* 页面基调：所有颜色都引用变量；transition 让切换主题时背景和文字平滑渐变，而不是瞬间跳变 */
  body {
    background: var(--bg);
    color: var(--text);
    transition: background .3s, color .3s;  /* 平滑过渡 */
    font-family: sans-serif;
    padding: 32px;
  }
  /* 卡片样式同样全部引用变量，所以主题切换时卡片自动跟着换色 */
  .card {
    background: var(--card);
    padding: 24px;
    border-radius: 8px;
    margin-top: 16px;
  }
  button {
    padding: 8px 16px;
    border: 0;
    border-radius: 6px;
    cursor: pointer;
  }
</style>
</head>
<body>
  <button onclick="toggleTheme()">切换主题</button>
  <div class="card">这是一张卡片</div>

  <script>
    // 切换逻辑：读当前主题 → 取反（light 变 dark / dark 变 light）→ 写回 <html> 的 data-theme
    function toggleTheme() {
      const html = document.documentElement;
      const next = html.dataset.theme === 'light' ? 'dark' : 'light';
      html.dataset.theme = next;
      // 把选择记住存进 localStorage，下次打开页面还是用户选的主题
      localStorage.setItem('theme', next);
    }
    // 启动时：用户存过 → 用存的；没存过 → 跟随系统偏好（T4 的"系统偏好检测"）
    document.documentElement.dataset.theme =
      localStorage.getItem('theme')
      || (matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light');
    // 可选进阶：没手动选过的人，系统切深色时页面跟着切
    matchMedia('(prefers-color-scheme: dark)').addEventListener('change', (e) => {
      if (!localStorage.getItem('theme'))
        document.documentElement.dataset.theme = e.matches ? 'dark' : 'light';
    });
  </script>
</body>
</html>
```

---

## 三、选择器进阶

### 3.1 :has() —— 父选择器（终于来了）

```css
/* :has() 让"父元素根据子元素的状态"改变样式，三条示例分别对应：有图、聚焦、勾选 */
/* 卡片里有图片时去掉 padding */
.card:has(img) { padding: 0; }

/* 表单中的 input 聚焦时高亮 label */
label:has(input:focus) { color: blue; }

/* 列表项被勾选 */
li:has(input:checked) { background: yellow; }
```

### 3.2 :is() / :where()

```css
/* :is() 把一串同层选择器合并写，省掉重复的"header"前缀；展开后与上面三行等价 */
/* 旧 */
header h1, header h2, header h3 { color: red; }

/* 新 */
header :is(h1, h2, h3) { color: red; }

/* :where() 与 :is() 一样，但优先级为 0 —— 容易被覆盖 */
/* 写重置样式（想"谁都能覆盖我"）时用 :where() 最合适 */
:where(article) p { line-height: 1.6; }
```

### 3.3 :not()

```css
/* :not() 是"排除法"：匹配除了指定条件之外的元素 */
/* 非激活状态的列表项显示灰色 */
li:not(.active) { color: gray; }
/* 未禁用的按钮悬停才变蓝（两个伪类连写：先排除禁用态，再要求悬停） */
button:not([disabled]):hover { background: blue; }
```

---

## 四、容器查询 @container（新一代响应式）

### 4.1 痛点

媒体查询基于**视口**，但卡片本身可能在侧栏 / 主区，宽度不同样式应不同。

### 4.2 写法

```css
/* 容器查询：先在父元素上声明"我是个容器"，之后 @container 按容器宽度（而非屏幕宽度）改样式 */
.parent {
  /* 声明为容器：按内联方向（横向）宽度测量，容器查询据此判断是否达标 */
  container-type: inline-size;   /* 声明为容器 */
  /* 给容器起名，媒体查询里用这个名字引用 */
  container-name: card;
}

/* 容器宽度 ≥ 400px 时，内部卡片切换为横向布局——卡片放侧栏还是主区，样式自动适配 */
@container card (min-width: 400px) {
  .card { display: flex; gap: 16px; }
}
```

**卡片的样式根据它所在的容器宽度变**，而不是整个屏幕。组件复用之神。

---

## 五、逻辑属性

中文从左到右、阿拉伯文从右到左。**逻辑属性自动适配**。

| 物理 | 逻辑 |
|------|------|
| `margin-left` | `margin-inline-start` |
| `margin-right` | `margin-inline-end` |
| `margin-top` | `margin-block-start` |
| `padding-left/right` | `padding-inline` |
| `padding-top/bottom` | `padding-block` |

```css
/* 逻辑属性按"书写方向"理解（inline=文字方向、block=阅读块方向），中文和阿拉伯文排版都能用同一套代码 */
/* 不要再写 */
.box { margin-left: 16px; margin-right: 16px; }

/* 写这个 */
/* margin-inline 一句替代左右两条，文字方向变了浏览器自动换边 */
.box { margin-inline: 16px; }
```

---

## 六、transform 变换

### 6.1 四大基础

```css
/* transform 四大基础：只改变"视觉表现"，元素原本占的空间不变 */
transform: translate(100px, 50px);  /* 平移 */
transform: rotate(45deg);            /* 旋转 */
transform: scale(1.5);               /* 缩放 */
transform: skew(20deg);              /* 倾斜 */

/* 组合 */
/* 多个效果用空格串起来，从左往右执行（先平移一半，再旋转，最后放大） */
/* 常用套路：translate(-50%, -50%) 配合 top/left:50% 做居中 */
transform: translate(50%, -50%) rotate(45deg) scale(1.2);
```

```
原始：    rotate(15deg):    scale(1.3):     translate(20,0):
┌──┐         ┌──┐             ┌──────┐          ┌──┐
│A │          \A \             │  A   │   ····   │A │
└──┘           └──┘             └──────┘          └──┘
```

### 6.2 3D 变换

```css
/* 3D 变换：perspective 决定"看多远"，值越小透视越夸张，像把眼睛凑近屏幕 */
.card {
  transform: perspective(800px) rotateY(20deg);
}

/* perspective 设在父元素上，子元素的 3D 效果会更稳定，避免多个元素各自透视造成混乱 */
.parent {
  perspective: 1000px;   /* 设在父元素上效果更稳 */
}
```

`perspective` 越小越夸张（像把眼睛凑近）。

### 6.3 transform-origin

变换的"轴心"，默认是元素中心。

```css
/* transform-origin 指定变换的轴心：默认是元素正中心，改它可以让旋转/缩放绕别的点转 */
.box {
  transform-origin: top left;   /* 从左上角旋转 */
  transform: rotate(45deg);
}
```

---

## 七、transition 过渡

> 当一个属性"改变"时，让它"花点时间"过渡，而不是瞬间变。

```css
/* transition 过渡：属性值变化时，从旧值平滑渐变到新值而不是瞬间跳变；这里给背景色和形变各配了时长 */
.btn {
  background: blue;
  transition: background 0.3s ease, transform 0.2s;
}
/* 悬停时触发：背景色花 0.3s 渐变，放大花 0.2s 渐变 */
.btn:hover {
  background: red;
  transform: scale(1.1);
}
```

### 7.1 四个属性

```css
/* transition 拆开的四个属性，逐个对应"哪个属性、多久、什么节奏、等多久" */
transition-property: background;     /* 哪个属性 */
transition-duration: 0.3s;            /* 多久 */
transition-timing-function: ease;     /* 缓动 */
transition-delay: 0.1s;               /* 延迟 */

/* 缩写 */
/* 缩写顺序：属性 时长 缓动 延迟（和上面四行一一对应） */
transition: background 0.3s ease 0.1s;
```

### 7.2 缓动函数

| 关键字 | 曲线 | 感觉 |
|--------|------|------|
| `linear` | 匀速 | 机械 |
| `ease` | 慢-快-慢 | 默认，自然 |
| `ease-in` | 慢-快 | 启动慢 |
| `ease-out` | 快-慢 | 减速到位 |
| `cubic-bezier(.68,-.55,.27,1.55)` | 自定义 | 反弹效果 |

可视化网站：https://cubic-bezier.com

### 7.3 动手任务 1：弹跳按钮

```css
/* 弹跳按钮：cubic-bezier(.68,-.55,.27,1.55) 是带回弹的缓动曲线，动画结束前会"弹过头再回来" */
.btn {
  padding: 12px 24px;
  background: #2563eb;
  color: white;
  border: 0;
  border-radius: 8px;
  /* 只给 transform 加过渡：形变属性性能好，不会触发页面重排 */
  transition: transform 0.3s cubic-bezier(.68,-.55,.27,1.55);
  cursor: pointer;
}
/* 悬停：放大一点并微微反向旋转 */
.btn:hover { transform: scale(1.1) rotate(-2deg); }
/* 按下：往回缩，模拟被按下去的手感 */
.btn:active { transform: scale(0.95); }
```

---

## 八、@keyframes 关键帧动画

> transition 只能管"两点之间"。复杂动画用 @keyframes。

### 8.1 基础

```css
/* @keyframes 定义动画：百分比是时间点，100% 表示动画结束；中间可自由加任意个关键帧 */
@keyframes bounce {
  /* 起点：原位 */
  0%   { transform: translateY(0); }
  /* 中点：弹到最高 */
  50%  { transform: translateY(-30px); }
  /* 终点：回到原位 */
  100% { transform: translateY(0); }
}

/* animation 是简写：名称 时长 缓动 次数（这里 1s、缓入缓出、无限循环） */
.ball {
  animation: bounce 1s ease infinite;
}
```

### 8.2 全部属性

```css
/* animation 拆开的七个属性 */
animation-name: bounce;
animation-duration: 1s;
animation-timing-function: ease;
animation-delay: 0s;
animation-iteration-count: infinite;   /* 或数字 */
animation-direction: alternate;        /* 来回 */
animation-fill-mode: forwards;         /* 停在最后一帧 */
animation-play-state: running;         /* 或 paused */

/* 缩写 */
/* 缩写顺序：名称 时长 缓动 延迟 次数 方向 填充（与上面七行一一对应） */
animation: bounce 1s ease 0s infinite alternate forwards;
```

### 8.3 案例：加载旋转图标

```css
/* 加载转圈：只写 to 表示"从当前状态转到 360°"，即完整转一圈 */
@keyframes spin {
  to { transform: rotate(360deg); }
}
/* 圆环由"4px 灰色描边 + 顶部一段蓝色"组成；旋转时视觉上就是蓝色弧在转 */
.spinner {
  width: 32px;
  height: 32px;
  border: 4px solid #e5e7eb;
  border-top-color: #2563eb;
  border-radius: 50%;
  /* 线性匀速 + 无限循环，就是常见的 loading 动画 */
  animation: spin 1s linear infinite;
}
```

---

## 九、滤镜 filter

### 9.1 基础滤镜

```css
/* filter 给元素整体"过滤镜"，多个滤镜用空格组合，从左往右依次作用 */
filter: blur(5px);              /* 模糊 */
filter: brightness(1.2);         /* 亮度 */
filter: contrast(1.5);           /* 对比 */
filter: grayscale(100%);         /* 灰度 */
filter: hue-rotate(90deg);       /* 色相 */
filter: drop-shadow(0 4px 8px #0008);

/* 组合 */
/* 先模糊，再压暗，一步到位 */
filter: blur(2px) brightness(0.8);
```

### 9.2 backdrop-filter（毛玻璃）

```css
/* 毛玻璃：backdrop-filter 模糊的是元素"后面"的已渲染内容，背景给半透明色才能透出模糊 */
.glass {
  background: rgba(255, 255, 255, 0.3);
  backdrop-filter: blur(20px);    /* 给元素**后面**的内容模糊 */
  border: 1px solid rgba(255,255,255,0.4);
  border-radius: 16px;
}
```

iOS 风格毛玻璃效果一行搞定。

---

## 十、渐变

```css
/* 下面这段：四种渐变写法——线性、径向、锥形、多色定位，都是 background 的一个值 */
/* 线性 */
background: linear-gradient(135deg, #ff6b6b, #4ecdc4);

/* 径向 */
background: radial-gradient(circle at center, yellow, red);

/* 锥形 */
background: conic-gradient(red, yellow, green, blue, red);

/* 多色 + 位置 */
background: linear-gradient(to right, red 0%, yellow 50%, green 100%);
```

可视化生成：https://cssgradient.io

---

## 十一、阴影

### 11.1 box-shadow

```css
/* 阴影参数顺序固定为：x偏移 y偏移 模糊 扩散 颜色；不写扩散就省略那一段 */
/* x偏移  y偏移  模糊  扩散  颜色 */
box-shadow: 0 4px 8px 0 rgba(0,0,0,0.1);

/* 多层叠加更立体 */
/* 逗号隔开的每层依次叠加，层数越多越有层次 */
box-shadow:
  0 1px 2px rgba(0,0,0,.05),
  0 4px 8px rgba(0,0,0,.08),
  0 16px 32px rgba(0,0,0,.12);

/* 内阴影 */
/* inset 表示内阴影：阴影画在元素内侧，做"凹进去"的质感 */
box-shadow: inset 0 2px 4px rgba(0,0,0,.2);
```

### 11.2 text-shadow

```css
/* 文字阴影多层叠加：前两层做"立体挤出"效果，最后一层做投影 */
text-shadow:
  0 1px 0 #ccc,
  0 2px 0 #c9c9c9,
  0 5px 10px rgba(0,0,0,.3);
```

---

## 十二、其他黑科技

### 12.1 clip-path 剪切

```css
/* clip-path 用坐标把元素剪成任意形状，坐标基于元素自身的宽高百分比 */
/* 三角形：三个顶点坐标 */
.triangle { clip-path: polygon(50% 0, 100% 100%, 0 100%); }
/* 圆形：半径 50% 即完整圆 */
.circle   { clip-path: circle(50%); }
/* 菱形：四边形四个顶点 */
.diamond  { clip-path: polygon(50% 0, 100% 50%, 50% 100%, 0 50%); }
```

可视化：https://bennettfeely.com/clippy

### 12.2 mix-blend-mode

```css
/* 下面这段：混合模式——文字与背景做差值运算，深底白字、浅底黑字自动反色 */
.text-overlay {
  mix-blend-mode: difference;  /* 像 PS 的"差值"图层 */
  color: white;
}
```

### 12.3 scroll-snap

```css
/* 滚动吸附：容器横向滚动时，每个滑块滚到中心就"咔哒"定格，像手机滑页 */
/* 容器端：声明滚动方向 x、吸附强度 mandatory（必须吸住），并允许横向溢出滚动 */
.container {
  scroll-snap-type: x mandatory;
  overflow-x: auto;
  display: flex;
}
/* 滑块端：对齐到视口中心；flex: 0 0 100% 保证每块占满一屏宽，正好一页一个 */
.slide {
  scroll-snap-align: center;
  flex: 0 0 100%;
}
```

像滑屏 App 一样按页吸附。

---

## 十三、本周大实战

### 13.1 纯 CSS 模态框（无 JS）

利用 `:target` 伪类：

```html
<!-- 纯 CSS 模态框：点击链接改变 URL 里的 # 锚点，:target 伪类选中对应元素，全程不写 JS -->
<a href="#modal">打开</a>
<div id="modal" class="modal">
  <div class="modal-content">
    <a href="#" class="close">×</a>
    <h2>这是模态框</h2>
  </div>
</div>

<style>
/* 遮罩层：fixed 铺满全屏 + flex 居中，inset:0 等价于 top/right/bottom/left 全为 0 */
.modal {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,.5);
  display: flex;
  align-items: center;
  justify-content: center;
  /* 默认隐藏：透明 + 不响应鼠标，保证页面其他部分可正常操作 */
  opacity: 0;
  pointer-events: none;
  /* 开合之间只渐变透明度，不做重排，过渡顺滑 */
  transition: opacity .3s;
}
/* 被 :target 选中（即 #modal 出现在地址栏）时显示：变实、恢复响应鼠标 */
.modal:target {
  opacity: 1;
  pointer-events: auto;
}
/* 弹窗本体：先缩小到 0.8 作为隐藏状态，配合遮罩一起过渡 */
.modal-content {
  background: white;
  padding: 32px;
  border-radius: 12px;
  position: relative;
  transform: scale(.8);
  transition: transform .3s;
}
/* 打开时放大到正常尺寸 */
.modal:target .modal-content { transform: scale(1); }
/* 关闭按钮：absolute 相对弹窗本体定位到右上角 */
.close {
  position: absolute;
  top: 8px; right: 16px;
  font-size: 24px;
  text-decoration: none;
  color: #666;
}
</style>
```

### 13.2 Apple 风格按钮

```html
<!-- Apple 风格按钮：胶囊形 + 渐变 + 阴影，悬停/按下三态各有形变和阴影变化 -->
<button class="apple-btn">购买 →</button>

<style>
.apple-btn {
  padding: 14px 32px;
  background: linear-gradient(180deg, #007aff, #0051d5);
  color: white;
  border: 0;
  border-radius: 980px;       /* 大圆角变胶囊 */
  font-size: 17px;
  font-weight: 500;
  cursor: pointer;
  box-shadow: 0 4px 16px rgba(0, 122, 255, 0.4);
  /* all 表示所有可过渡属性都加 0.25s 过渡（形变、阴影一起平滑变化） */
  transition: all .25s;
}
/* 悬停：往上浮 2px，阴影变大变淡，产生"浮起来"的层次 */
.apple-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 24px rgba(0, 122, 255, 0.5);
}
/* 按下：回到原位，阴影收窄，模拟被按下去 */
.apple-btn:active {
  transform: translateY(0);
  box-shadow: 0 2px 8px rgba(0, 122, 255, 0.4);
}
</style>
```

### 13.3 滚动驱动动画（scroll-driven animations）

> ⚠️ 旧提案的 `@scroll-timeline` at-rule **已废弃**——现行标准是下面这个 `animation-timeline` 属性写法。

```css
/* 滚动驱动动画：元素进入视口的过程当作动画时间轴，不用 JS 监听滚动 */
@keyframes fadeIn {
  /* 离视口远：透明、下移 */
  from { opacity: 0; transform: translateY(40px); }
  /* 完全进入：正常可见 */
  to   { opacity: 1; transform: translateY(0); }
}
.section {
  animation: fadeIn linear;
  animation-timeline: view();      /* 元素进入视口时触发 */
  /* 动画的时间范围：entry 0% ~ cover 30%，即从开始进入视口算起，到进入后 30% 的阶段内播完 */
  animation-range: entry 0% cover 30%;
}
```

**支持度要心里有数**（caniuse 口径，2026-11）：Chrome / Edge（115+）完整支持；Firefox 新版本已跟进；**Safari 仍未落地**。做章项目（Apple/Stripe 页）时，面向 Safari 用户要么接受"静态也能看"（动画只是锦上添花，内容不依赖它），要么用 JS 兜底——最省事的兜底就是 IntersectionObserver 加个类：

```javascript
// 兜底：不支持 animation-timeline 时，进视口加 .in 类触发普通 transition
// CSS.supports 先探测浏览器是否支持，不支持再走 IntersectionObserver
const supported = CSS.supports('animation-timeline', 'view()');
if (!supported) {
  // 监听 .section 元素：进入视口（可见比例超过 0.2）就加上 .in 类
  const io = new IntersectionObserver(es => es.forEach(e =>
    e.isIntersecting && e.target.classList.add('in')), { threshold: 0.2 });
  document.querySelectorAll('.section').forEach(el => io.observe(el));
}
```
```css
/* 配合上面 JS 兜底：.in 类出现时，用普通 transition 从隐藏渐变到可见 */
.section.in { opacity: 1; transform: none; transition: .6s ease; }
```

> 🎯 章项目 B/C 的**视差、滚动驱动缩放、GSAP/Lenis 完整工作流**见第 04 篇 §十六「章项目集成」——那里是主战场，本节先把 CSS 原生方案装进工具箱。

### 13.4 两个漏补的现代特性：CSS 嵌套 与 subgrid

**CSS 原生嵌套**（2023 起全浏览器可用，别再只会 Sass）：

```css
/* CSS 原生嵌套：& 代表"当前这层选择器"，子规则直接写在父规则里，不必再抄一遍父选择器 */
.card {
  padding: 24px;
  & h3 { margin: 0 0 8px; }              /* & = 父选择器 */
  &:hover { box-shadow: 0 8px 24px #0002; }
  .price { color: oklch(60% .2 145); }   /* 后代直接写 */
}
```

**subgrid：让嵌套网格对齐父网格的列**。章项目里「卡片网格的标题/价格行跨卡对齐」就靠它：

```css
/* subgrid：子网格直接继承父网格的轨道，嵌套网格与外层严格对齐 */
/* 父级：三列等宽网格 */
.grid  { display: grid; grid-template-columns: repeat(3, 1fr); }
/* 子级：行轨道复用父网格（subgrid），并纵向跨 3 行与父级行对齐 */
.card  { display: grid; grid-template-rows: subgrid; grid-row: span 3; }
/* 卡片内部的标题/正文/按钮三行，与父网格行列严格对齐——
   不用 subgrid 就得硬编码行高，字体一换就错位 */
```

## 十四、T3 三件套：纯 CSS 手风琴 / 开关 / 步骤条

总纲 T3 要求「仅 CSS」实现三个组件（模态框见 13.1），这里补齐——**核心思路全一样：把状态藏进 HTML（`<details>` / 表单控件 / :target），CSS 用 `:checked` / `:open` / `:has()` 响应状态**。

### 14.1 手风琴（`<details>` 零 JS）

```html
<!-- 手风琴：details 原生支持展开/收起，summary 是可点击的标题行；同名 name 让一组互斥（开一个自动关另一个） -->
<details class="acc" name="faq" open>          <!-- 同名 name = 互斥展开（2024 起全支持） -->
  <summary>什么是语义化？</summary>
  <p>标签选得准：h1 是标题不是"大号字"。</p>
</details>
<details class="acc" name="faq">
  <summary>Flex 和 Grid 怎么选？</summary>
  <p>一维 Flex，二维 Grid，混用很常见。</p>
</details>
```

```css
/* 手风琴样式：下边框分隔各项；summary 的三角用 list-style 去掉，换成自己画的字符 */
.acc { border-bottom: 1px solid #e5e5e5; }
.acc summary { padding: 14px 0; cursor: pointer; font-weight: 600;
               list-style: none; }              /* 去掉默认三角 */
/* 收起时显示 ＋，展开时（[open] 属性存在）换成 －，符号随状态自己变化 */
.acc summary::before { content: '＋'; margin-right: 8px; }
.acc[open] summary::before { content: '－'; }
.acc p { margin: 0 0 14px; color: #555; }
```

### 14.2 切换开关（`:checked` + 兄弟选择器）

```html
<!-- 开关：input 藏在 label 里，用 checkbox 的勾选状态驱动后面的轨道样式，全程不写 JS -->
<label class="switch">
  <input type="checkbox" id="dark">
  <span class="track"></span> 深色模式
</label>
```

```css
/* 开关样式：input 本身藏起来（绝对定位 + 透明），但焦点和键盘操作仍然保留 */
.switch { display: inline-flex; align-items: center; gap: 8px; cursor: pointer; }
/* 藏起来后点击 label 依然能勾选，键盘 Tab 也能找到它 */
.switch input { position: absolute; opacity: 0; }     /* 藏原生框但保留可聚焦/可读 */
/* 轨道：圆角长条 + 相对定位，作为滑块的参照 */
.track { width: 44px; height: 24px; border-radius: 12px; background: #ccc;
         position: relative; transition: .25s; }
/* 滑块圆点：贴在轨道左端，和轨道一样有过渡，切换时平滑滑动 */
.track::after { content: ''; position: absolute; inset: 2px auto 2px 2px;
                width: 20px; border-radius: 50%; background: #fff; transition: .25s; }
/* 核心手法：用 + 兄弟选择器读取 input 的勾选状态，勾选时改轨道颜色 */
.switch input:checked + .track { background: oklch(65% .2 255); }
/* 勾选时圆点右移 20px（正好是轨道内宽减圆点宽） */
.switch input:checked + .track::after { transform: translateX(20px); }
/* 键盘聚焦时给轨道加可见轮廓，保证键盘用户知道焦点在哪 */
.switch input:focus-visible + .track { outline: 2px solid; outline-offset: 2px; }
```

### 14.3 步骤条（计数器 + 状态类）

```html
<!-- 步骤条结构：ol 保序，done/cur 是状态类，CSS 靠它们给对应步骤上色 -->
<ol class="steps">
  <li class="done">注册</li><li class="cur">填资料</li><li>完成</li>
</ol>
```

```css
/* 步骤条：flex 横排，counter-reset 在容器上建计数器，每项 counter-increment 自增 */
.steps { display: flex; padding: 0; counter-reset: s; list-style: none; }
.steps li { flex: 1; text-align: center; position: relative; counter-increment: s; }
/* 圆圈编号：用伪元素 content 读取计数器值，自动给每一项编号，不用手写数字 */
.steps li::before {                        /* 圆圈 + 自动编号 */
  content: counter(s);
  display: grid; place-items: center;
  width: 32px; height: 32px; margin: 0 auto 6px; border-radius: 50%;
  background: #e5e5e5; color: #888; font-weight: 700;
}
/* 连接线：绝对定位画在圆圈后面，左移 -50% + z-index:-1 让线从两圆中点处衔接 */
.steps li::after {                         /* 连接线 */
  content: ''; position: absolute; top: 16px; left: -50%; z-index: -1;
  width: 100%; height: 2px; background: #e5e5e5;
}
/* 第一个步骤左边没有线，隐藏它的伪元素 */
.steps li:first-child::after { display: none; }
/* 状态类：done 的圆圈变绿并显示 ✓，连接线也变绿；cur 的圆圈高亮蓝色 */
.steps li.done::before { background: oklch(65% .2 145); content: '✓'; color: #fff; }
.steps li.done::after  { background: oklch(65% .2 145); }
.steps li.cur::before  { background: oklch(55% .2 255); color: #fff; }
```

> 💡 三个组件合起来就是「纯 CSS 交互」的全套心法：**状态在 HTML，样式靠伪类**。Tailwind 篇（04 篇 §四的 `peer-checked:` / `group-open:`）会把同一套逻辑翻译成工具类写法——两处对上号，T3 就闭环了。

## ✅ 周末 Checklist

- [ ] 用 CSS 变量替换写死的颜色
- [ ] 实现暗黑模式 + 平滑过渡 + **系统偏好检测（matchMedia）**
- [ ] 用 :has() 写过 1 次父选择器
- [ ] 写过 @keyframes 动画
- [ ] 知道 transform 比 left/top 性能好
- [ ] **T3 四件全过：纯 CSS 模态框 / 手风琴 / 开关 / 步骤条（§13.1 + §十四）**
- [ ] 知道毛玻璃怎么写
- [ ] 用过 CSS 嵌套与 subgrid 各 1 次

## 🐛 本周常见错误

| 现象 | 原因 | 解决 |
|------|------|------|
| 动画卡顿 | 用了 left/top/width 触发 layout | 改用 transform/opacity |
| transition 不生效 | 起点没值（如 display:none → block） | 用 opacity + visibility 替代 |
| transform 不生效 | 用在 inline 元素 | 改为 inline-block 或 block |
| 暗黑模式闪一下白屏 | JS 后才设置 | 头部内联脚本读 localStorage |
| backdrop-filter 没效果 | 父元素背景不透明 | 设半透明背景或祖先无 overflow |
| 动画结束后回弹 | 默认 animation-fill-mode: none | 加 `forwards` |
| animation-timeline 没反应 | Safari 不支持 / 忘了 animation-range | 用 §13.3 的 IO 兜底 |

## 📚 资源

- 动画灵感：https://animista.net
- 缓动可视化：https://easings.net
- clip-path 工具：https://bennettfeely.com/clippy
- CSS-Tricks：https://css-tricks.com
- 渐变生成：https://cssgradient.io
- 滚动驱动动画规范与示例：https://developer.chrome.com/docs/css-ui/scroll-driven-animations

下周用工具加速：Tailwind！章项目的还原工作流见第 04 篇 §十六。
