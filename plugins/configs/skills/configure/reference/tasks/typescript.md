# TypeScript Tasks

This reference defines tasks for TypeScript projects using Bun in unified execution order, along with target applicability and environment-specific overrides for Git hooks (`Lefthook`), CI/CD pipelines (`GitHub Actions`), and AI agent instructions (`AGENTS.md`).

## When to Use

Apply this reference whenever configuring `.config/lefthook.yml`, CI/CD workflows (`.github/workflows/*.yml`), or `AGENTS.md` for a TypeScript project. Include only tasks corresponding to tools actively configured in the project, preserving the order below.

## 1. Install dependencies

Installs project dependencies using Bun.

- **Command**:
  ```bash
  bun i
  ```
- **Targets**: GitHub Actions, `AGENTS.md`
- **Overrides**:
  - **GitHub Actions**:
    ```bash
    bun ci
    ```

## 2. Check Bun lockfile

Verifies that `bun.lock` stays synchronized with `package.json` without modifying `node_modules`. Omit from GitHub Actions because `bun ci` already verifies lockfile integrity.

- **Command**:
  ```bash
  bun i --frozen-lockfile --lockfile-only
  ```
- **Targets**: Git Hook (`pre-commit`)

## 3. editorconfig-checker

Verifies that repository files adhere to the formatting rules defined in `.editorconfig` (when `editorconfig-checker` is installed from npm and configured).

- **Command**:
  ```bash
  bun run -b ec
  ```
- **Targets**: Git Hook (`pre-commit`), GitHub Actions, `AGENTS.md`
- **Overrides**:
  - **GitHub Actions**:
    ```bash
    bun run -b ec -format=github-actions
    ```

## 4. Tombi

Formats and validates TOML files against schemas and rules configured in `.config/tombi.toml` (installed from npm as `@tombi-toml/cli`).

- **GitHub Actions**: Split into separate steps named `Tombi (Formatter)` and `Tombi (Linter)`.
- **Git Hook (`Lefthook`)**: Group under `name: Tombi` with `group` child jobs `Formatter` and `Linter`.
- **`AGENTS.md`**: Run both commands sequentially on two lines (`Formatter` followed by `Linter`).

### Formatter

- **Command**:
  ```bash
  bun run -b tombi format --check --error-on-warnings
  ```
- **Targets**: Git Hook (`pre-commit`), GitHub Actions, `AGENTS.md`
- **Overrides**:
  - **GitHub Actions**:
    ```bash
    bun run -b tombi format --check --diagnostics-format=github --error-on-warnings
    ```
  - **`AGENTS.md`**:
    ```bash
    bun run -b tombi format --error-on-warnings
    ```

### Linter

- **Command**:
  ```bash
  bun run -b tombi lint --error-on-warnings
  ```
- **Targets**: Git Hook (`pre-commit`), GitHub Actions, `AGENTS.md`
- **Overrides**:
  - **GitHub Actions**:
    ```bash
    bun run -b tombi lint --diagnostics-format=github --error-on-warnings
    ```

## 5. Oxc

Runs linting and formatting with Oxc tools.

- **Git Hook (`Lefthook`)**: Group `Oxlint` and `Oxfmt` under `name: Oxc` with `group` child jobs `Oxlint` and `Oxfmt`.
- **GitHub Actions / `AGENTS.md`**: Treat `Oxlint` and `Oxfmt` as separate standalone tools rather than grouping them under `Oxc`.

### Oxlint

Runs static analysis, lint rules, and TypeScript compiler type checking configured in `.oxlintrc.jsonc`. Because Oxlint handles type checking alongside linting, a separate `tsc` or `tsrs` check is unnecessary.

- **Command**:
  ```bash
  bun run -b oxlint
  ```
- **Targets**: Git Hook (`pre-commit`), GitHub Actions, `AGENTS.md`
- **Overrides**:
  - **GitHub Actions**:
    ```bash
    bun run -b oxlint -f=github
    ```
  - **`AGENTS.md`**:
    ```bash
    bun run -b oxlint --fix -f=agent
    ```

### Oxfmt

Formats code and verifies formatting rules defined in `.oxfmtrc.jsonc`.

- **Command**:
  ```bash
  bun run -b oxfmt --check
  ```
- **Targets**: Git Hook (`pre-commit`), GitHub Actions, `AGENTS.md`
- **Overrides**:
  - **`AGENTS.md`**:
    ```bash
    bun run -b oxfmt
    ```

## 6. Fallow

Detects unused exports, dependencies, and dead code configured in `.fallow.toml` (when `Fallow` is configured).

- **Command**:
  ```bash
  FALLOW_TYPE_AWARE_BACKEND=tsrs bun run -b fallow dead-code
  ```
- **Targets**: GitHub Actions, `AGENTS.md` (after structural changes)

## 7. bun test / Vitest

Runs the project test suite. Use `bun test` as the step name for Bun's built-in test runner, or `Vitest` when Vitest is configured.

- **Command (`bun test`)**:
  ```bash
  bun test
  ```
- **Command (`Vitest`)**:
  ```bash
  bun run -b vitest run
  ```
- **Targets**: GitHub Actions, `AGENTS.md`

## 8. Build

Produces and verifies distributable build artifacts when the project defines a build target.

- **Targets**: GitHub Actions, `AGENTS.md` (when verifying build output)

## 9. commitlint

Validates commit messages against Conventional Commits rules configured in `.commitlintrc.json`.

- **Command**:
  ```bash
  bun run -b commitlint --edit $1
  ```
- **Targets**: Git Hook (`commit-msg`), GitHub Actions (pull request commit validation)
