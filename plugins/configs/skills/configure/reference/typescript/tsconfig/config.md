# Configuration Files Reference

This reference provides detailed configuration guidelines and specifications for `tsconfig.config.json`.

## Overview

`tsconfig.config.json` type checks build tooling configurations, bundler settings, and repository scripts (e.g., `*.config.ts`, Vite, Vitest, ESLint, Playwright, Tailwind).

## Target File

- `tsconfig.config.json` (located alongside `tsconfig.json` in the project root or package root)

## Configuration Guidelines

Configure `tsconfig.config.json` adhering to the following settings:

- **Target files (`"include"`)**: Specify configuration file glob patterns using `"include": ["./*.config.ts"]` (or include repository script folders such as `./scripts/` when applicable).
- **No emission (`"noEmit": true`)**: Configuration files are executed directly by runtimes or bundlers (such as Bun, Node.js, or Vite), so generating build outputs (`.js` or `.d.ts`) is unnecessary.
- **Modern module resolution**: Set `"module": "ESNext"` and `"moduleResolution": "Bundler"` to align with modern bundler resolution semantics.
- **Import TypeScript extensions (`"allowImportingTsExtensions": true`)**: Enables configuration files to import other TypeScript modules using explicit `.ts` file extensions.
- **Target and libraries**: Set `"target": "ESNext"` and `"lib": ["ESNext"]` for access to the latest ECMAScript features supported by current runtimes.
- **Isolated build cache**: Configure `"incremental": true` with `"tsBuildInfoFile": "./node_modules/.tmp/tsconfig.config.tsbuildinfo"`. This isolates the incremental build cache inside `node_modules/.tmp/` and prevents `.tsbuildinfo` files from cluttering the project root.

## Configuration Example

```jsonc
{
  "$schema": "https://www.schemastore.org/tsconfig",
  "extends": [
    "@tsconfig/recommended/tsconfig",
    "@tsconfig/strictest/tsconfig",
  ],
  "include": ["./*.config.ts"],
  "compilerOptions": {
    "allowImportingTsExtensions": true,
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "noEmit": true,
    "lib": ["ESNext"],
    "target": "ESNext",
    "incremental": true,
    "tsBuildInfoFile": "./node_modules/.tmp/tsconfig.config.tsbuildinfo",
  },
}
```
