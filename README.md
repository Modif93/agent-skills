# Project AI Skills

Agent skills for coding agents, organized using the Anthropic `skills` repository pattern.

A skill is a self-contained directory with a `SKILL.md` file and optional supporting resources such as examples, templates, scripts, or reference documents. Agents load `SKILL.md` first and read files under `references/` only when the task requires more detail.

## Repository Structure

```text
project-ai-skills/
  .github/                 Issue templates, PR template, and validation workflow
  skills/                  Installable agent skills
    adr/
      SKILL.md
      references/
    ddd/
      SKILL.md
      references/
    ddd-lite/
      SKILL.md
      references/
    hexagonal/
      SKILL.md
      references/
    layered-architecture/
      SKILL.md
      references/
    electron-sveltekit/
      SKILL.md
      references/
    sveltekit-fsd-lite/
      SKILL.md
      references/
  spec/                    Reserved for local skill/spec notes
  template/                Reserved for reusable skill templates
  README.md                Repository overview
```

## Available Skills

### `adr`

Create, review, and maintain Architecture Decision Records (ADRs).

Use when documenting architectural or technical decisions, comparing alternatives, updating ADR status, extracting decision records from discussions, or establishing ADR conventions.

### `ddd`

Apply Domain-Driven Design to backend systems: entities, value objects, domain services, repositories, ports, bounded contexts, ubiquitous language, and domain/API/infrastructure separation.

### `ddd-lite`

Apply DDD Lite, a pragmatic FastAPI backend architecture that combines Domain-Driven Design and Hexagonal Architecture.

Use when organizing Python services into `api`, `domain`, `infrastructure`, `application.py`, and `container.py`; designing entities, domain services, ports, adapters, schemas, routers, dependency injection, and persistence boundaries.

### `hexagonal`

Apply Hexagonal Architecture (Ports and Adapters) when decoupling core business/application logic from FastAPI, databases, SDK clients, files, processes, queues, or other external systems.

### `layered-architecture`

Apply a pragmatic layered backend architecture with endpoints, services, repositories, models, exceptions, core infrastructure, and application setup. Use as a simpler alternative for CRUD-heavy systems.

### `electron-sveltekit`

Build and serve SvelteKit apps inside Electron. Use when configuring adapter-static, Electron main/preload/renderer structure, IPC, packaging, and production desktop build scripts.

### `sveltekit-fsd-lite`

Apply FSD-Lite, a SvelteKit-oriented Feature-Sliced Design variant.

Use when organizing SvelteKit projects with `routes`, `widgets`, `features`, `entities`, and `shared`; deciding code placement; enforcing import boundaries and public APIs; configuring aliases; or migrating from ad-hoc SvelteKit structures.

## Skill Authoring Conventions

- Keep `SKILL.md` focused on core operating instructions.
- Put long examples, templates, and edge-case guidance in `references/`.
- Use YAML frontmatter with `name` and `description`.
- Make `description` explicit about when the skill should be used.
- Keep skill folder names aligned with the frontmatter `name`.
- Prefer concise workflows, checklists, and decision tables over broad prose.

## Validation

The GitHub workflow in `.github/workflows/validate.yml` checks each skill for:

- Valid frontmatter delimiters
- Required `name` and `description` fields
- `SKILL.md` body size under the 500-line guidance
- Resolvable internal markdown links
- Installability through the `skills` CLI
