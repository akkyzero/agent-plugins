# Agent Guidelines

The `agent-plugins` project maintains modular, multi-platform plugins compatible with the Agent Plugins specification (`agent-plugins.org`), Claude Code (`.claude-plugin/`), and Google Antigravity (`.antigravity-plugin/`). Each plugin packages reusable skills, Model Context Protocol (MCP) server configurations, and assets into self-contained units.

## Project Structure

- `.claude-plugin/marketplace.json`: Claude Code marketplace manifest listing cross-platform plugins.
- `plugins/`: Modular plugin packages.
  - `antigravity-basics/`: Antigravity-only plugin (`.antigravity-plugin/` only) providing Antigravity-specific rules such as hierarchical `AGENTS.md` loading (`agents-md-loading`).
  - `basics/`: Baseline skills, including Markdown authoring conventions (`write-markdown`).
  - `configs/`: Configuration standards and skill (`configure`) for managing project settings, runtimes, editors, tools, and manifests.
  - `docs/`: Technical documentation retrieval skills (`read-docs`) integrated with documentation MCP servers.
  - `schemastore/`: Integration with the SchemaStore MCP server for JSON and YAML schema discovery.
  - `xcode/`: Integration with the Apple Xcode MCP bridge (`xcrun mcpbridge`) for Apple platform development.

### Plugin Directory Layout

- `plugins/<plugin-name>/`: Root directory for an individual plugin.
  - `.antigravity-plugin/plugin.json`: Antigravity plugin manifest (all plugins).
  - `.claude-plugin/plugin.json`: Claude Code plugin manifest (cross-platform plugins only).
  - `assets/`: Static assets such as logos and icons (optional).
  - `rules/`: Directory containing Antigravity-specific agent rules (Antigravity-only plugins).
  - `skills/`: Directory containing reusable skills (optional).
    - `<skill-name>/`: Directory containing an individual skill.
      - `reference/`: Detailed reference documentation and platform guides associated with the skill (optional).
      - `SKILL.md`: Reusable skill definition containing YAML frontmatter and comprehensive instructions.
  - `.mcp.json`: Claude Code MCP server configuration (optional, cross-platform plugins).
  - `AGENTS.md`: Plugin-scoped guidelines for AI agents (optional).
  - `mcp.json`: Agent Plugins MCP server configuration (optional, cross-platform plugins).
  - `mcp_config.json`: Antigravity MCP server configuration (optional).
  - `plugin.json`: Agent Plugins manifest file (cross-platform plugins only).
  - `README.md`: User-facing plugin documentation.

## Agent Workflow

When executing tasks in this project, follow these sequential steps:

1. **Implement Changes**: Review and reference existing files (`plugin.json`, `.antigravity-plugin/plugin.json`, `.claude-plugin/plugin.json`, `SKILL.md`, `mcp.json`, `.mcp.json`, `mcp_config.json`) to maintain consistency across all supported plugin formats.
2. **Verify & Validate**: When plugin structures, manifests, or configurations are modified, validate each plugin using Antigravity CLI (e.g., `agy plugin validate ./plugins/<plugin-name> --json`). Note that some warnings are expected.
3. **Update Documentation**: Keep `AGENTS.md` (such as the `Project Structure` section), `README.md`, and `.claude-plugin/marketplace.json` up-to-date whenever plugins, skills, or conventions change.

## Commit Message Conventions

Every commit message must adhere to Conventional Commits format:

- **Format**: `<type>[optional scope][!]: <description>`
- **Types**: `chore`, `docs`, `feat`, `fix`, `refactor`, `revert`, `style`
  - Even when editing Markdown files, updates to functional plugin components (such as `skills/`, `rules/`, and their reference guides) should use `feat` or `fix` (or `refactor`) rather than `docs`. Reserve `docs` for non-functional documentation such as `README.md` and `AGENTS.md`.
- **Scope**: Typically the target plugin name (e.g., `antigravity-basics`, `basics`, `configs`, `docs`, `schemastore`, `xcode`).
- **Breaking Changes**: Append `!` before the colon (e.g., `feat!:` or `feat(configs)!:`) to indicate a breaking change.
- **Examples**:
  - `feat(configs): support updating config files for ...`
  - `feat(configs)!: remove legacy configuration format`
  - `fix(docs): fix MCP tool list in ...`
  - `docs(basics): update README for ...`
  - `style: format plugin manifests`
