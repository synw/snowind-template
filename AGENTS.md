# Snowind Template

## Mission
A Vue 3 + TypeScript starter template with multi-theme support, Tailwind CSS v4, and a mobile-responsive layout.

## Repositories

| Repo | Path | Purpose |
|------|------|---------|
| snowind-template | `/` | Vue 3 + TypeScript SPA starter with Tailwind CSS theming and AI streaming |

## Quick Start for AI Agents

1. Read `.agents/documentation/decision-tree.md` — the router: it tells you exactly which doc or source file your task needs.
2. Most tasks end here: go straight to the listed source files. Do not load every doc.
3. Load additional docs only when needed:
   - `.agents/documentation/project-overview.md` — only for conceptual context
   - `.agents/documentation/codebase-summary.md` — only for entry points, key files, and architecture detail
   - `.agents/documentation/project-nav.md` — only for deep reference (routes, conventions, snippets)

## Conventions

→ See `.agents/documentation/project-nav.md` § Key Conventions & Patterns (single source of truth).

## Documentation

- `decision-tree.md` — Router: task → doc/file map
- `project-overview.md` — Concise context (~1 page)
- `project-nav.md` — Canonical deep reference (conventions, snippets, maps)
- `codebase-summary.md` — Machine-readable summary of this module
- `colors.md` — Tailwind semantic colors cheat sheet
- `css-system-guide.md` — CSS system guide: Tailwind v4 + semantic-colors internals, theming & dark mode patterns
- `src/` — Application source root (see codebase-summary.md for module breakdown)

Use this documentation to navigate the project, starting with `.agents/documentation/decision-tree.md`.
