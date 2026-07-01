# Electron SvelteKit Skill

Guidance for building SvelteKit apps that are served inside Electron desktop applications.

## Use When

- Creating a desktop app with SvelteKit + Electron
- Configuring `@sveltejs/adapter-static` for Electron packaging
- Fixing packaged-app blank screens, asset paths, routing, or `file://` issues
- Designing Electron main/preload/renderer boundaries
- Adding IPC and secure preload APIs
- Choosing between static renderer mode and local SvelteKit server mode

## Structure

```text
electron-sveltekit/
  SKILL.md                    Core Electron + SvelteKit rules
  references/
    static-build.md           adapter-static, SPA fallback, asset paths
    electron-processes.md     main/preload/renderer boundaries and IPC
    packaging.md              build scripts, packaging, release checklist
```
