---
tags: [ai-agent, coding-agent, agent-harness, terminal, context-management, benchmark, microsoft, open-source]
created: 2026-12-07
source: "https://github.com/microsoft/FreeHand"
---

# Freehand（微软 Agent Harness）

微软开源的**「把决策交给模型」的 Agent harness**：运行时提示词仅约 200 词、只给一个 `bash` 工具、由模型自己编辑上下文，并附带一个上下文 / 成本 / 耗时计量器。论文（arXiv:2612.02442，2026-12）宣称在 5 个基准、3 个模型家族、11 组设置下，相比 Codex、Claude Code、Gemini CLI、OpenCode、Pi、DeepSeek Harness **得分最高、成本最低**。PyPI 包名 `freehand-ai`，MIT 许可，当前为 Alpha。

> 定位：它是 [[pi]] 那种「内核极简」思路的激进版本，但把极简推到了**提示词、工具、超时、上下文管理**全部由模型决定的程度。

## 核心概念

- **Bitter Lesson 式 harness 设计**：主流 harness 把「怎么做」（prompt 里的规则与流程）、「用什么做」（几十个预设工具）、「做多久」（固定超时与轮询间隔）、「记什么」（固定阈值的自动 compaction）都预先写死；Freehand 认为对前沿模型这些预设会变成「笼子」。
- **一个工具：`bash`**：模型自己用 shell 拼出任务需要的一切；命令超时由模型逐条设定，可把长任务挂到后台（detached）运行。
- **模型自管上下文**：默认关闭自动 compaction，需要时可在 Settings → Context 或 `config.json` 中开启（实现改编自 [[pi]]）。
- **计量器（meter）**：每轮之后，模型都能看到自己的上下文大小、token（含缓存占比）、成本与耗时——把「资源意识」交还给模型。
- **启动开销极低**：任务开始前模型只看到约 0.35K token 与一个工具。

| 决策 | 典型 harness | Freehand |
|------|-------------|----------|
| 任务策略 | 长系统提示词中的规则、流程与提醒 | 纯描述性运行时提示，无规则 |
| 工具选择 | 数十个预设工具 | 一个 `bash`，由模型自行组合 |
| 命令时长 | 固定超时与轮询间隔 | 模型逐条设定超时，可后台运行 |
| 上下文记忆 | 达到固定阈值自动 compaction | 模型运行时自行管理 |

## 产品形态

- **终端 CLI**：`freehand`（交互）、`freehand -c`（续接上次会话）、`freehand -p "..."`（无头模式，活动输出到 stderr，最终摘要到 stdout）。
- **浏览器界面**：`freehand web`，与终端共享会话。
- **桌面应用（beta）**：把文件、改动、Git 与终端放在对话旁边；与终端共享会话和设置。
- **ACP 服务**：`freehand acp` 通过 ACP v1 向编辑器等本地客户端暴露同一个 agent。
- **交互能力**：流式 Markdown、中断、会话与续接、逐轮 undo、模型切换、成本与上下文显示、HTML 导出。

## 模型与提供商

| 提供商 | 登录方式要点 |
|--------|-------------|
| OpenAI（默认） | `freehand login`，ChatGPT Plus / Pro 订阅，或 API Key |
| Anthropic | `freehand login anthropic` |
| GitHub Copilot（实验性） | 需先安装可选 SDK |
| Amazon Bedrock、Azure OpenAI / Claude in Foundry、Google Vertex AI | 各自的 API Key / 项目与区域配置 |
| 任意 OpenAI 兼容 Chat Completions | `--provider openai-chat` 加 API base 与 key 环境变量 |
| LiteLLM 等网关 | 用一把 key 接 GPT / Claude / Gemini |

`/model` 可在会话中切换模型（连同提供商一起切换）。

## 基准结果（作者自报）

| 基准 | 模型 | Freehand（得分 · 每任务成本） | 原厂 harness（得分 · 每任务成本） |
|------|------|------|------|
| Terminal-Bench 4 | GPT-6-astra | **57.1%** · **$3.12** | Codex 54.6% · $5.88 |
| Terminal-Bench 4 | Claude Opus 5.5 | **61.9%** · **$3.38** | Claude Code 54.9% · $4.91 |
| Terminal-Bench 4 | Gemini 4 Carbon | **57.1%** · **$8.76** | Gemini CLI 49.5% · $13.72 |
| Terminal-Bench Science | GPT-6-astra | **63.8%** · **$7.71** | Codex 58.1% · $12.99 |
| Terminal-Bench Science | Claude Opus 5.5 | **55.2%** · **$8.16** | Claude Code 54.3% · $12.86 |
| Agents' Last Exam | GPT-6-astra | **67.5%** · **$1.92** | Codex 63.6% · $4.45 |
| Agents' Last Exam | Claude Opus 5.5 | **66.5%** · **$1.16** | Claude Code 62.2% · $2.29 |
| OSWorld 2.1 | GPT-6-astra | **76.2%** · **$3.96** | Codex 68.3% · $14.94 |
| OSWorld 2.1 | Claude Opus 5.5 | **80.1%** · **$2.09** | Claude Code 74.9% · $7.49 |
| AutomationBench | GPT-6-astra | **49.5%** · **$0.56** | Codex 44.8% · $0.89 |
| AutomationBench | Claude Opus 5.5 | **54.4%** · **$0.19** | Claude Code 47.9% · $0.27 |

