# 05 — Backend Schema Doc

> Replace every bracketed placeholder with repo-specific content before committing.

## 1. Data store

- Primary DB: [e.g. Postgres + Prisma / Drift SQLite]
- Cache: [e.g. Redis]
- Roles: [e.g. admin / app with RLS]

## 2. Entities

| Entity | Key fields | Tenant-scoped? | RLS? |
|---|---|---|---|
| [Entity 1] | [fields] | [yes/no] | [yes/no] |
| [Entity 2] | [fields] | [yes/no] | [yes/no] |

## 3. Relationships

- [Entity A] → [Entity B]: [one-to-many / many-to-many] via [FK]

## 4. Indexes & constraints

- [Index name] on [table]([columns]) — [reason]
- [CHECK / UNIQUE / FK constraint]

## 5. API contracts

- [Endpoint] — [method] — [request] → [response]
- [Endpoint] — [method] — [request] → [response]

## 6. Links

- Related docs: `01-product-requirement.md`, `02-technical-requirement.md`, `03-app-flow.md`, `04-design-brief.md`, `06-implementation-plan.md`
