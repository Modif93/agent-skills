---
name: sveltekit-fsd-lite
description: >
  Apply FSD-Lite, a SvelteKit-oriented Feature-Sliced Design variant. Use when
  organizing SvelteKit projects with routes, widgets, features, entities, and
  shared layers; deciding where Svelte components, load functions, stores,
  actions, API code, business logic, assets, and shadcn-svelte UI should live;
  configuring SvelteKit aliases; enforcing lower-layer imports, slice public
  APIs, shared segment APIs, kebab-case Svelte filenames, PascalCase component
  exports, and Svelte 5 Runes TypeScript conventions.
---

# FSD-Lite for SvelteKit

FSD-Lite is a SvelteKit-specific adaptation of Feature-Sliced Design. It keeps
SvelteKit's file-based `src/routes/` as the application entry and page layer,
then adds FSD-style lower layers for reusable composition and domain code.

Use this skill for SvelteKit frontend architecture tasks: new feature placement,
folder refactoring, slice decomposition, public API design, import boundary
checks, Svelte component naming, shared UI placement, SvelteKit alias setup, and
Svelte 5 Runes conventions.

When applying this skill, prefer small, local decisions over architectural
ceremony. FSD-Lite is a placement and dependency discipline, not a requirement to
extract every component into a slice.

---

## Operating Workflow

1. **Inspect the existing project first.** Check `src/routes`, existing layer
   folders, aliases, component naming, and any established conventions before
   proposing changes.
2. **Classify by ownership and reuse.** Decide whether code is route-local,
   widget-level, feature-level, entity-level, or shared infrastructure.
3. **Preserve framework conventions.** SvelteKit route files, load functions,
   form actions, server-only modules, and layouts stay where SvelteKit expects
   them unless there is a clear reason to extract supporting code.
4. **Enforce import direction.** Higher layers may import lower layers; lower
   layers must not import higher layers; sibling slices should not cross-import.
5. **Expose public APIs deliberately.** Slices export through `index.ts`; shared
   exposes segment/component APIs rather than one global barrel.
6. **Make minimal migrations.** Move only code with a clear boundary and update
   imports/tests together. Avoid large folder reshuffles unless the user asks for
   a migration.
7. **Report decisions.** Explain why each moved or created file belongs in its
   chosen layer.

---

## 1. Layer Model

FSD-Lite merges the classic FSD `app` and `pages` layers into SvelteKit's
`routes/` layer.

```text
Layer order: higher → lower imports are allowed

routes/     → SvelteKit app initialization, layouts, routing, page composition
widgets/    → Large independent UI blocks composed from features/entities/shared
features/   → Reusable user scenarios and interactions
entities/   → Business entities and reusable domain model code
shared/     → Project-wide reusable infrastructure and UI primitives
```

### Classic FSD vs FSD-Lite

```text
Classic FSD:  app → pages → widgets → features → entities → shared
FSD-Lite:     routes → widgets → features → entities → shared
```

`routes/` owns SvelteKit route files and page-level composition. Do not create a
separate FSD `app/` or `pages/` layer in SvelteKit unless the project explicitly
chooses a different architecture.

---

## 2. Core Import Rule (MUST)

A module may import only from layers below it.

```text
routes   may import widgets, features, entities, shared
widgets  may import features, entities, shared
features may import entities, shared
entities may import shared
shared   imports no FSD layer above itself
```

Same-layer cross-imports between different slices are prohibited by default.
If two slices on the same layer need each other, merge them, move shared logic
lower, or compose them from a higher layer. Read
`references/cross-import-patterns.md` when resolving such cases.

```svelte
<script lang="ts">
  // ✅ feature → entity/shared
  import { DeviceCard } from '@/entities/device';
  import { Button } from '@/shared/ui/button';

  // ❌ feature → feature cross-import
  import { OperationPanel } from '@/features/operation-panel';
</script>
```

---

## 3. Decision Framework

When adding or moving code, decide by ownership and reuse.

1. **Is it route-specific or used by one page only?**
   - Keep it inside the relevant `src/routes/...` route directory.
   - SvelteKit route-local components, form actions, load functions, route-local
     validation, and one-off UI belong here.

2. **Is it a large independent UI block?**
   - Put it in `widgets/<slice>/` only when it is reusable or meaningfully
     separates a large page section.
   - Examples: `ribbon-menu`, `footer-bar`, `dock-component`, `sidebar`.

3. **Is it a reusable user scenario/action?**
   - Put it in `features/<slice>/`.
   - Examples: `panel-map`, `dialog-device`, `control-set-operation`, reusable
     search form, login form used in multiple surfaces.

4. **Is it a reusable business concept/domain model?**
   - Put it in `entities/<slice>/`.
   - Examples: `military-symbol`, `operation-device`, `scenario`, `user`,
     `product`.

