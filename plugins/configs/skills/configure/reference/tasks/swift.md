# Swift Tasks

This reference defines tasks for Swift projects in unified execution order, along with target applicability and environment-specific overrides for Git hooks (`Lefthook`), CI/CD pipelines (`GitHub Actions`), and AI agent instructions (`AGENTS.md`).

## When to Use

Apply this reference whenever configuring Git hooks (`.config/lefthook.yml`), CI/CD workflows (`.github/workflows/*.yml`), or `AGENTS.md` for a Swift project. Include only tasks corresponding to tools actively configured in the project, preserving the order below. Because Swift does not have a project-local CLI package execution concept and `swift-format` is bundled with the Swift toolchain, task commands are invoked directly.

## 1. swift-format

Verifies or applies formatting and lint rules defined in `.swift-format`.

- **GitHub Actions / Git Hook (`Lefthook`)**: Run `lint` only as a single task named `swift-format`. Omit `format` from Git hooks and CI because `swift format` has no check mode—running without `-i` writes formatted output to standard output and exits with status `0` even when files are unformatted.
- **`AGENTS.md`**: Run both commands sequentially on two lines (`format` followed by `lint`).

### format

- **Command**:
  ```bash
  swift format -irp .
  ```
- **Targets**: `AGENTS.md` (omitted from Git hooks and GitHub Actions because `swift format` lacks a check mode and exits `0` without `-i` even when formatting changes are needed)

### lint

- **Command**:
  ```bash
  swift format lint -rps .
  ```
- **Targets**: Git Hook (`pre-commit`), GitHub Actions, `AGENTS.md`

## 2. Tombi

Formats and validates TOML files against schemas and rules configured in `.config/tombi.toml`.

- **GitHub Actions**: Split into separate steps named `Tombi (Formatter)` and `Tombi (Linter)`.
- **Git Hook (`Lefthook`)**: Group under `name: Tombi` with `group` child jobs `Formatter` and `Linter`.
- **`AGENTS.md`**: Run both commands sequentially on two lines (`Formatter` followed by `Linter`).

### Formatter

- **Command**:
  ```bash
  tombi format --check --error-on-warnings
  ```
- **Targets**: Git Hook (`pre-commit`), GitHub Actions, `AGENTS.md`
- **Overrides**:
  - **GitHub Actions**:
    ```bash
    tombi format --check --diagnostics-format=github --error-on-warnings
    ```
  - **`AGENTS.md`**:
    ```bash
    tombi format --error-on-warnings
    ```

### Linter

- **Command**:
  ```bash
  tombi lint --error-on-warnings
  ```
- **Targets**: Git Hook (`pre-commit`), GitHub Actions, `AGENTS.md`
- **Overrides**:
  - **GitHub Actions**:
    ```bash
    tombi lint --diagnostics-format=github --error-on-warnings
    ```

## 3. swift test

Runs the Swift package test suite.

- **Command**:
  ```bash
  swift test
  ```
- **Targets**: GitHub Actions, `AGENTS.md`

## 4. swift build

Builds Swift targets.

- **Command**:
  ```bash
  swift build
  ```
- **Targets**: GitHub Actions, `AGENTS.md`
