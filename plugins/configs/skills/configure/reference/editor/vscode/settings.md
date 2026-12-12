# Workspace Settings

This reference provides configuration guidelines, baseline options, extension-specific settings, language-scoped formatting rules, and configuration examples for Visual Studio Code workspace settings (`.vscode/settings.json`).

## When to Use

Apply this reference whenever:

- Setting up or reviewing `.vscode/settings.json`.
- Configuring workspace-level formatting, linters, file associations, and search exclusions.

## Target File

- `.vscode/settings.json`

## Guidelines

- **Include only what is needed**: Add settings and language blocks only for tools, languages, and extensions active in the project.
- **Omit JSON Schema**: Omit `$schema` because no JSON Schema exists for `.vscode/settings.json`.
- **Scope formatting and code actions**: Do not configure formatters, format-on-save, or code actions globally. Always scope them to language blocks (`"[<language>]"`). Combine multiple languages sharing the same configuration into a single concatenated block (e.g., `"[json][jsonc]"`).
- **Strict ordering**:
  1. Base settings (`files.associations`, `search.exclude`)
  2. Extension-specific settings (`json.*`, `python.*`, `ty.*`, `yaml.*`)
  3. Language-scoped configuration blocks (`"[...]"`), sorted alphabetically by primary language ID

## 1. Baseline Settings

Configure baseline workspace settings by selecting only the patterns applicable to your project. Separate each setting and determine whether to specify or omit it based on the following criteria:

### File Associations (`files.associations`)

Associate JSON files allowing comments with the `jsonc` language mode:

- **`".zed/*.json": "jsonc"`**
  - **When to specify**: Projects maintaining Zed editor configurations (e.g., `.zed/settings.json`, `.zed/keymap.json`).
  - **When to omit**: Projects that do not configure or commit settings for Zed.

```jsonc
"files.associations": {
  ".zed/*.json": "jsonc",
}
```

### Search Exclusions (`search.exclude`)

Exclude Git-tracked, automatically generated files from workspace search to eliminate search noise:

- **`"**/*.lock": true`**
  - **When to specify**: Projects that track generated lockfiles (e.g., `bun.lock`, `package-lock.json`, `pnpm-lock.yaml`, `Cargo.lock`, `uv.lock`).
  - **When to omit**: Projects without tracked lockfiles.
- **`"**/Package.resolved": true`**
  - **When to specify**: Swift / Xcode projects tracking Swift Package Manager resolution files.
  - **When to omit**: Non-Swift projects, or projects not using Swift Package Manager.

```jsonc
"search.exclude": {
  "**/*.lock": true,
  "**/Package.resolved": true,
}
```

## 2. Extension-Specific Settings

Configure settings specific to installed extensions:

### JSON

#### Schema Trust (`json.schemaDownload.trustedDomains`)

When configuration files reference remote JSON Schemas, add every remote schema URL or domain prefix to `json.schemaDownload.trustedDomains`, **except** for the URLs and domains that VS Code trusts by default:

- **When to specify**: Projects referencing any remote JSON Schema outside VS Code's default trusted list (e.g., `https://docs.renovatebot.com/renovate-schema.json` for Renovate).
- **When to omit**: Projects that only use local schemas or remote schemas under the default trusted URLs and domains.

VS Code trusts the following schema URLs and domain prefixes by default, so omit them from `json.schemaDownload.trustedDomains`:

- `https://schemastore.azurewebsites.net/`
- `https://raw.githubusercontent.com/microsoft/vscode/`
- `https://raw.githubusercontent.com/devcontainers/spec/`
- `https://www.schemastore.org/`
- `https://json.schemastore.org/`
- `https://spec.openapis.org/`
- `https://json-schema.org/`
- `https://developer.microsoft.com/json-schemas/`

```jsonc
"json.schemaDownload.trustedDomains": {
  "https://docs.renovatebot.com/renovate-schema.json": true,
}
```

#### Schemas (`json.schemas`)

In VS Code, applying a JSON Schema that does not specify `allowTrailingCommas` causes trailing comma warnings even in `jsonc` files. When using Zed, configure `json.schemas` to permit trailing commas for `.zed/*.json`:

- **When to specify**: Projects maintaining Zed editor configurations (`.zed/*.json`).
- **When to omit**: Projects that do not configure or commit settings for Zed.

```jsonc
"json.schemas": [
  {
    "fileMatch": [".zed/*.json"],
    "schema": {
      "allowTrailingCommas": true,
    },
  },
]
```

### Python

Use the default language server:

```jsonc
"python.languageServer": "Default"
```

### ty

Disable duplicate language services when using Astral's `ty` as a type checker:

```jsonc
"ty.disableLanguageServices": true
```

### YAML

