---
title: RAG 完整实现
type: weekly-tutorial
chapter: "07"
chapter_title: AI 基础 Prompt + LLM
order: 5
week: 4
duration: 7-10 天
prerequisites:
  - 第 01~03 篇
goals:
  - 从零搭一套生产可用的 RAG：上传 PDF → 提问 → 流式答案 + 引用跳转
outputs:
  - 文档问答系统
tags: [rag, embedding, vector-db, hybrid-search, rerank, citations]
prev: "[[03-Function-Calling与Tool-Use]]"
next: "[[05-评测与LLM-as-Judge]]"
created: 2026-06-19
updated: 2026-12-03
---

# 第 04 篇 · RAG 完整实现

> RAG = **R**etrieval-**A**ugmented **G**eneration（检索增强生成）。一句话：**先查再答**。

---

## 0. 为什么要 RAG

LLM 三大痛：
1. 知识截止，不知公司私域
2. 容易幻觉，胡编人名/数字
3. 上下文虽长，但**全塞进去贵且糊涂**

RAG 让模型在回答前**先去你的资料库查相关片段**，再"开卷答题"。事实正确率立刻起飞。

---

## 1. RAG vs Fine-tune

| 维度 | RAG | Fine-tune |
|---|---|---|
| 改了什么 | 上下文 | 模型权重 |
| 上线速度 | 分钟 | 几小时-几天 |
| 知识更新 | 改文档即可 | 重训 |
| 适合 | 事实/私域知识 | 风格、特定指令格式 |
| 成本 | 低 | 中-高 |
| 可解释 | 高（有引用） | 低 |

经验：**先做 RAG，撞墙再 fine-tune，几乎所有问题都不用 fine-tune**。

---

## 2. 类比：开卷考试

LLM = 学霸（脑子好但不能现查）
RAG = 给学霸一摞书 + 一个图书管理员
管理员根据问题翻到最相关的几页递给学霸，学霸照着答。

---

## 3. RAG 完整流水线（10 步）

```
PDF/Word/网页
   │ 1. 接入
   ▼
Raw 文档
   │ 2. 解析
   ▼
长文本
   │ 3. 切片  →  4. 元数据（source/page/doc_type 挂到每个 chunk 上）
   ▼
Chunks（含元数据）
   │ 5. 向量化
   ▼
Embedding 向量
   │ 6. 存储
   ▼
向量库
─────── 查询时 ───────
用户问题 → 7. 向量检索 → 8. 混合 BM25（+RRF 融合） → 9. 重排 → 10. 拼 prompt 生成（带引用）
```

---

## 4. 第 1 步：数据接入

来源清单：
- **PDF**：合同、论文、说明书
- **Word/PPT**：内部文档
- **Markdown**：技术 wiki
- **HTML**：网页
- **Confluence / Notion**：用官方 API 拉
- **Google Drive / SharePoint**：connector

经验：先**统一转 Markdown**，所有下游环节只处理 markdown。

---

## 5. 第 2 步：解析

| 工具 | 适合 | 优点 | 坑 |
|---|---|---|---|
| **Docling** (IBM 2024) | 通用 | 表格/公式好 | 慢 |
| **Unstructured.io** | 通用 | 输出结构化元素 | 闭源高级版 |
| **PyMuPDF (fitz)** | PDF 文字 | 极快 | 不识表；**AGPL 双许可**，商用闭源需授权或换 pdfplumber |
| **pdfplumber** | 表格 PDF | 表抽得稳 | 慢 |
| **MarkItDown** (微软) | 多格式→md | 简单 | 表格糙 |

扫描件（图片型 PDF）上面都无能为力，需先过 OCR（如 PaddleOCR）再进解析流程——AskMyDocs 的「图片 OCR」需求就在这一步补。

```python
# 下面这段：PyMuPDF 逐页提取文本——返回 (页码, 文本) 列表，页码供引用跳转用；
# 实战入口统一收 bytes（上传端点拿到的是内存数据，别强求文件路径）
import fitz
def parse_pdf(data: bytes):
    doc = fitz.open(stream=data, filetype="pdf")
    pages = []
    for i, page in enumerate(doc):
        pages.append({"page": i+1, "text": page.get_text()})
    return pages
```

