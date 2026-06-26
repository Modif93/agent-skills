# Asset Handling in FSD-Lite

Assets follow the same locality rule as code: place them near the thing that
uses them, and extract only when reuse is real.

---

## Decision Tree

1. **Used by one route/slice?** Keep it inside that route or slice.
2. **Used by a shared UI component?** Keep it next to that shared component.
3. **Reusable across many places?** Put it in a focused `shared/ui` or
   `shared/lib` subfolder.
4. **Global stylesheet/theme/font imported by root layout?** Keep it near
   `src/routes/+layout.svelte` or a focused shared config/style location.
5. **Served at a fixed URL?** Use SvelteKit's `static/` directory.

---

## Route-Local Assets

```text
src/routes/
  landing/
    +page.svelte
    hero-image.webp
    hero-section.svelte
```

If deleting the route should delete the asset, keep them together.

---

## Slice-Local Assets

```text
src/features/report-export/
  ui/
    export-button.svelte
  model/
    report-template.pdf    ← coupled to export logic
    create-report.ts
  index.ts
```

Assets tied to business/model behavior may belong in `model/`, not `ui/`.

---

## Shared UI Assets

```text
src/shared/ui/
  select/
    select.svelte
    chevron-down.svg       ← only select uses it
    index.ts
  icons/
    alert-triangle.svelte
    map-pin.svelte
    index.ts
```

For shadcn-svelte-style UI packages, keep assets inside the component package
when possible.

---

## Global CSS and Fonts

SvelteKit commonly imports global CSS from root layout:

```text
src/routes/
  +layout.svelte
  app.css
```

```svelte
<script lang="ts">
  import './app.css';
</script>

<slot />
```

Fonts can live in `static/` if served directly, or near the global stylesheet if
bundled/imported by CSS.

---

## SvelteKit `static/`

SvelteKit serves files in project-root `static/` as-is.

Use `static/` for:

- `favicon.png`, `robots.txt`, `manifest.json`
- OG images that must have stable URLs
- Downloadable files served by path

```text
static/
  favicon.png
  robots.txt
  og-image.png
src/
  routes/
  shared/
```

`static/` is not an FSD layer.

---

## Avoid

- A top-level `src/assets/` dump for all images/icons/fonts.
- Moving single-use images into shared "just in case".
- Separating component-specific SVGs from the component that uses them.
- Putting SvelteKit `static/` under `src/`.
