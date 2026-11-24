---
tags: [ui-sdk, vercel-labs, headless-ui, agent-ui, accessibility, webmcp, behaviors, react, vue, svelte, solid, web-components, typescript]
created: 2026-11-24
source: "https://github.com/vercel-labs/ui（原始剪藏：raw/2026-11-24-vercel-labs-ui-sdk.md）"
---

# UI SDK（`vercel-labs/ui`）

Vercel Labs 开源的**行为库**：把键盘导航、焦点、选择、关闭、弹层、拖放及其 ARIA 做成 `@ui-sdk/core` 里可组合的小函数，用 React / Vue / Svelte / Solid / Web Components 五个适配器渲染成无样式组件；同时给页面装一座「agent 桥」（`snapshot` / `act` / `query`），让 Agent 直接读组件状态、调组件动作，而不是靠截图或无障碍树去点。

> 官方定位：A library of behaviors for agents to build and drive the next generation of user interfaces · 站点 [ui-sdk.dev](https://ui-sdk.dev) · Apache-2.0 · TypeScript · 仓库 2026-10-26 创建，剪藏时约 6.9k stars / 241 forks / 148 open issues · **Beta**

## 核心概念

- **Behavior（行为）**：积木。每个只做一件事，如 `createRovingFocus`（方向键移动焦点）、`createPopup`、`createFocusRecovery`、`spatialMove`、`fuzzyScore`、`announce`
- **Primitive（原语）**：用 `definePrimitive` 把一个组件的 options、state、behaviors、parts 放进**一份无样式**定义；状态以 data 属性和 CSS 变量暴露
- **Adapter（适配器）**：`createParts(primitive, tags)` 在五个框架里渲染同一个 primitive，**part 名字与契约处处一致**；换元素用 `render`，**任何框架都没有 `as` 属性**
- **Checking（校验）**：`@ui-sdk/core/testing` 按 WAI-ARIA 模式检查结果，含 RTL 与服务端渲染
- **Agent bridge**：`@ui-sdk/core/agent`（各框架 `…/agent`）的 `createAgent` → `snapshot` / `act` / `query`，另可经 WebMCP 交给浏览器内置 Agent
- **不是组件库，是组件库下面那一层**：官方立场是 menus/dialogs/tabs 已有人做，而看板、可拖拽时间线、为单一任务定制的选择器没人发，Agent 现在能生成这类界面，却每次都从零重造焦点/方向键/读屏支持且「差一点点」——所以给它们**测过的行为**和**检查手段**

## 详细内容

### 安装与最小例子

```bash
npm install @ui-sdk/react @ui-sdk/core        # 其它框架换成 vue / svelte / solid / web
npx skills@latest add vercel-labs/ui --skill ui-sdk   # 给 Agent 装 ui-sdk skill
```

README 的 `search-field`：一份 primitive，五个框架同形渲染。

```ts
import { createFocusRecovery, definePrimitive } from "@ui-sdk/core"

const searchField = definePrimitive({
  name: "search-field",
  state: () => ({ value: "" }),
  api: (context) => ({
    set: (value: string) => context.store.set({ value }),
    recovery: createFocusRecovery({ fallback: () => context.element("input") }),
  }),
  slots: (slot) => ({
    input: slot({
      attrs: (state) => ({ value: state.value }),
      on: { input: (event, { api }) => api.set((event.target as HTMLInputElement).value) },
    }),
    clear: slot({
      present: (state) => state.value !== "",   // 为空时 Clear 不存在
      attrs: () => ({ type: "button" }),
      press: ({ api }) => api.set(""),
      bind: (el, part) => part.api.recovery.bind(el, part), // 按钮消失时焦点回退到 input
    }),
  }),
})
```

- React：`createParts(searchField, { input: "input", clear: "button" })` → `parts.Root / .Input / .Clear`（Vue / Svelte / Solid 同形）
- Web Components：`createParts(searchField, { root: "search-field", input: { tag: "search-field-input", target: wrappedChild("input") }, clear: { tag, target: wrappedButton } })`，再在 HTML 里写自定义元素

### 仓库结构与分层（`contributing/architecture.md`）

| 层 | 路径 | 职责 |
|----|------|------|
| Kernel | `packages/core/src/foundation/kernel/` | `definePrimitive`、store、生命周期、parts/binding、controllers、changes/reasons、输入来源；**不 import core 其它部分** |
| Platform | `foundation/platform/` | 页面共性：`platform`、`layers`（关闭栈）、`position`（自研定位）、announcer |
| Jobs | `foundation/<job>/`：`focus` `selection` `drag-and-drop` `direct-manipulation` `lists` `motion` `popups` `canvas` `date` `text` `forms` `disclosure` `gauge` `shortcuts` … | 一个文件夹一类工作，与文档 Behaviors 页同名 |
| Component behavior | `packages/core/src/components/<name>/` | 一个组件的状态、转换、键盘、焦点（目录里 50+ 个组件，如 menu / select / combobox / dialog / drawer / calendar / tree / carousel / toast / waterfall） |
| Page | `src/page/`：`agent` `observe` `history` `overlays` `shortcuts` | 跨整页的能力 |
| Adapters / Parts | `packages/{react,vue,svelte,solid,web}` | 适配器泛型、不 import 具体组件；Parts 只做 prop 映射与渲染 |

- **只向下 import**：kernel → platform → jobs → components → page；`pnpm lint` 的 `import-layers` 校验
- **共享引擎**：一个 listbox 引擎撑起 Select / Combobox / Autocomplete / Command / Trigger Menu；一个 `createRovingFocus` 撑起 Tabs / Radio / Toggle Group / Toolbar / Menubar / Carousel 指示器——**官方组件与 Agent 自己造的组件用同一套积木**
- **原则**：零运行时依赖；SSR 与 hydration 前可用；RTL 无需 Provider；弹层无需 portal；小而可预测的 API，**一个形状走遍所有组件与框架**，让模型用很少 token 就写对

### `definePrimitive` 速览

- `name`：`data-slot` 变成 `"<name>-<slot>"`；`options` 声明每个选项的 kind（`string/number/boolean/list/value/callback/action/id/key`），渲染器据此区分 option 与元素 props
- `state` / `live`（高频变化、只写 DOM 不重渲染）/ `sync`（受控选项）/ `api`（`createChange` 触发 `on<Key>Change`，带 `reason`、`event`、`source`、`cancel`）
- `slots`：`attrs`（纯函数、SSR 安全）、`press`、`on`、`present`、`role`、`focus: "roving"`、`bind(el, part)`（元素入页后做焦点/定位/观察，返回清理）
- `agent: { actions: [...] }`：声明哪些 api 方法可被 Agent 调用；不写则**名字像变更的方法**（`setValue`、`toggle`）自动成为 action，`keydown` 等事件处理保持内部
- 状态属性用 `openAttrs` / `checkedAttrs`，**不用 `data-state`**；属性只有字符串，布尔用 `""`
- 作者自己写的 `id` 优先，核心会把 `aria-controls` / `aria-labelledby` / `for` 等引用重指向它

### 各框架渲染约定

| 框架 | 要点 |
|------|------|
| React | `render` 可传元素（props 合并）或 `(props, state) => element`；`className/style/children` 接受状态函数；**每个组件从子路径导入**（`@ui-sdk/react/dialog`），无 root entry；模块带 `"use client"`，`renderElement` 保持服务端组件可调 |
| Vue | `render` slot 收 `{ props, state }`；回调变成 emit，`v-model:<x>` 直接可用；`@ui-sdk/vue/nuxt` 是 Nuxt 模块（Nuxt 4+） |
| Solid 2 | 像 React over signals；hydration 期间从 `hydrate()` 之后的微任务起绑定 |
| Svelte 5 | `render` snippet 收 `{ props, state }`；可绑定 prop 是 `$bindable` |
| Web Components | 每个 part 一个自定义元素（前缀固定 `ui-`）；表单控件是 form-associated custom elements（`ElementInternals`，无隐藏 input）；事件小写、composed 但不冒泡；规则在 `@layer ui-sdk`；页面无构建时可直接 `https://ui-sdk.dev/web.js` + `web.css` 两个标签引入 |

表单控件在 React/Vue/Solid/Svelte 里渲染一个视觉隐藏的原生 input 且在服务端 HTML 中，因此**hydration 前表单即可提交**。

### 弹层层（Popups）

所有 overlay 必须走 `popups/popup.ts`，**不得复制 presence / 关闭 / 焦点返回 / modal 代码**：

- `createPopup({ preset })`：预设 `menu` / `select` / `combobox` / `popover` / `dialog` / `tooltip` / `hoverCard`，定义 Tab 模式、blur、外部点击时机、shield、焦点落点等
- `createOpenSteps(...)`：统一 presence 与**焦点返回链**——`finalFocus` → trigger → 打开前聚焦元素 → 父弹层 trigger → trigger 原位置最近的幸存元素，逐个尝试聚焦
- Top layer 用 `popover="manual"`（在 `bind` 里设，保证服务端渲染的开态在 hydration 前可见）；modal 三件套 `{ consumeOutsidePress, trapFocus, inertAndLock }`；Tab 模式 `close / flow / trap / native`
- 自研定位 `position(...)`：翻转、沿锚点位移、逻辑 `start/end`（RTL 对调），写 `data-side`、`--available-height`、`--anchor-width` 等变量
- `dismissible` / `onDismissAttempt`；Tooltip 与 Hover Card 不可拒绝关闭（WCAG 1.4.13）；小触屏上 `presentation: "auto"` 切换为从 Drawer 引擎来的 sheet

### Agent 桥：`createAgent` / `snapshot` / `act` / `query`

```ts
import { createAgent } from "@ui-sdk/react/agent"
const agent = createAgent()

agent.snapshot()
// [{ ref: "c1", component: "input", label: "Project name", value: "Apollo", actions: ["setValue","clear"] }]

await agent.act({ steps: [{ ref: "Project name", action: "setValue", args: ["Atlas"] }] })
```

- **标签匹配**：按整词、忽略大小写与重音；有歧义返回错误并列出候选，用 `ref` 精确指定
- **`act`**：多步按序执行，失败则 `ok: false` 且**之前步骤保持已应用**；变更走组件 API 与 change 回调，`details.source === "agent"`，**可 `details.cancel()`**——取消后 `act` 仍可能 `ok: true` 但该步无变化，要看 `changes` / `values`
- **`query`**：`within` 列出 Select / Combobox 的候选（最多 50 条，`more` 给溢出数量），`text` 做模糊找组件；**从不主动打开**，列表只在打开时才渲染的话 `items` 为空并带 `note`
- `snapshot` 超过 100 个组件会截断并提示余量；离页组件（如关闭 tab 里的字段）标 `offPage: true`
- `agentTools` 提供三个工具的名称/描述/JSON Schema，接到自己的模型 SDK；模型在服务端时用 **run-on-your-server** 把调用转回页面执行

**权限与隐私（文档 `permissions`）**

| 机制 | 作用 |
|------|------|
| `allow` 回调 | 选择哪些 action 可跑；返回 `false` 即拒；可返回 `Promise<boolean>` 接自家确认 UI，默认 5 分钟超时（`timeout` 可调，并 abort `signal`）；在步骤改任何东西**之前**运行 |
| `data-agent-confirm="…"` | 标在按钮/表单/dialog 内容上，说明「这会扣 $20」；快照里带 `confirm`，无 `allow` 时直接失败并提示让人自己按；**`allow` 若不读 `step.confirm` 就等于替人答了 yes** |
| `data-agent-hidden` | 区域内组件**不出现**在 `snapshot` / `query`，点名操作会被告知找人 |
| `data-agent-secret` | 组件出现但值显示 `"[redacted]"`，Agent 仍可输入；密码/卡号/一次性码字段默认视为 secret |
| 其它 | 被 CSS / `hidden` / 关闭的 `<details>` / `aria-hidden` 隐藏的不给；`inert` 区域（如 modal 背后）列为 disabled |
| `onValueChange` | 与人共用的校验点；注意 `setValue` 这类 action 直接调 API，**写在键盘/指针处理器里的检查不会跑** |

**WebMCP**：`registerTools(agent, { allow })` 通过浏览器的 `document.modelContext.registerTool` 暴露三工具；`allow` 必填（因为浏览器侧 Agent 不是你写的），在 bridge 的 permissions 之后再过一道；不支持该 API 的浏览器里**什么也不做**。注解：`snapshot` / `query` 带 `readOnlyHint`，三者都带 `untrustedContentHint`（返回里含用户输入的文本），`act` 带 `consequentialHint`（可能点到不可撤销的按钮）。另有 Observe（把人的改动同步给 Agent）与 History/Undo（记录、撤销、预览建议）两页。

### Benchmark：Agent 用一个屏要花多少功夫

同一个「项目设置」屏：3 个 tab、24 个带菜单的成员行、确认 dialog、开关 accordion；任务是改名为 Atlas、可见性改 Internal、Priya Shah 设管理员、删除 Tom Becker 并确认、Email 里开 Deploy failures 关 Weekly digest（Slack 不动）、保存。正确 = 页面恰好保存一次且改动一致。

三次运行取中位数，Sonnet 经 Claude Code，2026-11-15，全部正确：

| 框架 | 库 + 工具 | 调用 | 读文本 | 耗时 | token | 成本 |
|------|-----------|------|--------|------|-------|------|
| React | Base UI + 浏览器工具 | 17 | 41.0k | 53 s | 291.7k | $0.139 |
| React | Ark UI + 浏览器工具 | 19 | 39.8k | 65 s | 330.9k | $0.144 |
| React | ui-sdk + 浏览器工具 | 17 | 41.3k | 56 s | 294.1k | $0.140 |
| React | **ui-sdk + Agent 工具** | **7** | **7.0k** | **31 s** | **69.5k** | **$0.044** |
| Vue | Reka UI + 浏览器工具 / ui-sdk + 浏览器 / ui-sdk + Agent | 16 / 17 / 9 | 34.0k / 41.3k / 7.4k | 56 / 59 / 34 s | 226.5k / 294.3k / 90.2k | $0.113 / $0.140 / $0.051 |
| Svelte | Bits UI + 浏览器工具 / ui-sdk + 浏览器 / ui-sdk + Agent | 17 / 17 / 8 | 36.2k / 41.3k / 10.8k | 56 / 57 / 30 s | 259.1k / 294.3k / 92.8k | $0.123 / $0.141 / $0.056 |

- 官方对比（相对同行最佳）：React 调用 −59%、token −76%、时间 −41%、成本 −68%；Vue −44% / −60% / −39% / −55%；Svelte −53% / −64% / −45% / −54%
- **关键读法**：用浏览器工具时 ui-sdk 与别家几乎一样（17 次 / ~294k）；**差距来自「工具」而非「库」**——accessibility tree + 点击 vs 语义化的 `snapshot/act/query`
- 可复现：`pnpm --filter agent-benchmark bench [--framework vue|svelte] [--runs 3] [--model sonnet] [--headless]`；浏览器工具仿 Playwright MCP（带 ref 的无障碍树快照，动作返回新快照）；每个库的屏各一个文件，鼓励 PR 改写得更好

### 随包 skill：`ui-sdk`

由 `skills.sh.json` 指向 `./packages/core/skills`，`npx skills add vercel-labs/ui` 安装；触发条件是「项目里装了 `@ui-sdk/*` 或用户提到 ui-sdk」。

- **先读文档**：已安装版本的文档以 Markdown 随包发布——`node_modules/@ui-sdk/<framework>/docs/llms.txt` 为索引，只读任务需要的页；**不读 `dist/*.js`**，文档与 `.d.ts` 就是 API，不清楚就写小测试验证
- **四条路径**：① 用现成组件搭界面（`references/build-interface.md`）② 造库里没有的组件/行为（`create-component.md`，例：stepper、splitter、transfer list、emoji picker）③ 让它 agent-ready（`agent-ready.md`）④ 测试（`testing.md`）。还有 `styles.md`、`patterns.md`、`web-components.md`
- **通用规则**：从各组件 entry 导入；一个形状；`defaultValue` 或受控 `value` + `onValueChange(value, details)`；**每个控件都要有名字**（对读屏用户与 Agent 都是定位依据）；样式靠 `data-slot` + 状态属性 + 组件列出的 CSS 变量，不用内联样式或生成的 id；全局样式顶部写 `@layer ui-sdk;`；对比度 4.5:1 / 控件边与焦点环 3:1；列表按 value/id 做 key；**别手写库里已有的组件**——`div role="listbox|menu|dialog|tablist|separator|switch|slider|radiogroup|toolbar|tree"` 出现在装了 ui-sdk 的项目里几乎一定是 bug
- **收尾四步**：类型检查（`tsc -b` / `svelte-check` / `vue-tsc`）→ 写并跑测试（每个界面至少有 agent 测试）→ 读 diff 里每条注释并删到只剩「浏览器 quirk / APG 规则 / 权衡」 → 汇报每条命令与退出码、未能检查的项、文档或类型的错漏。若测试发现的是任务范围外的 bug：标 `test.fails` + 一行原因并上报，保持套件为绿

### 仓库自身的 Agent 工作流（`AGENTS.md` / `contributing/`）

- **AGENTS.md 先读两件**：`contributing/README.md` 与 `tests/README.md`；规则：零运行时依赖、一个形状、**改公共 API 命名/形状、加组件、加依赖、改原则前先讨论**、conventional commit 小写主题、代码无返回类型标注、命名导出写文件末尾、**注释极少**（≤3 行、句号结尾，绝不描述代码做什么）、示例无注释
- **`.agents/skills/` 四个内部 skill**（标记 `internal`，`npx skills add` 不会列出）：`ui-sdk-write-code`、`ui-sdk-write-docs`、**`ui-sdk-unslop`**（提交前对 diff 去「AI 味」）、`ui-sdk-expert-review`
- **框架专家**：`.agents/experts/<react|vue|svelte|solid|web>/` 各含 `expert.md`（身份）、`knowledge.md`（所知）、`decisions.md`（已定决策）；Claude Code 还把它们加载为命名 subagent（`.claude/agents/<framework>-expert.md`）；合并改动前跑 `ui-sdk-expert-review`，`node scripts/expert-scope.mjs` 看改动触达哪些专家
- **门禁**：`pnpm lint`、`pnpm format`、`pnpm typecheck`、受影响包的单测、`pnpm --filter examples build`、`pnpm check:packages --build`、`pnpm test:pr`（涉及指针/滚动/焦点/文本输入/手势/表单关联元素加 `--engines`）；共享代码合并后 `pnpm test:sweep`。并行会话各用独立 git worktree 与端口，经 `scripts/test-slot.sh` 跑测试，**看退出码而非 grep 输出**
- **现状**：`components/` 里每个组件都已在五个框架里交付，各有 specs、kitchen sink、文档与示例；**先把已有的做完，再加新组件**。外部 PR 创建权限目前为 collaborators-only

## 风险与局限

- **Beta**：受 Vercel beta 条款约束，框架、API、文档与行为在 GA 前可能变化；仓库 2026-10 底才创建，`contributing` 里仍写「完成已有组件优先于新组件」
- **桥只认 ui-sdk 组件**：别家库的组件不会进 `snapshot`；用 Agent 桥的收益**要求页面本身用 ui-sdk 组件（或自己的 `definePrimitive`）搭**，不是对任意现有应用的外挂
- **Benchmark 是厂商自跑、单任务、单模型**（Sonnet via Claude Code）；「Delta」对比的是「ui-sdk+桥 vs 同行最佳+浏览器工具」，而 ui-sdk+浏览器工具与同行持平——它证明的是「语义工具比无障碍树省」，不是「ui-sdk 组件更好」
- **可见性/权限的边界**：`allow` 只管 action，找组件或候选时**可能先打开**某节/弹层再校验，要拦需用 `onOpenChange`；取消变更会出现 `ok: true` 却无变化；`snapshot` 100 / `query` 50 条上限；虚拟列表或按输入过滤的列表只暴露已渲染项（对 `data-agent-confirm` 同理，标在 trigger 或外层更稳）
- **WebMCP 依赖浏览器支持** `document.modelContext.registerTool`，不支持时静默无效
- **SSR 局限**：Solid 与 Svelte 在渲染前读不到组合的子节点，所以组合式 Select 在服务端 HTML 里先显示 value key，挂载后才变
- **Agent 生成的组件仍需自己验证**：`testing` 套件检查键盘/焦点/ARIA/RTL/SSR，但**颜色对比度 jsdom 看不见**，需真实浏览器

## 相关链接

- [[agent-browser]] — 同属 Vercel Labs：浏览器侧「无障碍树 + `@eN` ref + 点击」的 Agent 工具；UI SDK 的 benchmark 正是拿这类浏览器工具作对照，主张**页面自带语义工具**能少读约 80% 文本（41k → 7k）
- [[agent-skills]] — `ui-sdk` skill 的结构（渐进式披露、`references/` 分路径、触发描述）属于同一范式；与 `npx skills add` 分发方式一致
- [[effective-context-engineering]] — 「找最小高信号 token 集」的工程化例子：`snapshot/act/query` 的限额（100 / 50）与 `more` / `note` 反馈
- [[demystifying-agent-evals]] — benchmark 的方法论对照：同任务、同 prompt、三次中位、correct = 可验证终态
- [[vercel-ai-gateway]] — 同属 Vercel AI 栈；`agentTools` 接到的模型调用可经 Gateway 统一入口
- [[impeccable]] / [[design-agent]] — 设计/视觉层 Skill 与 Agent；UI SDK 管**行为与可访问性**层，两者互补
- [[e2e-testing-framework]] — 自然语言 E2E；UI SDK 的 `testing` 套件与 agent 测试给组件级的可编程检查
- [[ilha]] — 同样强调「小到可塞进 AI 上下文」的 Web UI 库，可对照其岛屿架构与 signal 响应式
- [[matt-pocock-skills]] / [[addy-osmani-agent-skills]] — 仓库内 `ui-sdk-unslop` 与「注释极少」规则，可与这类工程 skill 的反合理化/去冗余思路对照

## 参考

- 仓库：[github.com/vercel-labs/ui](https://github.com/vercel-labs/ui) · 文档：[ui-sdk.dev/docs](https://ui-sdk.dev/docs) · Agent 文档：[ui-sdk.dev/docs/agents](https://ui-sdk.dev/docs/agents)
- Benchmark：仓库 `benchmarks/agent`
- 原始剪藏：`raw/2026-11-24-vercel-labs-ui-sdk.md`（含 README、AGENTS.md、随包 `ui-sdk` SKILL.md、agents 文档、benchmark、core 简介与 `architecture.md` 原文）
