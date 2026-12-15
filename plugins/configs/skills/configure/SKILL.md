---
name: configure
description: Applies project-appropriate configurations and settings.
disable-model-invocation: true
---

# Configuration Skill

This skill provides a guide for configuring your project with appropriate settings.

## Principles

The following principles define the standard rules and conventions to adhere to when creating and maintaining project configurations. When a tool's own format, parser, or syntax constraint conflicts with a general principle below, follow the tool-specific reference under `reference/`:

### Basics

- **Conciseness**: Keep configurations concise and minimal. Avoid unnecessary verbosity or redundant boilerplate.
- **Consistency**: Prioritize consistency in naming, formatting, and structural conventions across all configuration files.
- **Strict Ordering**: Use strict, deterministic ordering for keys, sections, and items (e.g., alphabetical or canonical schema order) to ensure predictable diffs and readability.
- **Language**: Use English across the project.

### File Naming

When multiple configuration file names are supported by a tool, apply the following criteria:

- **Include explicit extensions**: Always use filenames with an explicit extension (e.g., `.renovaterc.jsonc` instead of an extensionless `.renovaterc`).
- **Prefer concise extensions**: Choose shorter file extensions when alternatives exist (e.g., `.yml` instead of `.yaml`).
- **Prefer dotfiles**: Favor filenames starting with a dot when supported (e.g., `.renovaterc.jsonc` instead of `renovate.jsonc`).
- **Support local overrides**: Choose base filenames that allow local overrides via separate uncommitted files (e.g., `.config/lefthook-local.yml` alongside `.config/lefthook.yml`).
- **Avoid legacy names**: Avoid outdated or deprecated conventions; use modern canonical naming (e.g., `compose.yml` instead of `docker-compose.yml`).

### File Formats

Select the appropriate format based on the configuration's purpose:

- **General configurations**: Prioritize **TOML** as the primary choice for general configuration files.
- **Sequential execution (CI / CD & Hooks)**: Prioritize **YAML** for workflow definitions, Git hooks, and CI/CD pipelines that execute sequentially.
- **JSON variants**: Prefer **JSON with Comments (JSONC)** over standard JSON. Do **not** use JSON5 due to limited parser, linter, and editor support. Use strict standard JSON (without comments or trailing commas) whenever required by a tool or specification (e.g., `package.json`, `.swift-format`, `.commitlintrc.json`).

### JSON Schema

Explicitly validate and document configuration files with JSON Schema whenever possible:

- **Specify schemas**: Provide a JSON Schema in configuration files whenever supported.
- **Prefer local paths**: Prioritize local file paths (e.g., paths within `./node_modules/` or the repository) over remote URLs whenever available.
- **Format-specific declarations**:
  - **JSON / JSONC**: Specify via the top-level `"$schema"` property:
    ```jsonc
    {
      "$schema": "./node_modules/..."
    }
    ```
  - **TOML**: Specify via a comment at the very beginning of the file using `#:schema`:
    ```toml
    #:schema ./node_modules/...
    ```
  - **YAML**: Specify via a comment at the very beginning of the file using `# $schema:`:
    ```yaml
    # $schema: ./node_modules/...
    ```

#### SchemaStore

If a schema is hosted on an official website or repository, use the official URL in principle, as it is generally kept more up to date than SchemaStore. When referencing schemas from SchemaStore:

- **Use `www.schemastore.org`**: Always use `www.schemastore.org` because `json.schemastore.org` is a legacy subdomain.
- **Omit `.json` extension**: Omit the `.json` extension to use the shorter form (e.g., `https://www.schemastore.org/tsconfig`).

### Paths

When specifying file or directory paths in configuration files:

- **Prefix relative paths with `./`**: Prefix relative file and directory paths with `./` in principle (e.g., `./src` instead of `src`).
- **Omit `./` for glob patterns**: Omit the leading `./` in glob patterns (e.g., `*.toml`, `**/*.lock`, `.vscode/*.json`, `.github/workflows/*.yml`) and in configuration fields whose tool specification does not support `./`-prefixed patterns.

### Shell Commands

When writing commands for Git hooks, CI/CD workflows, or command examples:

- **Use short aliases/abbreviations**: Use abbreviated forms for subcommands and commands (e.g., `bun i` instead of `bun install`).
- **Combine short options**: Group single-character flags together whenever possible (e.g., `tar -xf ...` instead of `tar -x -f ...`).
- **Bind option values with `=`**: Connect options to their arguments using `=` whenever supported (e.g., `-f=...` instead of `-f ...`).
- **Run local packages via the project package runner**: Whenever a CLI tool is distributed on the project's ecosystem registry (e.g., npm or PyPI), install it as a project-local development dependency and execute it through the ecosystem's local package runner (`bun run -b <cmd>` for Bun/npm, `uv run <cmd>` for uv/PyPI) rather than ephemeral runners (`bunx`, `npx`, `uvx`) or bare binary names, even if a global binary is present in the environment. Invoke commands directly only when the tool is not distributed on the ecosystem's registry, when the language lacks a project-local CLI package execution concept (e.g., Rust, Swift), or inside `package.json` `"scripts"` (e.g., `postinstall`), where local package binaries are already on `PATH`.

### Dependencies

When configuring package manifests, package managers, dependency automation tools, or dependency-related settings:

- **Version Pinning**: Use version ranges (such as `~` or `^`) for library dependencies, and pin exact versions without range operators for application dependencies and development dependencies (such as `devDependencies` and tooling).
- **Dependency Cooldown**: Configure a dependency cooldown (minimum release age) of 3 days in principle whenever supported by the tool (e.g., `minimumReleaseAge = 259200` in `bunfig.toml`, `minimumReleaseAge` in `.renovaterc.jsonc`) to mitigate supply chain risks from recently published releases. This applies to dependencies distributed through package registries (such as npm, PyPI, or crates.io) and GitHub Actions; tool and runtime versions from clearly identified, trusted publishers (such as language toolchains and official vendor-released tools) are excluded.

## Tech Stack Selection and Verification

Before applying configurations, evaluate and verify the project's technology stack:

- **For newly initialized projects**: Determine the appropriate tools from each category based on the project's language, runtime, and deployment target.
- **For existing projects**:
  - Inspect existing configuration files, package manifests (e.g., `package.json`, `Cargo.toml`), and CI pipelines to identify the currently adopted stack.
  - Check existing settings and respect established conventions to prevent introducing conflicting or duplicate tools (e.g., do not add `Lefthook` if `rusty-hook` is already configured).
  - Review and align existing configuration files with the principles in this skill rather than overwriting them unconditionally.
- **For language-specific configurations**: Consult the respective language reference under `reference/` (e.g., [TypeScript](reference/typescript/index.md)) for language-tailored runtime, package manager, and manifest guidelines.

Select and configure only the tools matching the verified stack:

### 1. Version Control & Repository Hosting

- **Git**
  - **When to Use**: All projects.
  - **Configuration Files**: `.gitattributes`, `.gitignore`
- **GitHub**
  - **When to Use**: All projects.

### 2. Editors and IDEs

- **Visual Studio Code**
  - **When to Use**: All projects.
  - **Configuration Files**: `.vscode/settings.json`, `.vscode/extensions.json`, `.vscode/tasks.json`, `.vscode/launch.json`
- **Xcode**
  - **When to Use**: iOS, macOS, and Apple platform development only (Swift / Objective-C).
- **Zed**
  - **When to Use**: All projects.
  - **Configuration Files**: `.zed/settings.json`

### 3. Formatting Baseline

- **EditorConfig**
  - **When to Use**: All projects.
  - **Configuration Files**: `.editorconfig`
- **Oxfmt**
  - **When to Use**: JavaScript and TypeScript projects.
  - **Configuration Files**: `.oxfmtrc.jsonc`
- **Tombi**
  - **When to Use**: All projects containing TOML files.
  - **Configuration Files**: `.config/tombi.toml`

### 4. Linting & Verification Tools

- **editorconfig-checker**
  - **When to Use**: Python and TypeScript projects.
  - **Configuration Files**: `.editorconfig-checker.json`
- **Fallow**
  - **When to Use**: JavaScript and TypeScript projects.
  - **Configuration Files**: `.fallow.toml`
- **Oxlint**
  - **When to Use**: JavaScript and TypeScript projects.
  - **Configuration Files**: `.oxlintrc.jsonc`
- **swift-format**
  - **When to Use**: Swift projects.
  - **Configuration Files**: `.swift-format`
- **typos**
  - **When to Use**: Python and Rust projects.
  - **Configuration Files**: `.typos.toml`

