# Snowind Template — Project Overview

> **Role**: Concise "what is this" for context loading (~1 page overview).
> **See also**: `.agents/documentation/decision-tree.md` to find the right doc for your task.
> **See also**: `.agents/documentation/project-nav.md` for deep reference (conventions, snippets, maps).

---

## What is Snowind Template?

A Vue 3 + TypeScript single-page application starter template for [Snowind](https://github.com/synw/snowind). It provides a complete foundation with multi-theme support (12 themes), Tailwind CSS v4 utility classes, mobile-responsive layout, and AI inference streaming integration via `@agent-smith` packages.

---

## Core Capabilities

- **Multi-Theme System** — 12 color themes (light + dark) using CSS custom properties; theme switching persisted in localStorage
- **Mobile-Responsive Layout** — Adaptive header with mobile slide-in menu, responsive breakpoints via `useScreenSize()`
- **AI Streaming Integration** — Real-time markdown streaming from AI inference service (`@agent-smith/server`, `markstream-vue`)
- **Composition API State** — Reactive state management via `@snowind/state` and `@vueuse/core` (no Vuex/Pinia)

---

## Key Architecture Patterns

- **Theme-Driven Styling**: CSS custom properties (`--prim-*`, `--sec-*`, `--background-*`, etc.) override per theme; `.theme-<name>` class on `<html>` triggers theme
- **Slot-Based Component Layout**: `TheHeader` composes `TheHeaderMain` with named slots for branding, menu, mobile-back, and mobile-menu
- **Service Composables**: Business logic extracted to standalone composables (`useMobileMenu`)
- **Lazy Route Loading**: Non-home routes use dynamic `import()` for code splitting
