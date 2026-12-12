# Swift Tasks

This reference defines tasks for Swift projects in unified execution order, along with target applicability and environment-specific overrides for Git hooks (`Lefthook`), CI/CD pipelines (`GitHub Actions`), and AI agent instructions (`AGENTS.md`).

## When to Use

Apply this reference whenever configuring Git hooks (`.config/lefthook.yml`), CI/CD workflows (`.github/workflows/*.yml`), or `AGENTS.md` for a Swift project. Include only tasks corresponding to tools actively configured in the project, preserving the order below. Because Swift does not have a project-local CLI package execution concept and `swift-format` is bundled with the Swift toolchain, task commands are invoked directly.

## 1. swift-format

Verifies or applies formatting and lint rules defined in `.swift-format`.

- **GitHub Actions**: Split into separate steps named `swift-format (format)` and `swift-format (lint)`.
- **Git Hook (`Lefthook`)**: Group under `name: swift-format` with `group` child jobs `format` and `lint`.
- **`AGENTS.md`**: Run both commands sequentially on two lines (`format` followed by `lint`).

### format

- **Command**:
  ```bash
  swift format -rp .
  ```
- **Targets**: Git Hook (`pre-commit`), GitHub Actions, `AGENTS.md`
- **Overrides**:
  - **`AGENTS.md`**:
    ```bash
    swift format -irp .
    ```

### lint

- **Command**:
  ```bash
  swift lint -rps .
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
