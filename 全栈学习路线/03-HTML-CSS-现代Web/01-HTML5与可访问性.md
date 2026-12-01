---
title: HTML5 与可访问性
type: weekly-tutorial
chapter: "03"
chapter_title: HTML / CSS 现代 Web
order: 2
week: 1
duration: 7 天
daily_hours: 2
difficulty: ⭐⭐
prerequisites: []
goals:
  - 能从零写出**结构清晰、对搜索引擎和盲人用户都友好**的网页。
outputs:
  - 个人简历页
tags: [HTML5, 语义化, 表单, 可访问性, SEO]
prev: "[[00-HTML-CSS总纲]]"
next: "[[02-CSS基础与Flex-Grid]]"
created: 2026-06-19
updated: 2026-11-28
---

# 第 01 篇 · HTML5 与可访问性

> 学习目标：能从零写出**结构清晰、对搜索引擎和盲人用户都友好**的网页。

---

## 一、HTML 是什么？

### 1.1 一个比喻

打开一份 Word 简历，里面有：标题、姓名、工作经历、联系方式。这些"内容块"如果脱掉样式（字体、颜色），剩下的就是"结构"。

**HTML 就是网页的结构层 / 骨架 / 简历的 Word 模板**。

```
┌─────────────────────────┐
│  [标题] 张三的简历         │  <- h1
│  [段落] 我是后端工程师...   │  <- p
│  [列表] · Python          │  <- ul > li
│         · JavaScript      │
│  [按钮] 联系我             │  <- button
└─────────────────────────┘
       结构（HTML）
+ 化妆（CSS）+ 行为（JS）= 网页
```

| 层 | 角色 | 类比 |
|----|------|------|
| HTML | 结构 / 内容 | 简历的文字内容 |
| CSS | 样式 / 外观 | 字体颜色排版 |
| JS | 行为 / 交互 | 点击按钮发邮件 |

### 1.2 第一个 HTML 文件

打开 VS Code，新建 `hello.html`，输入下面内容（敲 `!` 然后按 Tab，VS Code 会自动生成骨架）：

```html
<!-- 文档类型声明：固定写 <!DOCTYPE html>，告诉浏览器这是 HTML5 文档 -->
<!DOCTYPE html>
<!-- 根元素，整页内容都包在里面；lang 声明内容语言，利于翻译和朗读 -->
<html lang="zh-CN">
<!-- head 是文档头部，里面放元信息，不会显示在页面上 -->
<head>
  <!-- 声明字符编码为 UTF-8；不写它，中文会显示成乱码 -->
  <meta charset="UTF-8">
  <!-- 页面标题：显示在浏览器标签页上，也是搜索引擎看重的字段 -->
  <title>我的第一个网页</title>
</head>
<!-- body 是页面主体，所有用户看得见的内容都放在这里 -->
<body>
  <!-- h1 是最高级别的标题，一个页面里最重要的标题用它 -->
  <h1>你好，世界！</h1>
  <!-- p 是段落标签，一行普通文字用它包裹 -->
  <p>这是我用 HTML 写的第一行字。</p>
</body>
</html>
```

保存后，**双击文件**或在文件管理器中"用浏览器打开"。你应该看到一个标题加一段文字。

> 💡 提示：`.html` 文件本质就是文本文件，浏览器会按 HTML 规则把它"解码"为可视化页面。

---

## 二、文档结构详解

### 2.1 五大必备元素

```html
<!-- 下面这段：一个 HTML 文档的五个必备元素——DOCTYPE 声明、根元素、head 头部、body 主体 -->
<!DOCTYPE html>           <- 告诉浏览器：我是 HTML5
<html lang="zh-CN">       <- 根标签，lang 用于翻译/朗读
  <head>...</head>        <- 头部：元信息（不显示）
  <body>...</body>        <- 身体：可见内容
</html>
```

### 2.2 head 里必装的"五件套"

