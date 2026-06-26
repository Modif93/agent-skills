---
name: ddd-lite
description: >
  Apply DDD Lite, a pragmatic FastAPI backend architecture that combines
  Domain-Driven Design and Hexagonal Architecture. Use when organizing Python
  services into api, domain, infrastructure, application.py, and container.py;
  designing entities, domain services, ports, adapters, schemas, routers,
  dependency injection, and persistence boundaries.
---

# DDD Lite Architecture

DDD Lite is a pragmatic backend architecture that mixes Domain-Driven Design
(DDD) and Hexagonal Architecture without excessive ceremony. It keeps business
rules in `domain/`, exposes use cases through API adapters, and connects external
systems through ports and infrastructure adapters.

This skill is FastAPI-first, but the dependency rules apply to most Python web
services.

---

## When to Use

Use this skill when:

- Creating or reorganizing a FastAPI backend structure.
- Deciding whether code belongs in `api`, `domain`, or `infrastructure`.
- Designing domain entities, domain services, ports, adapters, schemas, routers,
  dependency injection, configuration, database, or logging modules.
- Refactoring code away from route handlers or ORM models into domain services.
- Introducing a lightweight Hexagonal/Ports-and-Adapters boundary without full
  enterprise DDD complexity.
- Reviewing import boundaries and dependency direction in a Python service.

Do not over-apply this skill to tiny scripts, CRUD prototypes, or applications
where a simple route/service/repository split is intentionally sufficient.

---

## Target Structure

Use this structure by default unless the project already has a compatible
convention:

```text
webapp/
  api/
    router/
    schema/
    deps.py
    openapi.py
  domain/
    entities/
    service/
    ports/
  infrastructure/
    adapter/
    config/
    database/
    logger/
  application.py
  container.py
```

`application.py` creates/configures the FastAPI app. `container.py` wires domain
services to infrastructure adapters and framework dependencies.

---

## Dependency Rule

Dependencies point inward:

```text
api  ───────────────┐
                    ↓
infrastructure → domain
```

More explicitly:

- `domain` must not import `api`, FastAPI, database sessions, SQLAlchemy models,
  HTTP clients, environment config, or concrete infrastructure adapters.
- `domain.service` may depend on `domain.entities` and `domain.ports`.
- `domain.ports` define protocols/interfaces required by domain services.
- `infrastructure.adapter` implements `domain.ports` using DBs, queues, HTTP
  clients, files, caches, or third-party SDKs.
- `api.router` handles HTTP concerns and calls domain services through injected
  dependencies.
- `api.schema` contains request/response DTOs and maps to/from domain data.
- `container.py` is the composition root that connects ports to adapters.

Avoid circular imports. If two modules need each other, introduce a port, move a
shared concept inward, or compose from `container.py`/API instead.

---

## Layer Responsibilities

### API Layer: `api/`

The API layer is an inbound adapter. It translates HTTP requests into domain
service calls and translates results/errors into HTTP responses.

Belongs in `api/`:

- FastAPI routers, route functions, request/response schemas, dependencies,
  authentication extraction, OpenAPI customization.
- HTTP-only validation such as query parsing, pagination parameters, and response
  shape.
- Mapping between Pydantic schemas and domain commands/value objects.

Does not belong in `api/`:

- Business rules, transaction orchestration, persistence details, ORM queries, or
  direct third-party integration logic.

### Domain Layer: `domain/`

The domain layer owns business meaning and application rules.

Use service-oriented DDD Lite by default:

```text
domain/
  entities/  # domain entities and value objects
  service/   # domain/application services and use-case orchestration
  ports/     # protocols required by services
```

Belongs in `domain/entities/`:

- Domain entities, value objects, domain enums, invariants, pure business methods.

Belongs in `domain/service/`:

- Use-case methods, domain orchestration, policy decisions, validation that
  depends on business rules, calls to ports.

Belongs in `domain/ports/`:

- `typing.Protocol` definitions or abstract interfaces for persistence, external
  APIs, message publishers, clocks, ID generators, and other side effects.

### Infrastructure Layer: `infrastructure/`

The infrastructure layer owns outbound adapters and technical implementations.

Belongs in `infrastructure/`:

- Port implementations, database/session setup, ORM models, migrations helpers,
  config loading, logging, HTTP clients, queues, caches, storage, third-party SDKs.

Adapters must implement domain ports rather than being imported directly by
domain services.

---

## Placement Decision Framework

When adding code, ask:

1. **Is it HTTP/framework-specific?** Put it in `api/`.
2. **Is it a business concept with invariants?** Put it in `domain/entities/`.
3. **Is it a user/system use case or business workflow?** Put it in
   `domain/service/`.
4. **Is it an interface the domain needs for side effects?** Put it in
   `domain/ports/`.
5. **Is it a concrete DB/API/cache/file/logging implementation?** Put it in
   `infrastructure/`.
6. **Does it wire concrete implementations together?** Put it in `container.py`.
7. **Does it create the FastAPI app?** Put it in `application.py`.

Default to keeping logic close to its current layer until a clear dependency or
reuse boundary appears. Avoid introducing entities, ports, or adapters that have
only one trivial CRUD call and no domain behavior unless the boundary is expected
to grow.

---

## FastAPI Conventions

- `api/router/*.py` should be thin: parse input, call a service, return schemas.
- `api/schema/*.py` should use Pydantic models for request/response contracts.
- `api/deps.py` may expose FastAPI `Depends` helpers, but actual wiring should be
  delegated to `container.py` when possible.
- Keep SQLAlchemy sessions, ORM queries, and transaction details out of routers
  unless the project has deliberately chosen a simpler CRUD style.
- Convert domain exceptions to HTTP exceptions at the API boundary.
- Keep domain models independent from Pydantic/ORM base classes unless the
  project explicitly accepts that coupling.

---

## Naming Guidance

Prefer singular module names by domain concept:

```text
domain/entities/user.py
domain/service/user.py
domain/ports/user.py
infrastructure/adapter/user.py
api/router/user.py
api/schema/user.py
```

Use names that describe the domain concept or use case. Avoid vague modules such
as `utils.py`, `helpers.py`, or `common.py` unless they are truly generic and
small.

---

## Anti-patterns

Avoid:

- FastAPI route handlers containing business workflows.
- Domain services importing FastAPI, SQLAlchemy sessions, ORM models, or concrete
  adapters.
- Ports defined in `infrastructure/` instead of `domain/ports/`.
- Adapters returning raw ORM models into the domain when that leaks persistence
  concerns.
- Large god services such as `domain/service/service.py`.
- Creating ports for every function when no side-effect boundary exists.
- Letting `container.py` become a place for business logic.

---

## Conditional References

Read reference files only when needed:

- **Creating or reviewing the folder structure and import boundaries**: read
  `references/structure-and-boundaries.md`.
- **Implementing FastAPI routers, schemas, dependencies, app setup, or DI wiring**:
  read `references/fastapi-integration.md`.
- **Designing domain entities, services, ports, adapters, or persistence flows**:
  read `references/domain-port-adapter-examples.md`.

The source prompt used to create this skill is preserved in `ddd-lite-desc.md`.

---

## Response Pattern

When completing a DDD Lite task, summarize:

- Which files/folders were created, moved, or intentionally left unchanged.
- The layer decision for each important module.
- Any dependency rule enforced or still at risk.
- Any FastAPI, persistence, or DI behavior that changed.
- Validation run, or why validation was not run.
