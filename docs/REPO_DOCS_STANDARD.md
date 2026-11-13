# Repo Docs Standard — The 6-Doc Rule

**Applies to:** every repo, existing and new (products, systems, apps, ideas).
**Audience:** every agent (Claude, Codex, OpenCode, etc.) and every human who touches the repo.

## The rule

Every repository must carry exactly **six living documents** under `docs/`. They are the single source of truth for what the repo is, why it exists, how it works, and how to build it.

No agent starts writing code in a repo until it has read all six docs. If any doc is missing or out of date relative to the code, the agent updates it first.

| # | File | Purpose | Answers |
|---|------|---------|---------|
| 01 | `docs/01-product-requirement.md` | Product Requirement Doc (PRD) | What are we building, for whom, and why? What problems does it solve? What's in/out of scope? How do we know it's successful? |
| 02 | `docs/02-technical-requirement.md` | Technical Requirement Doc (TRD) | How is it built? Stack, architecture, interfaces, constraints, non-functional requirements. |
| 03 | `docs/03-app-flow.md` | App Flow Doc | What are the user journeys and screen flows? States, transitions, edge cases, empty/error/loading states. |
| 04 | `docs/04-design-brief.md` | Design Brief Doc | Visual and interaction direction — tone, tokens, components, accessibility. |
| 05 | `docs/05-backend-schema.md` | Backend Schema Doc | What is the data model? Entities, relationships, roles/RLS, API contracts. |
| 06 | `docs/06-implementation-plan.md` | Implementation Plan | Who builds what, when? Phases, tasks, dependencies, rollout, cutover. |

## Where the files live

```
<repo>/
  docs/
    01-product-requirement.md
    02-technical-requirement.md
    03-app-flow.md
    04-design-brief.md
    05-backend-schema.md
    06-implementation-plan.md
    REPO_DOCS_STANDARD.md   (this file)
    templates/              (copied to new repos — see docs/templates/README.md)
```

## Agent awareness (mandatory)

Every repo must make agents aware of this rule via:

- `AGENTS.md` — documents the 6-doc rule and points at `docs/`.
- `CLAUDE.md` — documents the 6-doc rule and points at `docs/`.
- Agent-specific config (`.claude/`, `.agents/`, `.qoder/`, etc.) where present.

When a new agent (Claude, Codex, OpenCode, Cursor, GitHub Copilot, etc.) opens the repo, `AGENTS.md` / `CLAUDE.md` is its first read, so it learns the rule immediately.

## For new repos / new ideas

1. Copy `docs/templates/` into the new repo's `docs/`.
2. Rename `templates/NN-*.md` → `NN-*.md` and fill in each section.
3. Add `AGENTS.md` and `CLAUDE.md` (see `docs/templates/agent-awareness.md`) pointing at the 6 docs.
4. Commit all six docs before writing feature code.

## Keeping them current

- The six docs are version-controlled with the code.
- Update them in the same PR as any change to product scope, stack, flows, design, schema, or plan.
- Treat them as living docs, not one-time artifacts.
