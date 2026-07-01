# Packaging Electron + SvelteKit

Use this reference when adding scripts or packaging configuration.

## Build Phases

A reliable build separates three concerns:

```text
1. Build SvelteKit renderer     -> build/
2. Build Electron main/preload  -> dist-electron/ or equivalent
3. Package Electron app         -> release artifacts
```

## Example Scripts

```json
{
  "scripts": {
    "dev": "concurrently \"vite dev\" \"wait-on http://localhost:5173 && electron .\"",
    "build:renderer": "vite build",
    "build:electron": "tsc -p electron/tsconfig.json",
    "build": "npm run build:renderer && npm run build:electron",
    "package": "npm run build && electron-builder"
  }
}
```

Adapt scripts to the project's package manager and tooling.

## Electron Builder Notes

When using `electron-builder`, ensure built files are included.

```yaml
files:
  - build/**
  - dist-electron/**
  - package.json

extraMetadata:
  main: dist-electron/main.js
```

Exact paths depend on the project. Verify the final package contains:

- SvelteKit `build/index.html`
- SvelteKit JS/CSS/assets
- Electron main JS
- Electron preload JS
- required native assets/resources

## Production Checklist

- `npm run build` completes.
- Electron production window loads built `index.html`.
- BrowserWindow preload path points to packaged preload file.
- `nodeIntegration` is false.
- `contextIsolation` is true.
- Renderer does not import Node-only modules.
- All static assets appear in packaged app.
- Deep links or client-side routes resolve through SPA fallback.
- IPC handlers validate input and return serializable data.

## Debugging Packaged Apps

If the packaged app is blank:

1. Open DevTools in a temporary debug build.
2. Check console and network/file errors.
3. Log the computed `loadFile` path from main process.
4. Inspect packaged app contents to confirm `build/` was copied.
5. Confirm `paths.relative = true` in SvelteKit config.
6. Check preload path separately from renderer path.
