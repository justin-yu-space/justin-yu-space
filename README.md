<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
  <img src="./assets/hero-light.svg" width="100%" alt="Justin Yu — 学习 AI，把 AI 用进工作和生活">
</picture>

<div align="center">

<a href="#方向--direction">方向</a> · <a href="#学习路径--how-i-learn-ai">学习路径</a> · <a href="#笔记分类--notes-by-topic">笔记分类</a> · <a href="#ai-实践--in-practice">AI 实践</a> · <a href="#工作与生活--daily-practice">工作与生活</a> · <a href="#工程底子--engineering-base">工程底子</a> · <a href="#工具箱--toolbox">工具箱</a>

</div>

## 方向 · Direction

我在系统学习 AI 应用，重点不是追新模型，而是把 Prompt、RAG、Agent、评测这些概念做成能跑的东西，再放回工作和生活里验证。

*I am learning applied AI in public — not chasing model releases, but turning prompts, RAG, agents and evaluation into working things, then testing them on real tasks.*

## 学习路径 · How I learn AI

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/diagrams/learning-loop-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/diagrams/learning-loop-light.svg">
    <img src="./assets/diagrams/learning-loop-light.svg" width="860" alt="学习路径：学、做、记、用">
  </picture>
</p>

学 → 做 → 记 → 用，把过程写下来，再回到真实任务里验证。

## 笔记分类 · Notes by topic

公开笔记已累计 **42 篇**，按 AI 主题归为六类：

| 主题 | 篇数 | 主线 |
| :--- | :--- | :--- |
| 入门与路线 | 4 | 从第一次 API 调用，到 Agent 的基本认知 |
| Prompt 与上下文 | 7 | 结构化输出、版本管理、前缀缓存、长对话记忆 |
| RAG 与检索 | 10 | 分块、Embedding、混合检索、重排、权限过滤 |
| Agent 与工具调用 | 3 | Tool Calling、并行调用、严格 Schema、零样本分类 |
| 评测、安全与可靠性 | 7 | 评测集、LLM-as-judge、拒答门控、注入与脱敏、容错 |
| 成本、性能与工程化 | 11 | 缓存、计费看板、模型路由、Batch API、tracing、多模态 |

<details>
<summary>展开全部 42 篇 · 按主题</summary>