5. **Is it project-wide infrastructure with no feature/domain ownership?**
   - Put it in `shared/`.
   - Examples: shadcn-svelte UI primitives, common UI kit, generic utilities,
     API client primitives, global store interfaces, route constants, i18n,
     env/config helpers.

**Default:** keep code close to the SvelteKit route that uses it. Extract to
`widgets`, `features`, or `entities` only when the boundary is clear.

---

## 4. Layer Responsibilities

### 4-1. Routes Layer: `src/routes/`

SvelteKit's file-based routing is the top layer and has priority over FSD
structure.

Belongs in `routes/`:

- `+layout.svelte`, `+layout.ts`, `+layout.server.ts`
- `+page.svelte`, `+page.ts`, `+page.server.ts`
- `+server.ts`, `+error.svelte`, route-local snapshots/options
- App initialization expressed through layouts
- Global styles/theme/provider wiring when it is naturally attached to root
  layout files
- Page-level composition of widgets/features/entities/shared
- Route-local UI and logic that is not reused elsewhere

Do not create custom router configuration outside SvelteKit's routing model.
SvelteKit routing conventions win over FSD purity.

### 4-2. Widgets Layer: `src/widgets/`

Widgets are comparatively large, independent UI blocks. They may combine several
features, entities, and shared components.

Use widgets for:

- Header, footer, sidebar, dock, ribbon menu
- Dashboard sections or panels that are reused or form a stable large block
- Router-like UI blocks with their own loading/error/empty states

Avoid widgets when:

- The block is used only once and is simply page content → keep in `routes/`.
- The block is a small primitive component → `shared/ui/`.

### 4-3. Features Layer: `src/features/`

Features are user-centered scenarios or interactions. They usually coordinate
one or more entities.

Use features for:

- Forms, search bars, dialogs, controls, command panels
- Actions such as login, add-to-cart, toggle-like, set-operation
- Behavior that a new team member can read to understand what users can do

Feature segments commonly include:

```text
features/<feature-name>/
  ui/       → interactive UI components
  model/    → local state, validation, schemas, business flow logic
  api/      → requests directly owned by this feature
  config/   → feature flags or feature-specific settings
  index.ts  → slice public API
```

### 4-4. Entities Layer: `src/entities/`

Entities represent core business concepts. They are lower than features and
widgets, so changes can affect many consumers. Keep entities focused.

Entity segments commonly include:

```text
entities/<entity-name>/
  model/    → domain types, state, schemas, domain logic
  api/      → entity-related requests when truly owned by the entity
  ui/       → reusable visual representation of the entity
  index.ts  → slice public API
```

Entity UI should stay reusable and receive behavior through props/snippets/events
rather than owning page-specific flows.

### 4-5. Shared Layer: `src/shared/`

Shared has **no slices**. It consists of segments only.

Common shared segments:

```text
shared/
  ui/       → project-wide UI components (shadcn-svelte recommended)
  lib/      → focused reusable utilities and project-wide common types
  hooks/    → project-wide hooks/helpers
  stores/   → project-wide Svelte stores or store abstraction interfaces
  api/      → API client primitives and generic request helpers
  config/   → env, global feature flags, constants
  routes/   → route constants/patterns
  i18n/     → translation setup and global strings
```

Shared must not contain feature-specific workflows or domain business rules.

---

## 5. Public API Rules

### Slices: export through `index.ts`

Every slice in `widgets`, `features`, and `entities` exposes its external API
through `index.ts`. External consumers import from the slice root.

```ts
// features/user-info-dialog/index.ts
import UserInfoDialog from './ui/user-info-dialog.svelte';

export { UserInfoDialog };
export type { UserInfoDialogProps } from './model/user-info-dialog';
```

```svelte
<script lang="ts">
  // ✅ external import through public API
  import { UserInfoDialog } from '@/features/user-info-dialog';

  // ❌ bypasses slice boundary
  import UserInfoDialog from '@/features/user-info-dialog/ui/user-info-dialog.svelte';
</script>
```

### Shared: segment-level public APIs

Shared has no slices. Prefer importing from the specific shared segment or
component package, not from a top-level `@/shared` barrel.

```svelte
<script lang="ts">
  import { Button } from '@/shared/ui/button';
</script>
```

For tree shaking, do not create a giant `shared/index.ts` that re-exports all
shared code.

---

## 6. Naming Rules

- Svelte component filenames use **kebab-case**: `user-info-dialog.svelte`,
  `user-info-panel.svelte`.
- Imported/exported Svelte components use **PascalCase**:

```ts
import UserInfoDialog from './ui/user-info-dialog.svelte';
export { UserInfoDialog };
```

- Slice names and folders use kebab-case: `user-info`, `organization`.
- Segment names should state responsibility. Prefer `ui`, `model`, `api`, `lib`,
  `config`, `routes`, `i18n` over vague catch-alls.
