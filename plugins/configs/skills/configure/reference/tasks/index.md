# Tasks

This reference defines concrete project verification, check, and build tasks independently of individual tool configuration references, specifying how each task is executed across Git hooks (`Lefthook`), CI/CD pipelines (`GitHub Actions`), and AI agent instructions (`AGENTS.md`).

## When to Use

Apply this reference whenever:

- Populating `pre-commit` or `commit-msg` jobs in Git hook configurations (`.config/lefthook.yml`).
- Configuring verification, test, and build steps in CI/CD workflows (`.github/workflows/*.yml`).
- Documenting verification and validation commands in `AGENTS.md` for AI agents.

## Guidelines

- **Separation of concerns**: Keep concrete task lists and commands under `reference/tasks/` rather than inside individual tool or workflow configuration references (such as [Lefthook](../git/lefthook.md) or [GitHub Actions](../ci-cd/github-actions/index.md)).
- **Stack alignment**: Apply only the tasks matching languages, runtimes, and verification tools actively configured in the project.
- **Canonical naming**: Use each tool or task's exact official name as defined in the task catalog (e.g., `Install dependencies`, `Check Bun lockfile`, `editorconfig-checker`, `Oxfmt`, `Tombi`, `typos`, `Oxlint`, `Fallow`, `rustfmt`, `Clippy`, `swift-format`, `commitlint`, `committed`):
  - **Single tasks**: Apply the exact task name to both GitHub Actions step `name` and Lefthook job `name`.
  - **Multi-subtask tools** (such as `Tombi`):
    - **GitHub Actions**: Split into separate steps named `<Tool> (<Subtask>)` (e.g., `Tombi (Formatter)` and `Tombi (Linter)`).
    - **Lefthook**: Group under `name: <Tool>` with `group` child jobs named `<Subtask>` (e.g., group `Tombi` with child jobs `Formatter` and `Linter`, which Lefthook renders as `Tombi / Formatter` and `Tombi / Linter`). Do not repeat the tool name in child job `name` values.
    - **`AGENTS.md`**: List the subtask commands sequentially on separate lines.
  - **Lefthook-only groups** (such as `Oxc` containing `Oxlint` and `Oxfmt`): Group under `name: Oxc` with `group` child jobs `Oxlint` and `Oxfmt` in `.config/lefthook.yml`, while treating them as separate standalone tools (`Oxlint`, `Oxfmt`) in GitHub Actions and `AGENTS.md`.
- **Unified execution order**: Order tasks consistently across Git hooks, CI/CD workflows, and `AGENTS.md` according to the exact sequence defined in each language task reference:
  1. **Dependencies and lockfile**: `Install dependencies`, `Check Bun lockfile`
  2. **Formatting, linting, type checking, and static analysis**: Run cross-cutting file checks first (`editorconfig-checker`, `typos`), followed by language-specific checks (`Oxlint`, `Oxfmt`, `Fallow`, `rustfmt`, `Clippy`, `cargo check`, `swift-format`), and then config-file-only tools (`Tombi`).
  3. **Testing and build**: `bun test`, `Vitest`, `Build`, `cargo test`, `cargo build`, `swift test`, `swift build`
  4. **Commit message linting**: `commitlint`, `committed`
- **Single command with overrides**: Each task defines one default command shared across applicable targets. Specify environment-specific variations (such as `--locked`, `-f=github`, `-f=agent`, `--diagnostics-format=github`, or mutating fix commands) only where a target differs from the default.
- **Execution-layer rules**:
  - **Git Hooks (`Lefthook`)**: Keep `pre-commit` fast and parallelizable (`parallel: true`) using check mode (`--check`, `--frozen-lockfile --lockfile-only`). Run commit message validation in `commit-msg`.
  - **CI / CD (`GitHub Actions`)**: Enforce frozen lockfiles (`bun ci`, `--locked`), use check mode with GitHub Actions-compatible diagnostic formats where supported (e.g., `-f=github-actions` for `editorconfig-checker`, `-f=github` for Oxlint, `--diagnostics-format=github` for Tombi), and run the full verification suite, including slower checks such as dead-code analysis, full tests, and builds.
  - **AI Agents (`AGENTS.md`)**: Document concise, non-interactive commands for AI agents to run after making changes. Use fix/format mode for tools that support modifying files (e.g., `Oxfmt`, `Oxlint`, `Tombi`, `typos`, `rustfmt`, `swift-format`), and use agent-friendly diagnostic formats where supported (e.g., `-f=agent` for Oxlint).
- **Local package execution**: Whenever a CLI tool is distributed on the stack's package registry (e.g., npm or PyPI), install it as a project-local development dependency and execute it through the ecosystem's local package runner (`bun run -b <cmd>` for Bun/npm, `uv run <cmd>` for uv/PyPI) rather than ephemeral runners (`bunx`, `npx`, `uvx`) or bare binary names, even if a global binary exists. Invoke task commands directly without a runner prefix only when the tool is unavailable on the stack's registry or when the language ecosystem has no project-local CLI package execution concept (e.g., Rust, Swift).
- **Mandatory stack catalog lookup**: Always open and copy exact commands from the stack-specific task catalog below (`rust.md`, `swift.md`, or `typescript.md`) rather than inferring commands from abstract rules. Cross-language tools such as `Tombi` and `editorconfig-checker` use different invocations depending on the stack (e.g., `bun run -b tombi` in TypeScript vs. direct `tombi` in Rust and Swift).
- **Concise CLI invocations**: Follow standard shell command conventions (`bun i`, `bun ci`, `bun run -b`, `uv run`, `cargo c`, `cargo t`, `cargo b`, grouped short flags, and `=` option bindings).

## Task Catalogs

Select and read the language task catalog matching the project's stack before populating Git hooks, GitHub Actions workflows, or `AGENTS.md`:

- **[Rust](rust.md)**: Rust tasks (`typos`, `rustfmt`, `Clippy`, `cargo check`, `Tombi`, `cargo test`, `cargo build`, `committed`).
- **[Swift](swift.md)**: Swift tasks (`swift-format`, `Tombi`, `swift test`, `swift build`).
- **[TypeScript](typescript.md)**: TypeScript and Bun tasks (`Install dependencies`, `Check Bun lockfile`, `editorconfig-checker`, `Oxlint`, `Oxfmt`, `Fallow`, `Tombi`, `bun test`, `Vitest`, `Build`, `commitlint`).

## References

- [Rust](rust.md)
- [Swift](swift.md)
- [TypeScript](typescript.md)
