# Migration Guide to FSD-Lite

Use this reference when migrating a SvelteKit project from classic FSD,
`$lib`-centered structure, or ad-hoc folders to FSD-Lite.

---

## Target Shape

```text
src/
  routes/       ← keep SvelteKit routing here
  widgets/      ← optional large UI blocks
  features/     ← optional user scenarios
  entities/     ← optional domain concepts
  shared/       ← shared UI, API, lib, stores, config
```

---

## From Classic FSD

Classic FSD:

```text
app/ → pages/ → widgets/ → features/ → entities/ → shared/
```

FSD-Lite:

```text
routes/ → widgets/ → features/ → entities/ → shared/
```

Migration steps:

1. Move app initialization concerns into SvelteKit root layouts/routes.
   - Providers/theme/global CSS → `src/routes/+layout.svelte` or files imported
     by it.
   - Router setup → remove custom router; use SvelteKit file routing.
2. Move page composition into `src/routes/<route>/+page.svelte` and route-local
   files.
3. Keep reusable `widgets`, `features`, `entities`, and `shared` under `src/`.
4. Update imports to layer aliases.
5. Remove obsolete `app/` and `pages/` FSD layers if empty.

---

## From `$lib`-Centered SvelteKit

Many SvelteKit projects start with most code under `src/lib`. Convert gradually.

### Step 1. Create layer aliases

Add aliases in `svelte.config.js`:

```js
kit: {
  alias: {
    '@/shared': 'src/shared',
    '@/features': 'src/features',
    '@/widgets': 'src/widgets',
    '@/entities': 'src/entities'
  }
}
```

### Step 2. Move reusable infrastructure to `shared`

```text
src/lib/components/button.svelte  → src/shared/ui/button/button.svelte
src/lib/utils/date.ts             → src/shared/lib/date/format-date.ts
src/lib/api/client.ts             → src/shared/api/client.ts
src/lib/stores/theme.ts           → src/shared/stores/theme.ts
```

### Step 3. Keep route-specific code in `routes`

Do not move every route component out of `routes`. If a component exists only for
one page, colocate it with that route.

```text
src/routes/devices/
  +page.svelte
  device-filter.svelte
  model/device-filter.svelte.ts
```

### Step 4. Extract features/entities only when boundaries are clear

Move reusable user interactions to `features`; move reusable domain concepts to
`entities`.

```text
src/features/dialog-device/
  ui/dialog-device.svelte
  model/device-form-schema.ts
  api/save-device.ts
  index.ts

src/entities/operation-device/
  model/operation-device.ts
  ui/operation-device-card.svelte
  index.ts
```

---

## From Generic Folders

If the project has folders such as `components`, `stores`, `services`, `utils`,
classify each file by ownership:

| Current kind | FSD-Lite destination |
| --- | --- |
| Page-only component | `src/routes/<route>/` |
| Reusable UI primitive | `src/shared/ui/<component>/` |
| Large reusable block | `src/widgets/<name>/` |
| User action/form/dialog | `src/features/<name>/` |
| Domain model/rule | `src/entities/<name>/model/` |
| API client/fetch wrapper | `src/shared/api/` |
| Feature-specific request | `src/features/<name>/api/` |
| Entity/domain query | `src/entities/<name>/api/` |
| Generic utility | `src/shared/lib/<topic>/` |
| Global store abstraction | `src/shared/stores/` |

---

## Import Update Checklist

- External consumers import slices from `index.ts`.
- Shared UI imports use segment/component public APIs:
  `@/shared/ui/button`, not `@/shared`.
- No lower layer imports from `routes`, `widgets`, or `features` above it.
- No cross-imports between sibling features/widgets/entities.
- Svelte component files are kebab-case; exported names are PascalCase.

---

## Incremental Migration Advice

- Migrate one route or one domain area at a time.
- Avoid a large "move everything" refactor unless tests are strong.
- Keep behavior unchanged while moving files.
- Run typecheck/tests after each slice or route migration.
- Leave temporary compatibility exports only if necessary, and remove them after
  imports are updated.
