# Bun Reference

This reference provides TypeScript configuration guidelines and specifications for projects using Bun as their runtime.

## Overview

In Bun runtime projects (such as backend services, CLI utilities, and server applications without frontend frameworks), TypeScript configurations are split into dedicated source and test configurations coordinated by a solution `tsconfig.json`.

## Target Files

- `tsconfig.json` (root solution coordinator)
- `tsconfig.src.json` (source code configuration)
- `tsconfig.test.json` (test code configuration for `bun test`)

## Dependency Installation

Install the required `@tsconfig/*` base configurations as development dependencies:

```bash
bun a -dE @tsconfig/recommended @tsconfig/bun @tsconfig/strictest
```

## Solution `tsconfig.json`

The root `tsconfig.json` references the Bun source, test, and tooling configurations:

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

## Source Configuration (`tsconfig.src.json`)

Compiles and type checks Bun application and library source code:

- **Target files (`"include"`)**: Specify the source directory using `"include": ["./src"]`.
- **Root directory (`"rootDir"`)**: Omit by default when `"include"` only specifies `"./src"`. TypeScript automatically infers `./src` as the common root directory.
- **Base inheritance (`"extends"`)**: Inherit `@tsconfig/recommended/tsconfig`, `@tsconfig/bun/tsconfig`, and `@tsconfig/strictest/tsconfig`.
- **Isolated build cache**: Configure `"incremental": true` with `"tsBuildInfoFile": "./node_modules/.tmp/tsconfig.src.tsbuildinfo"`.

```jsonc
{
  "$schema": "https://www.schemastore.org/tsconfig",
  "extends": [
    "@tsconfig/recommended/tsconfig",
    "@tsconfig/bun/tsconfig",
    "@tsconfig/strictest/tsconfig",
  ],
  "include": ["./src"],
  "compilerOptions": {
    "incremental": true,
    "tsBuildInfoFile": "./node_modules/.tmp/tsconfig.src.tsbuildinfo",
  },
}
```

## Test Configuration (`tsconfig.test.json`)

Type checks test suites and test utilities executed by Bun's native test runner (`bun test`):

- **Target files (`"include"`)**: Include both `"./src"` and `"./tests"` (`"include": ["./src", "./tests"]`) so tests can resolve source modules directly without referencing `tsconfig.src.json` via `"references"`.
- **No emission (`"noEmit": true`)**: Bun runs TypeScript tests directly without emitting output files.
- **Isolated build cache**: Configure `"incremental": true` with `"tsBuildInfoFile": "./node_modules/.tmp/tsconfig.test.tsbuildinfo"`.

```jsonc
{
  "$schema": "https://www.schemastore.org/tsconfig",
  "extends": [
    "@tsconfig/recommended/tsconfig",
    "@tsconfig/bun/tsconfig",
    "@tsconfig/strictest/tsconfig",
  ],
  "include": ["./src", "./tests"],
  "compilerOptions": {
    "noEmit": true,
    "incremental": true,
    "tsBuildInfoFile": "./node_modules/.tmp/tsconfig.test.tsbuildinfo",
  },
}
```
