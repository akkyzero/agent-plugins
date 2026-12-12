# Import Plugin Reference

This reference documents the module import and export rules provided by the `import` plugin in Oxlint.

## Overview

The `import` plugin provides rules ported from `eslint-plugin-import`. It validates ES2015+ module syntax, prevents circular dependencies, catches unresolved specifiers, and enforces consistent import organization.

Rules under this plugin use the `import/` prefix in `.oxlintrc.jsonc` (e.g., `import/no-cycle`).

## Rules

- **`import/consistent-type-specifier-style`**: `["deny", "prefer-top-level-if-only-type-imports"]`
- **`import/export`**: `"deny"`
- **`import/extensions`**: `["deny", "ignorePackages"]`
- **`import/first`**: `"deny"`
- (`import/named`): Disabled by default.
  - Detectable by TypeScript type checking.
- **`import/newline-after-import`**: `["deny", { "considerComments": true }]`
  - `exactCount` is replaced by Oxfmt.
- **`import/no-absolute-path`**: `"deny"`
- **`import/no-amd`**: `"deny"`
- **`import/no-commonjs`**: `["deny", { "allowConditionalRequire": false }]`
- **`import/no-cycle`**: `"deny"`
- **`import/no-default-export`**: `"deny"`
  - Enforces named exports over default exports. Exempt configuration files (`./**/*.config.ts`) and framework entrypoints (e.g., WXT `./entrypoints/**/*.ts`) using `overrides`.
- **`import/no-duplicates`**: `["deny", { "preferInline": true }]`
- (`import/no-dynamic-require`): Disabled by default.
  - Detectable by `import/no-commonjs`.
- **`import/no-empty-named-blocks`**: `"deny"`
- **`import/no-mutable-exports`**: `"deny"`
- **`import/no-named-as-default`**: `"deny"`
- **`import/no-named-as-default-member`**: `"deny"`
- **`import/no-named-default`**: `"deny"`
- (`import/no-namespace`): Configured via `overrides`.
  - Disallows wildcard namespace imports (`import * as foo`). Intended to be enabled (`"deny"`) specifically for source code files when using a bundler to ensure optimal tree-shaking.
- (`import/no-nodejs-modules`): Intended for Web frontends and client-side applications.
  - Forbids Node.js built-in modules (`node:*`, `fs`, `path`). Intended specifically for Web frontends, browser environments, and Web Extensions (e.g., WXT) to prevent accidental runtime errors and unsupported polyfill bloat.
- **`import/no-self-import`**: `"deny"`
- **`import/no-unassigned-import`**: `["deny", { "allow": ["./**/*.css"] }]`
  - Disallows unassigned side-effect imports, while allowing stylesheets or polyfills via the `allow` option.
- **`import/no-webpack-loader-syntax`**: `"deny"`

## Overrides

Configure `overrides` in `.oxlintrc.jsonc` to adapt `import` plugin rules for specific file types and project structures:

- **Web Frontend & Bundled Source Code Files (`./src/**/*.ts`)**:
  - **`import/no-namespace`**: Set to `"deny"` when using a bundler (e.g., Vite, Rollup, Webpack, Rsbuild) to prevent scope pollution and ensure optimal tree-shaking across production application bundles.
  - **`import/no-nodejs-modules`**: Set to `"deny"` for Web frontends, browser applications, and Web Extensions (e.g., WXT) to forbid Node.js built-in modules (`node:path`, `fs`) in client-side code.
- **Configuration Files (`./**/*.config.ts`)**:
  - **`import/no-default-export`**: Set to `"allow"` because tool and framework configuration files (e.g., Vite, Vitest, Tailwind, Playwright) standardly expect or require default exports.
- **Framework & Extension Entrypoints (e.g., WXT Entrypoints, `./entrypoints/**/*.ts`)**:
  - **`import/no-default-export`**: Set to `"allow"` for entrypoint files (e.g., `./entrypoints/**/*.ts`) because Web Extension frameworks like WXT require default exports for background scripts, content scripts, and UI roots (`export default defineBackground(...)`, `export default defineContentScript(...)`).
- **Unassigned / Side-Effect Imports (`import/no-unassigned-import`)**:
  - In baseline rules, permit stylesheet imports (e.g., `./**/*.css`) via the rule's `"allow"` option: `["deny", { "allow": ["./**/*.css"] }]`.
  - Alternatively, if unassigned imports are restricted without global allowances, exempt specific entrypoints or setup files via `overrides`.

```jsonc
"overrides": [
  {
    "files": ["./src/**/*.ts"],
    "rules": {
      "import/no-namespace": "deny",
      "import/no-nodejs-modules": "deny",
    },
  },
  {
    "files": ["./**/*.config.ts"],
    "rules": {
      "import/no-default-export": "allow",
    },
  },
  {
    "files": ["./entrypoints/**/*.ts"],
    "rules": {
      "import/no-default-export": "allow",
    },
  },
]
```
