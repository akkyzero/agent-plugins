# Tombi

This reference provides guidelines and configuration patterns for Tombi using `.config/tombi.toml` across all projects containing TOML files.

## When to Use

Apply this reference whenever:

- Introducing Tombi to format and lint TOML files (`*.toml`) in any project regardless of programming language.
- Reviewing, creating, or modifying `.config/tombi.toml`.

## Target File

- `.config/tombi.toml` (located in the project root)

## Guidelines

- **JSON Schema**: Include the SchemaStore schema declaration (`#:schema https://www.schemastore.org/tombi`) at the very beginning of `.config/tombi.toml` for editor autocompletion and schema validation.
- **File format and location**: Place the configuration at `.config/tombi.toml` (TOML format inside `.config/`).
- **Cross-language standard**: Use Tombi as the standard TOML formatter and linter across all language stacks (including JavaScript/TypeScript, Python, Rust, and Swift projects) rather than delegating TOML formatting to language-specific formatters such as Oxfmt.
- **Development dependencies and runner execution**: Install `@tombi-toml/cli` from npm in TypeScript projects or `tombi` from PyPI in Python projects as a development dependency, and always invoke it through the ecosystem's local package runner (`bun run -b tombi` in TypeScript, `uv run tombi` in Python) rather than calling `tombi` directly—even if a global binary is available in the environment. Invoke `tombi` directly only in ecosystems without a project-local CLI package runner (such as Rust and Swift).

## 1. Configuration Structure

Define `.config/tombi.toml` in the project root with the SchemaStore declaration and formatting rules:

```toml
#:schema https://www.schemastore.org/tombi

[format.rules]
line-width = 100
```

- **`[format.rules]`**:
  - **`line-width`**: Set to `100` to cap formatted TOML lines at 100 characters.

## 2. Dependency Installation

Install Tombi according to the project's language and package manager:

- **TypeScript (`Bun` / npm)**:
  ```bash
  bun a -dE @tombi-toml/cli
  ```
- **Python (`uv` / PyPI)**:
  ```bash
  uv add --dev tombi
  ```
- **Rust / Swift (Standalone CLI)**: Install `tombi` as a standalone CLI (e.g., via system package manager or CI setup action) and invoke it directly, as these languages do not use a project-local CLI package runner.

## References

- [Tasks](../tasks/index.md)
- [Rust Tasks](../tasks/rust.md)
- [Swift Tasks](../tasks/swift.md)
- [TypeScript Tasks](../tasks/typescript.md)
