# Static SvelteKit Build for Electron

Use this reference when configuring SvelteKit to be served by Electron as static files.

## Recommended Adapter

Use `@sveltejs/adapter-static` for most Electron renderer apps.

```js
// svelte.config.js
import adapter from '@sveltejs/adapter-static';
import { vitePreprocess } from '@sveltejs/vite-plugin-svelte';

const config = {
  preprocess: vitePreprocess(),
  kit: {
    adapter: adapter({
      pages: 'build',
      assets: 'build',
      fallback: 'index.html',
      precompress: false,
      strict: false
    }),
    paths: {
      relative: true
    }
  }
};

export default config;
```

## Route Options

For Electron UI routes that rely on browser/Electron globals:

```ts
// src/routes/+layout.ts
export const ssr = false;
export const prerender = true;
```

Use SSR only if you understand which code runs at build/server time. Electron APIs are not available during SvelteKit SSR.

## Asset Rules

- Put public static files in `static/`.
- Reference static assets with root-relative or imported paths that SvelteKit can rewrite.
- Use `kit.paths.relative = true` for packaged `file://` loading.
- Confirm the packager copies the `build/` directory.

## Routing Rules

For client-side routing in Electron:

- Use `fallback: 'index.html'`.
- Avoid depending on server-side route handlers in static mode.
- For deep links or custom protocols, map the incoming URL to a renderer route in the main process.

## When Static Mode Is Not Enough

Static mode is not enough if the app requires runtime SvelteKit server features:

- `+page.server.ts` runtime data loading
- form actions
- `+server.ts` API routes
- server-only modules
- runtime cookies/session logic handled by SvelteKit server

In those cases, either move those capabilities behind Electron IPC/local services, or use local server mode.