<b>1. 入门与路线 · 4 篇</b>
<ul>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/why-i-learn-ai.html">你好，AI：我为什么开始系统学习 AI 应用</a></li>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/first-llm-api.html">第一次调用大模型 API：一个 Hello World 的完整记录</a></li>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/agent-and-tools.html">Agent 是什么？从「工具调用」说起</a></li>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/reading-assistant.html">我用 AI 做了个读书笔记助手</a></li>
</ul>
<b>2. Prompt 与上下文 · 7 篇</b>
<ul>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/prompt-engineering-notes.html">从 Prompt 到 Prompt Engineering：我踩过的几个坑</a></li>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/multi-turn-context.html">多轮对话聊久了就「失忆」，我做了个上下文管理器</a></li>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/structured-output-json.html">让模型稳定输出 JSON，我踩了格式解析的四个坑</a></li>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/prompt-version-registry.html">把 Prompt 从代码里搬出来后，我第一次能回答「上周那批摘要到底是谁生成的」</a></li>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/prompt-prefix-caching.html">NPI 摘要的 system prompt 有 12000 token，一个空格让缓存命中率归零：前缀缓存踩坑记</a></li>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/lost-in-the-middle-context.html">把 12 份工艺卡塞进上下文后，模型只答首尾两份：中间遗忘害我返工一整晚</a></li>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/agent-memory-layers.html">AI 图片编辑器聊到第 40 轮就「失忆」：记忆拆成三层后，token 从 2.8 万压到 6 千</a></li>
</ul>
<b>3. RAG 与检索 · 10 篇</b>
<ul>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/rag-first-try.html">RAG 入门：给大模型接上自己的知识库</a></li>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/embedding-model-choice.html">Embedding 模型选型：我被「维度越高越好」骗了</a></li>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/rerank-latency-tradeoff.html">加了 rerank 后 MRR 从 0.51 涨到 0.78，延迟也涨到 620ms：这买卖怎么算</a></li>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/grounded-citation.html">让 RAG 回答逐句带出处：我把幻觉率从 18% 压到 3%</a></li>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/vector-db-hnsw-tuning.html">给 file-manager 挑向量库：HNSW 的 M 从 16 调到 48，召回率 0.83→0.97，内存也翻了一倍</a></li>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/query-rewriting-hyde.html">给 file-manager 检索加了查询改写：Recall@5 从 0.68 到 0.81，HyDE 却把结果拖回 0.71</a></li>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/rag-chunking-strategy.html">给 file-manager 重做 RAG 分块：一张 14 行工艺表被腰斩，改父子块后完整答案命中率 61% → 88%</a></li>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/matryoshka-dim-truncation.html">把 Embedding 从 1024 维砍到 256 维：file-manager 索引体积降 73%，代价是召回掉了 3 个点</a></li>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/rag-metadata-permission-filter.html">给 NPI 工艺卡检索加权限过滤：搜到了别的项目，越权 7 次后我把 post-filter 换成 pre-filter</a></li>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/hybrid-search-bm25-rrf.html">给 file-manager 上 BM25 + 向量混合检索：编号搜索 Recall@5 从 0.72 到 0.86，分数直接相加却让 BM25 一家独大</a></li>
</ul>
<b>4. Agent 与工具调用 · 3 篇</b>
<ul>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/parallel-tool-calls.html">让模型一次调 4 个工具：我把周报生成从 11 秒压到 3 秒，也踩了并发的坑</a></li>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/function-calling-strict-schema.html">给 PDF 工具箱接 Function Calling 抽发票字段：strict 模式下 5 个字段全返回 null，我差点以为是模型瞎了</a></li>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/zero-shot-classification.html">给 NPI 上 AI 文件自动归类：零样本只有 71%，卡在「生产模修」和「工艺更改」的边界上</a></li>
</ul>
<b>5. 评测、安全与可靠性 · 7 篇</b>
<ul>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/eval-set-recall.html">我给 AI 检索建了套 60 题评测集，才发现「优化见效」全是自我感觉</a></li>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/llm-as-judge-calibration.html">让模型给工作日报打分，和人工评分相关性只有 0.42：加了锚点和位置对调后到 0.79</a></li>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/abstention-gate-hallucination.html">检索不到时它编了一个淬火温度：给 NPI 问答加拒答门控，幻觉 18% → 2%</a></li>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/prompt-injection.html">我的 AI 助手被「越狱」了：Prompt 注入入门</a></li>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/pii-redaction-before-api.html">日报发给云端模型前我先做了一层脱敏：正则 + 本地小模型双通道，泄露 0 例但回填踩了四个坑</a></li>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/llm-fault-tolerance.html">给 NPI 批量摘要加了容错层：一次 503 让 200 份工艺卡全崩，逐条落库 + 幂等键后失败率 3.1%→0.2%</a></li>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/self-consistency-vote.html">硬度换算边界值总判错表：让模型采样 5 次投票，准确率 78% → 89%，但 temperature=0 时白烧 5 倍钱</a></li>
</ul>
<b>6. 成本、性能与工程化 · 11 篇</b>
<ul>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/temperature-and-sampling.html">temperature 调多少？我把同一问题问了 100 遍</a></li>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/streaming-output.html">流式输出：从「等待 8 秒」到「逐字出现」</a></li>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/semantic-cache-cost.html">语义缓存踩坑记：命中率冲到 62%，我差点把「退款」答成「退货」</a></li>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/token-billing-dashboard.html">一个月 1200 块的 AI 账单我全靠猜：装了 token 计费看板，当月降了 38%</a></li>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/model-router-ratelimit.html">主模型半夜返回 429，我的 AI 摘要全线崩了：加了模型路由 + 退避后可用性到 99.7%</a></li>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/summarization-map-reduce.html">180 份日报汇总成一页月报：refine 跑了 9 分钟，层级 map-reduce 只要 63 秒</a></li>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/finetune-or-fewshot.html">为了抽工艺参数我差点微调 7B：8 个 few-shot 样本把完整率从 71% 拉到 92%</a></li>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/reasoning-model-tradeoff.html">给 NPI 工艺冲突判断换上推理模型：准确率 71% → 88%，但延迟从 1.2 秒涨到 8.4 秒</a></li>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/batch-api-offline-inference.html">把工作日报的周报生成搬进 Batch API：账单 312 → 165 元，代价是等 12 小时</a></li>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/llm-tracing.html">给每一次 AI 调用装上行车记录仪：我用 trace ID 揪出了烧 token 的元凶</a></li>
<li><a href="https://justin-yu-space.github.io/my-tech-blog/posts/vision-api-screenshots.html">把 NPI 的报错截图丢给视觉模型：我从 413 错误一路调到了可用</a></li>
</ul>

</details>

