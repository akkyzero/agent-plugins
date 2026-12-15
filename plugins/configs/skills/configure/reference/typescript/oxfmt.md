# Oxfmt

This reference provides guidelines and configuration patterns for Oxfmt using `.oxfmtrc.jsonc` across JavaScript and TypeScript projects.

## When to Use

Apply this reference whenever:

- Introducing Oxfmt to a JavaScript or TypeScript project.
- Reviewing, creating, or modifying `.oxfmtrc.jsonc`.
- Configuring Oxfmt formatting options, file associations, and framework-specific integrations.

## Target File

- `.oxfmtrc.jsonc` (located in the project root)

## Guidelines

- **JSON Schema**: Include the local schema declaration (`"$schema": "./node_modules/oxfmt/configuration_schema.json"`) at the top of the file for editor autocompletion and schema validation.
- **Explicit extension**: Use `.oxfmtrc.jsonc` with the `.jsonc` extension to support inline comments and trailing commas.
- **Alphabetical key ordering**: Order top-level keys alphabetically after `"$schema"`.
- **Conditional framework options**: Enable `sortTailwindcss` and `svelte` only when the corresponding framework (Tailwind CSS or Svelte) is actively used in the project. Omit them otherwise.
- **Development dependencies**: Install `oxfmt` as a development dependency.

## 1. Configuration Structure

Every project using Oxfmt should define a standard `.oxfmtrc.jsonc` in the project root with top-level keys sorted alphabetically:

```jsonc
{
  "$schema": "./node_modules/oxfmt/configuration_schema.json",
  "arrowParens": "avoid",
  "associations": [
    { "files": [".vscode/*.json", ".zed/*.json", "**/tsconfig{,.*}.json"], "language": "jsonc" },
  ],
  "experimentalOperatorPosition": "start",
  "ignorePatterns": ["*.toml"],
  "jsdoc": true,
  "objectWrap": "collapse",
  "proseWrap": "never",
  "semi": false,
  "sortImports": true,
}
```

## 2. Configuration Settings

### Baseline Formatting Options

Configure the following baseline options for all JavaScript and TypeScript projects:

- **`arrowParens`**: Set to `"avoid"` to omit parentheses around a sole arrow function parameter when possible.
- **`associations`**: Map editor and TypeScript JSON configuration files (`.vscode/*.json`, `.zed/*.json`, `**/tsconfig{,.*}.json`) to `"jsonc"` so comments and trailing commas are preserved and formatted properly.
- **`experimentalOperatorPosition`**: Set to `"start"` to place binary operators at the beginning of the line when wrapping expressions.
- **`ignorePatterns`**: Set to `["*.toml"]` to exclude TOML files from Oxfmt and delegate TOML formatting to Tombi, preventing formatter conflicts.
- **`jsdoc`**: Set to `true` to enable formatting of JSDoc comments.
- **`objectWrap`**: Set to `"collapse"` to keep object literals on a single line when they fit within the print width.
- **`proseWrap`**: Set to `"never"` to avoid wrapping prose in Markdown and documentation files, keeping one paragraph per line.
- **`semi`**: Set to `false` to omit semicolons at the ends of statements except where required for disambiguation.
- **`sortImports`**: Set to `true` to enable built-in import sorting.

### Framework-Specific Options

Include the following options only when the corresponding framework is detected in the project's dependencies or configuration:

- **`sortTailwindcss`**:
  - **Condition**: Projects using Tailwind CSS.
  - **Value**: `true` (enables automatic sorting of Tailwind CSS utility classes).
- **`svelte`**:
  - **Condition**: Projects using Svelte.
  - **Value**: `true` (enables formatting for `.svelte` files).

### Full Example (Tailwind CSS and Svelte)

When both Tailwind CSS and Svelte are used in the project, include `sortTailwindcss` and `svelte` in alphabetical order:

```jsonc
{
  "$schema": "./node_modules/oxfmt/configuration_schema.json",
  "arrowParens": "avoid",
  "associations": [
    { "files": [".vscode/*.json", ".zed/*.json", "**/tsconfig{,.*}.json"], "language": "jsonc" },
  ],
  "experimentalOperatorPosition": "start",
  "ignorePatterns": ["*.toml"],
  "jsdoc": true,
  "objectWrap": "collapse",
  "proseWrap": "never",
  "semi": false,
  "sortImports": true,
  "sortTailwindcss": true,
  "svelte": true,
}
```

## 3. Dependency Installation

Install Oxfmt from npm as a development dependency:

```bash
bun a -dE oxfmt
```

## References

- [Tasks](../tasks/index.md)
- [TypeScript Tasks](../tasks/typescript.md)
