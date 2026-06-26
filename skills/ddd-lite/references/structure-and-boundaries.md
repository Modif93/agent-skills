# DDD Lite Structure and Boundaries

Use this reference when creating, reviewing, or refactoring a FastAPI service that follows DDD Lite.

## Canonical Structure

```text
webapp/
  api/
    router/
      user.py
      product.py
    schema/
      user.py
      product.py
    deps.py
    openapi.py
  domain/
    entities/
      user.py
      product.py
    service/
      user.py
      product.py
    ports/
      user.py
      product.py
  infrastructure/
    adapter/
      user.py
      product.py
    config/
      config.py
    database/
      database.py
    logger/
  application.py
  container.py
```

## Dependency Direction

```text
api -> domain <- infrastructure
api -> container -> infrastructure
```

Rules:

- `domain/` is the center and should be framework-independent.
- `api/` may import domain services and schemas/mappers, but should not directly depend on persistence details.
- `infrastructure/` may import domain ports/entities to implement them.
- `container.py` may import both domain services and infrastructure adapters to wire dependencies.
- `application.py` may import API routers and container setup.

## Layer Checklist

### `api/`

Good:

- FastAPI `APIRouter`
- Pydantic request/response schemas
- Auth/session/request dependency extraction
- HTTP status mapping
- OpenAPI metadata

Bad:

- SQL queries
- Business workflows
- Domain invariants
- Direct third-party SDK orchestration

### `domain/`

Good:

- Entities and value objects
- Business validation and policies
- Use-case services
- Port protocols
- Domain exceptions

Bad:

- FastAPI imports
- SQLAlchemy session imports
- Environment variable parsing
- Concrete adapter construction

### `infrastructure/`

Good:

- Database connection/session setup
- ORM models and repository adapters
- HTTP client adapters
- Cache/queue/storage adapters
- Config and logging implementations

Bad:

- Business policy decisions
- HTTP route declarations
- Domain service orchestration that should be in `domain/service/`

## Common Refactoring Moves

| Problem | Move |
| --- | --- |
| Router contains business rules | Move rule to `domain/service/<concept>.py` |
| Domain imports SQLAlchemy session | Define a port in `domain/ports/`, implement it in `infrastructure/adapter/` |
| API calls third-party SDK directly | Define a domain port and infrastructure adapter |
| Adapter constructs service internally | Move wiring to `container.py` |
| Pydantic model used as domain entity | Create a domain entity/value object and map at API boundary |
| Shared technical helper used everywhere | Place in focused `infrastructure/` or project-level common module, not domain unless pure |

## Boundary Review Questions

- Can `domain/` be imported and unit-tested without FastAPI or a database?
- Can an adapter be swapped without changing domain service code?
- Are HTTP status codes and request details kept outside domain services?
- Are transactions owned by a clear boundary: adapter, unit-of-work, or service policy?
- Does `container.py` wire dependencies without hiding business rules?
