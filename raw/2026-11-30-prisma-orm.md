---
url: "https://github.com/prisma/orm"
clipped: 2026-11-30
title: "prisma/orm — The Prisma ORM: write your application in TypeScript with human-readable queries instead of SQL"
---

# prisma/orm（Prisma ORM）

The Prisma ORM: write your application in TypeScript with human-readable queries instead of SQL. Host your database on Prisma Postgres and your app on Prisma Compute.

## 仓库元数据（GitHub API，剪藏时）

- 仓库：https://github.com/prisma/orm · 主页：https://www.prisma.io
- Stars 47813 · Forks 2634 · Open issues 2748 · Watchers 47813 · Subscribers 301
- 语言：TypeScript · 许可：Apache-2.0 · 默认分支：main · 体积约 325 MB
- 创建：2019-06-20 · 最近 push：2026-11-30
- Topics：cockroachdb, database, javascript, loggy-core, loggy-terminal, mariadb, mongodb, mssql, mysql, nodejs, orm, postgres, postgresql, prisma, prisma-client, query-builder, sql-server, sqlite, sqlserver, typescript
- 备注：WebFetch 对仓库页只返回一句简介；下列 README 为从 raw.githubusercontent.com 下载的 main 分支源文件（2026-11-30）。

---

## 源文件：README.md（仓库首页）

> 来源：https://raw.githubusercontent.com/prisma/orm/main/README.md

