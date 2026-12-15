# Lefthook

This reference provides guidelines and configuration structure for Lefthook using `.config/lefthook.yml` to manage Git hooks.

## When to Use

Apply this reference whenever:

- Introducing Lefthook to a project (e.g., Python, Rust, Swift, or TypeScript).
- Reviewing, creating, or modifying `.config/lefthook.yml`.
- Configuring the structure and installation of Lefthook Git hooks.

## Target File

- `.config/lefthook.yml` (located in the `.config/` directory at the project root)

## Guidelines

- **JSON Schema**: Include the local schema declaration (`# $schema: ./../node_modules/lefthook/schema.json`) at the very beginning of `.config/lefthook.yml` in TypeScript projects, or the official remote schema (`# $schema: https://raw.githubusercontent.com/evilmartians/lefthook/master/schema.json`) in projects without `node_modules` (such as Python, Rust, or Swift).
- **File location and naming**: Place the configuration at `.config/lefthook.yml` using the concise `.yml` extension.
- **Local overrides**: Keep personal hook overrides in `.config/lefthook-local.yml` and `.lefthook-local/`, ensuring both are ignored in `.gitignore` (see [Git Ignore](gitignore.md)).
- **Parallel execution**: Enable `parallel: true` in `pre-commit` (and inside `group` blocks where child jobs can run concurrently) so independent jobs run concurrently.
- **Job grouping**: Use `group` with nested `jobs` to group subtasks of a single tool (e.g., `Tombi` -> `Formatter`, `Linter`) or Lefthook-only tool groups (e.g., `Oxc` -> `Oxlint`, `Oxfmt`). Do not include the group name inside nested job `name` values because Lefthook displays them together as `<Group> / <Job>`.
- **Separate task definitions**: Do not hardcode project-specific task lists in this reference. Read [Tasks](../tasks/index.md) and the stack-specific catalog ([Rust Tasks](../tasks/rust.md), [Swift Tasks](../tasks/swift.md), or [TypeScript Tasks](../tasks/typescript.md)) to select the concrete `pre-commit` and `commit-msg` jobs matching the project's verified tech stack, preserving each task's exact command (including runner prefixes such as `bun run -b`), canonical job `name`, and unified execution order.
- **Development dependencies**: Install `lefthook` as a development dependency from npm in TypeScript projects or from PyPI in Python projects and run hook installation through the ecosystem's local package runner. In ecosystems without a project-local CLI package runner (such as Rust and Swift), install `lefthook` as a standalone CLI and run `lefthook install` directly.

## 1. Configuration Structure

Define `.config/lefthook.yml` with the JSON Schema header and hook blocks structured using `jobs`:

```yaml
# $schema: ./../node_modules/lefthook/schema.json

pre-commit:
  parallel: true
  jobs:
    - name: <Canonical Task Name>
      run: <check-command>

    - name: <Canonical Group Name>
      group:
        parallel: true
        jobs:
          - name: <Subtask Name>
            run: <check-command>

commit-msg:
  jobs:
    - name: <Canonical Task Name>
      run: <commit-lint-command> $1
```

Populate the `pre-commit` and `commit-msg` `jobs` entries with the exact commands, canonical names, grouping rules, and execution order defined in [Tasks](../tasks/index.md) and the corresponding stack catalog ([Rust Tasks](../tasks/rust.md), [Swift Tasks](../tasks/swift.md), or [TypeScript Tasks](../tasks/typescript.md)).

## 2. Hook Mechanics

- **`pre-commit`**: Set `parallel: true` and register verification checks under `jobs` with descriptive `name` and `run` fields (or `group` blocks).
- **`group`**: Nest `parallel: true` and `jobs` inside `group:` for multi-subtask tools or Lefthook-only groups, keeping child `name` values free of the parent group name (e.g., `Tombi` with `Formatter` and `Linter`, or `Oxc` with `Oxlint` and `Oxfmt`).
- **`commit-msg`**: Register commit message validation under `jobs`, passing `$1` so Lefthook forwards the path to the commit message file.

## 3. Local Overrides

Developers can define machine-specific or temporary hook overrides in `.config/lefthook-local.yml` or `.lefthook-local/`. Ensure `.gitignore` excludes both patterns as specified in [Git Ignore](gitignore.md).

## 4. Dependency Installation and Setup

Install Lefthook as a development dependency and install the Git hooks using the project's local package runner:

- **TypeScript (`Bun` / npm)**: Configure `"postinstall": "lefthook install"` under `"scripts"` in `package.json` (see [package.json](../typescript/package.md)) so hooks install automatically on `bun i`, and install Lefthook as a development dependency:
  ```bash
  bun a -dE lefthook
  bun run -b lefthook install
  ```
- **Python (`uv` / PyPI)**:
  ```bash
  uv add --dev lefthook
  uv run lefthook install
  ```
- **Rust / Swift (Standalone CLI)**: Install `lefthook` as a standalone CLI (e.g., via system package manager) and run `lefthook install` directly, as these languages do not use a project-local CLI package runner.

## References

- [package.json](../typescript/package.md)
- [Tasks](../tasks/index.md)
- [Rust Tasks](../tasks/rust.md)
- [Swift Tasks](../tasks/swift.md)
- [TypeScript Tasks](../tasks/typescript.md)
