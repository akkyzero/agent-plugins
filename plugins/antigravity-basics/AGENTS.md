# Antigravity Basics Plugin Guidelines

The `antigravity-basics` plugin provides baseline agent rules specific to Google Antigravity. It is packaged exclusively with an Antigravity manifest (`.antigravity-plugin/plugin.json`) because its rules rely on Antigravity's plugin rule loader.

## Plugin Structure

- `plugins/antigravity-basics/`: Root directory for the `antigravity-basics` plugin.
  - `.antigravity-plugin/plugin.json`: Antigravity plugin manifest file.
  - `rules/`: Directory containing Antigravity-specific agent rules.
    - `agents-md-loading.md`: Enforces discovery and hierarchical precedence of nested `AGENTS.md` files.
  - `AGENTS.md`: Plugin-scoped guidelines for AI agents.
  - `README.md`: User-facing plugin documentation.
