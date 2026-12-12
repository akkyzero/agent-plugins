# Fallow

This reference provides guidelines and configuration patterns for Fallow using `.fallow.toml` across JavaScript and TypeScript projects.

## When to Use

Apply this reference whenever:

- Introducing Fallow to a JavaScript or TypeScript project.
- Reviewing, creating, or modifying `.fallow.toml`.
- Configuring Fallow type-aware analysis and rule settings.

## Target File

- `.fallow.toml` (located in the project root)

## Guidelines

- **JSON Schema**: Include the local schema declaration (`#:schema ./node_modules/fallow/schema.json`) at the very beginning of `.fallow.toml` for editor autocompletion and schema validation.
- **File format and naming**: Use `.fallow.toml` (TOML format with dotfile naming).
- **Strict ordering**: Order top-level keys and tables consistently (`typeAware.enabled` followed by `[rules]`).
- **Type-aware analysis**: Enable `typeAware.enabled = true` for TypeScript projects to activate semantic, type-aware analysis, and execute Fallow with `FALLOW_TYPE_AWARE_BACKEND=tsrs` to use the experimental `tsrs` backend.
- **Rule configuration**: Set `unused-dev-dependencies = "off"` under `[rules]` to prevent false positives on development dependencies used implicitly in configuration files, build scripts, or CLI tooling.
- **Development dependencies**: Install `fallow` (and `tsrs` when type-aware analysis with the `tsrs` backend is enabled) as development dependencies.

## 1. Configuration Structure

Every project using Fallow should define a standard `.fallow.toml` in the project root:

```toml
#:schema ./node_modules/fallow/schema.json

typeAware.enabled = true

[rules]
unused-dev-dependencies = "off"
```

## 2. Configuration Settings

### Type-Aware Analysis

- **`typeAware.enabled`**: Set to `true` to enable type-aware semantic analysis for TypeScript projects.

### Rules (`[rules]`)

- **`unused-dev-dependencies`**: Set to `"off"` to disable reporting of unused `devDependencies`, as development tools, type packages, and build plugins are frequently referenced outside direct source imports.

## 3. Dependency Installation and Execution

Install Fallow and the `tsrs` backend from npm as development dependencies:

```bash
bun a -dE fallow tsrs
```

When running Fallow with type-aware analysis enabled, set `FALLOW_TYPE_AWARE_BACKEND=tsrs` and invoke it via `bun run -b` to use the experimental `tsrs` backend:

```bash
FALLOW_TYPE_AWARE_BACKEND=tsrs bun run -b fallow dead-code
```

## References

- [TypeScript Tasks](../tasks/typescript.md)
