# Configurations Plugin Guidelines

The `configs` plugin provides configuration standards and a consolidated skill (`configure`) for project initialization and maintenance. It covers version control, editors, runtimes, package manifests, and development tooling.

## Plugin Structure

- `plugins/configs/`: Root directory for the `configs` plugin.
  - `.antigravity-plugin/plugin.json`: Antigravity plugin manifest file.
  - `.claude-plugin/plugin.json`: Claude Code plugin manifest file.
  - `assets/`: Static assets such as the plugin icon (`icon.svg`).
  - `skills/`: Directory containing reusable configuration skills.
    - `configure/`: Consolidated configuration skill defining global configuration principles, execution order, and tool-specific references (`disable-model-invocation: true`).
      - `SKILL.md`: Entry point defining core configuration principles, tech stack selection, and execution order.
      - `reference/`: Modular reference guides organized by domain and language:
        - `agents/`: AI agent instruction guides (`agents-md/index.md`, `agents-md/root.md`, `agents-md/nested.md`).
        - `ci-cd/`: CI/CD configuration guides (`github-actions/index.md`, `github-actions/workflows/ci.md`, `renovate.md`).
        - `editor/`: Editor configuration guides (`editorconfig.md`, `vscode/index.md`, `vscode/`, `zed.md`).
        - `git/`: Git configuration guides (`gitattributes.md`, `gitignore.md`, `lefthook.md`).
        - `rust/`: Rust language guide (`index.md`) and tooling references (`cargo.md`).
        - `swift/`: Swift tooling references (`swift-format.md`).
        - `tasks/`: Independent task definitions organized by stack and scope (`index.md`, `rust.md`, `swift.md`, `typescript.md`).
        - `toml/`: TOML formatting and linting reference (`tombi.md`).
        - `typescript/`: TypeScript language guide (`index.md`) and tooling references (`package.md`, `tsconfig/index.md`, `tsconfig/`, `bun.md`, `oxlint/index.md`, `oxlint/rules/`, `oxfmt.md`, `fallow.md`, `commitlint.md`).
  - `AGENTS.md`: Plugin-scoped guidelines for AI agents.
  - `plugin.json`: Agent Plugins manifest file declaring metadata (`configs`).
  - `README.md`: User-facing plugin documentation.

## Skill Architecture

The `configs` plugin consolidates all configuration guidelines into a single manually-invoked skill (`configure`) with progressive disclosure through `reference/`:

1. **Entry Point (`skills/configure/SKILL.md`)**:
   - Configured with `disable-model-invocation: true` so it is only loaded when manually specified.
   - Serves as the single source of truth for global configuration principles (`## Principles`), tech stack selection, and sequential execution order.
2. **Tool, Language, & Task References (`skills/configure/reference/`)**:
   - `<category>/<tool>.md`: Reference file for a single-file tool (e.g., `editor/editorconfig.md`, `toml/tombi.md`).
   - `<category>/<tool>/`: Subdirectory for tools, languages, or cross-cutting domains with multiple files, using `index.md` as the entry point (e.g., `tasks/index.md`, `typescript/index.md`, `typescript/tsconfig/index.md`).
   - Language references (`rust/index.md`, `typescript/index.md`) define language-specific tech stack selection and execution order.
   - Tool references define exact target files, structured sections, deterministic ordering rules, and tool configuration mechanics without hardcoding concrete automation tasks.
   - Task references (`tasks/`) independently define concrete verification, build, and automation tasks and specify how each task is executed in Git hooks, CI/CD pipelines, and `AGENTS.md`.

### Naming & Document Conventions

