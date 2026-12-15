# Zed

This reference provides guidelines for configuring workspace settings in the Zed editor.

## When to Use

Apply this reference whenever:

- Setting up Zed editor workspace configurations for a project.
- Reviewing, creating, or modifying `.zed/settings.json`.

## Target File

- `.zed/settings.json` (located in the project root)

## Guidelines

- **Include only what is needed**: Add settings, LSP options, and language blocks only for tools and languages active in the project.
- **Omit JSON Schema**: Omit `$schema` because no JSON Schema exists for `.zed/settings.json`.
- **Strict ordering**:
  1. LSP settings (`lsp`)
  2. Language-scoped configuration blocks (`languages.<Language>`), sorted alphabetically by language name

> **Warning**: If there are items that must be specified but are not included in the configurations below, warn the developer accordingly.

## 1. LSP Settings (`lsp`)

Configure settings for specific Language Server Protocol (LSP) integrations:

### ty

When using Astral's `ty` as a Python type checker alongside `pyright`, disable `ty`'s language services so `pyright` provides the richer general language server features while `ty` functions purely for type checking:

```jsonc
"lsp": {
  "ty": {
    "settings": {
      "disableLanguageServices": true,
    },
  },
}
```

## 2. Language-Specific Settings (`languages`)

Configure formatting and language server settings per language under the `"languages"` block. Include only the languages actively used in the project, evaluating whether each language block is required based on the criteria below.

### Astro

- **When to configure**: Projects using Astro where Oxc (`oxfmt`) is adopted as the formatter.
- **When to omit**: Projects that do not use Astro, or projects not using Oxc.

```jsonc
"languages": {
  "Astro": {
    "format_on_save": "on",
    "formatter": {
      "language_server": {
        "name": "oxfmt",
      },
    },
    "language_servers": [
      "astro-language-server",
      "oxfmt",
    ],
  },
}
```

### CSS

- **When to configure**: Projects using CSS where Oxc (`oxfmt`) is adopted as the formatter.
- **When to omit**: Projects that do not contain CSS files, or projects not using Oxc.

```jsonc
"languages": {
  "CSS": {
    "format_on_save": "on",
    "formatter": {
      "language_server": {
        "name": "oxfmt",
      },
    },
    "language_servers": [
      "oxfmt",
    ],
  },
}
```

### GraphQL

- **When to configure**: Projects using GraphQL files (`*.graphql`, `*.gql`) where Oxc (`oxfmt`) is adopted as the formatter.
- **When to omit**: Projects that do not contain GraphQL files, or projects not using Oxc.

```jsonc
"languages": {
  "GraphQL": {
    "format_on_save": "on",
    "formatter": {
      "language_server": {
        "name": "oxfmt",
      },
    },
    "language_servers": [
      "oxfmt",
    ],
  },
}
```

### HTML

- **When to configure**: Projects containing HTML files where Oxc (`oxfmt`) is adopted as the formatter.
- **When to omit**: Projects that do not contain HTML files, or projects not using Oxc.

```jsonc
"languages": {
  "HTML": {
    "format_on_save": "on",
    "formatter": {
      "language_server": {
        "name": "oxfmt",
      },
    },
    "language_servers": [
      "oxfmt",
    ],
  },
}
```

### JSON

- **When to configure**: Projects containing JSON files where Oxc (`oxfmt`) is adopted as the formatter.
- **When to omit**: Projects that do not use Oxc for JSON formatting (Zed supports JSON natively via `json-language-server`).

```jsonc
"languages": {
  "JSON": {
    "format_on_save": "on",
    "formatter": {
      "language_server": {
        "name": "oxfmt",
      },
    },
    "language_servers": [
      "json-language-server",
      "oxfmt",
    ],
  },
}
```

### JSONC

- **When to configure**: Projects containing JSON with Comments files where Oxc (`oxfmt`) is adopted as the formatter.
- **When to omit**: Projects that do not use Oxc for JSONC formatting.

```jsonc
"languages": {
  "JSONC": {
    "format_on_save": "on",
    "formatter": {
      "language_server": {
        "name": "oxfmt",
      },
    },
    "language_servers": [
      "json-language-server",
      "oxfmt",
    ],
  },
}
```

### Markdown

- **When to configure**: Projects containing Markdown documentation where Oxc (`oxfmt`) is adopted as the formatter.
- **When to omit**: Projects that do not use Oxc for Markdown formatting.

