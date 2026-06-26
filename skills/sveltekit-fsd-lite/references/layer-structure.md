# FSD-Lite Layer Structure Reference

Use this reference when creating, reviewing, or reorganizing folders in a
SvelteKit project that follows FSD-Lite.

---

## Canonical Structure

```text
src/
  routes/       ← SvelteKit routing, layouts, pages, route-local logic
  widgets/      ← Large independent UI blocks
  features/     ← User scenarios and interactions
  entities/     ← Business entities and domain models
  shared/       ← Reusable infrastructure, UI primitives, utilities
```

FSD-Lite intentionally does **not** add classic FSD `app/` and `pages/` layers.
SvelteKit's `src/routes/` handles both app initialization and page composition.

---

## `routes/` Layer

SvelteKit file-based routing has priority. Keep route files where SvelteKit
expects them.

```text
src/routes/
  +layout.svelte
  +layout.server.ts
  +page.svelte
  dashboard/
    +page.svelte
    +page.server.ts
    device-list.svelte       ← route-local component
    model/
      dashboard-state.ts     ← route-local state/logic
  scenario/[id]/
    +page.svelte
    +page.ts
    scenario-toolbar.svelte  ← local to this route
```

Belongs here:

- `+page.svelte`, `+page.ts`, `+page.server.ts`
- `+layout.svelte`, `+layout.ts`, `+layout.server.ts`
- `+server.ts`, `+error.svelte`
- Route-specific UI, validation, actions, load data, and composition
- One-off page sections that are not reused

A route may import from all lower layers:

```svelte
<script lang="ts">
  import { AppSidebar } from '@/widgets/app-sidebar';
  import { DeviceDialog } from '@/features/device-dialog';
  import { DeviceCard } from '@/entities/device';
  import { Button } from '@/shared/ui/button';
</script>
```

---

## `widgets/` Layer

Widgets are large, independent UI blocks. They can contain their own `ui`,
`model`, `api`, and `config` segments.

```text
src/widgets/
  ribbon-menu/
    ui/
      ribbon-menu.svelte
      ribbon-section.svelte
    model/
      ribbon-menu.ts
    index.ts
  dock-component/
    ui/
      dock-component.svelte
    model/
      dock-state.svelte.ts
    index.ts
```

Use widgets for headers, footers, sidebars, dock panels, dashboard panels, or
large composite blocks. If a block is only page content for one route, keep it
in `routes/`.

---

## `features/` Layer

Features represent user scenarios and interactions.

```text
src/features/
  dialog-device/
    ui/
      dialog-device.svelte
      device-form.svelte
    model/
      device-form-schema.ts
      dialog-device.svelte.ts
    api/
      save-device.ts
    index.ts
  control-set-operation/
    ui/
      control-set-operation.svelte
    model/
      operation-command.ts
    index.ts
```

A feature can import from `entities` and `shared`, but not from another feature.
If two features need to work together, compose them in `routes/` or `widgets/`.

---

## `entities/` Layer

Entities represent domain concepts and reusable domain models.

```text
src/entities/
  operation-device/
    model/
      operation-device.ts
      operation-device-schema.ts
    api/
      get-operation-device.ts
    ui/
      operation-device-card.svelte
    index.ts
  scenario/
    model/
      scenario.ts
    index.ts
```

Use entity UI for reusable visual representation of a domain object. Keep it
behavior-light; inject page/feature-specific behavior through props, snippets,
events, or callbacks.

---

## `shared/` Layer

Shared has no slices. Organize by segments and focused subfolders.

```text
src/shared/
  ui/
    button/
      button.svelte
      index.ts
    select/
      select.svelte
      select-trigger.svelte
      select-content.svelte
      index.ts
  lib/
    date/
      format-date.ts
      index.ts
    text/
      truncate.ts
      index.ts
  api/
    client.ts
    request.ts
  stores/
    theme.ts
  config/
    env.ts
  routes/
    paths.ts
  i18n/
    messages.ts
```

For shared UI packages such as shadcn-svelte components, expose each component
package through its own `index.ts`:

```svelte
<script lang="ts">
  import { Button } from '@/shared/ui/button';
  import { Select, SelectTrigger } from '@/shared/ui/select';
</script>
```

Avoid a top-level `src/shared/index.ts` that re-exports everything.

---

## Segment Meanings

| Segment | Purpose |
| --- | --- |
| `ui/` | Svelte components, visual composition, component-local styles |
| `model/` | State, schemas, domain logic, validation, runes/store modules |
| `api/` | Requests and backend integration owned by the slice |
| `lib/` | Slice-internal or shared focused utilities |
| `config/` | Feature flags, env wrappers, configuration values |
| `routes/` | Route constants/patterns, not SvelteKit route files |
| `i18n/` | Translation setup/messages |
| `stores/` | Project-wide Svelte stores or store abstraction interfaces |

Segment names should communicate responsibility. Avoid generic dumping grounds.

---

## Public API Pattern

For `widgets`, `features`, and `entities`, each slice exports through `index.ts`.

```ts
// src/entities/scenario/index.ts
export type { Scenario } from './model/scenario';
export { normalizeScenario } from './model/scenario';

import ScenarioCard from './ui/scenario-card.svelte';
export { ScenarioCard };
```

External consumers import from the slice root:

```ts
import { ScenarioCard, type Scenario } from '@/entities/scenario';
```

Internal files within the same slice may use relative imports.

---

## Naming

- Svelte files: `kebab-case.svelte`
- Component imports/exports: `PascalCase`
- Slice folders: `kebab-case`
- Files inside `model`, `api`, and `lib`: name by topic/domain, not by vague
  technical role.

```text
// Prefer
model/operation-device.ts
api/get-operation-device.ts
lib/format-coordinate.ts

// Avoid when it becomes a dump
model/types.ts
lib/utils.ts
helpers.ts
components/
```
