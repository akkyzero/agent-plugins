# SvelteKit Reference

This reference provides TypeScript configuration guidelines and specifications for projects using Svelte and SvelteKit.

## Overview

In SvelteKit applications, TypeScript configurations are structured around SvelteKit's generated bases, separating the main web application into `tsconfig.app.json` and optionally Service Worker scripts into `tsconfig.app.service-worker.json`.

## Target Files

- `tsconfig.json` (root solution coordinator)
- `tsconfig.app.json` (main application and component configuration)
- `tsconfig.app.service-worker.json` (Service Worker configuration, when applicable)

## Dependency Installation

Install the required `@tsconfig/*` base configurations and Svelte TypeScript plugin as development dependencies:

```bash
bun a -dE @tsconfig/recommended @tsconfig/strictest typescript-svelte-plugin
```

> **Note**: The Svelte TypeScript plugin (`typescript-svelte-plugin`) may potentially transition to TypeScript's Content Mappers in the future.

## Solution `tsconfig.json`

The root `tsconfig.json` coordinates the SvelteKit application and configuration files:

### Standard Application

```jsonc
{
  "$schema": "https://www.schemastore.org/tsconfig",
  "files": [],
  "references": [
    { "path": "./tsconfig.app.json" },
    { "path": "./tsconfig.config.json" },
  ],
}
```

### Application with Service Worker

When utilizing a Service Worker in SvelteKit (e.g., `src/service-worker.ts`), include `tsconfig.app.service-worker.json` in the root references:

```jsonc
{
  "$schema": "https://www.schemastore.org/tsconfig",
  "files": [],
  "references": [
    { "path": "./tsconfig.app.json" },
    { "path": "./tsconfig.app.service-worker.json" },
    { "path": "./tsconfig.config.json" },
  ],
}
```

## Application Configuration (`tsconfig.app.json`)

Compiles and type checks SvelteKit routes, components, and application source code:

- **Base inheritance (`"extends"`)**: Inherit `@tsconfig/recommended/tsconfig`, SvelteKit's generated configuration `"$app/tsconfig"`, and `@tsconfig/strictest/tsconfig`.
- **Target files (`"include"`)**: Specify the source directory using `"include": ["./src"]`.
- **Service Worker exclusion (`"exclude"`)**: When utilizing a Service Worker, specify `"exclude": ["./src/service-worker.*"]`. This prevents `tsconfig.app.json` and `tsconfig.app.service-worker.json` from compiling the Service Worker simultaneously, avoiding type conflicts between DOM/browser globals and Service Worker global scope definitions. When no Service Worker is used, omit `"exclude"`.
- **Language service plugins**: Register `[{ "name": "typescript-svelte-plugin" }]` under `"compilerOptions.plugins"`. This plugin enables TypeScript files to interact with Svelte files (`.svelte`), providing accurate type checking, autocompletion, and symbol navigation when importing Svelte components into TypeScript modules. Note that `typescript-svelte-plugin` may potentially transition to TypeScript's Content Mappers in the future.
- **Isolated build cache**: Configure `"incremental": true` with `"tsBuildInfoFile": "./node_modules/.tmp/tsconfig.app.tsbuildinfo"`.

### Example (Standard Application)

```jsonc
{
  "$schema": "https://www.schemastore.org/tsconfig",
  "extends": [
    "@tsconfig/recommended/tsconfig",
    "$app/tsconfig",
    "@tsconfig/strictest/tsconfig",
  ],
  "include": ["./src"],
  "compilerOptions": {
    "plugins": [{ "name": "typescript-svelte-plugin" }],
    "incremental": true,
    "tsBuildInfoFile": "./node_modules/.tmp/tsconfig.app.tsbuildinfo",
  },
}
```

### Example (With Service Worker Exclusion)

```jsonc
{
  "$schema": "https://www.schemastore.org/tsconfig",
  "extends": [
    "@tsconfig/recommended/tsconfig",
    "$app/tsconfig",
    "@tsconfig/strictest/tsconfig",
  ],
  "include": ["./src"],
  "exclude": ["./src/service-worker.*"],
  "compilerOptions": {
    "plugins": [{ "name": "typescript-svelte-plugin" }],
    "incremental": true,
    "tsBuildInfoFile": "./node_modules/.tmp/tsconfig.app.tsbuildinfo",
  },
}
```

## Service Worker Configuration (`tsconfig.app.service-worker.json`)

When developing a Service Worker in SvelteKit (`src/service-worker.ts`), configure a separate TSConfig to target the Service Worker runtime environment:

- **Base inheritance (`"extends"`)**: Inherit `@tsconfig/recommended/tsconfig`, SvelteKit's Service Worker configuration `"$app/tsconfig/service-worker"`, and `@tsconfig/strictest/tsconfig`.
- **Target files (`"include"`)**: Specify the service worker file using `"include": ["./src/service-worker.ts"]`.
- **Isolated build cache**: Configure `"incremental": true` with `"tsBuildInfoFile": "./node_modules/.tmp/tsconfig.app.service-worker.tsbuildinfo"`.

```jsonc
{
  "$schema": "https://www.schemastore.org/tsconfig",
  "extends": [
    "@tsconfig/recommended/tsconfig",
    "$app/tsconfig/service-worker",
    "@tsconfig/strictest/tsconfig",
  ],
  "include": ["./src/service-worker.ts"],
  "compilerOptions": {
    "incremental": true,
    "tsBuildInfoFile": "./node_modules/.tmp/tsconfig.app.service-worker.tsbuildinfo",
  },
}
```
