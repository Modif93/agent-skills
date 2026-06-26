# FSD-Lite: Agent Skills

Agent skills that teach AI coding agents **FSD-Lite**, a SvelteKit-oriented adaptation of [Feature-Sliced Design (FSD)](https://fsd.how).

FSD-Lite keeps SvelteKit's file-based `src/routes/` as the app/page layer, then adds FSD-style lower layers for reusable UI blocks, user scenarios, domain models, and shared infrastructure.

```text
routes → widgets → features → entities → shared
```

## Installation

```bash
npx skills add ./ --skill sveltekit-fsd-lite
```

For a remote repository, replace `./` with the GitHub repository identifier or URL.

## Available Skills

### sveltekit-fsd-lite

Apply FSD-Lite principles when structuring SvelteKit frontend projects. The agent learns the `routes`, `widgets`, `features`, `entities`, and `shared` layer hierarchy; lower-layer import rules; slice public APIs; shared segment APIs; SvelteKit route/data-flow placement; and Svelte 5 + TypeScript naming conventions.

**Use when:**

- Setting up or reorganizing a SvelteKit project structure with FSD-Lite
- Deciding where to place code between `routes`, `widgets`, `features`, `entities`, and `shared`
- Keeping route-specific UI, load functions, form actions, and page-only logic inside `src/routes/`
- Creating reusable widgets such as headers, sidebars, docks, ribbon menus, or dashboard panels
- Creating reusable user scenarios such as dialogs, forms, search panels, map panels, or operation controls
- Deciding whether a business concept belongs in `entities/`, or whether it should stay route-local or feature-local
- Placing shadcn-svelte or project UI components under `shared/ui/<component>/`
- Configuring SvelteKit aliases such as `@/shared`, `@/features`, `@/widgets`, and `@/entities`
- Enforcing slice public APIs through `index.ts`
- Avoiding a top-level `@/shared` barrel and using shared segment/component APIs instead
- Resolving same-layer cross-imports between features, widgets, or entities
- Placing static assets, global CSS, fonts, and SvelteKit `static/` files
- Migrating from classic FSD, `$lib`-centered SvelteKit structure, or generic `components/utils/services` folders
- Applying Svelte file naming rules: kebab-case filenames and PascalCase imports/exports
- Applying Svelte 5 Runes + TypeScript conventions in FSD-Lite slices

**Examples:**

```text
Set up an FSD-Lite structure for a SvelteKit project
```

```text
Where should I put this +page.server.ts load logic and reusable request code?
```

```text
Should this device dialog be a route-local component, a feature, or a widget?
```

```text
These two features need to coordinate with each other. How do I avoid a cross-import?
```

```text
Where should I put shadcn-svelte Button and Select components?
```

```text
How do I migrate code from src/lib/components and src/lib/utils into FSD-Lite?
```

## Skill Structure

```text
sveltekit-fsd-lite/
  SKILL.md                         Core FSD-Lite rules and decision framework
  references/
    layer-structure.md             SvelteKit FSD-Lite folders, layers, slices, segments, and public APIs
    framework-integration.md       SvelteKit routes, load/actions, aliases, server-only boundaries, stores/runes
    cross-import-patterns.md       Same-layer dependency resolution for features, widgets, and entities
    excessive-entities.md          When to create entities, when to keep code local, and how to avoid over-extraction
    asset-handling.md              Assets, global CSS, fonts, shared UI assets, and SvelteKit static/ placement
    migration-guide.md             Migration from classic FSD, $lib-centered SvelteKit, or generic folders
    practical-examples.md          SvelteKit/Svelte examples for public APIs, props, runes, load/actions, and shared UI
```

The agent reads only `SKILL.md` by default. Reference files are loaded on demand based on the task.

## FSD-Lite Summary

### Layers

```text
src/routes/     SvelteKit app initialization, layouts, routing, and page composition
src/widgets/    Large independent UI blocks composed from features/entities/shared
src/features/   Reusable user scenarios and interactions
src/entities/   Business entities and reusable domain model code
src/shared/     Project-wide reusable infrastructure and UI primitives
```

Classic FSD's `app` and `pages` layers are merged into SvelteKit's `routes/` layer.

### Import Direction

```text
routes   may import widgets, features, entities, shared
widgets  may import features, entities, shared
features may import entities, shared
entities may import shared
shared   imports no FSD layer above itself
```

Same-layer cross-imports between different slices are avoided by default. Prefer merging slices, moving shared logic lower, or composing slices from `routes/` or `widgets/`.

### Public API

Slices in `widgets`, `features`, and `entities` export through `index.ts`:

```ts
import DeviceDialog from './ui/device-dialog.svelte';

export { DeviceDialog };
```

Consumers import from the slice root:

```ts
import { DeviceDialog } from '@/features/dialog-device';
```

Shared has no slices. Prefer segment/component-level APIs:

```ts
import { Button } from '@/shared/ui/button';
```

## Contributing

When adding or modifying reference files, keep these constraints in mind:

- `SKILL.md` body ≤ 500 lines
- Each reference file should stay focused and reasonably small
- `SKILL.md` + any single reference should remain easy for an agent to load together
- If a reference grows too large, split it and update the conditional loading section at the bottom of `SKILL.md`
- Keep examples SvelteKit/Svelte-first unless a reference is explicitly comparing against classic FSD
- Use kebab-case Svelte filenames and PascalCase component imports/exports in examples

## References

- [fsd.how](https://fsd.how): Feature-Sliced Design official documentation
- [SvelteKit docs](https://svelte.dev/docs/kit): SvelteKit routing, load functions, actions, and project structure
- [Svelte docs](https://svelte.dev/docs/svelte): Svelte 5, Runes, and component syntax
- [skills.sh](https://skills.sh): Agent skills directory

## License

MIT
