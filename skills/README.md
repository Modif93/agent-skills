# Skills

This directory contains installable agent skills. Each skill folder name should match the `name` field in its `SKILL.md` frontmatter.

## Skills

### `adr`

Create, review, and maintain Architecture Decision Records (ADRs).

```text
adr/
  SKILL.md                  Core ADR workflow and quality rules
  references/
    template.md             Default ADR template
    example-1.md            Example ADR: PostgreSQL adoption
    example-2.md            Example ADR: OAuth 2.1 authentication
    example-3.md            Example ADR in the current repository style
```

### `ddd`

Apply Domain-Driven Design to backend systems.

```text
ddd/
  SKILL.md                         Core DDD rules and decision framework
  references/
    tactical-patterns.md           Entities, value objects, services, ports, exceptions, aggregates
    fastapi-domain-boundaries.md   FastAPI/schema/domain mapping based on HTZ-SDK-API/webapp_new
```

### `ddd-lite`

Apply DDD Lite, a pragmatic FastAPI backend architecture that combines Domain-Driven Design and Hexagonal Architecture.

```text
ddd-lite/
  SKILL.md                         Core DDD Lite rules and decision framework
  ddd-lite-desc.md                  Source architecture note
  references/
    structure-and-boundaries.md     Folder structure, dependency direction, and boundary checks
    fastapi-integration.md          FastAPI routers, schemas, app setup, and DI wiring
    domain-port-adapter-examples.md Domain entity, service, port, and adapter examples
```

### `hexagonal`

Apply Hexagonal Architecture (Ports and Adapters) to backend systems.

```text
hexagonal/
  SKILL.md                         Core Hexagonal Architecture rules
  references/
    ports-and-adapters.md          Port/adapter naming, mapping, and dependency review
    fastapi-composition-root.md    FastAPI application/container wiring
```

### `layered-architecture`

Apply a pragmatic layered architecture to backend services.

```text
layered-architecture/
  SKILL.md                         Core layered architecture rules
  layered-desc.md                  Source architecture note
  references/
    layer-map.md                   Local HTZ-SDK-API/webapp layer mapping
    migration-to-ddd-hexagonal.md  Migration guidance toward DDD/Hexagonal
```

### `electron-sveltekit`

Build and serve SvelteKit apps inside Electron desktop applications.

```text
electron-sveltekit/
  SKILL.md                    Core Electron + SvelteKit rules
  references/
    static-build.md           adapter-static, SPA fallback, asset paths
    electron-processes.md     main/preload/renderer boundaries and IPC
    packaging.md              build scripts, packaging, release checklist
```

### `sveltekit-fsd-lite`

Apply FSD-Lite, a SvelteKit-oriented Feature-Sliced Design variant.

```text
sveltekit-fsd-lite/
  SKILL.md                         Core FSD-Lite rules and decision framework
  references/
    layer-structure.md             Folder, layer, slice, segment, and public API details
    framework-integration.md       SvelteKit routes, load/actions, aliases, and server/client boundaries
    cross-import-patterns.md       Same-layer dependency resolution
    excessive-entities.md          Entity extraction guidance
    asset-handling.md              Static assets, CSS, fonts, and public files
    migration-guide.md             Migration strategies
    practical-examples.md          Concrete SvelteKit/Svelte examples
```
