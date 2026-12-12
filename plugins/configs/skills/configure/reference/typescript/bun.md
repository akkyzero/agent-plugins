# Bun

This reference provides guidelines and configuration patterns for Bun runtime and package manager settings in `bunfig.toml`.

## When to Use

Apply this reference whenever:

- Introducing Bun to a project.
- Reviewing, creating, or modifying Bun configurations (`bunfig.toml`).

## Target File

- `bunfig.toml` (located in the project root)

## Guidelines

- **Include only what is needed**: Include only configuration sections and keys applicable to the project.
- **JSON Schema**: Declare the schema at the very beginning of `bunfig.toml` using `#:schema https://www.schemastore.org/bunfig`.

## 1. Package Installation (`[install]`)

Configure dependency installation behavior under the `[install]` table:

### `linker`

Specifies the linking strategy for installed dependencies:

- **Single-package projects**: Set to `"isolated"` to use a symlinked, non-hoisted dependency structure that isolates packages and prevents phantom dependencies:
  ```toml
  [install]
  linker = "isolated"
  ```
- **Workspaces / Monorepos**: Omit this setting. Workspaces use `"isolated"` by default, so explicit configuration is redundant.

### `globalStore`

Enables the global package store to save disk space and accelerate dependency installation by sharing packages across projects:

- **All projects**: Set to `true`:
  ```toml
  [install]
  globalStore = true
  ```

### `publicHoistPattern`

Defines package name glob patterns to hoist to the root `node_modules` directory under an isolated linker layout:

- **When depending on `@types/bun`**: Specify `["@types/node", "bun-types"]` so ambient type definitions can be resolved globally by TypeScript:
  ```toml
  [install]
  publicHoistPattern = ["@types/node", "bun-types"]
  ```
- **When not depending on `@types/bun`**: Omit this setting unless other transitive packages explicitly require hoisting.

### `minimumReleaseAge`

Configures the minimum age (in seconds) required for a package release to be installed, preventing supply chain attacks from recently published packages:

- **All projects**: Set to `259200` (3 days):
  ```toml
  [install]
  minimumReleaseAge = 259200
  ```

## Configuration Examples

### Single Package

#### With `@types/bun`

```toml
#:schema https://www.schemastore.org/bunfig

[install]
linker = "isolated"
globalStore = true
publicHoistPattern = ["@types/node", "bun-types"]
minimumReleaseAge = 259200
```

#### Without `@types/bun`

```toml
#:schema https://www.schemastore.org/bunfig

[install]
linker = "isolated"
globalStore = true
minimumReleaseAge = 259200
```

### Workspace / Monorepo

#### With `@types/bun`

```toml
#:schema https://www.schemastore.org/bunfig

[install]
globalStore = true
publicHoistPattern = ["@types/node", "bun-types"]
minimumReleaseAge = 259200
```

#### Without `@types/bun`

```toml
#:schema https://www.schemastore.org/bunfig

[install]
globalStore = true
minimumReleaseAge = 259200
```
