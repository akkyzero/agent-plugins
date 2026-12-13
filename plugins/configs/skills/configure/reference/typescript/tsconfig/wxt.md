# WXT Reference

This reference provides TypeScript configuration guidelines and specifications for browser extension projects built with WXT.

## Overview

In WXT browser extension projects, extension application code is configured in `tsconfig.app.json` using Project References and WXT's generated configuration.

## Target Files

- `tsconfig.json` (root solution coordinator)
- `tsconfig.app.json` (extension application configuration)

## Dependency Installation

Install the required base configurations as development dependencies:

```bash
bun a -dE @tsconfig/recommended @tsconfig/strictest
```

## Generated Files Preparation

WXT generates `./.wxt/tsconfig` and `./.wxt/wxt.d.ts` via `wxt prepare`. Configure `"postinstall": "wxt prepare"` under `"scripts"` in `package.json` (chaining with other `postinstall` commands such as `lefthook install` if applicable; see [package.json](../package.md)) so these generated files stay available after dependency installation:

```jsonc
{
  "scripts": {
    "postinstall": "wxt prepare",
  },
}
```

## Solution `tsconfig.json`

The root `tsconfig.json` coordinates the WXT extension application and project configuration files:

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

## Extension Application Configuration (`tsconfig.app.json`)

Compiles and type checks WXT extension entry points (background scripts, content scripts, popups, and components):

- **Base inheritance (`"extends"`)**: Inherit `@tsconfig/recommended/tsconfig`, WXT's generated configuration `"./.wxt/tsconfig"` (and `@tsconfig/bun/tsconfig` when Bun is used as the package manager / runtime), and `@tsconfig/strictest/tsconfig`.
- **Ambient type declarations**: Include WXT-generated ambient declarations (`"./.wxt/wxt.d.ts"`) alongside `"./src"` in the `"include"` array. This explicit declaration is necessary because defining `"include"` completely overrides any `"include"` patterns defined in the base configuration inherited via `"extends"` (such as `"./.wxt/tsconfig"`), which would otherwise cause framework-generated ambient types to be excluded from type checking.
- **Root directory (`"rootDir"`)**: Explicitly specify `"rootDir": "./src"`. Because `"include"` contains files outside `./src` (`"./.wxt/wxt.d.ts"`), `"rootDir"` must be pinned to prevent TypeScript from calculating the common root directory as the project root.
- **UI framework integration**: When using Svelte within WXT, register `[{ "name": "typescript-svelte-plugin" }]` under `"compilerOptions.plugins"` (note that this plugin may potentially transition to TypeScript's Content Mappers in the future).
- **Isolated build cache**: Configure `"incremental": true` with `"tsBuildInfoFile": "./node_modules/.tmp/tsconfig.app.tsbuildinfo"`.

```jsonc
{
  "$schema": "https://www.schemastore.org/tsconfig",
  "extends": [
    "@tsconfig/recommended/tsconfig",
    "./.wxt/tsconfig",
    "@tsconfig/strictest/tsconfig",
  ],
  "include": ["./src", "./.wxt/wxt.d.ts"],
  "compilerOptions": {
    "rootDir": "./src",
    "incremental": true,
    "tsBuildInfoFile": "./node_modules/.tmp/tsconfig.app.tsbuildinfo",
  },
}
```
