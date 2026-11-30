---
tags: [prisma, orm, typescript, database, postgresql, mysql, sqlite, mongodb, extensions, agent-skills]
created: 2026-11-30
source: "https://github.com/prisma/orm（原始剪藏：raw/2026-11-30-prisma-orm.md）"
---

# Prisma ORM（`prisma/orm`）

Prisma 的 TypeScript ORM：用可读的 TypeScript 查询代替手写 SQL，覆盖 PostgreSQL、MongoDB、SQLite、MySQL、MariaDB 等数据库；当前主线 **Prisma 8** 是一次 TypeScript 重写，核心被刻意做小，数据库支持、功能都通过公开的扩展 SPI 实现，并且把 skill 随包分发给 AI 编码 Agent。

> 仓库：Apache-2.0 · TypeScript · 剪藏时约 47.8k stars / 2.6k forks / 2.7k open issues · 创建于 2019-06-20 · 剪藏当天仍有 push
> 状态（README，2026-11-30）：**Prisma 8 为 release candidate，正式版预计 4–8 周内发布**；Prisma 7 维护在 `v7` 分支，8.0 之后再维护 18 个月

## 核心概念

- **Contract（契约）**：项目的数据模型是源头。`orm init` 会生成 `prisma.config.ts`、起始 contract 与 `src/prisma/db.ts`，查询和类型都从它推导
- **Minimal core + SPI**：Prisma 8 核心很小；包括 Postgres 支持本身在内，都建立在同一套公开扩展 SPI 上，第三方可以接入同样的层
- **Extension（扩展）**：通过 `using-extensions` 注册，已有 pgvector、PostGIS、Supabase、arktype JSON、citext 等官方/生态包
- **Maturity level（成熟度）**：8.0 起每个包都标注成熟度（GA / Early Access 等），用来判断可依赖程度
- **Agent-first 分发**：`npx prisma skills sync` 把每个工作流一个 `SKILL.md` 装进 `.claude/`、`.cursor/`、`.agents/`、`.devin/` 等目录，顶层放一份 `prisma-8.md` primer；skill 随 npm 包发布，因此永远和项目里安装的版本一致

## 详细内容

### 快速上手

```bash
# 新项目：交互式脚手架，可选 Next.js / Hono / Nuxt / Astro / NestJS / SvelteKit / TanStack Start / Elysia
npm create prisma

# 已有项目：在仓库根目录
npx prisma orm init
npx prisma skills sync
```

前置要求：Node.js 24+，以及 npm / pnpm / yarn 之一。`orm init` 只写 Prisma 相关文件，不改框架与构建配置。

### 支持的数据库（按 8.0 版本）

| 数据库 | 8.0 起的状态 | 备注 |
|--------|-------------|------|
| PostgreSQL | Generally Available | 唯一 GA 的数据库 |
| MongoDB | Early Access | — |
| SQLite | Early Access | — |
| MySQL | Early Access | 需 MySQL 8.4+，包 `@prisma/orm-mysql` |
| MariaDB | Early Access | 需 MariaDB 10.11+，包 `@prisma/orm-mariadb` |

仓库的 `scorecard.md` 列出 PostgreSQL / SQLite / MongoDB 的功能覆盖差距，未覆盖 MySQL 与 MariaDB。

### 扩展生态

- `@prisma/orm-extension-pgvector`：向量列与相似度检索
- `@prisma/orm-extension-postgis`：几何列与地理查询
- `@prisma/orm-extension-supabase`：Supabase 的 auth / storage 表与角色绑定客户端（8.0 起 Early Access）
- `@prisma/orm-extension-arktype-json`：用 arktype schema 校验 JSON 列
- `@prisma/orm-postgres-contrib`：PostgreSQL contrib 模块包，首个是 `citext`
- `@cipherstash/stack-prisma`：可搜索加密与数据级访问控制（第三方）

### 随包 Agent Skills 的工作方式

- 顶层 `prisma-8.md` 是给任何 Agent 先读的入口；具体工作流（改 contract、写查询、反馈问题等）各有一个 `SKILL.md`
- 反馈流程：`prisma-8` skill 会起草结构化 GitHub issue，或给出 Discord 链接，提交前由用户确认
- 这与 [[agent-skills]] 描述的范式一致：渐进式加载、按触发条件自动选择 skill，而不是把所有 API 文档塞进上下文
- 对照 [[ui-sdk]]：同样是「库随包带 skill、skill 描述的版本即已安装版本」的做法，前者作用于数据层，后者作用于 UI 行为层

### 贡献方式

- 小改动可直接 PR；**实质性改动请先开 issue**，团队会先根据 [vision](https://github.com/prisma/orm/blob/main/docs/design/00-purpose/vision.md) 与 steering list 给出方向反馈
- 安全问题走 SECURITY.md 中的私密漏洞报告流程，不要公开提 issue
- 提交需 DCO signoff，见 CONTRIBUTING.md

## 与其它文章的关系

- 数据模型的「先定义契约、再派生运行时」思路与 [[json-schema-dynamic-data-model]] 相近：后者把 JSON Schema 编译成动态数据模型运行时，Prisma 则把 contract 编译成类型化的查询客户端
- Prisma 8 的 arktype 扩展与 [[standard-json]] 所覆盖的 ArkType / Standard Schema 生态有交集，可对照看 schema 库如何接入数据层
- 面向 Agent 设计 API 的取向（小而一致的表面、可随包分发的 skill）与 [[ui-sdk]]、[[agent-skills]] 是同一类设计选择

## 注意事项

- **版本分叉**：Prisma 8 仍是 RC，README 明确说新项目从 8 开始，已有 Prisma 7 应用可渐进迁移；查资料时注意区分 `v7` 分支与 `main`
- **数据库差异**：8.0 起只有 PostgreSQL 是 GA，其它库的功能与 API 稳定性都低于 PostgreSQL
- **README 是厂商自述**：stars、成熟度与路线图都以官方文档为准，本文不做独立验证

## 相关链接

- [[agent-skills]] — Agent Skill 的结构与渐进式加载，Prisma 8 的 `SKILL.md` 分发即属此范式
- [[ui-sdk]] — 同样「为 Agent 设计 + 随包 skill」的库，但作用于 UI 行为层
- [[json-schema-dynamic-data-model]] — 把 schema 编译为动态数据模型运行时的架构思路
- [[standard-json]] — Standard Schema / ArkType 等 schema 生态的统一转换层

## 参考

- 仓库：[github.com/prisma/orm](https://github.com/prisma/orm) · 文档：[prisma.io/docs/orm](https://www.prisma.io/docs/orm) · 博客：[prisma.io/blog](https://www.prisma.io/blog)
- 原始剪藏：`raw/2026-11-30-prisma-orm.md`