---

## 6. 第 3 步：切片（chunking）

四种策略：

### 6.1 固定窗口

```python
# 下面这段：固定窗口切片——实现最简单，但会切断句子；注意尾部处理，
# 不加"最后一整块"判断会产生一个被前一块完全包含的 5 字符碎块，重复内容稀释检索
def fixed_chunks(text, size=500, overlap=50):
    out = []
    for i in range(0, len(text), size - overlap):
        if i + size >= len(text):        # 剩余不足一整块：直接收尾，不再产生碎块
            out.append(text[i:])
            break
        out.append(text[i:i+size])
    return out
```

简单但会切断句子。

### 6.2 递归字符（最常用）

```python
from langchain_text_splitters import RecursiveCharacterTextSplitter
splitter = RecursiveCharacterTextSplitter(
    chunk_size=500, chunk_overlap=50,
    separators=["\n\n", "\n", "。", "！", "？", " ", ""],
)
chunks = splitter.split_text(text)
```

按段→句→字逐级切，**首选**。

### 6.3 语义切片

用 embedding 比较相邻句子相似度，相似度骤降处切。

```python
# 伪代码
sims = [cos(emb(s[i]), emb(s[i+1])) for i in range(len(s)-1)]
breakpoints = [i for i, x in enumerate(sims) if x < threshold]
```

慢但块更"内聚"。

### 6.4 标题切（Markdown）

```python
from langchain_text_splitters import MarkdownHeaderTextSplitter
splitter = MarkdownHeaderTextSplitter(headers_to_split_on=[
    ("#", "h1"), ("##", "h2"), ("###", "h3"),
])
```

文档天然有结构时最准。

**经验值**：chunk 500-800 字符，overlap 50-100。

---

## 7. 第 4 步：元数据

每个 chunk 必须带：

```python
{
    "id": "doc_123_p5_c2",
    "text": "……",
    "source": "员工手册.pdf",
    "page": 5,
    "section": "请假流程",
    "created_at": "2026-03-01",
    "doc_type": "policy",
}
```

后续过滤、引用、时效性都靠它。

---

## 8. 第 5 步：向量化

主流 embedding 模型：

| 模型 | 维度 | 适合 |
|---|---|---|
| **voyage-3** (Anthropic 推荐) | 1024 | 通用强（上一代，仍广泛使用；voyage-4 系已出，含可本地跑的 voyage-4-nano） |
| **text-embedding-3-large** (OpenAI) | 3072 | 通用 |
| **bge-m3** (BAAI) | 1024 | 多语言 + 开源 |
| **Qwen3-Embedding** | 0.6B=1024（另有 4B/8B 更高维） | 中文榜单表现强 |

```python
import voyageai
vo = voyageai.Client()
vecs = vo.embed(texts, model="voyage-3", input_type="document").embeddings
# 查询时 input_type="query"
```

注意：document 与 query 用**不同 input_type**，准确率明显提升。

---

## 9. 第 6 步：向量库

| 库 | 适合 |
|---|---|
| **pgvector** | 已用 Postgres，最省心 |
| **Qdrant** | 独立部署，过滤强 |
| **LanceDB** | 嵌入式，零运维 |
| **Milvus** | 超大规模 |

pgvector 示例：

```sql
CREATE EXTENSION vector;
CREATE TABLE chunks (
    id text primary key,
    -- 列名叫 text 和类型同名合法但可读性差；自己建表时可改 content
    text text,
    embedding vector(1024),
    -- source/page 供引用跳转，doc_type/section/created_at 供过滤（物化成列才好建索引，
    -- 别只塞 meta jsonb——jsonb 过滤没有索引，表一大就慢）
    source text, page int, meta jsonb,
    doc_type text, section text, created_at date
);
CREATE INDEX ON chunks USING hnsw (embedding vector_cosine_ops);
CREATE INDEX ON chunks (doc_type);
```

