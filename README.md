<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
  <img src="./assets/hero-light.svg" width="100%" alt="Justin Yu — 学习 AI，把 AI 用进工作和生活">
</picture>

<div align="center">

<a href="#方向--direction">方向</a> · <a href="#学习路径--how-i-learn-ai">学习路径</a> · <a href="#ai-实践--in-practice">AI 实践</a> · <a href="#工作与生活--daily-practice">工作与生活</a> · <a href="#工程底子--engineering-base">工程底子</a> · <a href="#工具箱--toolbox">工具箱</a>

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

公开笔记共 **24 篇**。按主题挑三处：

| 主题 | 代表笔记 | 记下来的结论 |
| :--- | :--- | :--- |
| Agent 与工具调用 | [Agent 是什么？从「工具调用」说起](https://justin-yu-space.github.io/my-tech-blog/posts/agent-and-tools.html) · [让模型一次调 4 个工具](https://justin-yu-space.github.io/my-tech-blog/posts/parallel-tool-calls.html) | 让模型决定调用哪个函数；并行调用之前，先处理上下文与并发。 |
| 检索与评测 | [RAG 入门](https://justin-yu-space.github.io/my-tech-blog/posts/rag-first-try.html) · [60 题评测集](https://justin-yu-space.github.io/my-tech-blog/posts/eval-set-recall.html) · [rerank 取舍](https://justin-yu-space.github.io/my-tech-blog/posts/rerank-latency-tradeoff.html) | 回答要带出处；收益和延迟一起算，否则「优化见效」只是感觉。 |
| 成本与可观测 | [token 计费看板](https://justin-yu-space.github.io/my-tech-blog/posts/token-billing-dashboard.html) · [trace ID](https://justin-yu-space.github.io/my-tech-blog/posts/llm-tracing.html) | 先看见调用和花费，再谈优化。 |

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
  <a href="https://justin-yu-space.github.io/my-tech-blog/"><img src="https://img.shields.io/badge/AI%20%E7%AC%94%E8%AE%B0-24%20%E7%AF%87-0F766E?style=flat-square&logo=rss&logoColor=white&label=Blog" alt="AI 笔记"></a>&nbsp;
  <a href="https://github.com/justin-yu-space/ai-retouch-agent"><img src="https://img.shields.io/badge/AI%20Agent-image%20editing-B45309?style=flat-square&logo=openai&logoColor=white&label=Project" alt="AI Agent"></a>&nbsp;
  <a href="https://github.com/justin-yu-space"><img src="https://img.shields.io/badge/justin--yu--space-2C2C2A?style=flat-square&logo=github&logoColor=white&label=GitHub" alt="GitHub"></a>&nbsp;
  <a href="https://github.com/justin-yu-space/npi-file-manager"><img src="https://img.shields.io/badge/%E5%B7%A5%E7%A8%8B%E5%BA%95%E5%AD%90-NPI%20%2F%20PDF-8B5E34?style=flat-square&logo=bookstack&logoColor=FFE7BE&label=More" alt="更多项目"></a>
</p>

<br>

<div align="center">
<sub>学一点，做一点，记一点。</sub><br>
<sub><i>Learn it, build it, write it down.</i></sub>
</div>
