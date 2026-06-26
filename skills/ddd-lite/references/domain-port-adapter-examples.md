# Domain, Port, and Adapter Examples

Use this reference when designing domain entities, domain services, ports, and infrastructure adapters.

## Domain Entity

```python
from dataclasses import dataclass


@dataclass(slots=True)
class User:
    id: str
    email: str
    name: str

    def rename(self, name: str) -> None:
        if not name.strip():
            raise ValueError("user name must not be empty")
        self.name = name
```

Keep entities pure. Avoid inheriting from ORM or Pydantic base classes unless the project explicitly chooses that tradeoff.

## Domain Port

Ports describe what the domain service needs. They live in `domain/ports/`.

```python
from typing import Protocol

from webapp.domain.entities.user import User


class UserRepository(Protocol):
    def get_by_email(self, email: str) -> User | None:
        ...

    def save(self, user: User) -> None:
        ...
```

Use ports for side effects such as persistence, external APIs, message publishing, clocks, ID generation, storage, and caches.

## Domain Service

Domain services orchestrate use cases and depend on ports, not adapters.

```python
from dataclasses import dataclass
from uuid import uuid4

from ..entities.user import User
from ..ports.user import UserRepository


class UserAlreadyExists(Exception):
    pass


class UserService:
    user_repository: UserRepository

    def create_user(self, email: str, name: str) -> User:
        if self.user_repository.get_by_email(email) is not None:
            raise UserAlreadyExists(f"user already exists: {email}")

        user = User(id=str(uuid4()), email=email, name=name)
        user.rename(name)
        self.user_repository.save(user)
        return user
```

## Infrastructure Adapter

Adapters implement ports using concrete technologies.

```python
from collections.abc import Callable

from sqlalchemy.orm import Session

from webapp.domain.entities.user import User
from webapp.domain.ports.user import UserRepository


class SqlAlchemyUserRepository(UserRepository):
    def __init__(self, session_factory: Callable[[], Session]) -> None:
        self._session_factory = session_factory

    def get_by_email(self, email: str) -> User | None:
        with self._session_factory() as session:
            row = session.query(UserRow).filter(UserRow.email == email).one_or_none()
            if row is None:
                return None
            return User(id=row.id, email=row.email, name=row.name)

    def save(self, user: User) -> None:
        with self._session_factory() as session:
            row = UserRow(id=user.id, email=user.email, name=user.name)
            session.add(row)
            session.commit()
```

`UserRow` is an ORM model owned by infrastructure. Map ORM rows to domain entities before returning to domain services.

## When Not to Create a Port

Avoid a port when:

- The code is pure computation with no side effects.
- The dependency is already a stable domain concept.
- The abstraction would only mirror one trivial adapter with no testing or replacement value.

Create a port when:

- The domain must be tested without the external system.
- The implementation may change, e.g. DB to API, local storage to cloud storage.
- The dependency crosses a process/network/persistence boundary.
- The operation has business meaning and should be named in domain language.

## Transaction Boundary Options

Choose one clear transaction strategy:

1. Adapter owns each transaction for simple use cases.
2. Unit-of-work port coordinates multi-repository transactions.
3. Application/domain service receives a transaction-capable port.

Do not let random routers, adapters, and domain services each partially own transaction state.