> **Using Prisma 7?** It is maintained for eighteen months after release 8.0; [supported versions](./docs/oss/versioning.md#supported-versions) says what that covers. Its source lives on the [`v7` branch](https://github.com/prisma/orm/tree/v7) of this repository and its docs at [prisma.io/docs/orm/v7](https://www.prisma.io/docs/orm/v7).

> **Prisma 8 is a release candidate.** Release 8.0 is expected in the next four to eight weeks. Until then a release candidate may include breaking changes, and every release ships with an upgrade recipe that the `prisma-8` skill applies for you. The candidate is a complete implementation we stand behind: we treat bugs in it as urgent, and the risk you take on is a feature that is not built yet rather than churn. The [feature scoreboard](./scorecard.md) names every gap. New projects should start here. Existing Prisma 7 applications can migrate incrementally, and Prisma 7 stays maintained on the [`v7` branch](https://github.com/prisma/orm/tree/v7) for eighteen months after release 8.0. Star the repo, follow [@prisma on X](https://pris.ly/x), or read along on the [Prisma blog](https://www.prisma.io/blog).

**Prisma 8** is a TypeScript rewrite of Prisma ORM, designed to be **extensible**, **composable**, and **AI-agent friendly** by default. Read the [announcement](https://pris.ly/pn-announcement) or start with the [docs](https://www.prisma.io/docs/orm).

## Prerequisites

- Node.js 24 or newer
- A package manager (`npm`, `pnpm`, or `yarn`)

## Getting started

### 1. Scaffold a new project

The interactive scaffolder picks an app template (Next.js, Hono, Nuxt, Astro, NestJS, SvelteKit, TanStack Start, or Elysia) and wires Prisma 8 in with your chosen database (PostgreSQL or MongoDB):

```bash
npm create prisma
```

You finish with a runnable app, a starter contract, and the agent skills already installed. See the [create-prisma reference](https://www.prisma.io/docs/prisma-orm/create-prisma) for every template and flag, or follow the [PostgreSQL](https://www.prisma.io/docs/prisma-orm/quickstart/postgresql) and [MongoDB](https://www.prisma.io/docs/prisma-orm/quickstart/mongodb) quickstarts.

### 2. Or, add Prisma 8 to an existing project

Run this from your repo root:

```bash
npx prisma orm init
```

`orm init` writes `prisma.config.ts`, scaffolds a starter contract and `db.ts` under `src/prisma/`, installs the runtime, and emits the contract. It does not touch your framework or build setup. Then install the agent skills:

```bash
npx prisma skills sync
```

See the [`orm init`](https://www.prisma.io/docs/cli/orm-init) and [`skills`](https://www.prisma.io/docs/cli/skills) CLI references, or the guides for adding Prisma 8 to an existing [PostgreSQL](https://www.prisma.io/docs/prisma-orm/add-to-existing-project/postgresql) or [MongoDB](https://www.prisma.io/docs/prisma-orm/add-to-existing-project/mongodb) app.

### 3. Use your AI agent for everything Prisma 8

Both installers leave a top-level **`prisma-8.md`** primer at your project root for any agent to read first, and install one **`SKILL.md`** per workflow into the directories agent runtimes read:

- `.claude/skills/ /SKILL.md` — Claude Code
- `.cursor/skills/ /SKILL.md` — Cursor
- `.agents/skills/ /SKILL.md` — universal location for Copilot Agent and other runtimes
- `.devin/skills/ /SKILL.md` — Devin

Skills ship inside the Prisma packages your project installs, so they always describe the version in use. Your editor's AI assistant auto-loads the right skill when your prompt matches.

Just describe what you want. For example:

> *"Add a `posts` model with a relation to `users`, then write a query that loads each user's three most recent posts."*

The agent loads the `prisma-8` skill, opens its contract and queries references, then drives the change end-to-end.

For the full catalogue and what each skill covers, see [`skills/README.md`](./skills/README.md).

## Found a bug, missing a feature, or have a question for the team?

Ask your agent. The `prisma-8` skill's feedback flow drafts a structured GitHub issue or hands you a Prisma Discord link for live Q&A. You can review and confirm before anything is submitted.

## For extension authors

Prisma 8 has a minimal core. Everything around it, including Postgres support itself, is built on the same public SPI that's available to any author. If you've wanted to integrate your tool, your database, or your library with Prisma, this is the way in.

Extensions already shipping:

- **[`@prisma/orm-extension-pgvector`](https://www.npmjs.com/package/@prisma/orm-extension-pgvector)**: vector columns and similarity search.
- **[`@prisma/orm-extension-postgis`](https://www.npmjs.com/package/@prisma/orm-extension-postgis)**: geometry columns and geo queries.
- **[`@prisma/orm-extension-supabase`](https://www.npmjs.com/package/@prisma/orm-extension-supabase)**: Supabase auth and storage tables, role-bound clients. Early Access from release 8.0.
- **[`@prisma/orm-extension-arktype-json`](https://www.npmjs.com/package/@prisma/orm-extension-arktype-json)**: JSON columns validated by an arktype schema.
- **[`@prisma/orm-postgres-contrib`](https://www.npmjs.com/package/@prisma/orm-postgres-contrib)**: packs for the trusted PostgreSQL contrib modules, starting with `citext` case-insensitive text.
- **[`@cipherstash/stack-prisma`](https://www.npmjs.com/package/@cipherstash/stack-prisma)**: searchable encryption and data-level access control.

See [Using extensions](https://www.prisma.io/docs/orm/extensions/using-extensions) for how to install and register one. Want to ship your own? The **[call for extension authors](https://pris.ly/pn-extension-authors)** walks through the SPI, the layers your extension can hook into, and how the team features new extensions.

## Supported databases

From release 8.0, every package has a [maturity level](./docs/oss/versioning.md#maturity-levels), which tells you how far you can rely on it. Until then, every package is a release candidate.

- **PostgreSQL**: Generally Available from release 8.0
- **MongoDB**: Early Access from release 8.0
- **SQLite**: Early Access from release 8.0
- **MySQL**: Early Access from release 8.0, MySQL 8.4 and later ([`@prisma/orm-mysql`](./packages/9-public/@prisma/orm-mysql/README.md))
- **MariaDB**: Early Access from release 8.0, MariaDB 10.11 and later ([`@prisma/orm-mariadb`](./packages/9-public/@prisma/orm-mariadb/README.md))

See the [feature scoreboard](./scorecard.md) for what PostgreSQL, SQLite and MongoDB support today; it does not yet cover MySQL or MariaDB.

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for setup, commands, DCO signoff, and PR expectations. For substantive changes, please open an issue first so we can give direction-fit feedback before you invest implementation time. The [vision](./docs/design/00-purpose/vision.md) says where Prisma 8 is going, and the [steering list](./docs/architecture%20docs/ADR-INDEX.md#steering-list) names requests we have already answered, with what to use instead.

Security issues: follow the Private Vulnerability Reporting flow in [SECURITY.md](./SECURITY.md). Please do not file them as public issues.

## Community

Built something with Prisma 8? Tag [@prisma](https://pris.ly/x) on X. The best community builds get a shout-out and a link here.

- **Discord**: Talk to us in [Discord](https://pris.ly/discord)
- **X**: [@prisma](https://pris.ly/x)
- **Blog**: [prisma.io/blog](https://www.prisma.io/blog)

## License

Apache 2.0. See [LICENSE](./LICENSE).
