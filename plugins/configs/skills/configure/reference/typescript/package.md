# package.json

This reference provides guidelines and patterns for configuring `package.json` manifests across TypeScript projects.

## When to Use

Apply this reference whenever:

- Initializing or setting up a TypeScript project.
- Reviewing, creating, or modifying `package.json`.

## Target File

- `package.json` (located in the project root or workspace package directory)

## Guidelines

- **Conciseness**: Keep `package.json` minimal, including only fields actively required by the project.
- **Standard JSON**: Write `package.json` as strict standard JSON without comments or trailing commas, as Node.js, npm, and ecosystem tooling parse manifests strictly.
- **Consistent ordering**: Maintain consistent and deterministic key ordering across all `package.json` manifests.
- **JSON Schema**: Include the official SchemaStore schema declaration (`"$schema": "https://www.schemastore.org/package"`) at the top of the file for editor autocompletion and validation.

## 1. Core Fields

Configure core manifest fields in accordance with the following rules:

### `name`

Specifies the unique name of the package or project using lowercase kebab-case (e.g., `my-project`), adhering to npm naming conventions (URL-safe characters without leading dots or underscores).

- **Workspace packages**: For packages in a monorepo workspace, always use the scoped format `@<project-name>/<package-name>`:
  ```json
  "name": "@my-project/core"
  ```

### `version`

Specifies the package version adhering to Semantic Versioning (SemVer):

- **TypeScript library development only**: Specify this field only when developing TypeScript libraries intended for publishing or versioned distribution. For private projects, internal applications, and services, omit this field:
  ```json
  "version": "0.1.0"
  ```

### `private`

Controls whether the package can be published to a package registry (such as npm):

- **Private projects**: Set to `true` for all projects, applications, services, internal tools, and monorepo workspace roots that are not explicitly intended for public release:
  ```json
  "private": true
  ```
- **Publishable libraries / tools**: Omit this field (or set to `false`) only when developing libraries, CLI tools, or packages specifically intended to be published to a registry.

### `type`

Specifies the package module format:

- **All projects**: Always set to `"module"` to enforce ECMAScript Modules (ESM) across the project:
  ```json
  "type": "module"
  ```

### `license`

Specifies the legal licensing terms for the codebase:

- **When a license exists**: Set to the appropriate valid SPDX license identifier (e.g., `"MIT"`, `"Apache-2.0"`):
  ```json
  "license": "MIT"
  ```
- **When no license exists**: Set to `"UNLICENSED"` to explicitly indicate that the code is proprietary and no reuse license is granted:
  ```json
  "license": "UNLICENSED"
  ```

## 2. Subpath Imports (`imports`)

Configure internal path aliases using Node.js-standard subpath imports (`"imports"`) in `package.json` instead of non-standard `tsconfig.json` `paths` mappings:

- **Named `#`-prefixed subpaths**: Always define named prefixes such as `#lib/*` rather than a bare root wildcard (`#/*`):
  ```json
  {
    "imports": {
      "#lib/*": "./src/lib/*"
    }
  }
  ```
- **Explicit relative target paths**: Prefix all target paths with `./` (e.g., `./src/lib/*`).

> **Warning**: Do **not** use `#/...` (e.g., `"#/*": "./src/*"`) as a subpath import pattern. Bun currently has a bug where `#/...` subpath imports cannot be resolved ([oven-sh/bun#28995](https://github.com/oven-sh/bun/issues/28995)).

## 3. Lifecycle Scripts (`scripts`)

Configure `"scripts.postinstall"` in `package.json` when project tools or frameworks require automated setup after installing dependencies (omit `"scripts"` if no lifecycle scripts are needed):

- **Lefthook**: Run `lefthook install` when [Lefthook](../git/lefthook.md) is configured so Git hooks are installed automatically on `bun i`.
- **WXT**: Run `wxt prepare` when [WXT](tsconfig/wxt.md) is used so generated TypeScript configs and ambient types (`./.wxt/tsconfig`, `./.wxt/wxt.d.ts`) are prepared automatically.
- **Multiple commands**: Chain multiple setup commands sequentially with `&&` when more than one applies:
  ```json
  {
    "scripts": {
      "postinstall": "lefthook install && wxt prepare"
    }
  }
  ```

### Single-Tool Examples

- **Lefthook only**:
  ```json
  {
    "scripts": {
      "postinstall": "lefthook install"
    }
  }
  ```
- **WXT only**:
  ```json
  {
    "scripts": {
      "postinstall": "wxt prepare"
    }
  }
  ```