Disable duplicate YAML schema detection on GitHub Actions workflow files so it does not overlap with the GitHub Actions extension (`github.vscode-github-actions`):

- **When to specify**: Projects configuring GitHub Actions workflows (`.github/workflows/*.yml`).
- **When to omit**: Projects without GitHub Actions workflows.

```jsonc
"yaml.disableSchemaDetection": ".github/workflows/*.yml"
```

## 3. Language-Specific Settings (`"[<language>]"`)

Configure formatting and save actions per language to prevent unintended effects on other files. Combine multiple languages sharing the same settings into a single concatenated block.

Select only the active languages from the supported list:

`astro` / `css` / `github-actions-workflow` / `graphql` / `html` / `json` / `jsonc` / `markdown` / `python` / `rust` / `svelte` / `toml` / `typescript`

Common scoped settings include:

- `editor.formatOnSave`: `true`
- `editor.formatOnPaste`: `true`

### Oxc (Oxlint & Oxfmt)

Used for formatting across: `astro`, `css`, `github-actions-workflow`, `graphql`, `html`, `json`, `jsonc`, `markdown`, `svelte`, `typescript`.

Separate configuration blocks based on whether the file type is supported by Oxlint:

- **Oxlint-supported languages (`svelte`, `typescript`)**: Configure both formatting and `"source.fixAll.oxc"`:
  - `editor.defaultFormatter`: `"oxc.oxc-vscode"`
  - `editor.codeActionsOnSave`: `"source.fixAll.oxc": "always"`

  ```jsonc
  "[svelte][typescript]": {
    "editor.codeActionsOnSave": {
      "source.fixAll.oxc": "always",
    },
    "editor.defaultFormatter": "oxc.oxc-vscode",
    "editor.formatOnPaste": true,
    "editor.formatOnSave": true,
  }
  ```

- **Formatting-only languages (`astro`, `css`, `github-actions-workflow`, `graphql`, `html`, `json`, `jsonc`, `markdown`)**: Configure formatting without `"source.fixAll.oxc"`:
  - `editor.defaultFormatter`: `"oxc.oxc-vscode"`

  ```jsonc
  "[astro][css][github-actions-workflow][graphql][html][json][jsonc][markdown]": {
    "editor.defaultFormatter": "oxc.oxc-vscode",
    "editor.formatOnPaste": true,
    "editor.formatOnSave": true,
  }
  ```

### Python (Ruff)

Used for: `python`

- `editor.defaultFormatter`: `"charliermarsh.ruff"`
- `editor.codeActionsOnSave`:
  - `"source.fixAll.ruff": "always"`
  - `"source.organizeImports.ruff": "always"`

```jsonc
"[python]": {
  "editor.codeActionsOnSave": {
    "source.fixAll.ruff": "always",
    "source.organizeImports.ruff": "always",
  },
  "editor.defaultFormatter": "charliermarsh.ruff",
  "editor.formatOnPaste": true,
  "editor.formatOnSave": true,
}
```

### Rust (rust-analyzer)

Used for: `rust`

- `editor.defaultFormatter`: `"rust-lang.rust-analyzer"`

```jsonc
"[rust]": {
  "editor.defaultFormatter": "rust-lang.rust-analyzer",
  "editor.formatOnPaste": true,
  "editor.formatOnSave": true,
}
```

### TOML (Tombi)

Used as the default formatter for `toml` across all projects containing TOML files, regardless of the project's primary language or whether Oxc is used.

- `editor.defaultFormatter`: `"tombi-toml.tombi"`

```jsonc
"[toml]": {
  "editor.defaultFormatter": "tombi-toml.tombi",
  "editor.formatOnPaste": true,
  "editor.formatOnSave": true,
}
```

## Configuration Example

A representative `.vscode/settings.json` configuration combining baseline, extension, and language-scoped settings:

```jsonc
{
  "files.associations": { ".zed/*.json": "jsonc" },
  "search.exclude": { "**/*.lock": true },
  "json.schemaDownload.trustedDomains": { "https://docs.renovatebot.com/renovate-schema.json": true },
  "json.schemas": [{ "fileMatch": [".zed/*.json"], "schema": { "allowTrailingCommas": true } }],
  "[css][html][json][jsonc][markdown]": {
    "editor.defaultFormatter": "oxc.oxc-vscode",
    "editor.formatOnPaste": true,
    "editor.formatOnSave": true,
  },
  "[toml]": {
    "editor.defaultFormatter": "tombi-toml.tombi",
    "editor.formatOnPaste": true,
    "editor.formatOnSave": true,
  },
  "[typescript]": {
    "editor.codeActionsOnSave": { "source.fixAll.oxc": "always" },
    "editor.defaultFormatter": "oxc.oxc-vscode",
    "editor.formatOnPaste": true,
    "editor.formatOnSave": true,
  },
}
```
