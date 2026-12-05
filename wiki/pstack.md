---
tags: [ai-agent, cursor, workflow, code-quality, agent-skills, plugin]
created: 2026-12-05
source: "raw/2026-12-05-pstack.md"
---

# pstack

pstack 是 Cursor 官方插件仓库（`cursor/plugins`）中的一套工程化 Agent 工作流插件：把 React 核心团队成员 poteto 在 Cursor 内每天使用的 skills 打包成可安装的 skill 集合，核心主张是「先求深，再求快」——让 Agent 写更少、质量更高的代码，并在有把握的前提下并行运行多个 Agent。

## 核心概念

- **少写代码而非多写**：目标不是最大化 LOC，而是减少 AI 产出的「slop」代码；吞吐量必须以质量为前提
- **`/poteto-mode` 是主入口**：在任务开始时使用，它读取请求、匹配 22 个 playbook 之一，并按步骤调度其余 skills
- **Fearless parallelism**：当单个 Agent 能被信任写出可验证的好代码，就可以放心地同时启动多个 `poteto-mode` Agent
- **多模型路由**：不绑定单一模型，许多 skill 采用多模型工作流，利用不同模型的长处（默认分工见下文）
- **不做规划 skill**：作者认为「最好的 spec 就是代码」；Cursor 自带的 plan mode 已经足够，`poteto-mode` 仅在需要时覆盖规划
- **可 fork 的规则集**：`/automate-me` 可以从用户自己的历史对话中提炼出一个个人版 `-mode` skill，与 `poteto-mode` 并存

## 安装与初始化

- Cursor 内：`/add-plugin pstack`
- Claude Code 内：`/plugin marketplace add cursor/plugins`，再 `/plugin install pstack@cursor-plugins`
- Claude Code 默认关闭第三方 marketplace 的自动更新，需要在 `/plugin` 的 marketplaces 页手动开启，或用 `claude plugin update pstack@cursor-plugins` 手动更新
- Claude Code 中插件命令带前缀，例如 `/poteto-mode` 变为 `/pstack:poteto-mode`；`/pstack:setup-pstack` 会把模型选择写入 `~/.claude/rules/pstack-models.md`，依赖 Cursor 专属功能（如 bugbot、automations）的步骤会被跳过并给出一行说明
- Claude Code 安装的是仓库根目录 `harness/pstack/` 生成的副本，修改后需运行 `node scripts/generate-pstack-harness-trees.mjs` 并提交，否则 CI 失败

两步上手：先运行 `/setup-pstack` 选择推理预算与模型，然后在需要严谨工程时使用 `/poteto-mode`。

## 默认模型分工

- 代码类委派（feature、refactoring、bug fix、perf、hillclimb）、文字与判断类任务：默认 Opus 5.5 at xhigh，任何角色都不超过 xhigh
- Fable 5.2 只在用户点名或同一 brief 连续两次 Opus 5.5 运行失败后才使用
- 默认评审面板：Fable 5.2 / Opus 5.5 / Gemini 4 Neon
- `/setup-pstack` 会生成一个 always-applied 规则，把每个角色映射到具体模型；未配置时各 skill 回退到默认值

## `poteto-mode` 的 22 个 playbook

| 类别 | Playbook |
|---|---|
| 调查与诊断 | investigation（只读问答）、bug fix（复现 → 根因 → 带运行时证据的修复）、perf（基于基线的性能优化）、runtime forensics（实时症状诊断）、trace forensics（分析 cpuprofile / trace / heap snapshot 等产物） |
| 持续改进 | hillclimb（以目标指标为对象的科学迭代，每个采纳的改进一个 commit） |
| 构建与变更 | feature、refactoring、prototype（用于做设计决策的廉价草稿）、visual parity（像素级 UI 对齐） |
| 元工作 | authoring a skill、eval（盲测 skill 或 prompt 变更对 Agent 行为的影响） |
| PR 与合入 | babysit（推进 PR 到可合并状态）、shipping（独立验证后自下而上合入）、opening a pr |
| 长任务编排 | autonomous run、autopilot-full（独立 PR 端到端合入，每个 PR 一个负责人）、autopilot-stack（同上但不合入，交由人工审阅）、multi-phase plan |
| 会话管理 | session pickup（接管他人进行中的工作）、pause safely（安全挂起）、worktree cleanup（回收 worktree 与 iOS 模拟器磁盘） |

每次调用时，`poteto-mode` 会把所选 playbook 的步骤逐字复制为 todo 列表，并在步骤触发时路由到其它 skill。在 Cursor 中，用 Alt+Enter 选择 skill 可把它设为 custom mode，在多轮对话中保持有效，直到退出。

## Skills 目录

除 `poteto-mode` 外，还包括：

