---
url: "https://github.com/vercel-labs/ui"
clipped: 2026-11-24
title: "vercel-labs/ui — UI SDK: A library of behaviors for agents to build the next generation of user interfaces"
---

# vercel-labs/ui（UI SDK）

A library of behaviors for agents to build the next generation of user interfaces.

## 仓库元数据（GitHub API，剪藏时）

- 仓库：https://github.com/vercel-labs/ui · 主页：https://ui-sdk.dev · 文档：https://ui-sdk.dev/docs
- Stars 6869 · Forks 241 · Open issues 148 · Watchers 8
- 语言：TypeScript · 许可：Apache-2.0 · 默认分支：main
- 创建：2026-10-26 · 最近 push：2026-11-24
- Topics：accessibility, agent, agents, ai, aria, behaviors, component, component-library, headless, mcp, react, solid, svelte, vue, web-components, webmcp
- 仓库顶层：`.agents` `.claude` `apps/{docs,playground}` `packages/{core,react,vue,svelte,solid,web}` `benchmarks/agent` `examples` `contributing` `tests` `scripts` `skills.sh.json`
- 备注：WebFetch 对仓库页只返回简介；下列各节均为从 raw.githubusercontent.com 下载的源文件原文（main 分支，2026-11-24）。

---

## 源文件：README.md（仓库首页）

> 来源：https://raw.githubusercontent.com/vercel-labs/ui/main/README.md

# UI SDK

A library of behaviors for agents to build and drive the next generation of user interfaces.

Keyboard navigation, focus, selection, dismissal, popups, drag and drop and the ARIA they need live in `@ui-sdk/core`, with adapters for React, Vue, Svelte, Solid and Web Components.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/behaviors-dark.svg">
  <img alt="An environment selector split into three behaviors: createPopup, createSelection and createTypeahead." src="./assets/behaviors-light.svg">
</picture>

**[Read the docs](https://ui-sdk.dev/docs)**

## Install

UI SDK is in beta. Install core and the adapter for your framework:

```bash
npm install @ui-sdk/react @ui-sdk/core
```

For other frameworks, swap `@ui-sdk/react` for `@ui-sdk/vue`, `@ui-sdk/svelte`, `@ui-sdk/solid` or `@ui-sdk/web`.

Then give your agent the UI SDK skill:

```bash
npx skills@latest add vercel-labs/ui --skill ui-sdk
```

## Example

Every component in UI SDK is built from behaviors. You start by creating the primitive with behaviors.

Don't worry, you don't need to learn how to write this. Your agents will. And we made them really good at it.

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
      on: {
        input: (event, { api }) =>
          api.set((event.target as HTMLInputElement).value),
      },
    }),
    clear: slot({
      present: (state) => state.value !== "",
      attrs: () => ({ type: "button" }),
      press: ({ api }) => api.set(""),
      bind: (el, part) => part.api.recovery.bind(el, part),
    }),
  }),
})

export { searchField }
```

Then render it in your framework with `createParts`. The parts are the same in all five.

### React

```tsx
import { createParts } from "@ui-sdk/react/primitive"
import { searchField } from "./search-field"

const parts = createParts(searchField, { input: "input", clear: "button" })

const SearchField = parts.Root
const SearchFieldInput = parts.Input
const SearchFieldClear = parts.Clear

function Search() {
  return (
    <SearchField>
      <SearchFieldInput placeholder="Search" />
      <SearchFieldClear>Clear</SearchFieldClear>
    </SearchField>
  )
}

export { Search }
```

### Vue

```vue
<script setup lang="ts">
import { createParts } from "@ui-sdk/vue/primitive"
import { searchField } from "./search-field"

const parts = createParts(searchField, { input: "input", clear: "button" })

const SearchField = parts.Root
const SearchFieldInput = parts.Input
const SearchFieldClear = parts.Clear
</script>

<template>
  <SearchField>
    <SearchFieldInput placeholder="Search" />
    <SearchFieldClear>Clear</SearchFieldClear>
  </SearchField>
</template>
```

### Svelte

```svelte
<script lang="ts">
  import { createParts } from "@ui-sdk/svelte/primitive"
  import { searchField } from "./search-field"

  const parts = createParts(searchField, { input: "input", clear: "button" })

  const SearchField = parts.Root
  const SearchFieldInput = parts.Input
  const SearchFieldClear = parts.Clear
</script>

<SearchField>
  <SearchFieldInput placeholder="Search" />
  <SearchFieldClear>Clear</SearchFieldClear>
</SearchField>
```

### Solid

```tsx
import { createParts } from "@ui-sdk/solid/primitive"
import { searchField } from "./search-field"

const parts = createParts(searchField, { input: "input", clear: "button" })

const SearchField = parts.Root
const SearchFieldInput = parts.Input
const SearchFieldClear = parts.Clear

function Search() {
  return (
    <SearchField>
      <SearchFieldInput placeholder="Search" />
      <SearchFieldClear>Clear</SearchFieldClear>
    </SearchField>
  )
}

export { Search }
```

### Web Components

Register a custom element for each part:

```ts
import { createParts, wrappedButton, wrappedChild } from "@ui-sdk/web"
import { searchField } from "./search-field"

createParts(searchField, {
  root: "search-field",
  input: { tag: "search-field-input", target: wrappedChild("input") },
  clear: { tag: "search-field-clear", target: wrappedButton },
})
```

Then use them in your HTML:

```html
<search-field>
  <search-field-input><input placeholder="Search" /></search-field-input>
  <search-field-clear><button>Clear</button></search-field-clear>
