# TypeScript

This reference provides configuration guidelines, technology stack selection, and applicable configuration skills for TypeScript projects.

## When to Use

Apply this reference whenever:

- Initializing or configuring a TypeScript project.
- Setting up or reviewing TypeScript package manifests and runtimes.
- Applying TypeScript-specific configuration skills and verification tools.

## Tech Stack Selection

Select and configure the following standard tools when developing TypeScript projects:

### 1. Runtime & Package Manager

- **Bun**
  - **When to Use**: Primary JavaScript/TypeScript runtime and package manager.
  - **Configuration Files**: `bunfig.toml`
  - **Reference**: [Bun](bun.md)

### 2. Package Manifest

- **package.json**
  - **When to Use**: All TypeScript projects.
  - **Configuration Files**: `package.json`
  - **Reference**: [package.json](package.md)

### 3. Compiler Configuration

- **TypeScript**
  - **When to Use**: All TypeScript projects.
  - **Configuration Files**: `tsconfig.json`, `tsconfig.config.json`, and runtime/framework-specific configurations (`tsconfig.src.json`, `tsconfig.test.json`, `tsconfig.app.json`, etc.)
  - **Reference**: [TSConfig](tsconfig/index.md)

### 4. Linting & Verification Tools

- **editorconfig-checker**
  - **When to Use**: Checking file adherence to formatting rules defined in `.editorconfig`.
  - **Configuration Files**: `.editorconfig-checker.json`
- **Fallow**
  - **When to Use**: Fast codebase intelligence, dead-code detection, and type-aware analysis for JavaScript and TypeScript projects.
  - **Configuration Files**: `.fallow.toml`
  - **Reference**: [Fallow](fallow.md)
- **Oxfmt**
  - **When to Use**: Fast, Prettier-compatible code formatting for JavaScript and TypeScript projects.
  - **Configuration Files**: `.oxfmtrc.jsonc`
  - **Reference**: [Oxfmt](oxfmt.md)
- **Oxlint**
  - **When to Use**: Fast linting, type-aware checking, and code quality verification for TypeScript projects.
  - **Configuration Files**: `.oxlintrc.jsonc`
  - **Reference**: [Oxlint](oxlint/index.md)
- **Tombi**
  - **When to Use**: Formatting and linting TOML files (`.config/tombi.toml`) when TOML files are present, installed from npm as `@tombi-toml/cli` and executed via `bun run -b tombi`.
  - **Configuration Files**: `.config/tombi.toml`
  - **Reference**: [Tombi](../toml/tombi.md)

### 5. Git Hooks

- **Lefthook**
  - **When to Use**: Managing fast, language-agnostic Git hooks for pre-commit linting and verification.
  - **Configuration Files**: `.config/lefthook.yml`
  - **Reference**: [Lefthook](../git/lefthook.md)

### 6. Commit Message Linting

- **commitlint**
  - **When to Use**: Validating commit messages against conventional commit standards.
  - **Configuration Files**: `.commitlintrc.json`
  - **Reference**: [commitlint](commitlint.md)

## Configurations

Apply TypeScript configurations in the following sequential order after applying baseline project configurations:

1. **[package.json](package.md)**: Configures the baseline `package.json` manifest. Refer to [package.json](package.md) for detailed guidelines.
2. **[Bun](bun.md)**: Configures runtime and package manager settings in `bunfig.toml`. Refer to [Bun](bun.md) for detailed guidelines.
3. **[TSConfig](tsconfig/index.md)**: Configures TypeScript compiler settings and Project References across `tsconfig` files. Refer to [TSConfig](tsconfig/index.md) for detailed guidelines.
4. **[Oxfmt](oxfmt.md)**: Configures Oxfmt formatter settings and options in `.oxfmtrc.jsonc`. Refer to [Oxfmt](oxfmt.md) for detailed guidelines.
5. **[Oxlint](oxlint/index.md)**: Configures Oxlint linter settings, plugins, rules, and options in `.oxlintrc.jsonc`. Refer to [Oxlint](oxlint/index.md) for detailed guidelines.
6. **[Fallow](fallow.md)**: Configures Fallow dead-code and type-aware analysis settings in `.fallow.toml`. Refer to [Fallow](fallow.md) for detailed guidelines.
7. **[Tombi](../toml/tombi.md)**: Installs `@tombi-toml/cli` from npm as a development dependency when TOML files are present (relying on `.config/tombi.toml` configured during baseline setup). Refer to [Tombi](../toml/tombi.md) for detailed guidelines.
8. **[Lefthook](../git/lefthook.md)**: Configures Git hooks in `.config/lefthook.yml`. Refer to [Lefthook](../git/lefthook.md) for detailed guidelines.
9. **[commitlint](commitlint.md)**: Configures commitlint commit message linting in `.commitlintrc.json`. Refer to [commitlint](commitlint.md) for detailed guidelines.

## Guidelines

- **Modern module standards**: Enforce ECMAScript Modules (ESM) uniformly across runtimes, manifests, and tooling, avoiding legacy CommonJS conventions.
- **Delegate to dedicated references**: Rely on specialized configuration references ([package.json](package.md), [Bun](bun.md), [TSConfig](tsconfig/index.md), [Oxfmt](oxfmt.md), [Oxlint](oxlint/index.md), [Fallow](fallow.md), [Tombi](../toml/tombi.md), [Lefthook](../git/lefthook.md), [commitlint](commitlint.md)) for granular file-level settings rather than defining ad-hoc configurations.
- **Minimal configuration**: Include only the settings, fields, and dependencies actively needed by the project, avoiding unnecessary boilerplate.
