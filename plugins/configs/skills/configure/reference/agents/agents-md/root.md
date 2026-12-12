# Root AGENTS.md Reference

This reference provides detailed structure guidelines, section specifications, and a full example for the root `AGENTS.md` file.

## Overview

A root `AGENTS.md` establishes repository-wide standards and coordinates AI agent activities across the entire workspace.

## Target File

- `AGENTS.md` (located in the project root)

## Document Structure

Structure the root `AGENTS.md` using the standard sections below:

- **Title**: Exactly `# Agent Guidelines`.
- **Project Overview**: Brief summary of the project's purpose, scope, and primary deliverables.
- **Project Structure (`## Project Structure`)**: Overview of the top-level directory layout and architectural boundaries.
- **Agent Workflow (`## Agent Workflow`)**: Deterministic, sequential steps for executing tasks:
  - `1. Implement Changes`: Review existing code and conventions, then apply modifications.
  - `2. Verify & Validate`: Run tests, linters, builds, or CLI validation commands.
  - `3. Update Documentation`: Update relevant documentation, specifications, and `AGENTS.md` files.
- **Commit Message Conventions (`## Commit Message Conventions`)**: Specification of commit message formatting (e.g., Conventional Commits format, allowed types, scopes, breaking changes with `!`, and concrete examples).

## Example

```markdown
# Agent Guidelines

The `my-project` project provides core application services and developer tools for the platform.

## Project Structure

- `packages/`: Modular workspace packages comprising the application.
  - `api/`: REST API backend service.
  - `core/`: Shared business logic and domain models.
  - `web/`: Frontend user interface application.
- `docs/`: Project documentation and architecture decision records.

## Agent Workflow

When executing tasks in this project, follow these sequential steps:

1. **Implement Changes**: Review existing implementations, follow local coding conventions, and implement changes cleanly.
2. **Verify & Validate**: Run tests, verify formatting, and check with linters.
3. **Update Documentation**: Update relevant documentation and `AGENTS.md` when architectural patterns or conventions change.

## Commit Message Conventions

Every commit message must adhere to Conventional Commits format:

- Format: `<type>[optional scope][!]: <description>`
- Types: `build`, `chore`, `ci`, `docs`, `feat`, `fix`, `perf`, `refactor`, `revert`, `style`, `test`
- Scope: Target package or component name (e.g., `api`, `core`, `web`, `docs`).
- Breaking Changes: Append `!` before the colon (e.g., `feat!:` or `feat(api)!:`) to indicate a breaking change.
- Examples:
  - `feat(api): add user profile endpoint`
  - `feat(api)!: remove deprecated v1 endpoints`
  - `fix(core): handle network timeout in auth client`
  - `docs: update setup instructions in README`
```
