# Avoiding Excessive Entities in FSD-Lite

Use this reference when deciding whether to create an entity or keep code in a
route, feature, widget, or shared segment.

---

## Principle

Entities are low in the dependency graph and can be imported by many layers.
That makes them powerful but expensive to change. Create an entity only when a
business concept has a stable, reusable boundary.

Starting without `entities/` is valid FSD-Lite.

---

## When Not to Create an Entity

Avoid creating an entity when:

- The code is used by only one route.
- The code is just an API response type with no domain behavior.
- The code is a simple CRUD wrapper.
- The domain boundary is speculative or likely to change.
- The only reason is "this looks like a noun".

```text
// Prefer route-local when used only here
src/routes/profile/
  +page.svelte
  +page.server.ts
  profile-form.svelte
  model/
    profile-schema.ts
```

---

## When to Create an Entity

Create `entities/<name>/` when:

- The domain concept is reused by multiple routes/features/widgets.
- It has domain rules, validation, transformations, or state that should stay
  consistent.
- The name matches language used by product/domain experts.
- It is useful for a new developer to understand the app's core concepts.

```text
src/entities/operation-device/
  model/
    operation-device.ts
    operation-device-schema.ts
  api/
    get-operation-device.ts
  ui/
    operation-device-card.svelte
  index.ts
```

---

## CRUD Placement

Generic CRUD plumbing belongs in `shared/api` or in the consuming feature/route.
Do not create an entity just to mirror every endpoint.

```text
src/shared/api/
  client.ts
  request.ts

src/features/dialog-device/api/
  save-device.ts        ← feature-owned command

src/entities/device/api/
  get-device.ts         ← entity query only if reused as domain API
```

If CRUD includes meaningful domain rules, transactions, optimistic updates, or
transformations used across the app, an entity can be appropriate.

---

## Auth/User Guidance

Do not create `entities/user` only to store a token or login response.

Recommended default:

```text
src/shared/stores/
  auth.ts               ← token/session store abstraction
src/shared/api/
  client.ts             ← reads token through shared abstraction
```

Create `entities/user` when user/profile data is a real domain model reused for
non-auth purposes, such as avatars, authors, mentions, permissions, or account
settings.

```text
src/entities/user/
  model/
    user.ts
    current-user.ts
  api/
    get-current-user.ts
  ui/
    user-avatar.svelte
  index.ts
```

---

## Thin Client vs Thick Client

- **Thin client:** backend owns most business logic; frontend displays and sends
  forms. Use fewer entities; keep more logic in routes/features.
- **Thick client:** frontend owns significant domain behavior. Entities become
  more valuable.

A single app may have both areas. Apply the rule per domain area.

---

## Entity UI Caution

Entity UI is allowed, but keep it representation-focused.

Good entity UI:

- `operation-device-card.svelte`
- `user-avatar.svelte`
- `scenario-badge.svelte`

Avoid entity UI that owns a workflow:

- Save dialogs
- Multi-step forms
- Page-specific panels
- Components importing sibling entities/features

Move workflows to `features` or compose them in `routes/widgets`.

---

## Review Checklist

Before adding an entity:

1. Is it used in at least two meaningful places now?
2. Does it contain domain logic, not just DTOs?
3. Would a route-local `model/` or feature `model/` be simpler?
4. Can shared infrastructure solve the problem without domain coupling?
5. Is the public API narrow and stable?