```html
<!-- head 头部：下面的元信息都不会显示在页面上，但共同决定浏览器和搜索引擎如何理解本页 -->
<head>
  <!-- UTF-8 编码声明：不写它中文会变成乱码 -->
  <meta charset="UTF-8">
  <!-- 视口设置：让页面在手机上按真实宽度显示；不写它，手机会显示一个被缩小的小字版页面 -->
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <!-- 浏览器标签页上显示的标题，也是 SEO 最重要的字段之一 -->
  <title>张三的个人主页 | 全栈工程师</title>
  <!-- 搜索结果里展示的页面摘要，搜索引擎会参考这段文字 -->
  <meta name="description" content="张三的简历与作品集，专注 Python/Web 开发。">
  <!-- Open Graph：把链接分享到微信 / Twitter 时，卡片上显示的封面图 -->
  <meta property="og:image" content="https://example.com/cover.png">
</head>
```

| 标签 | 作用 | 不写的后果 |
|------|------|-----------|
| `charset=UTF-8` | 中文编码 | 中文乱码🀄→???? |
| `viewport` | 移动端缩放 | 手机上字超小 |
| `title` | 浏览器标签文字 | 显示文件名 |
| `description` | 搜索引擎摘要 | 谷歌随机截一段 |
| `og:image` | 微信/Twitter 分享卡片 | 分享只有链接没图 |

---

## 三、语义化标签全集

### 3.1 什么叫"语义化"？

非语义化（旧写法 ❌）：

```html
<!-- 旧写法：全靠 div + class，浏览器和屏幕阅读器无法知道这块区域是什么 -->
<div class="header">...</div>
<div class="nav">...</div>
<div class="content">...</div>
```

语义化（HTML5 ✅）：

```html
<!-- HTML5 语义化写法：标签名本身就说明这块区域是什么，不用靠 class 猜 -->
<header>...</header>
<nav>...</nav>
<main>...</main>
```

**好处**：搜索引擎能识别区块、屏幕阅读器能正确朗读、代码自己说话。

### 3.2 页面骨架图

```
┌──────────────────────────────────┐
│  <header>  网站标题 / Logo        │
├──────┬───────────────────────────┤
│ <nav>│  <main>                   │
│      │   <article>               │
│ 侧栏  │     <section>子区块       │
│      │     <section>子区块       │
│      │   </article>              │
│      │   <aside>相关链接</aside>   │
├──────┴───────────────────────────┤
│  <footer>  版权 / 联系方式        │
└──────────────────────────────────┘
```

### 3.3 完整对照表

| 标签             | 用途            | 例子                                      |
| -------------- | ------------- | --------------------------------------- |
| `<header>`     | 页眉/标题区        | 网站 logo + 导航                            |
| `<nav>`        | 导航条           | 主菜单                                     |
| `<main>`       | 主内容（每页只能 1 个） | 正文区                                     |
| `<article>`    | 独立成篇的内容       | 一篇博客                                    |
| `<section>`    | 主题分组          | "关于我"小节                                 |
| `<aside>`      | 边栏/相关         | 推荐文章                                    |
| `<footer>`     | 页脚            | 版权信息                                    |
| `<figure>`     | 图+说明          | 配图                                      |
| `<figcaption>` | 图片说明文字        | "图1: 原理图"                               |
| `<time>`       | 时间            | `<time datetime="2026-06-19">今天</time>` |
| `<mark>`       | 高亮            | 像荧光笔涂的黄色                                |

### 3.4 通用标签速查

```html
<!-- 常用标签速查：先记个大概，用到了再查文档；代码里这些说明都是注释，浏览器不显示 -->
<h1>一级标题</h1> ... <h6>六级</h6>   <!-- 一页只用 1 个 h1 -->
<p>段落文字。</p>
<a href="https://google.com">链接</a>
<!-- href 以 mailto: 开头：点击不是打开网页，而是打开邮件客户端 -->
<a href="mailto:me@x.com">发邮件</a>
<!-- alt 是图片的替代文字：加载失败时显示，屏幕阅读器也朗读它，必须写 -->
<img src="cat.jpg" alt="一只橘猫" />
<br>  <!-- 换行 -->
<hr>  <!-- 水平分割线 -->

<!-- ul 是无序列表（前面是圆点），每一项用 li 包起来 -->
<ul>无序列表
  <li>项 1</li>
  <li>项 2</li>
</ul>

<!-- ol 是有序列表（前面自动带 1、2、3 编号），适合"步骤"类内容 -->
<ol>有序列表
  <li>第 1 步</li>
  <li>第 2 步</li>
</ol>

<!-- div / span 是"无语义"的通用容器：只负责排版分组，本身不说明内容类型 -->
<div>块级容器（无语义）</div>
<span>行内容器（无语义）</span>
```

