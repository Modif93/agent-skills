# FastAPI Integration for DDD Lite

Use this reference when implementing API routers, schemas, dependency injection, app setup, or container wiring.

## `application.py`

`application.py` should create the FastAPI application and include routers.

```python
from fastapi import FastAPI

from webapp.api.router import user
from webapp.container import build_container


def create_app() -> FastAPI:
    container = build_container()

    app = FastAPI(title="Web App")
    app.state.container = container
    app.include_router(user.router, prefix="/users", tags=["users"])
    return app


app = create_app()
```

## `container.py`

`container.py` is the composition root. It constructs infrastructure adapters and injects them into domain services.

```python
from dataclasses import dataclass

from webapp.domain.service.user import UserService
from webapp.infrastructure.adapter.user import SqlAlchemyUserRepository
from webapp.infrastructure.database.database import create_session_factory


@dataclass(slots=True)
class Container:
    user_service: UserService


def build_container() -> Container:
    session_factory = create_session_factory()
    user_repository = SqlAlchemyUserRepository(session_factory=session_factory)
    user_service = UserService(user_repository=user_repository)
    return Container(user_service=user_service)
```

## `api/deps.py`

Keep FastAPI dependency extraction in `api/deps.py`. It may read from `app.state.container`.

```python
from typing import Annotated

from fastapi import Depends, Request

from webapp.domain.service.user import UserService


def get_user_service(request: Request) -> UserService:
    return request.app.state.container.user_service


UserServiceDep = Annotated[UserService, Depends(get_user_service)]
```

## Router Pattern

Routers should be thin.

```python
from fastapi import APIRouter, HTTPException, status

from webapp.api.deps import UserServiceDep
from webapp.api.schema.user import CreateUserRequest, UserResponse
from webapp.domain.service.user import UserAlreadyExists

router = APIRouter()


@router.post("/", response_model=UserResponse, status_code=status.HTTP_201_CREATED)
def create_user(payload: CreateUserRequest, user_service: UserServiceDep) -> UserResponse:
    try:
        user = user_service.create_user(email=payload.email, name=payload.name)
    except UserAlreadyExists as exc:
        raise HTTPException(status_code=status.HTTP_409_CONFLICT, detail=str(exc)) from exc

    return UserResponse.from_domain(user)
```

## Schema Pattern

Pydantic schemas are API contracts, not domain entities.

```python
from pydantic import BaseModel, EmailStr

from webapp.domain.entities.user import User


class CreateUserRequest(BaseModel):
    email: EmailStr
    name: str


class UserResponse(BaseModel):
    id: str
    email: str
    name: str

    @classmethod
    def from_domain(cls, user: User) -> "UserResponse":
        return cls(id=user.id, email=user.email, name=user.name)
```

## Error Mapping

- Domain raises domain-specific exceptions.
- API maps them to HTTP status codes.
- Infrastructure raises adapter-specific errors only when they cannot be translated into domain outcomes.

## Testing Strategy

- Unit-test domain services with fake port implementations.
- Test adapters with database or external-service test doubles.
- Test routers with dependency overrides or a test container.
