# Extensions

This reference provides configuration guidelines, an extension catalog, and configuration examples for Visual Studio Code recommended extensions (`.vscode/extensions.json`).

## When to Use

Apply this reference whenever:

- Setting up or reviewing `.vscode/extensions.json`.
- Selecting recommended extensions matching the project's technology stack.

## Target File

- `.vscode/extensions.json`

## Guidelines

- **Include only what is needed**: Do not recommend extensions for languages, tools, or frameworks not actively used in the project.
- **Omit JSON Schema**: Omit `$schema` because no JSON Schema exists for `.vscode/extensions.json`.
- **Strict alphabetical sorting**: Always list extension IDs in the `recommendations` array in alphabetical order.

## Extension Catalog

- **`astral-sh.ty`** (Python): Python projects using ty for type checking
- **`bradlc.vscode-tailwindcss`** (TypeScript / Web): Projects using Tailwind CSS
- **`charliermarsh.ruff`** (Python): Python projects using Ruff
- **`EditorConfig.EditorConfig`** (EditorConfig): All projects (baseline formatting)
- **`github.vscode-github-actions`** (CI/CD): Projects using GitHub Actions workflows
- **`lextudio.restructuredtext`** (Documentation): Projects using reStructuredText (`*.rst`) or Sphinx docs
- **`llvm-vs-code-extensions.vscode-clangd`** (C / C++): Projects using Clangd
- **`ms-python.python`** (Python): Python projects (core support)
- **`oven.bun-vscode`** (TypeScript): Projects using Bun
- **`oxc.oxc-vscode`** (TypeScript): Projects using Oxc (Oxlint / Oxfmt)
- **`redhat.vscode-yaml`** (File Formats): Projects using YAML configuration files
- **`rust-lang.rust-analyzer`** (Rust): Rust projects
- **`svelte.svelte-vscode`** (TypeScript / Web): Projects using Svelte / SvelteKit
- **`swiftlang.swift-vscode`** (Swift): Swift projects
- **`tombi-toml.tombi`** (File Formats): Projects using TOML configuration files
- **`typescriptteam.native-preview`** (TypeScript): TypeScript projects using native compiler preview
- **`vitest.explorer`** (Testing): Projects using Vitest

## Configuration Example

```jsonc
{
  "recommendations": [
    "astral-sh.ty",
    "charliermarsh.ruff",
    "EditorConfig.EditorConfig",
    "github.vscode-github-actions",
    "ms-python.python",
    "tombi-toml.tombi",
  ],
}
```
