---
name: electron-sveltekit
description: >
  Build and serve SvelteKit apps inside Electron. Use when creating desktop apps
  with SvelteKit and Electron, configuring adapter-static or local server builds,
  Electron main/preload/renderer structure, Vite/SvelteKit settings, packaging,
  routing, asset paths, IPC, and production-safe desktop build scripts.
---

# Electron + SvelteKit

Use this skill when connecting a SvelteKit frontend to an Electron desktop shell.
The goal is to keep SvelteKit as the renderer UI, Electron as the desktop runtime,
and the main/preload process as the only bridge to Node.js or OS APIs.

Default recommendation: **build SvelteKit as a static renderer with
`@sveltejs/adapter-static` and load it from Electron**. Use a local HTTP server
only when the app requires SvelteKit server features at runtime.

---

## When to Use

Use this skill when:

- Creating an Electron desktop app with SvelteKit as the UI.
- Configuring SvelteKit builds for Electron packaging.
- Fixing blank screens caused by `file://`, base paths, asset paths, or routing.
- Choosing between static renderer mode and a bundled local SvelteKit server.
- Setting up Electron `main`, `preload`, IPC, and secure renderer boundaries.
- Adding build scripts for `electron`, `electron-builder`, `electron-vite`, or
  similar packaging tools.
- Migrating a browser-first SvelteKit app into Electron.

Do not use this skill for plain Svelte web apps without Electron, or for Tauri
unless the user explicitly wants Electron comparisons.

---

## Core Architecture

Recommended project shape:

```text
project/
  src/                       # SvelteKit renderer app
    routes/
    lib/
  electron/
    main.ts                  # Electron main process
    preload.ts               # Safe bridge exposed to renderer
  static/                    # SvelteKit static assets
  svelte.config.js
  vite.config.ts
  package.json
  electron-builder.yml       # optional
```

Runtime boundaries:

```text
Electron main process  → BrowserWindow, app lifecycle, native APIs
Electron preload       → narrow, typed IPC bridge
SvelteKit renderer     → UI only; no direct Node.js access
```

Keep `nodeIntegration: false`, `contextIsolation: true`, and expose only explicit
APIs from `preload.ts`.

---

## Build Strategy Decision

### Static renderer mode: preferred

Use when:

- The SvelteKit app is primarily client-side UI.
- Runtime server `load` functions/actions are not needed.
- Data comes from IPC, local files, SQLite, HTTP APIs, or a backend service.
- You want simple packaging and offline desktop behavior.

Use `@sveltejs/adapter-static` with SPA fallback for client-side routing.

### Local server mode: only when needed

Use when:

- You need SvelteKit server routes, server `load`, or form actions at runtime.
- You intentionally bundle/start a local Node server from Electron.
- You accept extra lifecycle, port, security, and packaging complexity.

If server mode is used, Electron should start the local server in the main process
and load `http://127.0.0.1:<port>` only after the server is ready.

---

## Static SvelteKit Configuration

For Electron static renderer builds, configure SvelteKit like this:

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

Important:

- Use `fallback: 'index.html'` for SPA-style routing.
- Use `paths.relative: true` so assets work under `file://` or packaged paths.
- Avoid server-only SvelteKit features unless using local server mode.
- Prefer `ssr = false` for routes that rely on Electron/browser APIs.

Example route-level SPA setting:

```ts
// src/routes/+layout.ts or src/routes/+layout.js
export const ssr = false;
export const prerender = true;
```

---

## Electron Main Process Pattern

Use the main process to create windows and load the SvelteKit renderer.

```ts
// electron/main.ts
import { app, BrowserWindow } from 'electron';
import path from 'node:path';
import { fileURLToPath } from 'node:url';

const __dirname = path.dirname(fileURLToPath(import.meta.url));
const isDev = !app.isPackaged;

function createWindow() {
  const win = new BrowserWindow({
    width: 1200,
    height: 800,
    webPreferences: {
      preload: path.join(__dirname, 'preload.js'),
      contextIsolation: true,
      nodeIntegration: false,
      sandbox: false
    }
  });

  if (isDev) {
    win.loadURL('http://localhost:5173');
    win.webContents.openDevTools();
  } else {
    win.loadFile(path.join(__dirname, '../build/index.html'));
  }
}

app.whenReady().then(createWindow);

app.on('window-all-closed', () => {
  if (process.platform !== 'darwin') app.quit();
});

app.on('activate', () => {
  if (BrowserWindow.getAllWindows().length === 0) createWindow();
});
```

Adjust the production `build/index.html` path to match the chosen bundler and
packager output. For packaged apps, verify whether `build/` is copied into
`resources`, `app.asar`, or another output directory.

---

## Preload and IPC Pattern

Expose a narrow API from preload instead of enabling Node.js in the renderer.

```ts
// electron/preload.ts
import { contextBridge, ipcRenderer } from 'electron';

contextBridge.exposeInMainWorld('electronAPI', {
  selectFile: () => ipcRenderer.invoke('dialog:select-file')
});
```

```ts
// electron/main.ts
import { dialog, ipcMain } from 'electron';

ipcMain.handle('dialog:select-file', async () => {
  const result = await dialog.showOpenDialog({ properties: ['openFile'] });
  return result.canceled ? null : result.filePaths[0];
});
```

In SvelteKit, type the exposed API in `src/app.d.ts` or a dedicated global type
file.

---

## Development Scripts

A common setup runs SvelteKit dev server and Electron together:

```json
{
  "scripts": {
    "dev": "concurrently \"vite dev\" \"wait-on http://localhost:5173 && electron .\"",
    "build:renderer": "vite build",
    "build:electron": "tsc -p electron/tsconfig.json",
    "build": "npm run build:renderer && npm run build:electron",
    "start": "electron ."
  },
  "devDependencies": {
    "@sveltejs/adapter-static": "latest",
    "concurrently": "latest",
    "electron": "latest",
    "wait-on": "latest"
  }
}
```

If using `electron-vite`, `vite-plugin-electron`, or `electron-builder`, follow
the project's existing toolchain and keep the same conceptual split: renderer
build, Electron build, package step.

---

## Common Problems

- **Blank packaged window**: check `loadFile` path, copied `build/` files,
  `paths.relative`, and console errors.
- **Routes fail on refresh/deep link**: use adapter-static `fallback:
  'index.html'` and SPA routing.
- **Assets missing in production**: use relative paths, SvelteKit `static/`, and
  ensure assets are included by the packager.
- **`window` or Electron API undefined during SSR**: disable SSR for Electron UI
  routes or guard browser-only code with SvelteKit `browser` checks.
- **Node APIs unavailable in Svelte components**: expected. Use preload + IPC.
- **CSP/security warnings**: avoid remote code, disable unsafe defaults, keep
  `nodeIntegration: false`, and validate IPC input.

---

## Conditional References

Read reference files only when needed:

- `references/static-build.md` for adapter-static, SPA fallback, asset paths, and
  packaged file loading.
- `references/electron-processes.md` for main/preload/renderer boundaries,
  secure IPC, and development/production loading.
- `references/packaging.md` for scripts, packaging files, and release checklist.

---

## Response Pattern

When applying this skill, summarize:

- Whether the solution uses static renderer mode or local server mode.
- Which SvelteKit config, Electron main/preload files, and package scripts changed.
- How production Electron loads the built SvelteKit output.
- Any security-relevant IPC or Node integration choices.
- Validation run, or why validation was not run.