### 5. Git Hooks

- **Lefthook**
  - **When to Use**: All projects.
  - **Configuration Files**: `.config/lefthook.yml`

### 6. Commit Message Linting

- **commitlint**
  - **When to Use**: TypeScript projects.
  - **Configuration Files**: `.commitlintrc.json`
- **committed**
  - **When to Use**: Python and Rust projects.
  - **Configuration Files**: `.committed.toml`

### 7. CI/CD & Dependency Automation

- **GitHub Actions**
  - **When to Use**: Recommended for all projects in principle, but may be omitted in contexts such as private repositories.
  - **Configuration Files**: `.github/workflows/*.yml`
- **Renovate**
  - **When to Use**: Recommended for all projects in principle, but may be omitted in contexts such as private repositories.
  - **Configuration Files**: `.renovaterc.jsonc`

### 8. Agent Instructions

- **AGENTS.md**
  - **When to Use**: All projects.
  - **Configuration Files**: `AGENTS.md`

## Configurations

Apply only the necessary configurations for the project in the strict sequential order specified below. Detailed instructions and settings for each item are documented in the respective reference guides:

### Baseline Configurations

Apply baseline configurations to all projects regardless of the technology stack:

- **[Git Attributes](reference/git/gitattributes.md)**: Configures line-ending normalization in `.gitattributes`.
- **[EditorConfig](reference/editor/editorconfig.md)**: Configures baseline editor formatting rules in `.editorconfig`.
- **[Tombi](reference/toml/tombi.md)**: Configures TOML formatting and linting rules in `.config/tombi.toml` (when TOML files are present).
- **[Visual Studio Code](reference/editor/vscode/index.md)**: Configures workspace settings and recommended extensions in `.vscode/`.
- **[Zed](reference/editor/zed.md)**: Configures workspace settings and language server integrations in `.zed/settings.json`.
- **[Git Ignore](reference/git/gitignore.md)**: Configures version control ignore patterns in `.gitignore`.
- **[AGENTS.md](reference/agents/agents-md/index.md)**: Creates the initial `AGENTS.md` skeleton for project guidelines and instructions (finalize project structure and concrete verification commands after completing language-specific and task configurations).

### Language-Specific Configurations

After applying baseline configurations, apply language-specific configurations matching the project's technology stack:

- **Rust**: Refer to [Rust Reference](reference/rust/index.md) for configuring [Cargo](reference/rust/cargo.md) and related Rust tooling.
- **Swift**: Configure Swift formatting and linting rules in `.swift-format` ([Swift Format](reference/swift/swift-format.md)).
- **TypeScript**: Refer to [TypeScript Reference](reference/typescript/index.md) for configuring [package.json](reference/typescript/package.md), [Bun](reference/typescript/bun.md), [TSConfig](reference/typescript/tsconfig/index.md), [Oxfmt](reference/typescript/oxfmt.md), [Oxlint](reference/typescript/oxlint/index.md), [Fallow](reference/typescript/fallow.md), [Tombi](reference/toml/tombi.md) (dependency installation), [Lefthook](reference/git/lefthook.md), [commitlint](reference/typescript/commitlint.md), and related TypeScript tooling.

### Task & Automation Configurations

After configuring individual tools, configure CI/CD workflows, populate the concrete commands and jobs for Git hooks and CI/CD pipelines from the dedicated task definitions, and finalize `AGENTS.md` with the resulting project structure and verification commands:

- **[GitHub Actions](reference/ci-cd/github-actions/index.md)**: Configures CI/CD workflow files in `.github/workflows/*.yml`.
- **[Renovate](reference/ci-cd/renovate.md)**: Configures automated dependency updates in `.renovaterc.jsonc`.
- **[Tasks](reference/tasks/index.md)**: Defines concrete tasks independently of tool configuration references across [Rust Tasks](reference/tasks/rust.md), [Swift Tasks](reference/tasks/swift.md), and [TypeScript Tasks](reference/tasks/typescript.md).

## References

Detailed guidelines and tool specifications for language-specific configurations and task definitions are documented in their respective reference files:

- [GitHub Actions](reference/ci-cd/github-actions/index.md)
- [Renovate](reference/ci-cd/renovate.md)
- [Rust](reference/rust/index.md)
- [Tasks](reference/tasks/index.md)
- [TypeScript](reference/typescript/index.md)
