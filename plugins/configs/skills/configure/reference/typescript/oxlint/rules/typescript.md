# TypeScript Plugin Reference

This reference documents the TypeScript lint rules provided by the `typescript` plugin in Oxlint.

## Overview

The `typescript` plugin provides rules ported from `@typescript-eslint`. It includes both AST-based syntactic checks and type-aware rules that require TypeScript type information.

Type-aware rules require `"typeAware": true` in `options` alongside the `tsrs` engine dependency.

Rules under this plugin use the `typescript/` prefix in `.oxlintrc.jsonc` (e.g., `typescript/no-floating-promises`).

## Rules

- **`typescript/explicit-function-return-type`**: `"deny"`