- **帮助与理解**：`poteto-help`（不确定用哪个 skill 时使用）、`in-your-own-words`（先复述目标与问题）、`sharpen`（把提示词做深而非做大，不执行任务）、`reframe`（从文件与用户描述中找到真正的问题并引入相邻领域术语）、`how` / `why`（基于 commit 与 PR 记录解释设计原因）、`recall`（重建近期上下文）、`ketchup` / `ketchup-video`（以易读形式汇报本次对话的变化与待决事项）、`teach`（how + why 合并成逐图讲解）
- **设计与审查**：`blast-radius`（小改动可能影响什么）、`architect`（跨函数边界前先确定调用方用法与类型）、`arena`（N 个并行尝试后取各自优点）、`swarm`（N 个 worker 分片执行后汇总报告）、`interrogate`（让不同模型尝试打破一个 diff，只保留可被运行证明的发现）、`no-comments`（删除注释并让 Comment Sicko 审查）
- **验证**：`tdd`、`benchmark-checklist`（核查 benchmark 数字的可信度）、`create-verification-skill` / `maintain-verification-skill`（为项目生成并维护验证 skill）、`create-formal-verification-skill` / `maintain-formal-verification-skill`（形式化验证）、`statechart`（用 TLA+ 或 Lean 4 检查行为并画出 Mermaid 状态图）
- **文档与写作**：`unslop`（去掉 AI 文风）、`bro`（用平实语言重述上一条消息）、`technical-writing`（基于 Diátaxis 与 Google 风格的分层文档规范）、`typescript-best-practices`
- **治理与自我改进**：`reflect`（把长任务的做法沉淀为 skill 修改）、`correct`（把反复出现的错误按架构 → 类型 / lint / CI → 测试 → 文档的层级修复，并维护规则与执行机制对照表）、`no-prose`（削减 agent 面向的 Markdown 冗余）、`show-me-your-work`（生成可提交的决策日志）、`automate-me`、`make-bot-ui`、`setup-pstack`、`figure-it-out`（无现成 playbook 时设计一个可审计的新 playbook）

## 24 条 principle

每条 principle 是一个短 skill，只表达一条规则，由 `poteto-mode` 在任务开始时读取索引。它们按核心、架构、验证、委派、元能力分组，代表性条目包括：

- **core**：`laziness-protocol`（偏向删除与最小改动）、`foundational-thinking`（先定核心数据结构）、`attack-the-premise`（两次修复失败后先检验前提）、`build-the-lever`（用脚本或生成器代替手工重复劳动，产物可被评审者重跑）、`experience-first`
- **architecture**：`model-the-domain`、`boundary-discipline`（守卫集中在系统边界，内部信任类型）、`type-system-discipline`（让非法状态不可表示）、`make-operations-idempotent`、`migrate-callers-then-delete-legacy-apis`（不保留兼容层）
- **verification**：`prove-it-works`（用真实产物验证，而非自述或「能编译」）、`fix-root-causes`、`sequence-verifiable-units`（小单元逐个验证，commit / PR 可被顺序证明）、`test-behavior-not-implementation`、`explain-the-number`（报告任何数字前先排除测量对象错误）
- **delegation**：`guard-the-context-window`（大量内容交给子 Agent，主线程只保留摘要）、`never-block-on-the-human`（先执行后汇报，只有不可逆操作才确认）
- **meta**：`encode-lessons-in-structure`（用 lint、类型、运行时检查或脚本代替更多文字规则）

## 子 Agent

- **`poteto-agent`**：由 `poteto-mode` 派生的子任务使用的包装类型；它会先完整读取 `poteto-mode` 及其内联的 principle 索引，直接用 `generalPurpose` 会跳过这一步并导致偏移
- **Comment Sicko**（`comment-sicko`）：只读注释审查员，通常通过 `/no-comments` 调用

## 自动化（benny）

仓库中还有一个休眠的 benny 自动化包：从 Slack 的问题反馈中分诊，复现并用真实 UI 证据修复已确认的 bug。它依赖 Cursor automations，仅适用于 Cursor；安装时将其复制到目标仓库的 `.cursor/automations/benny/`。

## 设计取舍与局限

- **不提供规划 skill**：依赖 Cursor 的 plan mode，pstack 本身不鼓励先写计划
- **依赖 Cursor 专属功能的部分**：bugbot、automations 在 Claude Code 中会被跳过
- **部分 skill 未随仓库发布**：`/deslop` 与 `control-cli`、`control-ui` 位于 `cursor-team-kit` 插件中，若需完整能力需一并安装
- **模型与行为绑定较紧**：默认分工和评审面板随版本变化，旧版本生成的规则会一直保留旧默认值，直到重新运行 `/setup-pstack`
- **文化层面的态度**：作者明确表示「`poteto-mode` 是我的风格，你不一定需要」，推荐 fork 后用 `/automate-me` 生成自己的版本

## 相关链接

- [[agent-skills]] — pstack 所采用的 Agent Skill 规范：目录结构、渐进加载与触发机制
- [[addy-osmani-agent-skills]] — 同类的生产级工程 skill 包，覆盖 Define→Ship 全流程，同样强调反合理化与评估闭环
- [[matt-pocock-skills]] — 同样主张对齐与 TDD 的可组合 skill 集，关注 grilling 与 CONTEXT.md
- [[ponytail]] — 同样反对冗余代码的规则集，以「最小可用代码」为核心，与 `laziness-protocol` 理念相近
- [[impeccable]] — 将设计 skill 编入 AI 编码助手的 skill 包，结构上与 pstack 的 playbook 路由类似
- [[trellis]] — 团队级 AI 编码脚手架与仓库内 wiki，与 pstack 的 `correct` / `encode-lessons-in-structure` 理念有交集
- [[demystifying-agent-evals]] — pstack 的 `eval` playbook 与 `prove-it-works` 原则背后的评估方法论
- [[effective-harnesses-long-running-agents]] — 跨多个 context window 的长任务 harness，对应 pstack 的 autonomous run / autopilot 类 playbook
