# AGENTS.md

This reference provides guidelines and patterns for configuring `AGENTS.md` files across projects and subtrees.

## When to Use

Apply this reference whenever:

- Introducing `AGENTS.md` to a project or repository.
- Setting up nested `AGENTS.md` files for subdirectories, packages, plugins, or modules.
- Reviewing, creating, or modifying agent instructions, workflows, and conventions.

## Target Files

- `AGENTS.md` (located in the project root)
- `<path>/AGENTS.md` (located in nested packages, plugins, or modules)

## Guidelines

- **Hierarchical Design**: Use the root `AGENTS.md` for project-wide conventions and nested `AGENTS.md` files for subtree-specific patterns. Nearest nested files take precedence within their directory.
- **Conciseness & Actionability**: Provide clear, deterministic, and actionable instructions. Keep descriptions concise and avoid conversational filler or redundant documentation.
- **Deterministic Workflows**: Always define clear verification and validation steps that agents can execute autonomously.
- **Two-Stage Authoring**: During project initialization, establish the initial `AGENTS.md` skeleton during baseline setup, then update it with the finalized project structure and concrete verification commands from [Tasks](../../tasks/index.md) after language-specific and automation configurations are complete.

## Document Architecture

Depending on the file location, structure `AGENTS.md` in accordance with the dedicated reference guides below:

- **[Root `AGENTS.md`](root.md)**: Establishes repository-wide standards and coordinates agent activities across the entire workspace (`# Agent Guidelines`).
- **[Nested `AGENTS.md`](nested.md)**: Provides subtree-scoped rules, architecture, and constraints for a specific directory, package, or plugin (`# <Scope> Guidelines`).

## References

- [Tasks](../../tasks/index.md)
