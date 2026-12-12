# Nested AGENTS.md Reference

This reference provides detailed structure guidelines, section specifications, and a full example for nested `AGENTS.md` files.

## Overview

A nested `AGENTS.md` provides subtree-scoped rules, architecture, and constraints for a specific directory, package, plugin, or module.

## Target File

- `<path>/AGENTS.md` (located in nested packages, plugins, or modules)

## Document Structure

Structure nested `AGENTS.md` files using the standard sections below:

- **Title**: `# <Scope> Guidelines` (e.g., `# Web Frontend Guidelines`, `# Backend Server Guidelines`).
- **Scope Overview**: Specific purpose and capabilities of the component or package.
- **Scope Structure (`## <Scope> Structure`)**: Detailed layout of files, subdirectories, and responsibilities within the subtree.
- **Architecture & Local Conventions**:
  - Detailed design patterns, module layers, or role division.
  - Subtree-specific constraints, dependencies, and integration points.
- **Local Workflow & Validation (Optional)**: Specific commands and verification procedures unique to the subtree (when differing from or supplementing the root workflow).

## Example

```markdown
# API Service Guidelines

The `@my-project/api` package exposes HTTP endpoints, request validation schemas, and route handlers for client applications.

## Service Structure

- `src/`: Root directory for the API package.
  - `handlers/`: Request handlers and business logic dispatchers.
  - `schemas/`: Input validation schemas and type declarations.
  - `routes.ts`: Main route definitions and middleware bindings.

## Service Architecture

The API layer follows strict modular separation:

- **Routing (`routes.ts`)**: Binds paths and HTTP verbs to handlers without embedding business logic.
- **Validation (`schemas/`)**: Validates inbound requests before handlers execute.
- **Handlers (`handlers/`)**: Dispatches validated requests to domain services and returns standardized JSON responses.
```