```jsonc
"languages": {
  "Markdown": {
    "format_on_save": "on",
    "formatter": {
      "language_server": {
        "name": "oxfmt",
      },
    },
    "language_servers": [
      "oxfmt",
    ],
  },
}
```

### Python

- **When to configure**: Projects containing Python code where Ruff is used for formatting / linting and ty is used for type checking. `pyright` is included alongside `ty` (with `ty`'s `disableLanguageServices` enabled) because `pyright` provides richer general language server features (completion, navigation, and symbol intelligence).
- **When to omit**: Projects that do not contain Python code.

```jsonc
"languages": {
  "Python": {
    "format_on_save": "on",
    "formatter": {
      "language_server": {
        "name": "ruff",
      },
    },
    "language_servers": [
      "pyright",
      "ruff",
      "ty",
    ],
  },
}
```

### Rust

- **When to configure**: Projects containing Rust code where `rust-analyzer` is used.
- **When to omit**: Projects that do not contain Rust code.

```jsonc
"languages": {
  "Rust": {
    "format_on_save": "on",
    "formatter": "language_server",
    "language_servers": [
      "rust-analyzer",
    ],
  },
}
```

### Svelte

- **When to configure**: Projects using Svelte or SvelteKit where Oxc (`oxfmt` & `oxlint`) is adopted.
- **When to omit**: Projects that do not use Svelte.

When using Oxc with Oxlint, execute the lint-fix code action first, followed by `oxfmt`. The order of formatters must be strictly preserved as written:

```jsonc
"languages": {
  "Svelte": {
    "format_on_save": "on",
    "formatter": [
      {
        "code_action": "source.fixAll.oxc",
      },
      {
        "language_server": {
          "name": "oxfmt",
        },
      },
    ],
    "language_servers": [
      "oxfmt",
      "oxlint",
      "svelte-language-server",
    ],
  },
}
```

### Swift

- **When to configure**: Projects containing Swift code where `sourcekit-lsp` is used.
- **When to omit**: Projects that do not contain Swift code.

```jsonc
"languages": {
  "Swift": {
    "format_on_save": "on",
    "formatter": "language_server",
    "language_servers": [
      "sourcekit-lsp",
    ],
  },
}
```

### TOML

- **When to configure**: Projects using TOML configuration files (e.g., `pyproject.toml`, `Cargo.toml`, `bunfig.toml`, `.config/tombi.toml`) regardless of the project's primary language.
- **When to omit**: Projects that do not use or manage TOML configuration files.

```jsonc
"languages": {
  "TOML": {
    "format_on_save": "on",
    "formatter": {
      "language_server": {
        "name": "tombi",
      },
    },
    "language_servers": [
      "tombi",
    ],
  },
}
```

### TypeScript

- **When to configure**: Projects using TypeScript where Oxc (`oxfmt` & `oxlint`) is adopted.
- **When to omit**: Non-TypeScript projects, or projects not using Oxc.

When using Oxc with Oxlint, execute the lint-fix code action first, followed by `oxfmt`. The order of formatters must be strictly preserved as written:

```jsonc
"languages": {
  "TypeScript": {
    "format_on_save": "on",
    "formatter": [
      {
        "code_action": "source.fixAll.oxc",
      },
      {
        "language_server": {
          "name": "oxfmt",
        },
      },
    ],
    "language_servers": [
      "oxfmt",
      "oxlint",
      "typescript-ls",
    ],
  },
}
```

### YAML

- **When to configure**: Projects containing YAML files where Oxc (`oxfmt`) is adopted as the formatter.
- **When to omit**: Projects that do not use Oxc for YAML formatting.

```jsonc
"languages": {
  "YAML": {
    "format_on_save": "on",
    "formatter": {
      "language_server": {
        "name": "oxfmt",
      },
    },
    "language_servers": [
      "oxfmt",
      "yaml-language-server",
    ],
  },
}
```

## Configuration Example

A representative `.zed/settings.json` configuration combining LSP and language-scoped settings:

```jsonc
{
  "lsp": {
    "ty": {
      "settings": {
        "disableLanguageServices": true,
      },
    },
  },
  "languages": {
    "Python": {
      "format_on_save": "on",
      "formatter": {
        "language_server": {
          "name": "ruff",
        },
      },
      "language_servers": [
        "pyright",
        "ruff",
        "ty",
      ],
    },
    "TOML": {
      "format_on_save": "on",
      "formatter": {
        "language_server": {
          "name": "tombi",
        },
      },
      "language_servers": [
        "tombi",
      ],
    },
  },
}
```