> 🎯 **div vs span**：`div` 独占一行（像 `<p>`），`span` 跟文字混排。

---

## 四、表单 form

表单是"用户输入" → "数据提交到后端"的关键。

### 4.1 基础结构

```html
<!-- form：表单容器；action 是提交到的后端地址，method="POST" 表示提交方式 -->
<form action="/submit" method="POST">
  <!-- label 是输入框的文字说明；for 指向下方 input 的 id，点文字也能聚焦到输入框 -->
  <label for="name">姓名：</label>
  <!-- 文本输入框；required 表示必填，不填提交会被浏览器拦下 -->
  <input id="name" name="name" type="text" required>

  <label for="email">邮箱：</label>
  <!-- type="email" 会按邮箱格式自动校验，手机上还会弹出带 @ 的键盘 -->
  <input id="email" name="email" type="email" required>

  <!-- type="submit"：点击后把表单按 action 提交出去 -->
  <button type="submit">提交</button>
</form>
```

> `label` 的 `for` 必须等于 `input` 的 `id`，点击文字时聚焦输入框（**对盲人极其重要**）。

### 4.2 input 的 10 种 type

| type | 用途 | 移动端键盘 |
|------|------|------------|
| `text` | 普通文本 | 字母键盘 |
| `password` | 密码（屏蔽显示） | 字母键盘 |
| `email` | 邮箱（自动校验 @） | 带 @ 键 |
| `tel` | 电话 | 数字键盘 |
| `url` | 网址 | 带 .com 键 |
| `number` | 数字（带 min/max） | 数字键盘 |
| `date` | 日期选择器 | 日历 |
| `color` | 颜色选择器 | 调色板 |
| `file` | 文件上传 | 系统选择器 |
| `range` | 滑块 | 拖动条 |

### 4.3 校验属性

```html
<!-- 原生表单校验：不写一行 JS，浏览器在提交时自动检查并弹红框提示 -->
<input type="text" required>                      <!-- 必填 -->
<!-- min/max 限定数字的可选范围，超出范围提交会被拦下 -->
<input type="number" min="0" max="100">           <!-- 数字范围 -->
<!-- pattern 是正则表达式，这里要求恰好 6 位数字，不匹配就报错 -->
<input type="text" pattern="[0-9]{6}">            <!-- 6 位数字 -->
<input type="email">                              <!-- 自动校验邮箱格式 -->
<!-- textarea 是多行文本框；minlength/maxlength 限制最少/最多输入字数 -->
<textarea minlength="10" maxlength="500"></textarea>
```

校验失败时浏览器会自动弹出红框提示，**0 行 JS**。

### 4.4 select / textarea / fieldset

```html
<!-- fieldset：把一组相关字段"圈成一组"的容器，legend 是这个组的标题 -->
<fieldset>
  <legend>个人信息</legend>

  <label>城市：
    <!-- select 是下拉选择框；name 是提交给后端时的字段名 -->
    <select name="city">
      <!-- value 才是提交给后端的值，尖括号里显示的是给人看的文字 -->
      <option value="bj">北京</option>
      <option value="sh">上海</option>
    </select>
  </label>

  <label>留言：
    <!-- textarea 是多行文本框，rows 决定默认显示几行 -->
    <textarea name="msg" rows="4"></textarea>
  </label>
</fieldset>
```

`fieldset + legend` 把相关字段视觉上"圈一起"，对屏幕阅读器极友好。

### 4.5 动手任务 1

写一个登录表单：邮箱 + 密码 + "记住我" 勾选 + 登录按钮。要求邮箱必填且必须是邮箱格式。

<details>
<summary>点击查看答案</summary>