```python
# 下面这段：把 chunk 批量写入 pgvector——必须先 register_vector 注册适配器，
# 否则裸 Python list 不会被适配成 pgvector 的向量字面量，插入直接报错
import psycopg2
from pgvector.psycopg2 import register_vector  # pip install pgvector

conn = psycopg2.connect("postgresql://dev:devpass@localhost/playground")
register_vector(conn)   # 注册后 list/numpy 数组才能自动转成 vector 类型
cur = conn.cursor()
cur.executemany("INSERT INTO chunks VALUES (%s,%s,%s,%s,%s,%s,%s,%s,%s)",
    [(c["id"], c["text"], c["vec"], c["source"], c["page"], json.dumps(c["meta"]),
      c.get("doc_type"), c.get("section"), c.get("created_at"))
     for c in chunks])
conn.commit()
```

> 不想装 pgvector 包也有兜底法：把向量拼成字符串 `'[' + ','.join(map(str, vec)) + ']'::vector` 传参，但性能与可读性都差，仅应急用。

---

## 10. 第 7 步：向量检索

```sql
SELECT id, text, source, page,
       1 - (embedding <=> %s::vector) AS score
FROM chunks
WHERE doc_type = 'policy'
ORDER BY embedding <=> %s::vector
LIMIT 20;
```

`<=>` 是 cosine 距离。先取 top 20，留给后面重排。

---

## 11. 第 8 步：混合检索 (BM25 + 向量 + RRF)

向量擅长**语义**，BM25 擅长**关键词**（产品 ID、错误码）。混合最稳。

```python
# 下面这段：RRF 融合两路检索结果——每路给文档按名次记分 1/(k+rank)，名次越靠前分越高，
# 最后按总分排序。注意它只返回 doc_id 列表，调用方要自己查表回填 chunk 内容（见 §12）
def rrf(lists, k=60):
    """Reciprocal Rank Fusion：返回按融合分排序的 doc_id 列表"""
    scores = {}
    for lst in lists:
        for rank, doc_id in enumerate(lst):
            scores[doc_id] = scores.get(doc_id, 0) + 1 / (k + rank)
    return sorted(scores, key=scores.get, reverse=True)

vec_top = vector_search(q)     # 各自返回 doc_id 列表（接口约定见 §18 pipeline.py）
bm25_top = bm25_search(q)
fused_ids = rrf([vec_top, bm25_top])[:20]
```

Postgres 也支持 `ts_rank` 做关键词检索的近似（注意：ts_rank 并非真 BM25 语义，工程上够用）。最小落地三步：

```sql
-- 1) 加 tsvector 生成列（数据更新自动维护），2) 建 GIN 索引
ALTER TABLE chunks ADD COLUMN tsv tsvector
  GENERATED ALWAYS AS (to_tsvector('simple', text)) STORED;
CREATE INDEX ON chunks USING gin (tsv);

-- 3) 关键词检索：tsquery 匹配 + ts_rank 排序
SELECT id, ts_rank(tsv, websearch_to_tsquery('simple', '年假 有几天')) AS score
FROM chunks
WHERE tsv @@ websearch_to_tsquery('simple', '年假 有几天')
ORDER BY score DESC LIMIT 20;
```

**中文坑**：`to_tsvector` 对中文默认按空格切词，整句中文会被当成一个词——两条路：入库前用 **jieba 预分词**（把分词结果空格拼接再存），或装 **zhparser** 扩展；规模大了再上 ParadeDB pg_search / Elasticsearch。`bm25_search(q)` 接口与 `vector_search` 一致：都返回 doc_id 列表（`SELECT id ...`），供 §11 的 RRF 融合。

---

## 12. 第 9 步：重排

混合检索后剩 20 条，用一个**交叉编码器**对每条 (query, chunk) 打分：

```python
# 下面这段：把 §11 融合出的 doc_id 查表回填成 chunk dict，再交给 Cohere 重排。
# 坑：rrf 只给 id，直接当 dict 用 c["text"] 会 TypeError——必须先建 id→chunk 映射
import cohere
co = cohere.ClientV2()   # rerank 走 ClientV2；2026 现行可换 rerank-v5.0 系列
id2chunk = {c["id"]: c for c in candidates}          # candidates = 两路检索的原始 chunk 并集
fused = [id2chunk[i] for i in fused_ids]
out = co.rerank(model="rerank-v3.5", query=q,
                documents=[c["text"] for c in fused], top_n=5)
top = [fused[r.index] for r in out.results]
```

