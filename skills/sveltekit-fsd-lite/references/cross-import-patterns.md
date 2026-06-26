# FSD-Lite Cross-Import Resolution Patterns

Use this reference when slices on the same layer want to import from each other.

---

## What Counts as a Cross-Import?

A cross-import is an import between different slices on the same layer:

```text
features/dialog-device → features/panel-map      ❌
widgets/sidebar → widgets/ribbon-menu            ❌
entities/scenario → entities/operation-device    ❌ by default
```

`routes/` is route tree code, and `shared/` has no slices. The rule mostly
applies to `widgets`, `features`, and `entities`.

---

## Why Avoid It?

Cross-imports blur ownership and often lead to circular dependencies. They make
it unclear which slice owns shared logic and make refactoring harder.

---

## Resolution Strategy A: Merge Slices

If two slices always change together, they are probably one slice.

```text
// Before
features/device-dialog/
features/device-form/

// After
features/dialog-device/
  ui/
    dialog-device.svelte
    device-form.svelte
  model/
    device-form-schema.ts
  index.ts
```

Use this when the split is artificial.

---

## Resolution Strategy B: Move Shared Logic Lower

If two features/widgets share domain logic, move that logic to `entities` or
`shared` depending on whether it is business-specific.

```text
entities/operation-device/
  model/
    operation-device.ts
    validate-device.ts
  index.ts

features/dialog-device/       ← imports validateDevice from entity
features/control-set-device/   ← imports validateDevice from entity
```

If the shared code has no business/domain meaning, move it to `shared/lib`,
`shared/ui`, or another focused shared segment.

---

## Resolution Strategy C: Compose from a Higher Layer

Let the parent route or widget import both slices and connect them. The sibling
slices stay unaware of each other.

```svelte
<!-- src/routes/devices/+page.svelte -->
<script lang="ts">
  import { PanelMap } from '@/features/panel-map';
  import { DeviceDialog } from '@/features/dialog-device';

  let selectedDeviceId = $state<string | null>(null);
</script>

<PanelMap onSelect={(id) => (selectedDeviceId = id)} />
<DeviceDialog deviceId={selectedDeviceId} />
```

For Svelte, composition tools include props, callback props, events, snippets,
slots, context, and store/rune objects passed down from the parent.

---

## Resolution Strategy D: Use a Higher-Layer Widget

When multiple features must be presented as a stable UI block, create a widget
that composes them.

```text
widgets/device-workspace/
  ui/
    device-workspace.svelte  ← imports panel-map and dialog-device
  model/
    selected-device.svelte.ts
  index.ts
```

This keeps feature slices independent while giving the product a reusable block.

---

## Entity Cross-References

Prefer merging entity boundaries or extracting a broader entity context instead
of cross-importing sibling entities.

```text
// Avoid many coupled sibling entities
entities/order/
entities/order-item/
entities/order-customer-info/

// Prefer a cohesive domain context when they always move together
entities/order-info/
  model/
    order.ts
    order-item.ts
    order-customer-info.ts
```

If the project intentionally supports FSD's `@x` pattern for entities, treat it
as a last resort and document why merging was not possible. Do not use `@x` for
features or widgets.

---

## Checklist

Before adding a same-layer dependency, ask:

1. Are these actually one slice?
2. Is the shared part domain logic that belongs in `entities`?
3. Is the shared part infrastructure/UI that belongs in `shared`?
4. Can `routes/` or a `widget` compose both slices instead?
5. If none apply, is the exception documented and narrow?
