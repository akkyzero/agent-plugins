# Documentations Plugin Guidelines

The `docs` plugin provides technical documentation retrieval skills integrated with Model Context Protocol (MCP) servers (`read-docs`). It enables AI agents to query official documentation, API references, specifications, and code samples across diverse languages, libraries, and frameworks.

## Plugin Structure

- `plugins/docs/`: Root directory for the `docs` plugin.
  - `.antigravity-plugin/plugin.json`: Antigravity plugin manifest file.
  - `.claude-plugin/plugin.json`: Claude Code plugin manifest file.
  - `skills/`: Directory containing documentation retrieval skills.
    - `read-docs/`: Skill for selecting appropriate MCP servers and retrieving documentation.
      - `reference/`: Platform and server-specific reference documentation.
  - `.mcp.json`: Claude Code MCP server configuration.
  - `AGENTS.md`: Plugin-scoped guidelines for AI agents.
  - `mcp.json`: Agent Plugins MCP server configuration.
  - `mcp_config.json`: Antigravity MCP server configuration.
  - `plugin.json`: Agent Plugins manifest file declaring metadata (`docs`).
  - `README.md`: User-facing plugin documentation.

## Skill & MCP Architecture

The `docs` plugin couples an intelligent query skill with targeted MCP documentation servers:

1. **Retrieval Skill (`read-docs`)**:
   - Acts as the decision and execution guide for agents needing technical documentation.
   - Maps specific libraries, ecosystems, and query intents to the most authoritative MCP server (delegating Context7 MCP configuration and specific usage to the official Context7 plugin).
   - Provides concrete lookup patterns, tool selection rules, and debugging workflows.
2. **MCP Configurations (`mcp.json`, `.mcp.json`, `mcp_config.json`)**:
   - Bundles remote MCP servers providing specialized documentation search and retrieval capabilities:
     - **DeepWiki**: In-depth repository documentation, architectural overviews, and design rationales for open-source projects.
     - **MDN**: Web standards, JavaScript language features, CSS, HTML, Web APIs, and browser compatibility data.
     - **Microsoft Learn**: Microsoft platforms, .NET, Azure, PowerShell, C#, and Microsoft Graph APIs.
     - **Svelte**: Svelte and SvelteKit syntax, Runes, routing, state management, and official examples.
3. **Server Reference Guides (`skills/read-docs/reference/`)**:
   - Detailed guides for each bundled MCP server outlining available tools, arguments, query strategies, and best practices.