或开源 `bge-reranker-v2-m3`。**重排是 RAG 提升幅度最大的一步**——Anthropic Contextual Retrieval 实验：加 rerank 后 top-20 检索失败率 2.9%→1.9%（约再降 1/3），实际增益依场景。

---

## 13. 第 10 步：生成 + 引用

```python
SYSTEM = """你是文档助手。只能根据 <context> 内的资料回答。
每个事实后面用 [n] 标注引用编号；找不到就回答"资料中未提及"。"""

ctx = "\n\n".join(f"[{i+1}] (来源:{c['source']} p.{c['page']})\n{c['text']}"
                  for i, c in enumerate(top))

resp = client.messages.create(
    model="claude-sonnet-5-5", max_tokens=1024,
    system=SYSTEM,
    messages=[{"role":"user","content":
        f"<context>\n{ctx}\n</context>\n\n问题：{q}"}],
)
```

引用 `[n]` 与上面的列表一一对应，前端可点击跳转到 PDF 第 n 页。

---

## 14. 进阶技巧

### 14.1 HyDE（Hypothetical Document Embeddings）

让模型先**假装回答**，用假答案去检索：

```python
# 下面这段：HyDE——假答案与真答案在向量空间更接近"文档"，比短查询检索更稳。
# 记得给假答案设 max_tokens 上限：长假答案既费钱也可能超 embedding 输入上限
fake_answer = llm("假设你知道答案，回答这个问题：" + q, max_tokens=256)
top = vector_search(emb(fake_answer))
```

短问题 → 长假答案，向量更稳。

### 14.2 父子文档

切两套：小切片（精准查）+ 大切片（完整给）。查命中小，回填用大。

### 14.3 Contextual Retrieval（Anthropic 2024）

每个 chunk 入库前，让 LLM 加一段**它在原文中的上下文摘要**再 embed：

```
chunk_with_context = "本节属于《员工手册》第 3 章请假流程，描述年假天数计算规则。\n\n" + chunk_text
```

Anthropic 实测：召回错误率降 49%。配合 prompt cache 成本可控。

### 14.4 GraphRAG (Microsoft)

把文档抽成知识图谱，问"X 与 Y 的关系"这类多跳问题特别准。重型方案。

### 14.5 多查询扩展

让 LLM 把用户问题改写成 3-5 个不同表述并行检索：

```
请把以下问题改写成 4 个不同表述，输出 JSON 数组：
{q}
```

---

## 15. 多轮对话 + RAG

每轮先做**问题改写**：把当前问题 + 前几轮历史融合成自包含问题，再去检索。

```python
# 下面这段：多轮改写（伪代码）——llm() 是 messages.create 的简化包装，签名见第 01 篇
def rewrite(history, q):
    sys = "把当前问题改写为不依赖上下文的独立问题。"
    return llm(sys, history + [{"role":"user","content":q}])
```

---

## 16. 缓存

- **embedding 缓存**：text → vec 用 sqlite/redis 缓存，重复文档不重算
- **检索缓存**：query → top-k 缓存 5 分钟，热门问题秒答
- **LLM 缓存**：完全相同的 prompt 直接返回上次结果

---

## 17. 评测（详见第 05 篇）

- **召回率 Recall@k**：金标 chunk 是否在 top-k 里
- **MRR**：金标排第几
- **答案相关度**：用 LLM-as-Judge 打分
- **忠实度 (Faithfulness)**：答案里的事实是否都能在 context 找到

工具：**Ragas** 是 RAG 专用评测库。

---

## 18. 实战：完整 RAG 系统

先约定统一接口——前面各节的片段按这套签名拼装，§11 的 rrf / §12 的 rerank / 本节前后端都对齐它：

