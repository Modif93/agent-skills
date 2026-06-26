# SvelteKit Integration Reference

Use this reference for SvelteKit-specific FSD-Lite setup: route files, aliases,
load functions, form actions, server/client boundaries, and stores.

---

## Directory Placement

Place FSD-Lite layers under `src/`:

```text
src/
  routes/       ← SvelteKit route layer; always present
  widgets/      ← optional
  features/     ← optional
  entities/     ← optional
  shared/       ← reusable foundation
```

Do not add classic FSD `src/app/` and `src/pages/` layers for SvelteKit. Root
layout and page composition live in `src/routes/`.

---

## Alias Configuration

SvelteKit defaults to `$lib`. FSD-Lite uses layer aliases for lower layers.

```js
// svelte.config.js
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

Usually avoid aliasing `routes/` because route files are the top layer and
SvelteKit owns their structure.

---

## Route Files

SvelteKit route files stay in `src/routes/`:

```text
src/routes/
  +layout.svelte
  +layout.server.ts
  +page.svelte
  devices/
    +page.svelte
    +page.server.ts
    +error.svelte
  api/devices/
    +server.ts
```

Route files can import from `widgets`, `features`, `entities`, and `shared`.
Lower layers must not import from `routes/`.

---

## Load Functions and Form Actions

### Route-specific data

Keep route-specific `load` functions and actions in the route file:

```ts
// src/routes/devices/+page.server.ts
import { fail } from '@sveltejs/kit';
import { getDevices } from '@/entities/operation-device';
import { saveDevice } from '@/features/dialog-device';

export const load = async () => {
  return { devices: await getDevices() };
};

export const actions = {
  save: async ({ request }) => {
    const formData = await request.formData();
    const result = await saveDevice(formData);

    if (!result.ok) return fail(400, result);
    return result;
  }
};
```

### Reusable request or domain logic

Move reusable work below the route:

- Feature-specific command/action → `features/<name>/api` or `model`
- Entity domain query → `entities/<name>/api` or `model`
- Generic fetch wrapper/client → `shared/api`

Do not move SvelteKit's `load` function itself into lower layers unless the
project has a deliberate wrapper pattern. SvelteKit route files are the public
entry point for route data flow.

---

## Server-Only Boundaries

SvelteKit distinguishes server-only files by filename and location:

- `+page.server.ts`, `+layout.server.ts`, `+server.ts`
- `$lib/server` or any project server-only convention
- Files ending in `.server.ts` when used consistently

In FSD-Lite, if a slice has both browser-safe and server-only exports, avoid
exporting server-only code from the browser-facing `index.ts`.

```text
src/entities/report/
  model/
    report.ts
  api/
    get-report.server.ts
  index.ts          ← browser-safe exports
  index.server.ts   ← server-only exports
```

```ts
// src/entities/report/index.ts
export type { Report } from './model/report';

// src/entities/report/index.server.ts
export { getReport } from './api/get-report.server';
```

Then import server-only APIs only from server route files:

```ts
// src/routes/reports/+page.server.ts
import { getReport } from '@/entities/report/index.server';
```

---

## Svelte Stores and Runes

FSD-Lite does not require a global store framework. Prefer Svelte's native
stores/runes and SvelteKit data flow.

Placement:

- Route-only state → route-local file near `+page.svelte`
- Feature state → `features/<name>/model/`
- Entity domain state → `entities/<name>/model/`
- Project-wide store abstraction/interface → `shared/stores/` or a focused
  shared segment

```ts
// src/features/panel-map/model/panel-map-state.svelte.ts
export const createPanelMapState = () => {
  const state = $state({ selectedId: null as string | null });

  return {
    get selectedId() {
      return state.selectedId;
    },
    select(id: string) {
      state.selectedId = id;
    }
  };
};
```

---

## Root Layout Concerns

Global CSS, theme initialization, and top-level providers normally attach to
root `+layout.svelte` or files imported by it.

```text
src/routes/
  +layout.svelte
  app.css
src/shared/config/
  theme.ts
```

```svelte
<!-- src/routes/+layout.svelte -->
<script lang="ts">
  import './app.css';
  import { initTheme } from '@/shared/config/theme';

  initTheme();
</script>

<slot />
```

Keep feature-specific setup out of root layout unless it is truly app-wide.

---

## When to Use Other Svelte Skills

- For `$state`, `$derived`, `$effect`, `$props`, `$bindable`: use the
  `svelte-runes` skill when available.
- For `load`, actions, invalidation, redirects, and errors: use the
  `sveltekit-data-flow` skill when available.
- For routing/layout/error-boundary details: use the `sveltekit-structure` skill
  when available.
