# Rust Tasks

This reference defines tasks for Rust projects in unified execution order, along with target applicability and environment-specific overrides for Git hooks (`Lefthook`), CI/CD pipelines (`GitHub Actions`), and AI agent instructions (`AGENTS.md`).

## When to Use

Apply this reference whenever configuring Git hooks (`.config/lefthook.yml`), CI/CD workflows (`.github/workflows/*.yml`), or `AGENTS.md` for a Rust project. Include only tasks corresponding to tools actively configured in the project, preserving the order below. Because Rust and Cargo do not have a project-local CLI package execution concept, standalone CLI tools (`tombi`, `typos`, `committed`) are invoked directly.

## 1. rustfmt

Verifies or applies consistent Rust code formatting.

- **Command**:
  ```bash
  cargo fmt --check
  ```
- **Targets**: Git Hook (`pre-commit`), GitHub Actions, `AGENTS.md`
- **Overrides**:
  - **`AGENTS.md`**:
    ```bash
    cargo fmt
    ```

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

## 3. typos

Checks source code, comments, and documentation for spelling errors (when `.typos.toml` is configured).

- **Command**:
  ```bash
  typos
  ```
- **Targets**: Git Hook (`pre-commit`), GitHub Actions, `AGENTS.md`
- **Overrides**:
  - **`AGENTS.md`**:
    ```bash
    typos -w
    ```

## 4. Clippy

Runs Clippy static analysis and lint rules configured in `Cargo.toml`.

- **Command**:
  ```bash
  cargo clippy --all-targets -- -D warnings
  ```
- **Targets**: Git Hook (`pre-commit`, when fast incremental checks are desired), GitHub Actions, `AGENTS.md`
- **Overrides**:
  - **GitHub Actions**:
    ```bash
    cargo clippy --locked --all-targets -- -D warnings
    ```

## 5. cargo check

Verifies compilation without producing binary artifacts.

- **Command**:
  ```bash
  cargo c
  ```
- **Targets**: `AGENTS.md` (for fast compilation checks during iteration; omitted in Git hooks and CI where `Clippy`, `cargo test`, and `cargo build` already cover compilation)

## 6. cargo test

Runs the Rust test suite.

- **Command**:
  ```bash
  cargo t
  ```
- **Targets**: GitHub Actions, `AGENTS.md`
- **Overrides**:
  - **GitHub Actions**:
    ```bash
    cargo t --locked
    ```

## 7. cargo build

Builds workspace artifacts.

- **Command**:
  ```bash
  cargo b
  ```
- **Targets**: GitHub Actions, `AGENTS.md` (when verifying build targets)
- **Overrides**:
  - **GitHub Actions**:
    ```bash
    cargo b --locked
    ```

## 8. committed

Validates commit messages against Conventional Commits and repository rules (when `.committed.toml` is configured).

- **Command**:
  ```bash
  committed --commit-file=$1
  ```
- **Targets**: Git Hook (`commit-msg`), GitHub Actions (pull request commit validation)