[翻开全部笔记 →](https://justin-yu-space.github.io/my-tech-blog/)

## AI 实践 · In practice

<p align="center">
  <a href="https://github.com/justin-yu-space/ai-retouch-agent">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/works/ai-retouch-agent-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="./assets/works/ai-retouch-agent-light.svg">
      <img src="./assets/works/ai-retouch-agent-light.svg" width="860" alt="ai-retouch-agent">
    </picture>
  </a>
</p>

<div align="center">

<b>ai-retouch-agent</b> · 自然语言指令驱动的图片编辑 Agent，支持背景替换、裁剪、画笔等多工具调用。<a href="https://github.com/justin-yu-space/ai-retouch-agent">查看仓库 →</a>

</div>

## 工作与生活 · Daily practice

笔记里几件真正拿去用的小实验：

| 场景 | 做法 | 记录 |
| :--- | :--- | :--- |
| 工作 · 日报汇总 | 层级 map-reduce 汇总 180 份日报 | 11.2 万字，63 秒；关键事件保留 8/8（[笔记](https://justin-yu-space.github.io/my-tech-blog/posts/summarization-map-reduce.html)） |
| 工作 · 参数抽取 | 8 个 few-shot 替代微调 | 完整率 71% → 92%（[笔记](https://justin-yu-space.github.io/my-tech-blog/posts/finetune-or-fewshot.html)） |
| 工作 · 报错排错 | 视觉模型读 NPI 报错截图 | 处理请求体过大与字符误读后可用（[笔记](https://justin-yu-space.github.io/my-tech-blog/posts/vision-api-screenshots.html)） |
| 生活 · 阅读 | PDF → 要点 → 追问的读书笔记助手 | 把 Prompt、API、RAG 串起来（[笔记](https://justin-yu-space.github.io/my-tech-blog/posts/reading-assistant.html)） |

## 工程底子 · Engineering base

AI 之外的工作同样在做事，这里只留入口，不展开：

| 项目 | 一句话 |
| :--- | :--- |
| [npi-file-manager](https://github.com/justin-yu-space/npi-file-manager) | 工程文件管理：多级目录、细粒度权限、审计日志与 3D 预览 |
| [pdf-toolbox](https://github.com/justin-yu-space/pdf-toolbox) | PDF 编辑工具箱：文字替换、插入对齐、样式检测，桌面端交付 |

## 工具箱 · Toolbox

<p align="center"><sub>AI / AGENT</sub></p>
<p align="center"><kbd>LLM API</kbd>&nbsp; <kbd>Prompt</kbd>&nbsp; <kbd>RAG</kbd>&nbsp; <kbd>Agent</kbd>&nbsp; <kbd>Tool Calling</kbd>&nbsp; <kbd>Eval</kbd>&nbsp; <kbd>Tracing</kbd>&nbsp; <kbd>Vision API</kbd></p>

<p align="center"><sub>工程 / ENGINEERING</sub></p>
<p align="center"><kbd>Python</kbd>&nbsp; <kbd>Java</kbd>&nbsp; <kbd>Flask</kbd>&nbsp; <kbd>Spring Boot</kbd>&nbsp; <kbd>SQLite</kbd>&nbsp; <kbd>MySQL</kbd>&nbsp; <kbd>Redis</kbd>&nbsp; <kbd>MinIO</kbd>&nbsp; <kbd>Vue 3</kbd>&nbsp; <kbd>Playwright</kbd>&nbsp; <kbd>PyInstaller</kbd></p>

## 通道 · Elsewhere

<p align="center">
  <a href="https://justin-yu-space.github.io/my-tech-blog/"><img src="https://img.shields.io/badge/AI%20%E7%AC%94%E8%AE%B0-42%20%E7%AF%87-0F766E?style=flat-square&logo=rss&logoColor=white&label=Blog" alt="AI 笔记"></a>&nbsp;
  <a href="https://github.com/justin-yu-space/ai-retouch-agent"><img src="https://img.shields.io/badge/AI%20Agent-image%20editing-B45309?style=flat-square&logo=openai&logoColor=white&label=Project" alt="AI Agent"></a>&nbsp;
  <a href="https://github.com/justin-yu-space"><img src="https://img.shields.io/badge/justin--yu--space-2C2C2A?style=flat-square&logo=github&logoColor=white&label=GitHub" alt="GitHub"></a>&nbsp;
  <a href="https://github.com/justin-yu-space/npi-file-manager"><img src="https://img.shields.io/badge/%E5%B7%A5%E7%A8%8B%E5%BA%95%E5%AD%90-NPI%20%2F%20PDF-8B5E34?style=flat-square&logo=bookstack&logoColor=FFE7BE&label=More" alt="更多项目"></a>
</p>

<br>

<div align="center">
<sub>学一点，做一点，记一点。</sub><br>
<sub><i>Learn it, build it, write it down.</i></sub>
</div>
