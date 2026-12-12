# Basics Plugin Guidelines

The `basics` plugin provides foundational skills and authoring standards for AI agents. It establishes baseline conventions applicable across projects, documentation, agent-facing instructions, and skill definitions.

## Plugin Structure

- `plugins/basics/`: Root directory for the `basics` plugin.
  - `.antigravity-plugin/plugin.json`: Antigravity plugin manifest file.
  - `.claude-plugin/plugin.json`: Claude Code plugin manifest file.
  - `assets/icon.svg`: Plugin icon asset.
  - `skills/`: Directory containing reusable foundational skills.
    - `write-markdown/`: Guidelines and best practices for writing clean, consistent, and standardized Markdown files.
  - `AGENTS.md`: Plugin-scoped guidelines for AI agents.
  - `plugin.json`: Agent Plugins manifest file declaring metadata (`basics`).
  - `README.md`: User-facing plugin documentation.

## Skill Architecture

Skills within the `basics` plugin define overarching, stack-agnostic standards:

- **Baseline Standards**: Skills in this plugin establish foundational practices (e.g., document formatting, prose style, formatting structures) utilized by other plugins and agents throughout the repository.
- **`write-markdown`**: Serves as the canonical reference for creating and maintaining Markdown documents across the entire project.
