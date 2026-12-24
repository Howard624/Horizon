---
layout: default
title: "Horizon Summary: 2026-12-24 (ZH)"
date: 2026-12-24
lang: zh
---

> 从 21 条内容中筛选出 3 条重要资讯。

---

**科技新闻**
1. [OpenAI 发布 Codex rust-v0.180.0 版本](#item-tech-news-1) ⭐️ 7.0/10
2. [Shellvetica：在字体格式中实现的响应式 Shell 环境](#item-tech-news-2) ⭐️ 7.0/10

**科技博客**
1. [OpenAI Agentic Workflows and Persistent Mode](#item-tech-blog-1) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 发布 Codex rust-v0.180.0 版本](https://github.com/openai/codex/releases/tag/rust-v0.180.0) ⭐️ 7.0/10

OpenAI 于版本 rust-v0.180.0 中发布了 Codex 工具的更新，主要为本地命令行运行引入了推理工作量（--effort）、详细程度（--verbosity）、推理摘要（--reasoning-summary）、服务层选择、网页搜索以及 Model Context Protocol（MCP）任务进度跟踪等控制选项。新版本还支持在运行期间启动新会话、恢复线程或打开设置，并将 eligible workspace-write 会话默认设为自动审批。此外，该版本修复了历史记录部分加载时/export 静默漏掉消息、Windows 下外部编辑器键位失效以及 Linux 沙箱权限和符号链接等多个错误。相关变更提升了多任务处理和安全管控的稳定性。

github · github-actions\[bot\] · 12月23日 01:47

**「背景介绍」** Codex 是 OpenAI 开发的一款面向软件工程和开发人员的 AI 辅助工具，支持命令行和终端用户界面（TUI）交互。Model Context Protocol（MCP）用于标准化 AI 模型与外部工具及上下文的通信。

**「影响」** 使用 Codex 命令行和 TUI 界面的开发人员可以直接在本地灵活控制推理强度、跟踪长时间运行的 MCP 任务，并减少由于上下文溢出或沙箱权限引起的中断。

**标签**: `#artificial intelligence`, `#software engineering`, `#developer tools`, `#openai`

---

<a id="item-tech-news-2"></a>
### [Shellvetica：在字体格式中实现的响应式 Shell 环境](https://eieio.games/shellvetica/) ⭐️ 7.0/10

开发者 samwho 推出了名为 Shellvetica 的创意项目，成功在字体格式内部实现了一个具备响应式特性的 Shell 环境。该项目不依赖 HarfBuzz 或 WebAssembly，巧妙利用字体格式展现了类似命令行的交互数据模型。用户不仅可以在其中执行命令，还能通过修改前文的文本内容实现输出结果的实时更新。

hackernews · samwho · 12月23日 17:13 · [社区讨论](https://news.ycombinator.com/item?id=51025885)

**「背景」** TrueType 等现代字体格式支持复杂的排版特性和嵌入式脚本技术（例如 OpenType 布局引擎），使开发者能够突破传统静态排版限制来实现高度交互和动态效果 \[tool-1-1\]。

**「影响」** 该项目为广大开发者和创意编程爱好者提供了一个探索字体文件底层机制的独特范例，展示了数据格式被用作交互式运行时环境的非凡潜力。

**「社区讨论」** 黑客新闻社区对该项目的极度创新与“疯狂”构思赞不绝口，同时也有技术爱好者提醒注意特殊换行符的使用限制，并将其与在字体中运行大语言模型的 llama.ttf 等同类前沿探索进行了对比。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://eieio.games/shellvetica/">The Shellvetica Font Operating System</a></li>

</ul>
</details>

**标签**: `#fonts`, `#creative coding`, `#shell`, `#software engineering`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [OpenAI Agentic Workflows and Persistent Mode](https://latent.space/p/openai-agentic-modes/) ⭐️ 6.0/10

rss · Latent Space · 12月23日 15:00

**「背景」** 随着 GPT-6.3 Astra 及其持续模式（persistent mode）、语音计算机使用工具 Skydive 以及个人代理 dots 等新产品的推出，开发者的工作流正迎来新的变革。OpenAI 的 Vaibhav Srivastav 在采访中探讨了这些工具在长周期任务和日常开发中的应用实践。

**「方案」** 作者指出，传统的“目标模式”在处理长任务时存在上下文丢失的缺点，而持续模式通过将整个任务合并为单一的巨大轮次，能够独立运行数小时甚至一天，非常适合代码迁移和遗留代码库的安全审计。为了驾驭长运行任务，开发者需要提前投入精力明确好输出的评判标准，并结合 AGENTS.md 文件设定防护栏。此外，Skydive 作为一种速度极快的计算机使用工具，适合用于多用户视角的 QA 测试等同步工作流，但目前仍面临隐私和高 Token 消耗的挑战。在日常开发中，个人代理 dots 则被用于晨间简报、日历管理以及监控持续集成（CI）错误并自动修复。

**「启示」** 持续模式和实时代理工具正在重新定义开发者的工作方式，而成功驾驭这些长周期代理的关键在于前期对预期输出的精确定义与合理的护栏设置。

**标签**: `#ai-agents`, `#developer-experience`, `#workflow-automation`, `#code-refactoring`

---