```html
<!-- 登录表单：input 直接写在 label 里，点文字也能聚焦；required 保证必填 -->
<form>
  <label>邮箱：<input type="email" name="email" required></label><br>
  <!-- minlength="6"：密码至少 6 位，不足会被浏览器拦下 -->
  <label>密码：<input type="password" name="pwd" required minlength="6"></label><br>
  <!-- checkbox 是勾选框，value 是勾选后提交的值 -->
  <label><input type="checkbox" name="remember"> 记住我</label><br>
  <button type="submit">登录</button>
</form>
```
</details>

---

## 五、表格

```html
<!-- 表格骨架：thead 放表头行，tbody 放数据行，tr 是一行，th/td 是单元格 -->
<table>
  <thead>
    <tr><th>姓名</th><th>年龄</th></tr>
  </thead>
  <tbody>
    <tr><td>张三</td><td>25</td></tr>
    <tr><td>李四</td><td>30</td></tr>
  </tbody>
</table>
```

```
┌──────┬──────┐
│ 姓名 │ 年龄 │   <- thead
├──────┼──────┤
│ 张三 │ 25   │   <- tbody > tr
│ 李四 │ 30   │
└──────┴──────┘
```

**注意**：表格用于**展示数据**，不要用于排版（那是 1999 年的事）。

---

## 六、多媒体

### 6.1 图片优化

```html
<!-- 基础 -->
<!-- 基础写法：width/height 写死尺寸可给浏览器预留位置，避免图片加载后页面跳动 -->
<!-- loading="lazy" 让浏览器等图片快滚进视口才开始下载，首屏流量省下来 -->
<img src="cat.jpg" alt="一只橘猫" width="400" height="300" loading="lazy">

<!-- 响应式（不同屏幕加载不同尺寸） -->
<!-- 响应式：srcset 列出多张不同尺寸的图，浏览器按屏幕宽度自动挑一张，sizes 描述不同断点下图片显示多宽 -->
<img src="cat-800.jpg"
     srcset="cat-400.jpg 400w, cat-800.jpg 800w, cat-1600.jpg 1600w"
     sizes="(max-width: 600px) 100vw, 50vw"
     alt="橘猫">

<!-- 不同格式（浏览器选最优） -->
<!-- picture：从上到下列出多种格式，浏览器支持哪个就选哪个，都不认识就落到最后的 img -->
<picture>
  <!-- AVIF 压缩率最高，是现在的优先选项 -->
  <source srcset="cat.avif" type="image/avif">
  <!-- WebP 是兼容性较好的现代格式，作为第二选择 -->
  <source srcset="cat.webp" type="image/webp">
  <!-- 兜底：老浏览器两者都不支持时，用这张传统格式的图 -->
  <img src="cat.jpg" alt="橘猫">
</picture>
```

| 属性 | 作用 |
|------|------|
| `alt` | 图加载失败时显示的文字 + 屏幕阅读器朗读 |
| `loading="lazy"` | 滚到附近才加载，长页面首屏明显变快（省的是屏外图片的全部流量） |
| `srcset` | 自动选合适尺寸 |
| `width/height` | 防止"加载时跳动"（CLS） |

### 6.2 视频和音频

```html
<!-- video/audio 加 controls 才会出现播放器控件；poster 指定视频未播放前显示的封面图 -->
<video src="movie.mp4" controls width="600" poster="cover.jpg"></video>
<audio src="music.mp3" controls></audio>
```

`controls` 显示播放器、`poster` 是封面图。

---

## 七、可访问性 a11y

> 全球约 15% 人口（约 12 亿）有某种残障。a11y = accessibility（11 个字母在中间）。

### 7.1 五条铁律

1. **每张 `<img>` 都要有 `alt`**（装饰图填空字符串 `alt=""`）
2. **`<label>` 必须配 `<input>`**
3. **按钮就用 `<button>`，链接就用 `<a>`**（不要用 `<div onclick>`）
4. **键盘必须能用**（按 Tab 应能逐个聚焦）
5. **颜色不是唯一信息源**（红色错误提示也要带 ✗ 图标）

### 7.2 ARIA 属性

