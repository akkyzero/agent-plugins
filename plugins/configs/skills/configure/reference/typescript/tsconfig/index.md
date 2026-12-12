# TypeScript

This reference provides guidelines and configuration patterns for TypeScript compiler options and Project References across runtimes, frameworks, and tooling.

## When to Use

Apply this reference whenever:

- Initializing or setting up TypeScript in a project.
- Reviewing, creating, or modifying `tsconfig.json` and runtime- or framework-specific TSConfig files.
- Organizing TypeScript projects using Project References across runtimes, frameworks, or workspace packages.

## Target Files

- `tsconfig.json` (root solution-style configuration or workspace root configuration)
- `tsconfig.config.json` (tooling and project configuration files)
- Runtime and framework configurations:
  - **Bun**: `tsconfig.src.json`, `tsconfig.test.json`
  - **SvelteKit**: `tsconfig.app.json`, `tsconfig.app.service-worker.json`
  - **WXT**: `tsconfig.app.json`

## Guidelines

- **Conciseness**: Keep configurations minimal. Inherit compiler options from `@tsconfig/*` and framework bases rather than repeating default options.
- **Consistent ordering**: Maintain consistent key ordering across TSConfig files (`$schema`, `files`, `extends`, `include`, `exclude`, `references`, `compilerOptions`).
- **JSON Schema**: Include the SchemaStore schema declaration (`"$schema": "https://www.schemastore.org/tsconfig"`) at the top of every TSConfig file.
- **Explicit relative paths**: Prefix all relative file and directory paths with `./` (e.g., `./src/**/*`, `./tsconfig.config.json`).
- **Solution-style root**: Use the top-level `tsconfig.json` as a solution-style coordinator with `"files": []` and `"references"` pointing to runtime-, framework-, or package-specific configurations.

## 1. TSConfig Bases (`extends`)

Configure compiler option inheritance using an array in the `extends` property:

### Required Bases

Configure compiler option inheritance using an array in the `extends` property. In TypeScript, later entries in the `extends` array override settings from earlier entries.

Order the entries as follows:

1. **`@tsconfig/recommended`**: Provides baseline modern compiler defaults.
2. **Runtime / Framework bases**: Insert runtime or framework configurations (e.g., `@tsconfig/bun`) to apply platform-specific settings.
3. **`@tsconfig/strictest`**: Place `@tsconfig/strictest` at the end of the `extends` array so maximum strictness rules take precedence and are not inadvertently weakened by runtime or framework defaults.

Example:

```jsonc
"extends": [
  "@tsconfig/recommended/tsconfig",
  "@tsconfig/bun/tsconfig",
  "@tsconfig/strictest/tsconfig",
]
```

### Runtime and Framework Bases

Insert runtime or framework configurations between `@tsconfig/recommended` and `@tsconfig/strictest` based on the project's technology stack:

- **Bun**: Insert `@tsconfig/bun/tsconfig`.
- **SvelteKit**: Insert `"$app/tsconfig"` (or `"$app/tsconfig/service-worker"` for Service Workers).
- **WXT**: Insert `"./.wxt/tsconfig"`.

### Dependency Installation

Install the required `@tsconfig/*` base packages as development dependencies:

- **Baseline**:
  ```bash
  bun a -dE @tsconfig/recommended @tsconfig/strictest
  ```
- **When using Bun runtime**:
  ```bash
  bun a -dE @tsconfig/recommended @tsconfig/bun @tsconfig/strictest
  ```

## 2. Solution `tsconfig.json`

The top-level `tsconfig.json` serves as the solution-style root coordinator using Project References (`references`) for both single-package projects and monorepo / workspace repositories:

- **Empty files list (`"files": []`)**: Always set `"files": []` so the root coordinator never compiles files directly.
- **Reference coordination (`"references"`)**: Loads all child configurations or workspace packages using Project References.
- **No `"composite": true` required**: Because the solution-style root specifies `"files": []`, TypeScript does not enforce `"composite": true` on its referenced configurations. Omitting `"composite": true` keeps configurations minimal and allows referenced files (such as `tsconfig.config.json` and `tsconfig.test.json`) to set `"noEmit": true` without conflicting with `composite`.
- **Strict ordering**: Declare references ordered by directories first, then files, each sorted in alphabetical order.

### Single-Package Projects

In a single-package project, the root `tsconfig.json` references `tsconfig.config.json` alongside the project's runtime- or framework-specific configurations:

```jsonc
{
  "$schema": "https://www.schemastore.org/tsconfig",
  "files": [],
  "references": [
    { "path": "./tsconfig.config.json" },
    { "path": "./tsconfig.src.json" },
    { "path": "./tsconfig.test.json" },
  ],
}
```

### Monorepo / Workspace Projects

In a monorepo or multi-package workspace, the top-level root `tsconfig.json` orchestrates workspace package directories alongside root-level configuration files (`tsconfig.config.json`):

```jsonc
{
  "$schema": "https://www.schemastore.org/tsconfig",
  "files": [],
  "references": [
    { "path": "./packages/cli" },
    { "path": "./packages/core" },
    { "path": "./tsconfig.config.json" },
  ],
}
```

- **Package-level configurations**: Each workspace package maintains its own solution-style `tsconfig.json` referencing its split category configurations (`tsconfig.src.json`, `tsconfig.app.json`, etc.). When package A depends on package B, package A's configuration references package B.

## 3. Runtimes and Frameworks

Configure TypeScript according to the runtime and framework adopted by the project. Detailed specifications, options, and full examples are documented in their respective reference guides:

- **Configuration Files (`tsconfig.config.json`)**: Type checks repository configuration files, bundler configurations, and development scripts (e.g., `*.config.ts`, Vite, ESLint, Playwright). Does not emit output (`"noEmit": true`). Refer to [Configuration Files Reference](config.md).
- **Bun**: For backend, CLI, and server applications running on Bun. Splits source code (`tsconfig.src.json`) and test suites (`tsconfig.test.json`), inheriting `@tsconfig/bun/tsconfig`. Refer to [Bun Reference](bun.md).
- **SvelteKit**: For SvelteKit web applications. Manages routes and components in `tsconfig.app.json` (inheriting `"$app/tsconfig"`, specifying `include`, and excluding `./src/service-worker.*` when a Service Worker is used) and Service Workers in `tsconfig.app.service-worker.json` (inheriting `"$app/tsconfig/service-worker"`). Registers `typescript-svelte-plugin` for Svelte component interaction (which may potentially transition to TypeScript Content Mappers in the future). Refer to [SvelteKit Reference](sveltekit.md).
- **WXT**: For browser extensions. Configures extension entry points in `tsconfig.app.json` inheriting `"./.wxt/tsconfig"`, pinning `"rootDir": "./src"`, and including `"./.wxt/wxt.d.ts"`. Refer to [WXT Reference](wxt.md).

## References

Detailed guidelines and configuration specifications for each runtime, framework, and tooling file are documented in their respective reference files:

- [Configuration Files (`tsconfig.config.json`)](config.md)
- [Bun Runtime](bun.md)
- [SvelteKit Framework](sveltekit.md)
- [WXT Browser Extension Framework](wxt.md)
