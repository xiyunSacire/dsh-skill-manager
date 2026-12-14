# Changelog

## [0.5.0] — 2026-12-14

### Added
- 面板小贴士下方新增「📂 在资源管理器中显示」（en: *Show in Explorer*）按钮。
  点击后调用新的 `skillManager.reveal` Remote 端点，由 host 半用系统文件管理器
  打开用户技能目录 `$DSH_HOME/skills`（默认 `~/.dsh/skills`）：Windows 走
  `explorer.exe`，macOS 走 `open`，Linux 走 `xdg-open`；目录不存在时先创建，
  不会出现“点了没反应”的空目录情况。

## [0.4.1] — 2026-12-01

### Fixed
- **不再把 DSH 宿主自带的包声明为 `dependencies`。** `@deepseek-ai/cordis`、
  `@deepseek-ai/dsh-typert-protocol` 与 `zod` 移入 `peerDependencies`，`zod` 放宽为
  `^3.23.8 || ^4.0.0`。此前它们会被重复安装到插件目录，运行时 `import` 命中的是旧副本
  （cordis 4.0.4 / dsh-typert-protocol 0.2.0-rc.2 / zod 3.25.76），与宿主提供的版本
  （4.1.0 / 0.2.2-rc.5 / 4.4.3）并存，存在"同一宿主里出现两个实例"的干扰风险，
  Typert 尤其会表现为远端 404 或类型不匹配。
- `dependencies` 现为空：插件不再自带任何运行时 npm 依赖，完全依赖宿主提供的 peer。
- 三个包保留在 `devDependencies`，使 `autoInstallPeers=false` 的本仓库仍可
  `typecheck` 与构建；`pnpm-lock.yaml` 已同步。

### Notes
- 兼容性范围未变：`cordis ^4.0.4`、`dsh-typert-protocol ^0.2.0-rc.2`，覆盖 DSH 0.2.x
  这一代宿主（实测 0.2.2-rc.5 / cordis 4.1.0）。

## [0.4.0] — 2026-10-10

### Changed
- **Migrated to `@deepseek-ai` 0.2.0-rc.2**（DSH desktop 2.0.17）。Typert strict codec 从
  `{ mode:'strict', typeSymbol, schema: z.any() }` 改为
  `{ mode:'strict', typeSymbol, create: () => z.any() }`（0.2.x 的 `dsh-typert-registry`
  要求 `create()` 工厂，否则 host 构造抛 `strict codec has no create() factory`）。
- 依赖对齐 0.2.0-rc.2（cordis 4.0.4）。
- 移除 0.2.x 已删除的 `@deepseek-ai/dsh-client-runtime`（`dsh.client.inject` 与 peerDeps）。

## [0.3.0] — 2026-08-29

### Changed
- **Renamed package to `dsh-skill-manager`** (it manages the DSH skill system).
- `list` now scans `~/.dsh/skills` directly (directory bundles + flat `.md`, minimal frontmatter description
  parsing) instead of `ctx.skills.list()`, which returned empty in the plugin context. No dependency on the
  skill registry; verified locally against the real directory.
- Fixed the v2 row layout (a leftover v1 grid squeezed rows into a 28px column — descriptions are now fully
  visible and wrap).

All notable changes to **dsh-skill-manager** are documented here.

## [0.2.0] — 2026-08-29

### Changed (v2: manage the REAL skill directory)
- **The plugin now manages the actual DSH skill directory (`~/.dsh/skills`)**
  instead of a private store. `list` returns the authoritative `ctx.skills`
  registry view (the same skills DSH loads into every session); `delete`
  removes a skill from the user skills directory (bundled/project skills are
  protected).
- **Features simplified to view + delete** per user request: scope
  (global/project/session), tags, create/edit, and JSON/Markdown
  import/export were removed. New skills are created through the Agent flow
  documented in the `dsh-skill-management` skill — the panel shows a tip pointing
  there.
- Storage model note: skills live per-installation (`$DSH_HOME/skills`,
  shared across profiles), matching how real skills behave.

## [0.1.1] — 2026-08-29

### Fixed
- **Double-envelope RPC crash**: host Remote methods returned a `{ ok, value }`
  envelope while the Typert Gateway wraps results itself, so the client received
  `result.value` = the inner envelope and `result.value.memories` was `undefined`
  — the panel crashed during render (`Cannot read properties of undefined
  (reading 'length')`) and the slot entry (sidebar button) disappeared with the
  fiber. Host methods now return bare business values; business failures throw.
- **Host build**: switched from tsdown to **esbuild** for the Node half.
  tsdown/rolldown emitted TypeScript standard decorators (`@Remote`) verbatim,
  which Node cannot parse (`Invalid or unexpected token` at loader import).
  esbuild lowers decorators to `__decorateClass` helpers and inlines `.ts`
  relative imports into a single `lib/index.mjs`.
- **Typert dispatch across module instances**: the `@Remote` marker table is
  module-private state in `dsh-typert-protocol`; the profile's copy and the
  app's copy are different module instances, so the Gateway could not see the
  markers (every RPC returned HTTP 404). The host now registers STRICT
  invocation descriptors into `ctx.typert` (`typert.register(...)`), which the
  Gateway dispatches through without reflection.
- **Client namespace access**: `ctx.remote.memoryManager` (dotted property)
  requires the namespace to be injected into the fiber; self-mounted namespaces
  cannot be injected (deadlock). Switched to `ctx.get('remote.memoryManager')`.
- **Idempotent slot registration**: `slots.inject` re-runs its callback when the
  slot declaration epoch changes; a second `register()` for the same id threw
  and slots.inject escalated it as an unhandled microtask error (fiber crash).
  The sidebar entry registration is now guarded.
- **Peer dependencies**: `dsh-storage-domain` declares `dsh-storage` /
  `dsh-invariants` as peers; profiles with `autoInstallPeers: false` (the DSH
  default template) must enable it or install the peers explicitly.
- Defensive `Array.isArray` guard on the list response before it enters state.

### Changed
- Sidebar entry is text-only (the 🧠 icon was removed for aesthetics).
- `package.json` exports/types align with the esbuild output (`.mjs` / `.d.ts`).

## [0.1.0] — 2026-08-18

### Added
- Initial plugin: sidebar「技能管理」entry (registered into
  `sidebar.footer.action`), full-screen management panel, CRUD + bulk delete,
  JSON/Markdown import/export, scope filter + search, zh/en locales, DSH
  theme-token styling.
- Host half: `skillManager` Typert Remote service over a `memory_manager`
  storage domain (`~/.dsh/storages/memory_manager.json`).
- Client bundle built to the `window.__ModuleLoader__.load({ id, factory })`
  handoff format consumed by `dsh-client-modules`.
