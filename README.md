# Demo Project Starter (Agents System)

A reusable starter template for building portfolio-ready demo projects with modular frontend architecture and agent-guided implementation.

## Purpose

This repository exists to standardize how demo projects are created, structured, and documented.

It is designed to help new projects start with:

- thin route files
- modular page composition
- reusable UI primitives
- clear separation of concerns
- consistent documentation
- predictable structure for coding agents like Codex

## Included Agents

The `.agents/` folder defines the project rules:

- `architecture-agent.md` → project structure and separation of concerns
- `design-agent.md` → visual consistency and UI direction
- `frontend-agent.md` → implementation standards
- `qa-agent.md` → validation and review checklist
- `docs-agent.md` → README and documentation quality

## Intended Structure

All demo projects built from this starter should use this structure inside `src/`:

- `app/` → route entrypoints only
- `modules/` → page-level composition
- `modules/*/sections/` → major page sections
- `components/ui/` → reusable UI primitives
- `components/[domain]/` → domain-specific components
- `hooks/` → reusable stateful logic
- `lib/` → types, data, and utilities

## How to Use

1. Clone this repository
2. Update `.agents/PROJECT_CONTEXT.md`
3. Create the project-specific modules, sections, components, hooks, and lib files
4. Ask your coding agent to follow all rules inside `.agents/`
5. Build the project on top of this architecture

## Notes

This is not meant to be a finished product.
It is a reusable system for creating small, high-quality demo repositories faster and with better consistency.