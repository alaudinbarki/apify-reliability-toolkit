# 02 — Technical Requirement Doc (TRD)

> Replace every bracketed placeholder with repo-specific content before committing.

## 1. Stack summary

| Layer | Choice | Version | Reason |
|---|---|---|---|
| Language | [e.g. TypeScript / Dart] | [x.y] | |
| Framework | [e.g. Next.js / NestJS / Flutter] | [x.y] | |
| Database | [e.g. Postgres / SQLite / Drift] | [x.y] | |
| Cache / queue | [e.g. Redis / BullMQ] | [x.y] | |
| Deploy | [e.g. Docker / VPS / Cloudflare] | | |

## 2. Architecture overview

[High-level description + a text diagram of services, packages, and data flow.]

```
[client] --> [api] --> [db]
     --> [worker] --> [redis]
```

## 3. Key interfaces & contracts

- [API contract / route]
- [Shared package contract]
- [Public surface]

## 4. Constraints & non-functional requirements

- Performance: [e.g. page load < 2s]
- Reliability: [e.g. 99.9% uptime]
- Security: [e.g. RLS, httpOnly cookies]
- Accessibility: [e.g. WCAG AA]

## 5. Integration points

- External APIs: [names + auth]
- Third-party services: [names]

## 6. Links

- Related docs: `01-product-requirement.md`, `03-app-flow.md`, `04-design-brief.md`, `05-backend-schema.md`, `06-implementation-plan.md`