- **Reference filename**: Use kebab-case matching the tool or target config name (e.g., `editorconfig.md`, `oxlint/index.md`, `package.md`).
- **No YAML frontmatter in reference files**: Reference files under `reference/` are plain Markdown documents without YAML frontmatter. Only `skills/configure/SKILL.md` has YAML frontmatter (including `disable-model-invocation: true`).
- **Canonical section hierarchy in `<tool>.md`**:
  1. **Title**: `# <Tool Name>`
  2. **Introduction**: Concise 1–2 sentence description (`This reference provides ...`).
  3. **When to Use**: Bulleted conditions specifying when to apply the reference.
  4. **Target Files**: List of target configuration files and their canonical locations.
  5. **Guidelines**: Tool-specific conventions, ordering criteria, and inheritance rules.
  6. **Configurations / Steps**: Ordered sections detailing baseline settings, language- or tool-specific blocks, or workflow steps.
  7. **References**: Links to sub-reference markdown documents or `../tasks/` when applicable.

### Authoring Rules

- **Comply with Canonical Principles**: All configuration guides and snippets must comply with `skills/configure/SKILL.md` (`## Principles`). Do not duplicate those principles in individual tool references unless tool-specific behavior requires clarification.
- **Separation of Tool Mechanics and Task Definitions**: Keep concrete commands for Git hooks, CI/CD, and `AGENTS.md` out of individual tool references. Define all concrete tasks in `skills/configure/reference/tasks/` (`index.md`, `rust.md`, `swift.md`, `typescript.md`) and link to them.
- **Progressive Disclosure**: Keep `skills/configure/SKILL.md` concise; place tool-specific details in `reference/` and split multi-part tools into `<tool>/index.md` + sub-references.

## Local Workflow & Validation

When adding, updating, or reviewing files under `plugins/configs/`:

### Integration Workflow

1. **Update `skills/configure/SKILL.md`**:
   - Add or update the tool under `## Tech Stack Selection and Verification` ("When to Use" and "Configuration Files").
   - Register and link the reference under `## Configurations` (and in the corresponding language reference such as `reference/rust/index.md` or `reference/typescript/index.md`) in exact sequential execution order.
2. **Update Task Definitions (`reference/tasks/`)**:
   - If the tool introduces verification, build, or formatting commands, define its Git Hook, CI/CD, and `AGENTS.md` tasks in the appropriate file under `skills/configure/reference/tasks/`.
3. **Keep Documentation Current**:
   - Update `## Plugin Structure` in this file (and root `AGENTS.md` if top-level plugin structure changes) whenever directories or reference files are added, renamed, or removed.

### Verification & Validation Checklist

1. **Plugin Manifest & Structural Validation**:
   ```bash
   agy plugin validate ./plugins/configs --json
   ```
   Verify exit code `0` and no critical errors (some warnings are expected).
2. **Configuration Principles Compliance**:
   - **Conciseness**: Unnecessary options or boilerplate omitted?
   - **Strict Ordering**: Keys, properties, dependencies, and file lists strictly ordered?
   - **File Naming**: Explicit extensions, concise extensions (`.yml`), dotfiles, local overrides (`*-local.yml`)?
   - **File Formats**: TOML for general configs, YAML for sequential workflows/CI, JSONC for JSON files?
   - **JSON Schema**: Schema declared (`"$schema"`, `#:schema`, `# $schema:`), using `www.schemastore.org` without `.json` when using SchemaStore?
   - **Paths**: Relative paths explicitly prefixed with `./`?
   - **Shell Commands**: Short subcommands (`bun i`), grouped flags (`-dE`), bound options (`-f=...`), local package runners (`bun run -b`, `uv run`), and registry install commands in tool references?
   - **Dependencies**: Version ranges (`~`, `^`) for library dependencies and exact versions for application/development dependencies, with 3-day dependency cooldown configured where supported (e.g., `minimumReleaseAge = 259200`)?
   - **Task Separation**: Concrete tasks excluded from individual tool references and centralized in `reference/tasks/`?
   - **Language**: All documentation, comments, and configuration content in English?
3. **Skill & Documentation Registration**:
   - Categorized and registered in `skills/configure/SKILL.md` under `## Tech Stack Selection and Verification`?
   - Execution order defined and linked under `## Configurations` (and language references if applicable)?
   - `plugins/configs/AGENTS.md` updated?
