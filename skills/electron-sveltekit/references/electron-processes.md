# Electron Process Boundaries

Use this reference when creating or reviewing Electron main, preload, and renderer code for SvelteKit.

## Main Process

Owns:

- `app` lifecycle
- `BrowserWindow`
- native dialogs, menus, tray, shell integration
- filesystem/process/OS access
- local server startup when using server mode
- IPC handlers

The main process loads the renderer:

```ts
if (isDev) {
  win.loadURL('http://localhost:5173');
} else {
  win.loadFile(path.join(__dirname, '../build/index.html'));
}
```

Adjust paths for the actual output of the Electron bundler/packager.

## Preload Process

Owns the safe bridge between renderer and main process.

```ts
import { contextBridge, ipcRenderer } from 'electron';

contextBridge.exposeInMainWorld('electronAPI', {
  invokeTask: (input: string) => ipcRenderer.invoke('task:invoke', input)
});
```

Guidelines:

- Expose a narrow API.
- Validate inputs in main handlers.
- Do not expose raw `ipcRenderer`.
- Keep `contextIsolation: true`.
- Keep `nodeIntegration: false`.

## Renderer Process

SvelteKit runs here.

Renderer should:

- Render UI.
- Call typed preload APIs.
- Treat Electron APIs as optional in browser-like contexts.
- Avoid importing Node.js modules directly.

Renderer should not:

- Access `fs`, `child_process`, or SDK clients directly.
- Disable security settings to make Node imports work.

## Type Declarations

Add global types for preload APIs:

```ts
// src/app.d.ts
import type { ElectronAPI } from './lib/electron-api';

declare global {
  interface Window {
    electronAPI: ElectronAPI;
  }
}

export {};
```

## Local Server Mode

If using a bundled SvelteKit server:

1. Start the server from the main process.
2. Bind to `127.0.0.1` and a controlled port.
3. Wait until the server is ready.
4. Load `http://127.0.0.1:<port>`.
5. Shut down the server on app quit.

Prefer static mode unless server features are truly required.