整体上，相对原厂 harness 平均高 5.1 分、成本低 49%，并在同机、同 API 端点的对照复跑中，其他 harness 耗时多出 17–62%。

**关键反例**：模型变弱时顺序会反转。在 Terminal-Bench 4 上，GPT-6 Sol（Codex 34.9% vs. Freehand 29.2%）、Claude Sonnet 5.5（Claude Code 41.6% vs. 34.9%）、DeepSeek V4.1 Flash（DeepSeek Harness 28.9% vs. 23.8%）都是原厂 harness 更好。作者自己的结论是：**Freehand 为前沿模型而生，小模型应优先用其原厂 harness。**

## 安全边界（重要）

- **无沙箱、无审批弹窗**：模型执行的命令以你的权限运行，可访问你的文件、网络、凭据与环境变量。
- 处理不可信代码应放进容器或虚拟机（见项目 `docs/container.md`）。
- 仓库内容属于不可信输入；`AGENTS.md` 与项目 skill 只在你信任的目录中加载。
- 官方声明无遥测；仅与你配置的模型服务与 MCP 服务通信（Web / 桌面界面中回复里的公开链接会通过 Google favicon 服务加载图标）。

## 平台支持

- 支持 **macOS 与 Linux**；CLI 与 Web 界面可在 **WSL2** 中运行。
- **原生 Windows 「coming soon」**（截至本剪藏时）。桌面端预览版目前只提供 macOS（Apple Silicon / Intel）与 Linux（x64）。

## 与本知识库的关系

- 与 [[pi]] **同源又对立**：Pi 也主张「内核极简、不内置 plan mode / sub-agent / MCP」，Freehand 更进一步，连「怎么做」的提示和固定工具集都去掉；Freehand 的 compaction 实现还直接改编自 Pi。
- 与 [[opencode]]、[[grok-build]]：同为终端 / 桌面 / ACP 形态的编码 Agent，但后两者的产品面（工具集、权限、MCP、skills）明显更重，Freehand 则是这些功能的对照组。
- 与 [[effective-context-engineering]]：该文主张「找最小高信号 token 集合」，并列出 compaction、结构化笔记、sub-agent 等手段；Freehand 的做法是把这些决策完全交给模型，是这一思路的极端实验。
- 与 [[harness-design-long-running-apps]]：Anthropic 的长时 harness 设计恰好相反——用 planner / generator / evaluator 三角色与 sprint contract 来约束模型。两者的分歧正是「harness 该不该替模型做决定」。Freehand 论文的核心论点是：随着模型变强，前者的脚手架会逐渐变成负担。
- 与 [[demystifying-agent-evals]]：Freehand 的结果全部来自作者自报的基准与成本数据，阅读时应对照该文的评估方法（pass@k、grader 类型、成本口径）审视其可比性。
- 与 [[agent-skills]]：Freehand 不依赖 skill 来注入流程，而是让模型用 `bash` 自行读写文件；项目 skill 仅在可信目录中生效。
- 与 [[headroom]]、[[codegraph]]：二者都是在工具层面压缩或检索上下文；Freehand 则反其道而行，把上下文管理整体交给模型。

## 风险与局限

- **证据来源单一**：基准均由作者在自家环境跑出，且仅覆盖 3 个前沿模型；社区复现尚未查到。
- **小模型表现反转**：对弱模型无优势，选型时必须先看模型档位。
- **无沙箱**：这是最大的工程风险，需要自行用容器或 VM 隔离。
- **Alpha 阶段**：CLI、配置与会话格式仍可能变化，Windows 原生支持尚未发布。

## 相关链接

- 仓库：[microsoft/FreeHand](https://github.com/microsoft/FreeHand)
- 论文：[arXiv:2612.02442](https://arxiv.org/abs/2612.02442)（Freehand: The Bitter Lesson Comes to Agent Harnesses）
- 项目主页：[microsoft.github.io/FreeHand](https://microsoft.github.io/FreeHand/)
- 安装包：[PyPI · freehand-ai](https://pypi.org/project/freehand-ai/)
- 所属系列：AgentOpt（SkillLens、SkillOpt、Resource2Skill、EnvOpt、EvalOpt），[系列页](https://microsoft.github.io/SkillOpt/agentopt/)
- 原始剪藏：`raw/2026-12-07-freehand.md`
- 同类对照：[[pi]]、[[opencode]]、[[grok-build]]、[[harness-design-long-running-apps]]、[[effective-context-engineering]]、[[demystifying-agent-evals]]
