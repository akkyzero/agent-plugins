# Visual Studio Code

This reference provides guidelines for configuring workspace settings and recommended extensions in Visual Studio Code.

## When to Use

Apply this reference whenever:

- Setting up Visual Studio Code workspace configurations for a project.
- Reviewing, creating, or modifying `.vscode/settings.json` or `.vscode/extensions.json`.

## Target Files

- `.vscode/extensions.json`
- `.vscode/settings.json`

## Workflow Order

Configure VS Code workspace files in the following strict order:

1. **Step 1: Extensions (`.vscode/extensions.json`)**: Identify and register all required extensions based on the project's verified tech stack. Refer to [Extensions Reference](extensions.md).
2. **Step 2: Workspace Settings (`.vscode/settings.json`)**: Configure project-specific editor preferences and tool integrations. Refer to [Settings Reference](settings.md).

> **Warning**: If there are items that must be specified but are not included in the configurations below, warn the developer accordingly.

## Configurations

Apply VS Code configurations according to the target file:

### 1. Extensions (`extensions.json`)

Inspect the project's tech stack and register only the relevant extension IDs in `.vscode/extensions.json`.

- **Reference**: [Extensions Reference](extensions.md)

### 2. Workspace Settings (`settings.json`)

Configure `.vscode/settings.json` with baseline, extension-specific, and language-scoped settings after configuring `extensions.json`.

- **Reference**: [Settings Reference](settings.md)

## References

Detailed guidelines and configuration specifications for VS Code workspace files are documented in their respective reference files:

- [Extensions](extensions.md)
- [Settings](settings.md)
