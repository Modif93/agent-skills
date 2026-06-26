# Practical FSD-Lite Examples for SvelteKit

Concrete examples for SvelteKit + Svelte 5 Runes projects using FSD-Lite.

---

## Slice Public API for Svelte Components

Svelte files use kebab-case. Export PascalCase names from `index.ts`.

```text
src/features/dialog-device/
  ui/
    dialog-device.svelte
  model/
    device-dialog.ts
  index.ts
```

```ts
// src/features/dialog-device/index.ts
import DeviceDialog from './ui/dialog-device.svelte';

export { DeviceDialog };
export type { DeviceDialogResult } from './model/device-dialog';
```

```svelte
<script lang="ts">
  import { DeviceDialog } from '@/features/dialog-device';
</script>

<DeviceDialog />
```

---

## Svelte 5 Props Pattern

```svelte
<!-- src/entities/operation-device/ui/operation-device-card.svelte -->
<script lang="ts">
  import type { OperationDevice } from '../model/operation-device';

  type Props = {
    device: OperationDevice;
    selected?: boolean;
    onSelect?: (id: string) => void;
  };

  let { device, selected = false, onSelect }: Props = $props();
</script>

<button
  type="button"
  aria-pressed={selected}
  onclick={() => onSelect?.(device.id)}
>
  {device.name}
</button>
```

```ts
// src/entities/operation-device/index.ts
import OperationDeviceCard from './ui/operation-device-card.svelte';

export { OperationDeviceCard };
export type { OperationDevice } from './model/operation-device';
```

---

## Feature State with Runes

```ts
// src/features/panel-map/model/panel-map-state.svelte.ts
export const createPanelMapState = () => {
  const state = $state({ selectedDeviceId: null as string | null });

  return {
    get selectedDeviceId() {
      return state.selectedDeviceId;
    },
    selectDevice(id: string) {
      state.selectedDeviceId = id;
    },
    clearSelection() {
      state.selectedDeviceId = null;
    }
  };
};
```

```svelte
<!-- src/features/panel-map/ui/panel-map.svelte -->
<script lang="ts">
  import { createPanelMapState } from '../model/panel-map-state.svelte';

  type Props = {
    onSelect?: (id: string) => void;
  };

  let { onSelect }: Props = $props();
  const mapState = createPanelMapState();

  const select = (id: string) => {
    mapState.selectDevice(id);
    onSelect?.(id);
  };
</script>
```

---

## Route Composition

```svelte
<!-- src/routes/devices/+page.svelte -->
<script lang="ts">
  import { DeviceWorkspace } from '@/widgets/device-workspace';
  import type { PageData } from './$types';

  type Props = { data: PageData };
  let { data }: Props = $props();
</script>

<DeviceWorkspace devices={data.devices} />
```

```svelte
<!-- src/widgets/device-workspace/ui/device-workspace.svelte -->
<script lang="ts">
  import { PanelMap } from '@/features/panel-map';
  import { DeviceDialog } from '@/features/dialog-device';
  import type { OperationDevice } from '@/entities/operation-device';

  type Props = { devices: OperationDevice[] };
  let { devices }: Props = $props();

  let selectedDeviceId = $state<string | null>(null);
</script>

<PanelMap {devices} onSelect={(id) => (selectedDeviceId = id)} />
<DeviceDialog deviceId={selectedDeviceId} />
```

The widget composes two features. The features do not import each other.

---

## Server Load with Entity API

```ts
// src/entities/operation-device/api/get-operation-devices.server.ts
import { request } from '@/shared/api/request.server';
import type { OperationDevice } from '../model/operation-device';

export const getOperationDevices = async (): Promise<OperationDevice[]> => {
  return request('/operation-devices');
};
```

```ts
// src/entities/operation-device/index.server.ts
export { getOperationDevices } from './api/get-operation-devices.server';
```

```ts
// src/routes/devices/+page.server.ts
import { getOperationDevices } from '@/entities/operation-device/index.server';

export const load = async () => {
  return {
    devices: await getOperationDevices()
  };
};
```

Keep server-only exports separate from browser-safe `index.ts`.

---

## Form Action with Feature API

```ts
// src/features/dialog-device/api/save-device.server.ts
import { request } from '@/shared/api/request.server';

export const saveDevice = async (formData: FormData) => {
  const name = String(formData.get('name') ?? '');

  if (!name.trim()) {
    return { ok: false, message: 'Name is required' } as const;
  }

  await request('/devices', {
    method: 'POST',
    body: JSON.stringify({ name })
  });

  return { ok: true } as const;
};
```

```ts
// src/features/dialog-device/index.server.ts
export { saveDevice } from './api/save-device.server';
```

```ts
// src/routes/devices/+page.server.ts
import { fail } from '@sveltejs/kit';
import { saveDevice } from '@/features/dialog-device/index.server';

export const actions = {
  save: async ({ request }) => {
    const result = await saveDevice(await request.formData());
    if (!result.ok) return fail(400, result);
    return result;
  }
};
```

---

## Shared UI Component Package

```text
src/shared/ui/button/
  button.svelte
  index.ts
```

```svelte
<!-- src/shared/ui/button/button.svelte -->
<script lang="ts">
  type Props = {
    variant?: 'default' | 'ghost';
    disabled?: boolean;
    children?: import('svelte').Snippet;
  };

  let { variant = 'default', disabled = false, children }: Props = $props();
</script>

<button class="button button-{variant}" {disabled}>
  {@render children?.()}
</button>
```

```ts
// src/shared/ui/button/index.ts
import Button from './button.svelte';
export { Button };
```

---

## Type Placement

| Type | Location |
| --- | --- |
| Route-only data shape | `src/routes/<route>/model/` or route file |
| Feature form values/schema | `src/features/<feature>/model/` |
| Entity domain model | `src/entities/<entity>/model/` |
| Generic API wrapper types | `src/shared/api/` |
| Generic utility types | focused file under `src/shared/lib/` |

Avoid a global `types.ts` unless it has a very narrow and obvious topic.
