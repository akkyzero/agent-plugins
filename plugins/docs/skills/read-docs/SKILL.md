---
name: read-docs
description: Searches and retrieves documentation, API references, specifications, and code examples for libraries, frameworks, languages, and APIs using MCP servers. Activates across all scenarios where technical information is needed, such as answering user research requests, gathering details during implementation, or debugging.
---

# Read Docs Skill

This skill guides the selection and retrieval of documentation, API references, specifications, and code examples using the documentation MCP servers bundled with the `docs` plugin, as well as the official Context7 plugin when available.

## When to Use This Skill

This skill is broadly applicable across all development phases whenever technical information regarding libraries, frameworks, programming languages, or APIs is required. Use this skill in any of the following scenarios:

- **User research requests**: Answering technical questions, conducting exploratory research, comparing libraries, or evaluating architectural options requested by the user.
- **Implementation & code authoring**: Gathering API signatures, idioms, configuration options, and verified code snippets during active coding or refactoring.
- **Debugging & error resolution**: Diagnosing runtime issues, investigating deprecations or breaking changes, and verifying error messages against official docs.
- **Setup & configuration**: Looking up package installation steps, environment requirements, config files, and migration guides.
- **Specification & compatibility checks**: Verifying API parameters, return types, quotas, limits, or browser compatibility rather than relying on training data.

## MCP Server Selection

Select the appropriate MCP server based on the target library, framework, or technology:

### Context7

- **When to Use**:
  - General purpose and primary choice for retrieving up-to-date documentation, API references, and code examples across any programming language, ecosystem, or toolchain (e.g., Python, TypeScript, JavaScript, Go, Rust, Java, C++, and more).
  - Any third-party libraries, frameworks, SDKs, CLI tools, and public APIs.
  - Version-specific documentation lookups when precise release or version context is required.
- **Note**: Provided by the official Context7 plugin; specific usage instructions are delegated to that plugin.

### DeepWiki

- **When to Use**:
  - Comprehensive repository-level documentation, architectural overviews, and structured wiki articles for open-source projects.
  - Deep codebase explanations, design rationales, or contextual inquiries about how a project is structured and intended to be used.
- **Reference**: [DeepWiki Reference](./reference/deepwiki.md)

### MDN

- **When to Use**:
  - Web platform standards, specifications, core browser technologies, and browser extensions (JavaScript language features, CSS properties, HTML elements, Web APIs, and WebExtensions APIs).
  - Checking official Browser Compatibility Data (BCD) across major desktop and mobile browsers.
  - Authoritative web development references, in-depth concept explanations, and specification links.
- **Reference**: [MDN Reference](./reference/mdn.md)

### Microsoft Learn

- **When to Use**:
  - Microsoft technologies, platforms, languages, and services (e.g., .NET, C#, F#, Azure, TypeScript/JavaScript in the Microsoft ecosystem, Windows, PowerShell, Microsoft Graph API).
  - Official Microsoft developer guides, conceptual architecture documentation, and Microsoft SDK references.
- **Reference**: [Microsoft Learn Reference](./reference/microsoft-learn.md)

### Svelte

- **When to Use**:
  - Svelte and SvelteKit applications, components, and project configurations.
  - Svelte syntax (including Svelte 5 Runes), SvelteKit routing, server-side data loading, state management, and official code examples.
- **Reference**: [Svelte Reference](./reference/svelte.md)

## References

Detailed usage instructions and tool specifications for each MCP server bundled with the `docs` plugin are documented in their respective reference files:

- [DeepWiki](./reference/deepwiki.md)
- [MDN](./reference/mdn.md)
- [Microsoft Learn](./reference/microsoft-learn.md)
- [Svelte](./reference/svelte.md)