</search-field>
```

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) to get the repo
running locally and land a change, and use
[issues](https://github.com/vercel-labs/ui/issues) to report bugs. By
participating, you agree to our [Code of Conduct](CODE_OF_CONDUCT.md).

## Security

Please do not open public issues for security vulnerabilities. Instead, follow
[SECURITY.md](SECURITY.md) and report responsibly to
[responsible.disclosure@vercel.com](mailto:responsible.disclosure@vercel.com).

## Beta terms

UI SDK is currently in beta and subject to the [Vercel beta terms](https://vercel.com/docs/release-phases/public-beta-agreement);
the framework, APIs, documentation, and behavior may change before general availability.

---

## 源文件：AGENTS.md

> 来源：https://raw.githubusercontent.com/vercel-labs/ui/main/AGENTS.md

# ui-sdk

ui-sdk is a TypeScript library of UI behaviors for building interfaces. It isn't a component library. It's the layer underneath one: keyboard navigation, focus, selection, dismissal, popups, drag and drop and the ARIA they need, as small functions you combine in `@ui-sdk/core`.

## How it fits together

- **Behaviors** are the building blocks. Each is one thing an interface does, like moving focus with the arrow keys (`createRovingFocus`).
- **Primitives** put one component's options, state, behaviors and parts together in a single definition (`definePrimitive`), with no styles.
- **Adapters** render a primitive in React, Vue, Svelte, Solid and web components, with the same names everywhere (`createParts`). You write the markup and styles. State shows up as data attributes and CSS variables.
- **Checking.** `@ui-sdk/core/testing` checks the result against its WAI-ARIA pattern, in right to left and on the server.
- **Agents** can operate a finished interface through `@ui-sdk/core/agent` (`snapshot`, `act`).

## Why we're building it

Component libraries cover familiar patterns like menus, dialogs and tabs. Real products also need things nobody ships: a kanban board, a timeline you can scrub, a picker made for one task. Agents can now generate those interfaces, but each time they rebuild focus, arrow keys and screen reader support from scratch, and they get it subtly wrong. ui-sdk gives people and their agents tested behaviors to build any component on, and a way to check the result.

## Principles

- No runtime dependencies.
- Works with SSR and before hydration. Right to left works without a provider. Popups work without portals.
- Small, predictable APIs with one shape across components and frameworks, so a model writes them correctly in few tokens.

## Read first

1. [contributing/README.md](contributing/README.md): the repo, where things stand and how we work, with links to the architecture, the API guide, the code standard, the pitfalls and the docs site.
2. [tests/README.md](tests/README.md): every kind of test and the exact command.

## Rules

- **Zero runtime dependencies** in shipped packages. Behavior lives in core; adapters stay generic.
- **One shape everywhere.** Every component follows the same composable shape, with the same contract in every framework. A part changes its element through `render`, never an `as` prop.
- **Discuss first** before changing a public API's name or shape, adding a component or a dependency, or changing a principle.
- **Commits** are conventional, with a lowercase subject.
- **Code** follows [contributing/code.md](contributing/code.md): no return type annotations, inline types, named exports listed at the end of each file. `pnpm lint` and `pnpm format` check what they can; `pnpm format:write` fixes formatting.
- **Comments are rare.** Write none unless a reader would get the code wrong without it: a browser bug, an APG rule, a trade-off. Three lines at most, ending in a period. Never say what the code does, what a value is or how the pieces connect. `pnpm lint` checks the length.
- **Finish with unslop.** Write code with [ui-sdk-write-code](.agents/skills/ui-sdk-write-code/SKILL.md), and run [ui-sdk-unslop](.agents/skills/ui-sdk-unslop/SKILL.md) on your diff before you commit.
- **Examples** have no comments, and follow [contributing/examples.md](contributing/examples.md).
- **Docs.** When writing or reviewing website docs, use [ui-sdk-write-docs](.agents/skills/ui-sdk-write-docs/SKILL.md). [Writing Website Docs](contributing/docs-writing.md) records the current style; [the docs-site guide](contributing/docs-site.md) covers the implementation.
- **Tests.** Every server command sets its own port. Run tests through `scripts/test-slot.sh`. Check exit codes, not grep output. Run the specs for what you touched (`pnpm test:pr`), and rerun only what failed.

## Skills

- `.agents/skills/` holds the skills for working on ui-sdk: `ui-sdk-write-code`, `ui-sdk-write-docs`, `ui-sdk-unslop` and `ui-sdk-expert-review`. [Its README](.agents/skills/README.md) says when to use each. Plain Markdown, usable from any harness: read `SKILL.md` and follow it.
- `packages/core/skills/ui-sdk` ships inside `@ui-sdk/core` to people building their own components on it. `skills.sh.json` points `npx skills add vercel-labs/ui` at that folder. The skills in `.agents/skills/` are marked `internal`, so it doesn't offer them.

## Framework experts

One expert per framework in `.agents/experts/<framework>/` (react, vue, svelte, solid, web): who it is in `expert.md`, what it knows in `knowledge.md` and what's already decided in `decisions.md`. Claude Code also loads each one as a named subagent from `.claude/agents/<framework>-expert.md`. Ask one any question about its framework, or ask it to review code. Before merging a change to an adapter, core, the specs, examples or framework docs, run `ui-sdk-expert-review` on it; `node scripts/expert-scope.mjs` shows which experts it reaches.

---

## 源文件：packages/core/skills/ui-sdk/SKILL.md（随 @ui-sdk/core 发布、`npx skills add vercel-labs/ui` 安装的 skill）

> 来源：https://raw.githubusercontent.com/vercel-labs/ui/main/packages/core/skills/ui-sdk/SKILL.md

> name: ui-sdk
> description: Builds interfaces with ui-sdk in React, Vue, Svelte, Solid or web components. Covers choosing and composing its components, building a component or behavior it doesn't ship from @ui-sdk/core (like a stepper, splitter, transfer list or emoji picker), making the interface usable by agents through createAgent, agent tools and WebMCP, and testing keyboard, focus, ARIA, server rendering and right to left, including writing tests for an existing component. Use whenever a project has @ui-sdk/* installed or the user mentions ui-sdk.


# Build with ui-sdk

ui-sdk is a library of UI behaviors: keyboard navigation, focus, selection, dismissal, popups, drag and drop and the ARIA they need. Its components are built from those behaviors and render no styles of their own, in React, Vue, Svelte, Solid and web components. `@ui-sdk/core/web.css` gives them an optional default look. When a component is missing, you build it from the same behaviors in `@ui-sdk/core`, and it gets the same keyboard, focus, server rendering and right to left support.

## Read first

The docs for the installed version ship in each package, as Markdown:

- `node_modules/@ui-sdk/<framework>/docs/llms.txt` is the index. Read it first. `<framework>` is `react`, `vue`, `svelte`, `solid` or `web`.
- Then read only the pages your task needs, like `docs/components/select.md`. Don't read the whole `docs/` folder; it's large.
- An interface built from our components doesn't need `docs/core.md`. Only path 2 below does, and even then you search it by heading: it's over 300 KB. `docs/rendering.md` sits next to it in the same `docs/` folder.
- Don't read compiled JavaScript in `dist/*.js`, even to debug. The docs and the `.d.ts` types are the API; when they don't answer, write a small test that tries it.

The same docs are online at https://ui-sdk.dev/docs. Prefer the installed copy: it matches the version in the project.

A page with no build step, like an Artifact, installs nothing: it loads `https://ui-sdk.dev/web.js` and `web.css` with two tags. Read https://ui-sdk.dev/web.md instead of `llms.txt`. It's the web components docs in one file, for that page, and [references/web-components.md](references/web-components.md#without-a-bundler) has the rest.

Otherwise, if no `@ui-sdk` package is installed yet, install `@ui-sdk/core` and the framework's package with the project's package manager. In a Nuxt 4 or newer app using `@ui-sdk/vue`, also add `"@ui-sdk/vue"` to `modules` in `nuxt.config.ts`.

## Pick your path

1. **Build an interface from our components**, like a settings page, a form or a command palette: read [references/build-interface.md](references/build-interface.md).
2. **Build a component or behavior ui-sdk doesn't ship**, or extend one of ours: read [references/create-component.md](references/create-component.md).

Most interfaces only need path 1. When one part of it needs a component we don't have, follow path 2 for that part.

Every path ends the same way:

3. **Make it agent-ready**: [references/agent-ready.md](references/agent-ready.md).
4. **Test it**: [references/testing.md](references/testing.md).

## Rules for every path

- **Import from entries.** Each component has its own entry, like `@ui-sdk/react/select`. Import components from there, not from a package root. Never import `@ui-sdk/core/internal/*`.
- **One shape everywhere.** A root and its parts, nested as the component page's Composition shows. Change a part's element with `render`, never an `as` prop.
- **Default or controlled.** `defaultValue` to start, or `value` with `onValueChange(value, details)` to control it (each framework's idiom: `v-model` in Vue, `bind:value` in Svelte, properties and events in web components). `details` has `reason`, `source` and `cancel()`.
- **Name every control.** Use the component's label part (`FieldLabel`, `SelectLabel`, `DialogTitle`), or `aria-label` when there's no visible text. People using screen readers and agents both find controls by name.
- **Style from state.** Target `data-slot` and state attributes like `data-open` or `data-pressed`, and the CSS variables each component lists. Never inline styles for state, and never generated ids. When the app uses `web.css`, read [references/styles.md](references/styles.md) first: it draws icons and sets sizes you can't see in the markup.
- **Declare the ui-sdk layer.** Put `@layer ui-sdk;` at the top of the global stylesheet, above `@import "tailwindcss"` if there is one.
- **Check color.** Text needs 4.5:1 against what's behind it, and control edges, focus rings and state fills 3:1. jsdom can't see color, so check it in a real browser.
- **Key lists by value or id**, never by index.
- **Right to left needs no provider.** Components read the direction from the page.
- **Comments are rare.** Write one only when a reader would get the code wrong without it, like a browser quirk or a trade-off, in one or two lines. Never comment what the code does, what a value is, or which section starts here, and no JSDoc blocks on app code.
- **Don't hand-roll what we ship.** Before you write any `role=` attribute, look for the component in the table in [references/build-interface.md](references/build-interface.md). A `div` with `role="listbox"`, `"menu"`, `"dialog"`, `"tablist"`, `"separator"`, `"switch"`, `"slider"`, `"radiogroup"`, `"toolbar"` or `"tree"` next to an installed ui-sdk package is almost always a bug.

## When you're done

1. **Typecheck.** If the root `tsconfig.json` has `"files": []` and `references`, `npx tsc --noEmit` checks nothing: run `npx tsc -b` or `npx tsc --noEmit -p <app config>`. For Svelte, run `svelte-check`; for Vue, `vue-tsc`.
2. **Write and run tests** (see testing.md). Every task gets tests, and every interface gets at least the agent test from agent-ready.md. If a test finds a bug in code you were asked only to test, mark it `test.fails` (or `it.fails`) with a one-line reason, report the bug, and leave the suite green.
3. **Read every comment in your diff.** Delete it unless it names a browser quirk, an APG rule or a trade-off, and cut what's left to two lines. Turn JSDoc on app code into a plain comment or delete it. Never tell the reader to replace something.
4. **Report** each command you ran with its exit code, anything you couldn't check, and anything the docs or types got wrong or left out.

---

## 源文件：docs / agents / index.mdx（Built for Agents）

> 来源：https://raw.githubusercontent.com/vercel-labs/ui/main/apps/docs/content/docs/agents/index.mdx

> title: Built for Agents
> description: ui-sdk gives agents the building blocks to create components and the tools to use them.


## Agents Build Components

You can ask an agent to build a component for your app, from a toggle button to an emoji picker or a kanban board.

`@ui-sdk/core` gives it **behaviors**: tested building blocks for focus, keyboard navigation, selection, popups, drag and drop, and more. The agent combines them to handle the interactions your component needs.

A **primitive** brings a component's state, actions and parts together. Here's a small one: a mute button.

```ts
import { definePrimitive } from "@ui-sdk/core"

const muteButton = definePrimitive({
  name: "mute-button",
  state: () => ({ muted: false }),
  api: (context) => ({
    toggle: () => context.store.set({ muted: !context.store.get().muted }),
  }),
  slots: (slot) => ({
    root: slot({
      attrs: (state) => ({
        type: "button",
        "aria-pressed": String(state.muted),
      }),
      press: ({ api }) => api.toggle(),
    }),
  }),
})

export { muteButton }
```

Pressing the button changes `muted`, and `aria-pressed` follows it. The same primitive can render in React, Vue, Svelte, Solid and Web Components. [Build a Component](../core/build-a-component) walks through connecting it to your framework and adding styles.

The [component skill](./skills) gives the agent a workflow to follow. Each package includes Markdown docs for the installed version, and the [testing kit](../core/testing) helps it check keyboard behavior, focus and ARIA in the finished component.

## Agents Use Your Components

Connect an agent to a UI built with ui-sdk and it can read component state and call component actions directly. For example, it can rename a project by calling the input's `setValue` action.

Create the bridge before the page renders. Import it from the same package as your components; this example uses React:

```ts
import { createAgent } from "@ui-sdk/react/agent"

const agent = createAgent()
```

Once the page has rendered, `agent.snapshot()` lists its components, their state and their available actions. For a project-name input, it includes:

```json
{
  "ref": "c1",
  "component": "input",
  "label": "Project name",
  "value": "Apollo",
  "actions": ["setValue", "clear"]
}
```

The agent can use that label to change the value:

```ts
await agent.act({
  steps: [{ ref: "Project name", action: "setValue", args: ["Atlas"] }],
})
```

The change goes through the input's API and change callback. Your app can provide an `allow` callback to approve or refuse requested actions. Change callbacks receive `source: "agent"` and can cancel a change too.

You can give these tools to your own agent, or register them with a supported browser through [WebMCP](./connect-an-agent/webmcp).

## Benchmark

We gave an agent one task on a project settings screen: rename the project, change its visibility, update two members and the notification settings, then save. We built the same screen with ui-sdk and with other component libraries, in React, Vue and Svelte.

On the other libraries, the agent used browser tools: it reads the page's accessibility tree, then clicks and types. On ui-sdk, it used the agent bridge.

### React

|            | Base UI + browser tools | Ark UI + browser tools | ui-sdk + agent bridge | Delta       |
| ---------- | ----------------------- | ---------------------- | --------------------- | ----------- |
| Tool calls | 17                      | 19                     | <Won>7</Won>          | 59% fewer   |
| Tokens     | 291.7k                  | 330.9k                 | <Won>69.5k</Won>      | 76% fewer   |
| Time       | 53 s                    | 65 s                   | <Won>31 s</Won>       | 41% faster  |
| Cost       | $0.139                  | $0.144                 | <Won>$0.044</Won>     | 68% cheaper |

### Vue

|            | Reka UI + browser tools | ui-sdk + agent bridge | Delta       |
| ---------- | ----------------------- | --------------------- | ----------- |
| Tool calls | 16                      | <Won>9</Won>          | 44% fewer   |
| Tokens     | 226.5k                  | <Won>90.2k</Won>      | 60% fewer   |
| Time       | 56 s                    | <Won>34 s</Won>       | 39% faster  |
| Cost       | $0.113                  | <Won>$0.051</Won>     | 55% cheaper |

### Svelte

|            | Bits UI + browser tools | ui-sdk + agent bridge | Delta       |
| ---------- | ----------------------- | --------------------- | ----------- |
| Tool calls | 17                      | <Won>8</Won>          | 53% fewer   |
| Tokens     | 259.1k                  | <Won>92.8k</Won>      | 64% fewer   |
| Time       | 56 s                    | <Won>30 s</Won>       | 45% faster  |
| Cost       | $0.123                  | <Won>$0.056</Won>     | 54% cheaper |

These are medians from three runs per column. Every agent used Sonnet through Claude Code with the same task and system prompt, plus instructions for its tools. Every run completed the task. Time runs from the agent's start to its last message. Tokens and cost are what Claude Code reported for the run. Delta compares ui-sdk with the best other result in the row.

We also ran the ui-sdk screen with browser tools. It took about as much as the other libraries, so the difference comes from the tools.

### Run It Yourself

The benchmark is in the repo, in [`benchmarks/agent`](https://github.com/vercel-labs/ui/tree/main/benchmarks/agent). It runs its agents with [Claude Code](https://claude.com/claude-code), so install it and sign in first.

```sh
git clone https://github.com/vercel-labs/ui
cd ui
pnpm install
pnpm exec playwright install chromium
pnpm --filter agent-benchmark bench
```

This opens every version of the React screen in its own browser window and starts one agent in each. When they finish, it prints a table with each run's tool calls, text read, time, tokens and cost, and whether the agent saved the right settings.

Pass `--framework vue` or `--framework svelte` for the other frameworks, and `--runs 3` for medians:

```sh
pnpm --filter agent-benchmark bench --framework vue --runs 3
```

The [README](https://github.com/vercel-labs/ui/tree/main/benchmarks/agent#readme) explains the task, what's measured, and how to add another library.

## Where to Start

- **[Build with an Agent](./build-with-an-agent):** give it the docs, describe the component, and check its work.
- **[Connect an Agent](./connect-an-agent):** set up the bridge, read your components, and call their actions.

---

## 源文件：docs / agents / connect-an-agent / index.mdx（Get Started）

> 来源：https://raw.githubusercontent.com/vercel-labs/ui/main/apps/docs/content/docs/agents/connect-an-agent/index.mdx

> title: Get Started
> description: Let an agent read your components and call their actions.


`createAgent` connects an agent to the ui-sdk components in your app. It can read their state, find the actions they support, and call those actions through the component's API.

In this example, an agent reads a text field labeled "Project name" and changes it from "Apollo" to "Atlas".

For a complete app you can run, follow the [Guide](./guide). It takes you from a Vite project to using a Select through the console and ChatGPT.

## Create the Bridge

Create the bridge once. These examples use React:

```ts title="agent.ts"
import { createAgent } from "@ui-sdk/react/agent"

const agent = createAgent()

export { agent }
```

The bridge finds the components already on the page when you create it, and registers new ones as they're created, so you can create it at startup or later, when an assistant opens.

Use the agent entry from the same package as your components:

| Framework      | Import From            |
| -------------- | ---------------------- |
| React          | `@ui-sdk/react/agent`  |
| Vue            | `@ui-sdk/vue/agent`    |
| Svelte         | `@ui-sdk/svelte/agent` |
| Solid          | `@ui-sdk/solid/agent`  |
| Web Components | `@ui-sdk/web/agent`    |

## Add a Component

Render a ui-sdk input with an accessible name:

```tsx
import { Input } from "@ui-sdk/react/input"
import "./agent"

function ProjectName() {
  return <Input aria-label="Project name" defaultValue="Apollo" />
}

export { ProjectName }
```

The name helps both people using a screen reader and agents identify the input. A [Field label](/docs/components/field) works too.

## Read the Page

After the component renders, call `snapshot`:

```ts
import { agent } from "./agent"

const components = agent.snapshot()
```

For this page, it returns:

```json
[
  {
    "ref": "c1",
    "component": "input",
    "label": "Project name",
    "value": "Apollo",
    "actions": ["setValue", "clear"]
  }
]
```

`ref` identifies this component. `actions` lists what the agent can ask it to do now.

The snapshot includes ui-sdk components. It can also include components that left the page, such as a field in a closed tab, marked with `offPage: true`. A page with more than 100 components lists the first 100 and ends with an entry that says how many more there are; use `query` to find the rest.

## Change a Value

Use `act` to call one of the input's actions:

```ts
const result = await agent.act({
  steps: [{ ref: "Project name", action: "setValue", args: ["Atlas"] }],
})
```

The input now reads **Atlas**. Its `onValueChange` callback runs with `details.source === "agent"`, so your app can respond to the change or cancel it. [Permissions](./permissions) covers those checks.

You can use the label or the `ref` from the snapshot. A label matches whole words regardless of case and accents, so `"project name"` works too. If a label is ambiguous, the bridge returns an error with the matches. Use a specific `ref` to choose one.

`result.steps` reports what each step changed, and `result.values` contains the current field values. A callback can cancel a change, so check those values when you need to know what took effect.

Put several steps in one call to run them in order. If a step fails, `result.ok` is `false` and `result.error` tells you which step failed and why. Earlier steps stay applied.

## Find List Items

For components with choices, such as a Select or Combobox, `query` with `within` lists the available values. For a Select labeled **Region**:

```ts
const found = await agent.query({ within: "Region", text: "Europe" })
if ("error" in found) {
  throw new Error(found.error)
}
const [region] = found
```

`query` returns `{ error }` when nothing on the page is named **Region**. Otherwise `region.items` holds up to 50 matching choices, each with a `value` and `label`, and `region.more` says how many matched beyond that. Leave out `text` to list the first 50. `query()` never opens anything. When a list's items only show while it's open, `items` is empty and `note` says so.

`query` also finds components without listing the page. `agent.query({ text: "Europe" })` returns the components whose label or row text has that word, and lists whose choices match, with those choices under them. `kind` keeps one kind, such as `"select"`.

## Connect the Tools

`agentTools` describes `snapshot`, `act`, and `query` with names, descriptions, and JSON Schemas:

```ts
import { agentTools } from "@ui-sdk/react/agent"
```

Use these definitions when setting up your agent's tools. Route each tool call to the matching method on `agent` and return its result to the model. Your model SDK determines how you register and handle those calls.

What the tools return comes from the page, so it can include text your users wrote, like a name in a table row. Their descriptions tell the model to treat it as data. Before an agent changes something that matters, have a person confirm it with [Permissions](./permissions).

When your model runs on your server, [send the calls to the page](./run-on-your-server) and return the results. For a browser that supports WebMCP, [register the tools with the browser](./webmcp).

## Your Own Components

A component built with [`definePrimitive`](/docs/core/kernel/define-a-primitive) joins the bridge too. Its `agent` key lists the API methods an agent can call, like `agent: { actions: ["setValue"] }`. Without one, methods named like changes, such as `setValue` or `toggle`, become its actions, and event handlers such as `keydown` stay internal.

The snapshot reads the primitive's `controlled` state keys. If none are declared, it reads `open`, `value`, and `checked` when present. [The Agent Key](./your-components) shows how to add the key and what each part of it does.

## Next Steps

- [Permissions](./permissions): approve, refuse, or cancel an agent's changes.
- [Observe Changes](./observe-changes): keep the agent up to date with what the person changed.
- [History and Undo](./history-and-undo): record changes, undo them, and preview suggestions.
- [Run the Model on Your Server](./run-on-your-server): keep the model on your server and run the tools in the browser.
- [WebMCP](./webmcp): make the tools available to a browser agent.
- [Reference](./reference): look up options, methods, and return values.

---

## 源文件：docs / agents / connect-an-agent / permissions.mdx

> 来源：https://raw.githubusercontent.com/vercel-labs/ui/main/apps/docs/content/docs/agents/connect-an-agent/permissions.mdx

> title: Permissions
> description: Choose what an agent can change, what it can see, and when to ask the person.


Use `allow` to choose which actions an agent can run. Use a component's change callback to reject a value before it's applied. These checks also apply when the agent uses [WebMCP](./webmcp).

The examples below use the **Region** Select from the [Guide](./guide).

## Choose the Actions

Without an `allow` callback, the bridge accepts supported actions. Add one to the `createAgent` call in `src/agent.ts` to let the agent change only Region:

```ts
import { createAgent } from "@ui-sdk/react/agent"

const agent = createAgent({
  allow: ({ component, label, action }) =>
    component === "select" && label === "Region" && action === "setValue",
})
```

Return `true` to let an action run or `false` to refuse it. On a refusal, `act` returns `ok: false` and stops. Any earlier steps stay applied.

The callback also receives `ref` and `args`. If the agent asks for an item by label, the bridge resolves it to a value first. For example, `"North America"` becomes `"north-america"`. A list whose items show only while it's open has to open to resolve a label, so the callback is asked first with the label, before it opens, and then with the value.

The callback runs before the step changes anything. A `press` that opens a closed menu or dialog to find its button asks before it opens, and closes it again when the answer is no.

## Ask First

To ask the person before changing Region, return their answer from `allow`:

```ts
import { createAgent } from "@ui-sdk/react/agent"

const agent = createAgent({
  allow: ({ component, label, action, args }) => {
    if (component !== "select" || label !== "Region" || action !== "setValue") {
      return false
    }

    return window.confirm(`Change Region to ${args[0]}?`)
  },
})
```

Try changing Region through the console or ChatGPT again. **OK** allows the change; **Cancel** refuses it.

For your own confirmation UI, return a `Promise<boolean>` that resolves with the person's answer. The bridge waits before running the action. Later `act` and `query` calls on the same bridge wait too. If nobody answers within 5 minutes, the step fails and the `signal` passed to `allow` aborts, so you can close your prompt. Set `timeout` on `createAgent` to change the wait.

## Mark What Needs a Person

Some controls should always wait for the person. Add `data-agent-confirm` with a sentence that says what the control does:

```tsx
<Button
  data-agent-confirm="Charges $20 to your card for 1,000 credits"
  onClick={buyCredits}
>
  Buy credits
</Button>
```

The snapshot lists the button with `confirm: "Charges $20 to your card for 1,000 credits"`, so the agent knows before it tries. Without an `allow` callback, pressing it fails with:

```text
Needs a person: "Charges $20 to your card for 1,000 credits". Ask them to press "Buy credits" themselves.
```

With `allow`, the step waits for your callback, and `step.confirm` carries the sentence. A step that touches several marks, like replacing one marked option with another, carries every sentence, joined by semicolons. Show it to the person and return their answer:

```ts
const agent = createAgent({
  allow: (step, { signal }) =>
    step.confirm ? showConfirm(step.confirm, { signal }) : true,
})
```

If the person says no, the step fails with `The person said no to "…"`.

An `allow` that returns `true` without reading `step.confirm` answers yes for the person. Check it in every `allow` you write, including the one you pass to [`registerTools`](./webmcp).

The mark covers its element and everything inside it, for any action. Put it on a form or section to cover every control in it, or on a dialog's content to cover the buttons inside, wherever the dialog renders.

A mark on one option of a Select or Combobox counts even while the list is closed, since the agent opens it for a moment to look. A list that renders only some of its options, like a virtualized one, or one filtered by text in its field, shows the agent only those. Mark something that stays on the page instead, like its trigger or a wrapper around it, and every choice in it waits for the person.

## Keep Parts of the Page from the Agent

Two more marks change what the agent sees:

| Attribute           | What the Agent Gets                                                                                                     |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `data-agent-hidden` | Nothing. Components inside are left out of `snapshot` and `query`, and a step that names one is told to ask the person. |
| `data-agent-secret` | The component, with its value shown as `"[redacted]"` once it's filled. The agent can still type into it.               |

```tsx
<section data-agent-hidden>
  <RecoveryCodes />
</section>

<Field data-agent-secret>
  <FieldLabel>Tax ID</FieldLabel>
  <Input />
</Field>
```

Changes inside `data-agent-hidden` still reach [Observe](./observe-changes), so your own logs see them, while `agent.subscribe` stays quiet. A secret value stays out of `snapshot`, `act` results and change events, and the field's error text reads `"[redacted]"` too. A secret File Input lists its files without their names. Password, card and one-time-code fields are treated as secret without a mark. A hidden input is left out without one.

The agent reaches what a person can reach. A component hidden with CSS, the `hidden` attribute, a closed `<details>` or `aria-hidden="true"` is left out without a mark. A component in an `inert` region, like the page behind a modal dialog, is listed as disabled until the region is usable again.

In development, a misspelled mark such as `data-agent-confim` logs a warning with the name it meant.

## Cancel a Value Change

An agent's changes reach the same callbacks as a person's changes. Check `details.source` to tell them apart, and call `details.cancel()` to keep the current value.

For example, add this prop to the Select in `src/App.tsx` to refuse an agent's request to choose Asia Pacific:

```tsx
onValueChange={(value, details) => {
  if (details.source === "agent" && value === "asia-pacific") {
    details.cancel()
  }
}}
```

You can still choose Asia Pacific yourself. To apply the rule to every change, remove the `details.source === "agent"` check.

Canceling a value change can leave `act` with `ok: true` and no change for that step. Check each step's `changes` and the returned `values` to confirm what happened.

Put value checks in these change callbacks. Actions such as `setValue` call the component's API directly, so checks in keyboard or pointer handlers won't run.

## What `allow` Covers

`allow` checks actions. Components and their actions remain visible in `snapshot()`, and the agent can still read choices with `query()`. Use `data-agent-hidden` to keep a region out of view.

Finding a component or its choices can open a section or popup before the requested action is checked. Use the component's `onOpenChange` or equivalent callback if you need to reject those changes too.

The [Reference](./reference) lists the fields passed to `allow` and the results returned by `act`.

---

## 源文件：docs / agents / connect-an-agent / webmcp.mdx

> 来源：https://raw.githubusercontent.com/vercel-labs/ui/main/apps/docs/content/docs/agents/connect-an-agent/webmcp.mdx

> title: WebMCP
> description: Let the agent built into a browser read and use your components.


`registerTools` exposes `snapshot`, `act`, and `query` through the browser's `document.modelContext` API. It uses the bridge you created in [Get Started](./index), so you register the tools once for your app.

For a complete example with ChatGPT prompts, follow the [Guide](./guide).

## Register the Tools

Import `registerTools` from the same package as your bridge:

```ts
import { registerTools } from "@ui-sdk/react/agent"
import { agent } from "./agent"

const unregister = registerTools(agent, {
  allow: (step) => step.action !== "press" || confirm(`Press ${step.args[0]}?`),
})
```

The browser's agent can now read components and call their actions. You didn't write that agent, so `registerTools` asks for an `allow` of its own. It runs for every step the browser's agent asks for, after your bridge's [permissions](./permissions), and works the same way: return `false` to refuse a step. Here it asks you before every press. Your change callbacks still apply.

A step on a control you marked with [`data-agent-confirm`](./permissions#mark-what-needs-a-person) arrives with `step.confirm`, and this `allow` answers for the person. To let every other step run and leave those to the person, pass `allow: (step) => !step.confirm`.

Registration requires a browser that provides `document.modelContext.registerTool`. In a browser without it, `registerTools` does nothing.

## Remove the Tools

Call the returned function when your integration is no longer needed:

```ts
unregister()
```

This removes the browser tools. You can still call methods on `agent` directly.

## Tool Annotations

`snapshot` and `query` have `readOnlyHint: true`. All three tools have `untrustedContentHint: true` because their results include page content, such as labels and text people entered.

`act` has `consequentialHint: true` because a step can press any button, including one whose action can't be undone. A browser can use it to ask the person before it runs `act`.

These are hints for the tool consumer. `snapshot` and `query` never open a component. Use [Permissions](./permissions) to decide which requested actions your app accepts.

---

## 源文件：benchmarks/agent/README.md（Agent benchmark）

> 来源：https://raw.githubusercontent.com/vercel-labs/ui/main/benchmarks/agent/README.md

# Agent benchmark

How much work does it take an agent to use a screen? This benchmark gives an agent one task on the same project settings screen, built with several component libraries, and counts what it took: tool calls, text read, time, tokens and cost.

Each framework runs the screen three ways:

| Framework | Library | Tools         |
| --------- | ------- | ------------- |
| React     | Base UI | Browser tools |
| React     | Ark UI  | Browser tools |
| React     | ui-sdk  | Browser tools |
| React     | ui-sdk  | Agent tools   |
| Vue       | Reka UI | Browser tools |
| Vue       | ui-sdk  | Browser tools |
| Vue       | ui-sdk  | Agent tools   |
| Svelte    | Bits UI | Browser tools |
| Svelte    | ui-sdk  | Browser tools |
| Svelte    | ui-sdk  | Agent tools   |

Browser tools are how agents use most pages today: read the accessibility tree, click, type, press a key. Agent tools are the three tools a ui-sdk page gives an agent, `snapshot`, `query` and `act`, from [`@ui-sdk/core/agent`](../../apps/docs/content/docs/agents/index.mdx). The ui-sdk screen runs with both, so you can tell what the tools change apart from what the library changes.

## Results

Medians of three runs per row, with Sonnet through Claude Code, on November 15, 2026. Every run was correct.

### React

| Library | Tools   | Tool calls | Text read | Time | Tokens | Cost   |
| ------- | ------- | ---------- | --------- | ---- | ------ | ------ |
| Base UI | Browser | 17         | 41.0k     | 53 s | 291.7k | $0.139 |
| Ark UI  | Browser | 19         | 39.8k     | 65 s | 330.9k | $0.144 |
| ui-sdk  | Browser | 17         | 41.3k     | 56 s | 294.1k | $0.140 |
| ui-sdk  | Agent   | 7          | 7.0k      | 31 s | 69.5k  | $0.044 |

### Vue

| Library | Tools   | Tool calls | Text read | Time | Tokens | Cost   |
| ------- | ------- | ---------- | --------- | ---- | ------ | ------ |
| Reka UI | Browser | 16         | 34.0k     | 56 s | 226.5k | $0.113 |
| ui-sdk  | Browser | 17         | 41.3k     | 59 s | 294.3k | $0.140 |
| ui-sdk  | Agent   | 9          | 7.4k      | 34 s | 90.2k  | $0.051 |

### Svelte

| Library | Tools   | Tool calls | Text read | Time | Tokens | Cost   |
| ------- | ------- | ---------- | --------- | ---- | ------ | ------ |
| Bits UI | Browser | 17         | 36.2k     | 56 s | 259.1k | $0.123 |
| ui-sdk  | Browser | 17         | 41.3k     | 57 s | 294.3k | $0.141 |
| ui-sdk  | Agent   | 8          | 10.8k     | 30 s | 92.8k  | $0.056 |

With browser tools, the ui-sdk screen takes about as much as the others. The difference comes from the agent tools.

## The task

The screen has three tabs, 24 members with a menu on every row, a confirm dialog and an accordion of switches. The agent is asked to:

- rename the project to Atlas
- set the visibility to Internal
- make Priya Shah an admin
- remove Tom Becker and confirm
- in Email, turn Deploy failures on and Weekly digest off, and leave Slack alone
- save

A run is correct when the page saved once, with exactly those changes.

## Run it

You need the [Claude Code CLI](https://claude.com/claude-code), signed in, and Chromium for Playwright (`pnpm exec playwright install chromium`).

```sh
pnpm install
pnpm --filter agent-benchmark bench
pnpm --filter agent-benchmark bench --framework vue --runs 3
```

It starts the app, opens one browser window per row of the table above, side by side, and starts one agent in each at the same moment. When they finish it prints a table, and the median of every measure when there is more than one run.

| Flag          | Default  |                                             |
| ------------- | -------- | ------------------------------------------- |
| `--framework` | `react`  | `react`, `vue` or `svelte`.                 |
| `--runs`      | `1`      | How many times to run every row.            |
| `--model`     | `sonnet` | Any model the Claude Code CLI takes.        |
| `--headless`  |          | Run without windows.                        |
| `--width`     | `480`    | The width of each window.                   |
| `--out`       |          | Where to write results. A temporary folder. |

Results go to `results.json`, with every tool call an agent made in `calls.jsonl` beside it. Set `CHROMIUM` to use a browser of your own.

To look at a screen by hand, run `pnpm --filter agent-benchmark dev` and open `http://localhost:5410/?screen=react-ui-sdk`. Add `&agent` to put the agent tools on the page as `window.__agent`.

## What is measured

- **Tool calls:** every call the agent made, with the last one, `done`.
- **Text read:** the characters the tools returned.
- **Time:** from the agent's start to its last message.
- **Tokens and cost:** what Claude Code reported for the run.
- **Correct:** whether the page saved once with the right values.

## How it stays fair

- **One screen.** Every version renders the same fields from [`src/settings.ts`](src/settings.ts) with the same labels, and reports its save the same way.
- **Each library the way its docs show.** The screens are in [`src/screens`](src/screens), one file per library. If one could be written better, open a pull request.
- **One agent.** Every run gets the same task, the same short system prompt and one command it may run, in an empty folder. The prompt is in [`harness/task.mjs`](harness/task.mjs).
- **Tools as they ship.** The browser tools follow the Playwright MCP server's: a snapshot of the accessibility tree with refs, and actions that answer with the new snapshot. The agent tools come with the descriptions `agentTools` exports, word for word.

## Add a library

Write its screen in `src/screens/<framework>-<library>`, with the same labels as the others, and add a row to `frameworks` in [`harness/bench.mjs`](harness/bench.mjs).

---

## 源文件：docs / core / index.mdx（Core Introduction）

> 来源：https://raw.githubusercontent.com/vercel-labs/ui/main/apps/docs/content/docs/core/index.mdx

> title: Introduction
> description: Give your agents the behaviors to build headless and accessible components, with keyboard, focus and screen reader support built in.


<Callout>

This section covers building your own components with `@ui-sdk/core`.

- To set up ui-sdk in your project, see [Get Started](/docs).
- To browse the components library, see [Components](/docs/components).

</Callout>

## What it is

`@ui-sdk/core` is a TypeScript library of UI behaviors, the layers that make up a component library. It provides building blocks for keyboard navigation, focus, selection, popups, drag and drop, and the ARIA attributes those interactions need.

You combine those pieces to build your own components.

## Let Me Show You

Here's an icon picker. This component is not available in `@ui-sdk/react`. An agent built this component by combining behaviors from `@ui-sdk/core`.

It has everything you expect: a popover that opens beside its button, arrow key navigation between icons, fuzzy search with ranked matches, and screen reader announcements.

<ComponentExample
  name="core/icon-picker"
  caption="Click Pick an Icon to open the picker, then click an icon or type to search. The best match is highlighted, so Enter picks it. Press Down to enter the results and use the arrow keys to move."
/>

The icon picker is built from five pieces of `@ui-sdk/core`, which work together to provide the behavior:

- **A popover.** [`createPopup`](./behaviors/popups#a-popup-of-your-own) with the popover preset opens the picker beside its button, moves focus to the search field, and closes on Escape or a click outside. Picking an icon closes it and puts focus back on the button.
- **One Tab stop.** [`createRovingFocus`](./behaviors/focus#roving-focus) lets Tab enter the grid once. The arrow keys move between icons, and the next Tab leaves it. You don't have to tab through every button.
- **Arrows that follow the layout.** [`spatialMove`](./behaviors/focus#spatial-focus) chooses the nearest icon in the direction you press. Down still goes down when the grid fits fewer columns on a small screen.
- **Search results.** [`fuzzyScore`](./text#rank-what-someone-searches-for) ranks each icon's name and keywords against what you type. "idea" finds the lightbulb, and "launch" finds the rocket.
- **Announcements.** [`announce`](./platform#announcements) tells screen readers how many icons match what you type.

The picker adds the connections between them, like moving focus from the search field into the grid when you press Down.

## How It Fits Together

The picker keeps state, like whether it's open, the search query and the focused icon. It has parts, like the button that opens it, the search field, the grid and each icon. A **primitive** puts that state, those parts and their behaviors together in one definition.

You write the primitive once. Framework adapters render its parts in React, Vue, Svelte, Solid and Web Components. The behavior stays in `@ui-sdk/core`, and each adapter connects it to your framework.

The parts are unstyled. They expose attributes and CSS variables for styling. You can style them how you want.

## Why It Exists

Component libraries cover familiar patterns, like menus, dialogs and tabs. Your product may need a kanban board, a timeline you can scrub, or a picker made for one task.

You can build the interface, but the interactions take work. Focus needs somewhere to go when an item disappears. A drag needs a keyboard alternative. Closing a popup needs to return you to where you were.

Agents face the same problems when they generate interfaces. `@ui-sdk/core` gives you and your agents tested behaviors to build on, so each new component can reuse that work.

You still choose how the pieces fit and give the component its names, roles and instructions. The [testing kit](./testing) in `@ui-sdk/core` helps you check the result, including keyboard behavior, ARIA relationships and server-rendered attributes.

## Build Your First Component

Start with [Build a Component](./build-a-component). You'll build a toggle with one piece of state and one button, render it in your framework, and add styles.

Then the Core guides take each step further: [Define a Primitive](./kernel/define-a-primitive), [Render a Primitive](./kernel/render-a-primitive) and [Style a Component](./kernel/style-a-component). [Compose Behaviors](./compose-behaviors) brings several behaviors together in a star rating, and [Handle Changes](./kernel/handle-changes) lets the app control and respond to state.

From there:

- [Behaviors](./behaviors) helps you find the pieces for what you're building.
- [Reference](./reference) lists the functions and types when you need the details.

---

## 源文件：contributing/README.md

> 来源：https://raw.githubusercontent.com/vercel-labs/ui/main/contributing/README.md

# Contributing

Everything you need to work on ui-sdk, for people and agents alike. Start with the root `AGENTS.md`, then read what your task needs:

| File                                     | What's in it                                                                                        |
| ---------------------------------------- | --------------------------------------------------------------------------------------------------- |
| [architecture.md](architecture.md)       | The layers in core, `definePrimitive`, the rendering contract per framework, and the popup layer    |
| [api-guide.md](api-guide.md)             | The API rules: names, state and callbacks, reasons, parts, attributes, controllers, settled choices |
| [code.md](code.md)                       | How code is written, structured and reviewed                                                        |
| [pitfalls.md](pitfalls.md)               | What cost real debugging time, by framework, browser and tool                                       |
| [docs-site.md](docs-site.md)             | How the docs site, examples and agent Markdown are built, and how docs are written                  |
| [docs-writing.md](docs-writing.md)       | The website's writing style, with current pages as references                                       |
| [examples.md](examples.md)               | How the docs examples are styled                                                                    |
| [releasing.md](releasing.md)             | Changesets, the version pull request and publishing to npm                                          |
| [../tests/README.md](../tests/README.md) | Every kind of test, where it runs and the exact command                                             |

## The repo

- `packages/core`: the behaviors, primitives and kernel, with no framework, and in `skills/` the skill that ships to people building with ui-sdk (`ui-sdk`). `packages/react`, `vue`, `svelte`, `solid` and `web` render them.
- `apps/docs`: the docs site, which also serves the compiled examples.
- `apps/playground`: the fixtures the browser specs open, one folder per component and framework.
- `examples`: every docs example, in every framework, compiled by Vite into `apps/docs/public/examples`.
- `tests`: the Playwright specs, fixtures and perf budgets.
- `.claude`: one expert per framework, and the skill that runs their review.
- `scripts`: lint, formatting, the test plan, package checks and docs generation.

## Where things stand

Every component in `packages/core/src/components/` ships in all five frameworks: React, Vue, Svelte 5, Solid 2 and web components. Each has specs, a kitchen sink, docs and examples in every framework. Finishing what exists comes before new components.

## How we work

- **Small steps, each green.** A change ships with the tests that prove it, and a fix with the test that fails without it.
- **Behavior first, then looks.** Core decides behavior; examples decide how it looks.
- **Start from a component that exists.** A new component copies Menu or Tabs, or Popover when it opens a popup: core, the five adapters, the playground fixtures and kitchen sink, the specs, the examples and one docs page per framework.
- **One shape everywhere.** Every component follows the same composable shape, and every framework gets the same contract. When something is right for one component or framework and not the rest, the shape is wrong.
- **Ask before changing what users see.** A public API's name or shape, a new component, a new dependency or a change to a principle needs a maintainer's sign-off. Internal layout, tests and tooling don't.
- **Parallel sessions** each get their own git worktree and their own ports, and run tests through `scripts/test-slot.sh`.
- **Gates.** Before a merge: `pnpm lint`, `pnpm format`, `pnpm typecheck`, unit tests for the packages you touched, `pnpm --filter examples build`, `pnpm check:packages --build` and `pnpm test:pr` (add `--engines` for changes to pointer, scroll, focus, text input, gestures or form-associated elements). After a merge that touches shared code, `pnpm test:sweep`. Check exit codes, and rerun only what failed.
- **Framework experts.** Before merging a change to an adapter, core, the specs, examples or framework docs, run the `ui-sdk-expert-review` skill. `node scripts/expert-scope.mjs` shows which experts a change reaches.

---

## 源文件：contributing/architecture.md

> 来源：https://raw.githubusercontent.com/vercel-labs/ui/main/contributing/architecture.md

# Architecture

How the code is shaped: the layers in core, how a primitive is defined, how each framework renders it, and the popup layer every overlay shares. Read it before you write core code.

## Layers

| Layer              | Path                                                                                                                                                                                                    | Owns                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Kernel             | `packages/core/src/foundation/kernel/`                                                                                                                                                                  | `primitive.ts` (`definePrimitive` and its instances, typed in `primitive-types.ts`), the store, the lifecycle, parts and binding, controllers, changes and reasons, input sources and modality, live and state attributes. Imports nothing else in core                                                                                                                                                                                                                                                                                         |
| Platform           | `packages/core/src/foundation/platform/`                                                                                                                                                                | What every job shares about the page: `platform` (checks, shortcut labels), `layers` (dismissal), `position` (our own positioning), the announcer                                                                                                                                                                                                                                                                                                                                                                                               |
| Jobs               | `packages/core/src/foundation/<job>/`: `focus`, `selection`, `drag-and-drop`, `direct-manipulation`, `lists`, `motion`, `popups`, `canvas`, `date`, `text`, `forms`, `disclosure`, `gauge`, `shortcuts` | One folder per job, named like the Behaviors docs pages. `popups` has `createPopup`, `createOpenSteps` and the sheet; `lists` the listbox engine Select, Combobox, Autocomplete, Command and Listbox share; `motion` presence and the gesture physics; `forms` form state, `text-field` and the toggle control Checkbox and Switch share; `disclosure` the trigger and panel Collapsible, Accordion, Tabs and Navigation Menu share; `gauge` the value bar of Progress and Meter; `shortcuts` the page's shortcut manager and the Shortcut part |
| Component behavior | `packages/core/src/components/<name>/`, one folder per component, files named `<name>-*.ts`                                                                                                             | State, transitions, keyboard, focus, everything that decides. A helper only this component uses lives here, like Select's `select-keyboard.ts`                                                                                                                                                                                                                                                                                                                                                                                                  |
| Page               | `packages/core/src/page/`: `agent`, `observe`, `history`, `overlays`, `shortcuts`                                                                                                                       | What works across a whole page. `page/shortcuts` is the public entry of the manager in `foundation/shortcuts`                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Adapters           | `packages/{react,solid}/src/use-primitive.tsx`, `packages/{vue,svelte}/src/create-parts.ts` and `use-primitive.*`, `packages/web/src/define-element.ts` (`createParts`, internal `definePart`)          | Generic. Never import a specific component                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| Parts              | `packages/{react,vue,web,solid}/src/<name>.*`, `packages/svelte/src/<name>/`                                                                                                                            | Prop mapping and rendering only                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |

Core imports downward only: kernel, platform, the jobs, components, page. Each foundation folder's `index.ts` lists what other folders may import from its files, and an import from another folder names only what that list has. Imports still name the file, not the index: a bundler places a module by what imports reach, so imports through an index would pull lazily loaded code, like the sheet, into every entry. A component imports foundation, not another component or the page. `pnpm lint` checks it (`import-layers` in `scripts/check-code.mjs`), and the exceptions are listed there with why: Date Picker on Calendar, Drawer on Dialog, Menu and Menubar on each other, Dialog and Toast on `page/overlays`, and the kernel's development warnings and lazy announcer.

## Shared engines

- **Lists.** One listbox engine sits under Select, Combobox, Autocomplete, Command and Trigger Menu (`lists/listbox*.ts`, `collection.ts`, `async-options.ts`, `fuzzy.ts`, `match.ts` with `Intl.Collator`). Autocomplete is the general "input filters a list" core; Command is Autocomplete inline, with action items.
- **Roving focus.** One engine, the public `createRovingFocus` (`focus/roving-focus.ts`), runs Tabs, Radio Group, Toggle Group, Toolbar, Menubar and Carousel's indicators. It's the same block an agent's component uses. `focus/roving-scope.ts` holds the scope a toggle joins in a toolbar. Components guard Shift themselves, since `createRovingFocus` reports it rather than swallowing it.
- **Pointer and actions.** Pointer tracking is in `drag-and-drop/pointer.ts` (`bindDrag`, `repeatWhileHeld`). Async actions are in `action.ts` (Button, Dialog Close, toast buttons).
- **Overlay host.** `page/overlays/overlays.ts`, plus one host per adapter (`<OverlayHost />`, `<ui-overlay-host>`), renders overlays opened from code: `await confirm({...})` and `toast()`.
- **Shortcuts.** `@ui-sdk/core/shortcuts` is a layer-aware manager; triggers and items take `shortcut="mod+k"`.
- **Dev checks.** Development-only code comes from the `#dev` conditional import (`dev.ts`, `dev-stub.ts`). Warnings name the component and its id, and production builds drop all of it. Wrap development work in `if (dev)` so esbuild drops the arguments too.

## definePrimitive

```ts
export const thing = definePrimitive({
  name: "thing", // data-slot becomes "thing-<slot>"
  // Every option's kind, which renderers read to tell options from element props. Required.
  options: {
    open: "boolean",
    defaultOpen: "boolean",
    onOpenChange: "callback",
  },
  state: (options: {
    open?: boolean
    defaultOpen?: boolean
    onOpenChange?: (open: boolean, details: ChangeDetails) => void
  }) => ({
    open: options.defaultOpen ?? false,
    highlighted: null as string | null,
  }),
  live: ["highlighted"], // Changes often, never affects rendering. Written to the DOM, no re-render.
  sync: (options) => (options.open === undefined ? {} : { open: options.open }), // Controlled options.
  // Context: { id, label, store, options, onOptions, onDestroy, parts, element, props }. Everything
  // else is an opt-in import, so a component pays only for what it uses.
  api: (context) => {
    // change() calls on<Key>Change with { reason, event, source, cancel, canceled } and skips the
    // write when controlled or canceled. Only for keys with a public on<Key>Change. It tracks
    // input from the start, so each change's details say what caused it.
    const change = createChange(context)
    // A `controller` option drives what this returns. elements(context, slot) reads bound parts in DOM order.
    return {
      toggle: (event?: Event) =>
        change("open", !context.store.get().open, {
          reason: "trigger-press",
          event,
        }),
    }
  },
  slots: (slot) => ({
    trigger: slot({
      attrs: (state, { id }) => ({
        type: "button",
        "aria-expanded": String(state.open),
      }), // Pure, SSR-safe.
      press: ({ api }, event) => api.toggle(event), // Runs on click.
    }),
    item: slot<{ value: string; disabled?: boolean }>({
      // Typed per-slot props, and their kinds, required when the slot takes props.
      props: { value: "string", disabled: "boolean" },
      present: (state) => state.open, // Element should exist. Custom elements bind and unbind on it.
      role: "menuitem", // Core writes it. Declared on the slot, never in attrs, so TypeScript asks for what the role needs.
      focus: "roving", // How the part takes focus, which a menuitem has to say.
      press: ({ api }, event) => api.toggle(event),
      attrs: (state, { id, key, props, api }) => ({
        "aria-disabled": props.disabled ? "true" : undefined,
      }), // Only the ARIA the role takes.
      live: live((state, { key }) => ({
        "data-highlighted": state.highlighted === key ? "" : undefined,
      })),
      selects: selects({ highlighted: ({ key }) => [key] }), // Hear only changes that concern this part.
      // Public state for render functions, typed by slot's second type argument: slot<Props, State>.
      state: (state, { key, props }) => ({
        highlighted: state.highlighted === key,
        disabled: !!props.disabled,
      }),
      on: { keydown: (event, { el, api }) => {} }, // Declarative DOM events. Use ctx.el, not event.currentTarget.
      bind: (el, part) => () => {}, // Once the element is in the page: focus, positioning, observers. part.props is the newest render's. Return cleanup.
    }),
  }),
  agent: { actions: ["toggle"] }, // The api methods an agent may call. After slots, so the api is inferred.
})
```

- **Attributes are HTML attributes,** strings only, with `""` for booleans. React renames 4 of them and Vue binds them as they are.
- **A slot's `direct` attributes** render like any other, but core writes them to a framework-rendered element itself, so a change to only those re-renders nothing (an option's `hidden`).
- **`bind` gets `onProps`** to hear each render, so work that depends on a prop, like a trigger's shortcut (`bindPartShortcut`), runs only while the prop asks for it.
- **Events go through adapters.** User handlers run first and can call `preventDefault()` to skip ours. Later props run first in `slot()` and React's `mergeProps`. React passes `event.nativeEvent`.
- **Element identity** is `props.id ?? props.value`, and a value of any type keys its part by `String(value)`. Singleton slots are found by `element(slot)` without a key.
- **Author ids win.** Adapters let a user's `id` win when they merge, and `applyAttrs` never replaces an id it didn't write, so an author's id stays on a part's element. Adapters hand that id to `takeOwnId` as the part renders, so the parts rendered after it point at it from their first render, on a server too. Once the element binds, and whenever its id changes, `attrs()` and `liveAttrs()` point every reference to the id its slot makes (`aria-controls`, `aria-labelledby`, `for` and the rest) at the element's. An api writing references to an element that isn't a part, like an editor, passes them through `aliasReferences`.
- **`elements(slot)`** returns bound elements in DOM order, so collections need no index bookkeeping.
- **Lifecycle.** Each instance has one lifecycle (`kernel/keep.ts`). Work that reaches outside it, like attaching its controller, the agent hearing it or following an editor, starts through `whenKept(start)` in its setup, and `start` returns its stop. The framework keeps the instance while it holds it: in a browser it's kept as it's made, and on a server never, so nothing outlives a request. React keeps it once it commits and releases it while `<Activity>` hides it, which keeps its state; Vue keeps it on mount. Every adapter calls `instance.destroy()` when the component leaves the page (React from a passive effect cleanup, a microtask later for StrictMode; Vue from `onScopeDispose`; web components from `whenGone`). It stops the kept work for good, which detaches the controller unless another instance attached since, then runs the `onDestroy` callbacks setup registered, once. `onDestroy` is for what the instance holds itself, like a timer.
- **Controllers.** `definePrimitive` connects a `controller` option to whatever `api` returns. It attaches once the framework keeps the instance, and again when `setOptions` swaps it, through `attachController()`: the attach hook is a symbol, so a controller's only public keys are its methods. Expose a typed `create<Name>Controller()` with JSDoc on every method, following the API guide (`get<Key>`/`is<Key>`, `set<Key>(value, { reason })`, verbs, `focus()`), and re-export it from every framework package.
- **Reasons.** Every `on<Key>Change` has an exported reason union, a subset of `ReasonVocabulary` in `details.ts`. A new reason goes into the vocabulary first, with its JSDoc line and its event type in `dev.ts`, which the docs' `ReasonTable` shows.
- **State attributes.** Use `openAttrs(open)` and `checkedAttrs(checked)` from `kernel/attrs.ts`. Never `data-state`.
- **Controlled warnings.** `definePrimitive` warns once in development for `x` with `defaultX`, and for `x` switching between controlled and uncontrolled, for whichever of `open`, `value` and `checked` the state has. Pass `controlled: [...]` when the state reuses one of those names for something else.
- **The api is named where it's defined.** `definePrimitive({ api: (context) => ({ ... }) })` returns what slots reach as `({ api }) => api.x()`. Helpers that build an api are `<name>Api` (`tabsApi`) in `<name>-api.ts`. The `options` schema is required only when `state` takes options with keys, and renderers read a missing one as `{}`.
- **Internal options.** Options only adapters pass, like a submenu's `parent`, go in `<Name>InternalOptions`, never the public `<Name>Options`.
- **Exports.** `@ui-sdk/core` exposes `.` and one entry per component. `.` is the kit for building components, ours and an agent's: the kernel plus building blocks like `createRovingFocus`, `createSelection`, `createFocusRecovery`, typeahead, `bindPanel`, `isRTL`, `pageLocale` and `idPart`. Part readers (`partAttrs`, `partState`, `partPresent`) are in `@ui-sdk/core/testing`. When a component needs a helper an outside primitive would need too, export it from `.` with JSDoc, a stability label and an example on its Behaviors docs page. A new component of ours uses these blocks too, so both stay one implementation. Helpers only renderers need are on `@ui-sdk/core/renderer`, a checked list kept out of the docs; renderers never import `@ui-sdk/core/internal/*` (the `renderer-imports` lint), which resolves only inside this repo.
- **Several components on one core.** When components share behavior (Accordion and Collapsible, Checkbox and Switch), put the shared logic in its own core module and keep one module per public component on top. Each component still gets its own fixtures, specs and docs page.
- **Form controls.** Anything that holds a value in a form follows `foundation/forms/form.ts`. React, Vue, Solid and Svelte render a visually hidden native input that's in the server HTML, so forms submit before hydration. Web components are form-associated custom elements (`formAssociated` in a part's options) with `ElementInternals` and no hidden input. Every control handles form reset, `disabled` on a parent `<fieldset>`, the `form` attribute, `required` with native validity, and labels through `<label>` and Field.
- **Data API, only for collections.** Add an `items` prop only when the component must know its items before they render: shortcuts while closed, typeahead over unrendered items, virtualization, filtering. That covers Menu, Context Menu, Select and Combobox. Export a type for the data (`ListData`, `MenuData`, `TreeItemData`) from every adapter, so a user writes `const plans: ListData = [...]`. Items with fields of their own extend `ListItem` and take the names `<Root>DataItem`, `<Root>DataGroup` and `<Root>Data`, since `<Root>Item` names a part. Render the data with the same parts the composition API uses, bare and unstyled. People style it by rendering the parts themselves, and web components copy the parts written in a `<template>` inside the element (`copy` and `templateOf` in `packages/web/src/list.ts`).
- **Docs read the core.** `DataAttributes` samples `attrs()` and greps `setAttribute("data-…")` in core files. `CssVariables` greps `setProperty("--…")`. `TypeTable` reads exported prop types with JSDoc. New attributes and variables show up in the docs only if they're written that way.

## Rendering contract

Every renderer has `createParts(primitive, tags)`, which returns `Root` and a Pascal-case part per tagged slot (`tab-icon` is `TabIcon`), typed from the primitive. `usePrimitive` is for a root written by hand, and `usePart(handleOrPrimitive, slot, slotProps, props, tag)` for a part written by hand, which re-renders it only for the attributes, presence and state it read. On web, `createParts(primitive, tags)` registers a custom element per part and returns their classes the same way; the package's own components also use the internal `definePart(primitive, slot, tag)`, which defines one element at a time.

It rests on the primitive's schema: `definePrimitive({ options })` and slot `props`, each name with its kind (`string`, `number`, `boolean`, `list`, `value`, `callback`, `action`, `id`, and `key` for a list item's value, which keys the part and reaches nested parts as that key). `{ kind, from: "item" }` marks a prop a nested part takes from its parent, and `required: true` makes a part outside that parent throw. TypeScript checks the schema names every option and prop. Schemas are plain object literals, never spreads, so esbuild can drop unused primitives.

- **Named types.** Define a primitive as `xPrimitive`, and export `interface XPrimitive extends Named<typeof xPrimitive> {}` with `const x: XPrimitive = xPrimitive` (see Separator), so adapters' declarations name `XPrimitive` instead of printing the whole primitive. A primitive whose types take a value type extends `WithGeneric<typeof xPrimitive, XGeneric>` instead (see Tabs), with `XGeneric` declared in a module that isn't an entry and exported from `@ui-sdk/core/renderer`; `pnpm build` fails with TS4023 when no entry exports it.
- **Every part renders as any element through `render`.** There is no `as` prop in any framework. Render functions get the slot's `state`. Export a `<Name><Part>State` type per slot with JSDoc, and declare it with `slot<Props, State>({ state })`.
- **State is tracked by reading.** A part re-renders for a state key only if its render function read it. Never make parts read live state eagerly, or highlight changes re-render every item again.
- **Links.** Keyboard activation of an `a[href]` item calls `el.click()`, so routers and modifier keys work. Do the same for any activatable part that can be a link.

Per framework:

- **React.** `render` takes an element (props merge) or `(props, state) => element`. `className`, `style` and `children` take functions of state. Library parts are named consts with JSDoc (`const TabsList = parts.List`), since TypeScript drops a property's JSDoc when a mapped type renames keys. `usePrimitive` returns one object for the instance's life, so context never re-renders consumers. Every component is imported from its subpath (`@ui-sdk/react/dialog`): there is no root entry, and helpers for custom parts come from `@ui-sdk/react/primitive`. Every module ships with "use client" except the build's `--server` list in `packages/react/package.json` (`render-element.ts` and the `primitive` entry), so `renderElement` stays a function a Server Component can call; `scripts/build/server-modules.mjs` checks it.
- **Vue.** The `render` slot receives `{ props, state }`, and the default slot `{ state }`. Schema props become runtime props, and callbacks become emits: `on<Key>Change` emits `<key>Change`, then `update:<key>` unless canceled, so `v-model:<key>` works. An `"action"` stays a function prop, so its return value counts. A part written by hand is a `defineComponent` with `inheritAttrs: false` calling `usePart`; optional booleans use `optionalBoolean`. Component refs are unwrapped to their element. `@ui-sdk/vue/nuxt` is a Nuxt module, built from `packages/vue/nuxt` rather than `src`: the build lists each entry's components and other values in `dist/nuxt/entries.json`, and the module registers them. Nothing in `src` imports Nuxt (`nuxt-imports` in `pnpm lint`).
- **Solid 2.** Like React over signals: `render(props, state)`, and `class`, `style` and `children` as functions of state. A part binds once its element is in the document, and from the microtask after `hydrate()` while hydrating.
- **Svelte 5.** `<Part tag part props>` renders a part and its `render` snippet with `{ props, state }`. Roots call `provideInstance(primitive, handle)`, and the library's parts stay hand-written on `useHandlePart`, since Svelte's runtime `createParts` costs about 1 KB per entry; `createParts` exists for components written outside the library. Popups pass `portalTo(container)` to `usePart`. Every bindable prop is `$bindable`, and the root passes it to `usePrimitive` as a getter (`get value() { return value }`), so a bindable prop is controlled from the start or once the parent sets it, never by the component's own write-back.
- **Web components.** One custom element per part, named like the React part (`MenuSubTrigger` is `<ui-menu-sub-trigger>`). `createParts(primitive, { root: { tag, display, state, api }, item: "ui-x-item" })` reads attributes, properties and events from the schema: string, number, boolean and list kinds are attributes, each reflected as a property too (booleans that start on are named in the root's `defaults`), `value` is a property only, and callbacks are lowercase events (`onCheckedChange` fires `checkedchange` with `detail.value`). Events don't bubble; they're composed, so a shadow host hears them, and a container hears every element inside with `{ capture: true }`. `state` declares the live property (`open`, `value`), `api` the controller methods `el.api` exposes. Triggers wrap the user's own `<button>` (`display: "contents"`), so native button behavior stays. `import "@ui-sdk/web/<entry>"` defines that entry's elements, with the same entries as React; the root `@ui-sdk/web` has no side effects. The prefix stays `ui-`, with no runtime renaming and no scoped registries, and a tag someone else defined first keeps their definition, with a development warning (`claimTag` in `define-element.ts`). Rules ship in `@layer ui-sdk`. A prop named `on` plus a capital letter becomes an event on web, so internal props must not look like that.

Solid and Svelte can't read composed children before they render, so a composed Select shows its value key in server HTML until mount.

## Popups

Every overlay uses the popup layer in `popups/popup.ts`. **New overlay components must use it,** and should copy Popover's shape. Don't copy presence, dismissal, focus return or modal code from an existing component.

- **`createPopup({ preset, ...wiring })`** once in `api`, then `popup.bind(el, { position, anchor, initialFocus })` from the content slot's `bind`. `preset` names the behavior (`menu`, `select`, `combobox`, `popover`, `dialog`, `tooltip`, `hoverCard` in `popups/popup-behavior.ts`: Tab mode, blur, outside press timing, shield, trigger kept live, focus on mount, focus loss, close watcher, blocking), and any of those passed beside it override the preset. A new kind of popup adds its preset there rather than another option. Then `createOpenSteps({ popup, store, change, onDestroy, payload?, returnFocus?, rules })` from `popups/popup-steps.ts` beside it, and spread its `api` into the component's api. It owns:
  - **presence and focus return** in one store subscriber, so a trigger press, Escape, an outside press, a controller and a controlled `open` prop all close the same way. A request's `focus` sets the mode for that close: `true`, `false`, or `"later"` (after the press, for presses on empty space);
  - **the focus return chain**, looked up at close time: `finalFocus` if set, then the trigger, the element focused before opening, the trigger of the popup it was opened from, then the nearest element that survived where the trigger was. Each candidate is checked by focusing it;
  - **the top layer**: `popover="manual"` is set in `bind`, never in `attrs`, so content rendered open on the server is visible before hydration. `showPopover()`, the z-index fallback and the StrictMode-safe `hidePopover()`;
  - **positioning** through a getter, so prop changes apply while open. Leave `position` out for sheets or CSS-placed popups;
  - **the dismissal layer**: the parent is `findLayer(trigger)` unless the component passes `parent` (submenus do), so any popup inside any other popup nests, portaled or not;
  - **the modal triple** `{ consumeOutsidePress, trapFocus, inertAndLock }`. Keep the component's public `modal` union and map it with `modalTriple()`. `inert` comes off when the close starts; the scroll lock stays until unmount;
  - **Tab modes**: `"close"` (menus), `"flow"` (computed order, close on focus out), `"trap"`, and `"native"` (the browser's own order, for comboboxes and tooltips). Call `popup.keydown(event)` from the content's keydown and `popup.triggerKeydown(event)` from the trigger's;
  - **blur**: `"always"`, `"iframe"` or `"never"`;
  - **openers** (`pointer`, `touch`, `keyboard`, `hover`, `imperative`, `initial`) from the request's `by`. Hover and an open from the start move no focus, touch focuses the popup, anything else calls the component's `initialFocus` resolver. Focus waits a frame after a pointerdown open.
- **What stays in the component:** its `modal` union, role and ARIA (`popupTriggerAttrs` and `popupContentAttrs`), its initial focus resolver, hover opening, item registries, typeahead, submenu trees and anything else only it does.
- **Dismissal.** Popover, Menu, Select, Combobox, Autocomplete, Trigger Menu, Dialog, Alert Dialog and Drawer take `dismissible` and `onDismissAttempt` (`popups/dismissal.ts`, checked in `createOpenSteps`). Focus or the window leaving is refused silently. Tooltip and Hover Card don't take it, since WCAG 1.4.13 requires hover content to be dismissible.
- **Controllers:** `createPopupController<Payload, Reason, ExtraOpenOptions, Result>()`, driven by `createOpenSteps`, which runs every open and close step in order and settles `open()` once: on the next close, on abort, or with `unmount`. A component adds only its rules: `open`, `reopen` and `close`; `pnpm lint` (`popup-steps`) fails on a direct `popup.opening(` or `popup.returnFocus(`. The payload lives in state until the next open. Content state is generic in it (`TooltipContentState<Payload = unknown>`), and each adapter's content part takes it as a type argument.
- **Several triggers and triggers outside the root.** Key each trigger by an id, keep the active trigger's key in state, and pass it to `popupTriggerAttrs(state, id, haspopup, key)`, so only that trigger is expanded and named. Adapters find a component from outside its tree through its `controller`, or `for="id"` on web parts.
- **Presence options:** `keepMounted` content binds while closed; `createPopup` shows it on open and hides it after the exit. `onOpenChangeComplete` comes from `createPopup`'s option of the same name.
- **Built in, not per component:** forms with `method="dialog"` close the popup and report the submitter's value; focus returns through `restoreFocus`, marked so a tooltip can skip it; `bindPersistentLayer(el)` keeps an element live over modals; `"unless-moved"` focus return skips the return when something the press opened took focus, like a dialog opened from a menu item.
- **Layers** (`platform/layers.ts`): `pushLayer({ contains, parent, active, exiting, overBackdrop, modal, keep, returnTarget, onEscape, onOutsidePress, onBlur })`. `createPopup` fills it in. An outside press is decided at pointerdown, never on a scrollbar, and touch dismisses on click. Escape skips IME composition. A layer animating out lets presses on its popup through to the page. A modal one swallows presses on its backdrop, outside the popup, so a double click that dismissed it never lands on the page, and shields the layers beneath it.
- **Modal side effects** (`popups/modal.ts`): `inertOutside(keep)` keeps live regions live, except a carousel's slides, which are page content, crosses shadow roots, and returns a release with `keep(el)` for child popups rendered into an inert container. `lockScroll()` locks whichever of `html` or `body` scrolls, keeps a classic scrollbar's gutter with `scrollbar-gutter`, writes `--scrollbar-width`, restores only the properties it set, and guards touch moves on iOS. Never `body { position: fixed }`.
- **Presentation.** Menu, Popover, Dialog, Select, Combobox and Autocomplete take `presentation`, and `"auto"` picks a sheet on small touch screens. The sheet comes from the Drawer's engine and loads with `import()` only for a popup set to `"sheet"`, or `"auto"` on a phone. A sheet is modal unless `modal={false}` is passed (`popups/presentation.ts`).
- **Portal into a container** for the cases the top layer doesn't cover: a specific container, iframes, shadow roots, or browsers without `popover`. Each root popup part takes a `container` prop, resolved with `portalTarget(container)` from `@ui-sdk/core/renderer`: the explicit container, else `document.body` when there's no top layer, else `null` to render in place. A popup without `container` inherits the nearest enclosing popup's. Each adapter has one helper: React `renderPopup` in `packages/react/src/popup.tsx`, Vue `renderPopup` and `containerProp` in `packages/vue/src/popup.ts`, Solid `renderPopup` in `packages/solid/src/popup.tsx`, Svelte `portalTo` from `packages/svelte/src/popup.svelte.ts`, and web a popup part's `portal` option (`popupPortal` in `packages/web/src/popup.ts`). Submenus and nested popups never portal; they move with their root popup. The `*-portal` Playwright projects rerun the popup specs with `?container=portal-root`.
- **Positioning:** `position(anchor, el, { side, align, sideOffset, alignOffset, collisionPadding })` from `platform/position.ts`. `anchor` is an element, a point, a rectangle, or a getter of one, read on every check. `side` takes logical `start` and `end`. `computePlacement` is pure and unit tested: flip to the side with more room, shift along the anchor, logical sides swapped in RTL. `position` places synchronously on bind, then checks each animation frame while something moves, sleeps after a few still frames, and wakes on scroll, resize, DOM changes, input, loads and animation starts, with a 500 ms slow check for anything else. It only writes values that changed, and measures at 0,0 first so popups inside transformed containers land right. It sets `data-side`, `data-align`, `--available-height`, `--available-width`, `--anchor-width`, `--anchor-height` and `--transform-origin`. The two `--available-*` variables are registered as not inherited, so a scroll restyles the popup and not every item in it; a child that needs them copies the value on the popup. Extend it there rather than adding a library.
- **Presence:** `mounted` is render state, separate from `open`. `createPopup` calls `animateIn(el)` on bind and `animateOut(el, done)` on close, which has a timeout and sets `inert` while exiting. Core writes a part's state attribute before `animateOut`, so exit keyframes keyed on `data-closed` play; a new part that animates out does the same.