```python
# pipeline.py 骨架签名（教学实现，函数体 = 前文各节代码的组装）
def parse(data: bytes) -> list[dict]: ...        # bytes → [{"page":n,"text":...}]
def chunk(text, source) -> list[dict]: ...       # → [{"id","text","source","page","meta","doc_type",...}]
def embed(chunks) -> None: ...                   # 就地给每个 chunk 填 c["vec"]
def store(chunks) -> None: ...                   # 批量写 pgvector（register_vector 后）
def vector_search(q, k=20) -> list[str]: ...     # 内部先 emb(q)，返回 doc_id 列表
def bm25_search(q, k=20) -> list[str]: ...       # tsvector 路径，返回 doc_id 列表
def retrieve(q, k=20) -> list[dict]: ...         # rrf 融合两路 + 查表回填 → chunk dict 列表
def rerank(q, chunks: list[dict], k=5) -> list[dict]: ...  # Cohere 重排 → chunk dict 列表
```

### 18.1 后端 FastAPI

```python
# app.py
from fastapi import FastAPI, UploadFile
from fastapi.responses import StreamingResponse
from pydantic import BaseModel
import voyageai, anthropic, json
from pipeline import parse, chunk, embed, store, retrieve, rerank

app = FastAPI()
ant = anthropic.Anthropic()

# 请求体模型：裸的 async def ask(q: str) 会被 FastAPI 当成 query 参数而非 JSON body，
# 前端 POST {"q": ...} 直接 422——必须显式声明 BaseModel
class AskIn(BaseModel):
    q: str

@app.post("/upload")
async def upload(file: UploadFile):
    # 校验类型，防乱传；解析是 CPU 密集活，扔线程池跑，否则同步解析会卡死 event loop
    if file.content_type not in ("application/pdf", "text/markdown", "application/vnd.openxmlformats-officedocument.wordprocessingml.document"):
        return {"ok": False, "error": "不支持的文件类型"}
    import asyncio
    from starlette.concurrency import run_in_threadpool
    data = await file.read()
    text = await run_in_threadpool(parse, data, file.filename)
    chunks = chunk(text, file.filename)
    embed(chunks)
    store(chunks)
    return {"ok": True, "chunks": len(chunks)}

@app.post("/ask")
async def ask(payload: AskIn):
    q = payload.q
    top = rerank(q, retrieve(q, k=20), k=5)
    ctx = "\n\n".join(f"[{i+1}] (来源:{c['source']} p.{c['page']})\n{c['text']}"
                      for i, c in enumerate(top))
    def gen():
        with ant.messages.stream(
            model="claude-sonnet-5-5", max_tokens=1024,
            system="只根据 context 回答，事实标 [n]，资料中未提及就直接说不知道。",
            messages=[{"role":"user","content":
                f"<context>\n{ctx}\n</context>\n问题：{q}"}],
        ) as s:
            for t in s.text_stream:
                yield t
        yield "\n\n__CITATIONS__:" + json.dumps(top)
    return StreamingResponse(gen(), media_type="text/plain")
```

### 18.2 前端 Next.js（关键片段）

Next.js 页面里 fetch 的相对路径 `/api/ask` 会打到 Next 自己的服务器，不是 FastAPI——
需要一个代理路由把请求（连同流式响应）转发到后端：

```ts
// app/api/ask/route.ts —— Next.js 服务端代理，把 /api/ask 转发给 FastAPI /ask
export const POST = async (req: Request) => {
  const r = await fetch("http://localhost:8000/ask", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: await req.text(),
  });
  // 透传流式响应体与 content-type
  return new Response(r.body, { headers: { "Content-Type": r.headers.get("Content-Type") ?? "text/plain" } });
};
```