- Avoid dumping unrelated code into `utils`, `helpers`, `components`, or `types`.
  If a `lib/` segment is needed, keep each file focused on one topic and add a
  README when scope is not obvious.

---

## 7. SvelteKit Alias Setup

SvelteKit defaults to `$lib`. FSD-Lite projects should add layer aliases in
`svelte.config.js` or `svelte.config.ts`.

```js
import { vitePreprocess } from '@sveltejs/vite-plugin-svelte';

/** @type {import('@sveltejs/kit').Config} */
const config = {
  preprocess: vitePreprocess(),
  kit: {
    alias: {
      '@/shared': 'src/shared',
      '@/features': 'src/features',
      '@/widgets': 'src/widgets',
      '@/entities': 'src/entities'
    }
  }
};

export default config;
```

Usually do not alias `routes/`; route files are framework entry points, not a
lower layer for consumers.

---

## 8. Svelte 5 + TypeScript Rules

Assume Svelte 5 Runes and TypeScript for all `.svelte` files unless the project
explicitly uses a different mode.

```svelte
<script lang="ts">
  type MyProps = {
    aaa: string;
    bbb: number;
    ccc?: boolean;
  };

  let { aaa, bbb, ccc = $bindable(false) }: MyProps = $props();
</script>
```

Use `$state`, `$derived`, `$effect`, `$props`, and `$bindable` according to
Svelte 5 rules. If a task is primarily about runes/reactivity, also use the
`svelte-runes` skill when available.

---

## 9. Quick Placement Table

| Scenario | Recommended location |
| --- | --- |
| Root layout, theme, provider wiring | `src/routes/+layout.svelte` or route-local layout files |
| Page route component | `src/routes/<route>/+page.svelte` |
| Page-only section/component | `src/routes/<route>/...` colocated with the route |
| Reusable header/sidebar/dock | `src/widgets/<widget-name>/` |
| Reusable user action/form/dialog | `src/features/<feature-name>/` |
| Business concept/domain model | `src/entities/<entity-name>/` |
| Entity card/avatar/badge reused across pages | `src/entities/<entity-name>/ui/` |
| Project-Wide Button/Select/Dialog UI | `src/shared/ui/<component>/` |
| Generic utility | `src/shared/lib/<topic>.ts` |
| API client base/fetch wrapper | `src/shared/api/` |
| Feature-specific request | `src/features/<feature-name>/api/` |
| Entity-owned request/domain query | `src/entities/<entity-name>/api/` |
| Svelte store abstraction used app-wide | `src/shared/stores/` or focused `src/shared/<segment>/` |

---

## 10. Anti-patterns

Avoid these unless the project has a documented reason:

- Creating FSD `app/` and `pages/` layers in addition to SvelteKit `routes/`.
- Moving single-use route UI into `widgets` or `features` prematurely.
- Importing from a slice's internal `ui/`, `model/`, or `api/` from outside.
- Cross-importing sibling features/widgets/entities.
- Putting domain business logic in `shared/`.
- Creating a top-level `@/shared` barrel for all shared segments.
- Naming Svelte files in PascalCase while the project follows kebab-case.
- Creating vague folders such as `components`, `helpers`, `utils`, or `types`
  when a more focused segment/file name is possible.
- Adding a global store framework when Svelte stores/runes or route data flow are
  sufficient.

---

## 11. Conditional References

This skill follows progressive disclosure: keep `SKILL.md` as the core rules and
read reference files only when the specific situation applies.

- **Creating, reviewing, or reorganizing FSD-Lite folders/layers/slices**:
  read `references/layer-structure.md`.
- **Configuring SvelteKit integration, route files, load/actions, aliases, or
  server/client boundaries**: read `references/framework-integration.md`.
- **Resolving same-layer imports, slice dependencies, or composition problems**:
  read `references/cross-import-patterns.md`.
- **Deciding whether to create entities or avoid excessive domain extraction**:
  read `references/excessive-entities.md`.
- **Placing images, icons, fonts, PDFs, stylesheets, or public assets**:
  read `references/asset-handling.md`.
- **Migrating from classic FSD, `$lib`/routes-only SvelteKit, or a custom
  structure to FSD-Lite**: read `references/migration-guide.md`.
- **Looking for concrete SvelteKit/Svelte examples for public APIs, props,
  stores, API clients, and feature/entity slices**:
  read `references/practical-examples.md`.

---

## 12. Response Pattern

When completing an FSD-Lite task, summarize:

- Which files or folders were created, moved, or intentionally left route-local.
- The layer decision for each notable change.
- Any import-boundary or public-API rule that was fixed or should be monitored.
- Any SvelteKit-specific constraint, such as server/client boundaries or route
  file placement.
- Validation run, or why validation was not run.

For advisory-only answers, provide a concise placement recommendation and the
reasoning. If the correct layer depends on expected reuse or ownership, state the
assumption explicitly.