```html
<!-- aria-label：元素本身没有可见文字时，用它给屏幕阅读器一个"朗读用的名字" -->
<!-- 没有可见文字的图标按钮 -->
<button aria-label="关闭对话框">×</button>

<!-- 用其他元素标注 -->
<!-- aria-labelledby：不用在元素里写文字，而是引用页面上另一个元素的 id 当名字 -->
<input id="search" aria-labelledby="search-label">
<span id="search-label">搜索商品</span>

<!-- div 没有内置键盘行为，role 声明"它是什么"，tabindex 决定能否被 Tab 键选中 -->
<!-- 自定义 tab -->
<div role="tablist">
  <!-- tabindex="0"：可被 Tab 键聚焦，进入键盘操作顺序 -->
  <div role="tab" tabindex="0">概览</div>
  <!-- tabindex="-1"：不进入 Tab 顺序，但代码仍可控制它聚焦（常配合方向键切换） -->
  <div role="tab" tabindex="-1">详情</div>
</div>
```

| 属性 | 用途 |
|------|------|
| `aria-label` | 给元素一个朗读用的名字 |
| `aria-labelledby` | 用别的元素当名字 |
| `role` | 告诉屏幕阅读器"我是什么" |
| `tabindex="0"` | 加入 Tab 顺序 |
| `tabindex="-1"` | 不被 Tab 聚焦但可被代码聚焦 |

### 7.3 自我测试

- 拔掉鼠标，只用 **Tab / Shift+Tab / Enter** 操作整个页面
- macOS：`Cmd + F5` 开 VoiceOver
- Windows：装 NVDA（免费）

---

## 八、SEO 基础

### 8.1 robots.txt

放在网站根目录 `/robots.txt`：

```
# robots.txt 放在网站根目录，是给搜索引擎爬虫看的"交通规则"，不是给浏览器看的
# User-agent 声明规则对哪个爬虫生效，* 表示所有爬虫
User-agent: *
# Allow 是允许抓取的路径，/ 表示整站都允许
Allow: /
# Disallow 是禁止抓取的路径，/admin/ 后台不希望被搜索引擎收录
Disallow: /admin/
# Sitemap 告诉爬虫本站的页面清单在哪，便于发现新页面
Sitemap: https://example.com/sitemap.xml
```

### 8.2 sitemap.xml

告诉搜索引擎你有哪些页面：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- urlset 是站点地图的根节点；xmlns 是命名空间声明，指向 sitemap 官方规范，照抄即可 -->
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <!-- 每个 <url> 描述一个页面，<loc> 就是该页面的完整网址 -->
  <url><loc>https://example.com/</loc></url>
  <url><loc>https://example.com/about</loc></url>
</urlset>
```

### 8.3 Open Graph（分享卡片）

```html
<!-- Open Graph：分享链接时卡片上显示的标题、描述、封面图，og: 前缀的 meta 专供社交平台抓取 -->
<meta property="og:title" content="张三的简历">
<meta property="og:description" content="全栈工程师">
<meta property="og:image" content="https://example.com/cover.png">
<meta property="og:url" content="https://example.com">
<!-- Twitter/X 专用卡（可选增强；多数平台已直接读 OG，加这两行更稳） -->
<!-- twitter:card 指定卡片样式为"大图摘要"，twitter:site 标注作者账号 -->
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:site" content="@zhangsan">
```

### 8.4 JSON-LD（结构化数据）

```html
<!-- JSON-LD：以 JSON 形式写结构化数据，包在特殊类型的 script 里，页面上不显示，只给搜索引擎读 -->
<script type="application/ld+json">
<!-- @context 声明遵循 schema.org 规范，@type 声明这是"人物"类型的数据 -->
{
  "@context": "https://schema.org",
  "@type": "Person",
  "name": "张三",
  "jobTitle": "全栈工程师",
  "url": "https://example.com"
}
</script>
```

谷歌看到后能在搜索结果里展示头像、职位等增强信息。

---

## 九、本周大实战：语义化简历页

### 任务

写一份完整简历页，包含个人信息、工作经历、项目、联系表单。

### 完整答案

```html
<!-- 完整简历页：head 放元信息，body 按 语义区块 从上到下排列，没有样式也应结构清晰 -->
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>张三 · 全栈工程师</title>
  <meta name="description" content="张三的个人简历与作品集">