```tsx
// app/page.tsx
"use client";
import { useState } from "react";
export default function Home() {
  const [q, setQ] = useState("");
  const [ans, setAns] = useState("");
  const [cites, setCites] = useState<any[]>([]);

  async function ask() {
    setAns(""); setCites([]);
    const r = await fetch("/api/ask", {method:"POST", body: JSON.stringify({q})});
    const reader = r.body!.getReader();
    // stream:true 是关键：中文多字节字符可能被 TCP 分包从中间切开，
    // 不开流式模式 decode 会抛 UnicodeDecodeError；流结束后再 decode() 一次冲刷残留字节
    const dec = new TextDecoder();
    let buf = "";
    let citesPending = false;   // 状态机：marker 出现后进入"等引用 JSON 收完"状态
    while (true) {
      const { done, value } = await reader.read();
      if (done) break;
      buf += dec.decode(value, { stream: true });
    }
    buf += dec.decode();       // 冲刷解码器里残留的多字节序列
    const i = buf.indexOf("__CITATIONS__:");
    if (i >= 0) {
      setAns(buf.slice(0, i));
      try { setCites(JSON.parse(buf.slice(i + "__CITATIONS__:".length))); }
      catch { /* 引用 JSON 不完整时静默降级：答案照常展示，引用为空 */ }
    } else setAns(buf);
  }
  return (
    <main className="p-8 max-w-3xl mx-auto">
      <input className="border p-2 w-full" value={q} onChange={e=>setQ(e.target.value)}/>
      <button onClick={ask} className="bg-black text-white px-4 py-2 mt-2">问</button>
      <article className="prose mt-6 whitespace-pre-wrap">{ans}</article>
      <ol className="mt-6 text-sm">
        {cites.map((c,i)=><li key={i}>[{i+1}] {c.source} p.{c.page}</li>)}
      </ol>
    </main>
  );
}
```

> 引用解析协议说明：正文与引用同流传输时，`__CITATIONS__:` 首次出现的分片里 JSON 几乎必然**没传完**——
> 在分帧循环里逐帧 `JSON.parse` 必抛 SyntaxError 且连正文都不渲染。上面改成"先收完整流、再一次性解析"，
> 就是要跑的 demo 能真跑起来的最小改法；生产建议升级为 SSE 事件流（`event: citations` 单独发）。

### 18.3 引用跳转：从口号到可运行

`[n]` 要变成可点击跳转，最少三步（以 react-pdf 为例）：

```tsx
// 1) 把正文里的 [3] 替换成锚点链接（渲染前处理纯文本）
function renderWithCites(text: string) {
  return text.split(/(\[\d+\])/).map((seg, i) =>
    /^\[\d+\]$/.test(seg)
      ? <a key={i} href={`#cite-${seg.slice(1, -1)}`} className="text-blue-600">{seg}</a>
      : seg
  );
}

// 2) 引用列表每项挂同名 id，点击滚到对应引用
<li id={`cite-${i+1}`} onClick={() => viewerRef.current?.scrollToPage(c.page)}>[{i+1}] {c.source} p.{c.page}</li>

// 3) react-pdf 渲染引用指向的页码（viewerRef 联动滚动、高亮交给 react-pdf 的 search 插件）
<Document file={cites[0]?.source}><Page pageNumber={cites[n-1]?.page ?? 1} /></Document>
```

原文高亮、跨文档定位属增量功能，先把「点 [n] 能看到出处页」跑通，AskMyDocs 的验收项就成立。

---

## 19. 练习

1. 上传 3 份不同 PDF（合同、论文、说明书），各问 5 个问题，记录命中率
2. 关掉重排，看准确率掉多少
3. 用 Contextual Retrieval 改造 chunk，对比效果
4. 给 RAG 加多轮对话，验证问题改写的必要性
5. 用 Ragas 跑出忠实度 / 答案相关度指标

---

## 20. Checklist

- [ ] RAG 10 步流水线能口述
- [ ] 至少 3 种切片策略实现并比较过
- [ ] 元数据 schema 设计完整
- [ ] embedding 模型选过、文档/查询 input_type 区分
- [ ] pgvector 或 Qdrant 跑通
- [ ] 实现混合检索（BM25 + 向量 + RRF）
- [ ] 重排接通
- [ ] 答案带可跳转引用
- [ ] HyDE / Contextual Retrieval 至少试一种
- [ ] FastAPI + Next.js 端到端 demo 跑通
- [ ] Ragas 出过一次评测报告

下一周：解决"我怎么知道改好了"的问题 — 评测与 LLM-as-Judge。