</head>
<body>

  <!-- 页眉区：姓名 + 一句话定位 + 页内导航 -->
  <header>
    <h1>张三</h1>
    <p>全栈工程师 · 北京</p>
    <!-- 页内导航：href="#xxx" 是锚点链接，点击跳到同页 id 为 xxx 的位置 -->
    <nav>
      <ul>
        <li><a href="#about">关于</a></li>
        <li><a href="#exp">经历</a></li>
        <li><a href="#contact">联系</a></li>
      </ul>
    </nav>
  </header>

  <!-- 主体区：main 全页只出现一个，是"页面真正内容"的容器 -->
  <main>
    <!-- 区块一：关于我；section 是带主题的分组，id 供导航锚点跳转 -->
    <section id="about">
      <h2>关于我</h2>
      <p>5 年经验的全栈工程师，擅长 <mark>Python</mark> 与 <mark>React</mark>。</p>
      <!-- figure 是"图 + 说明"的组合，figcaption 是图下面的说明文字 -->
      <figure>
        <img src="me.jpg" alt="张三的工作照" loading="lazy">
        <figcaption>2024 年于公司年会</figcaption>
      </figure>
    </section>

    <!-- 区块二：工作经历；每条经历用 article 独立成篇，便于单独引用 -->
    <section id="exp">
      <h2>工作经历</h2>
      <article>
        <h3>ABC 公司 · 高级工程师</h3>
        <!-- datetime 是机器可读的标准日期，显示的则是给人看的文字 -->
        <time datetime="2022-03">2022.03</time> - 至今
        <ul>
          <li>负责后端 API 开发</li>
          <li>带 5 人小组</li>
        </ul>
      </article>
    </section>

    <!-- 区块三：联系我；aria-labelledby 引用下方标题的 id，让屏幕阅读器正确朗读区块名 -->
    <section id="contact" aria-labelledby="contact-title">
      <h2 id="contact-title">联系我</h2>
      <form action="/submit" method="POST">
        <fieldset>
          <legend>留言</legend>
          <label>姓名：<input type="text" name="name" required></label>
          <label>邮箱：<input type="email" name="email" required></label>
          <label>留言：<textarea name="msg" required minlength="10"></textarea></label>
          <button type="submit">发送</button>
        </fieldset>
      </form>
    </section>
  </main>

  <!-- 页脚区：版权信息 -->
  <footer>
    <p>&copy; <time datetime="2026">2026</time> 张三</p>
  </footer>

</body>
</html>
```

把它保存为 `index.html`，浏览器打开。**没有任何样式**也应该结构清晰、可滚动、可点击锚链跳转。

---

## ✅ 周末 Checklist

- [ ] 能解释 HTML / CSS / JS 三层职责
- [ ] head 里能背出五件套
- [ ] 不再用 `<div>` 当 header / nav / footer
- [ ] 每张 `<img>` 都有 `alt`
- [ ] 表单有 `<label for>` 配对
- [ ] 知道 input 的 10 种 type
- [ ] 用 Tab 能走完整个页面
- [ ] 写完了简历页

## 🐛 本周常见错误

| 现象           | 原因                          | 解决                                   |
| ------------ | --------------------------- | ------------------------------------ |
| 中文乱码         | 没写 `<meta charset="UTF-8">` | 头部加上                                 |
| 手机上字超小       | 没写 viewport                 | 加 `viewport` meta                    |
| `<img>` 显示叉  | 路径错或没有 alt                  | 检查路径，加 alt                           |
| 表单提交后页面消失    | form 没 action               | 加 action 或 `onsubmit="return false"` |
| Tab 不到自定义按钮  | 用了 `<div onclick>`          | 改成 `<button>`                        |
| `<h1>` 用了好几个 | 滥用                          | 一页 1 个 h1                            |

## 📚 资源

- MDN HTML 参考：https://developer.mozilla.org/zh-CN/docs/Web/HTML
- W3C 校验：https://validator.w3.org/
- 可访问性自查工具：axe DevTools（Chrome 扩展）；T1 用的 WAVE：https://wave.webaim.org/
- Schema.org：https://schema.org/
- HTML 模板生成：emmet 速记法（VS Code 自带）
- 浏览器 API（IntersectionObserver / Web Storage 等）的教学在第 02 章第 06 篇《DOM 与事件》，本章 demo 直接引用那边的知识

下周开始上"妆"——CSS 见！
