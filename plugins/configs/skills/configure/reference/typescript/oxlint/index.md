# Oxlint

This reference provides guidelines and configuration patterns for Oxlint using `.oxlintrc.jsonc` across JavaScript and TypeScript projects.

## When to Use

Apply this reference whenever:

- Introducing Oxlint to a JavaScript or TypeScript project.
- Reviewing, creating, or modifying `.oxlintrc.jsonc`.
- Configuring Oxlint options, plugins, categories, and rule overrides.

## Target File

- `.oxlintrc.jsonc` (located in the project root)

## Guidelines

- **JSON Schema**: Include the local schema declaration (`"$schema": "./node_modules/oxlint/configuration_schema.json"`) at the top of the file for editor autocompletion and schema validation.
- **Explicit extension**: Use `.oxlintrc.jsonc` with the `.jsonc` extension to support inline comments and trailing commas.
- **Alphabetical key ordering**: Order top-level keys alphabetically.
- **Type-aware configuration**: For TypeScript projects, enable `"typeAware": true` and `"typeCheck": true` under `"options"` to activate deep type-aware linting and TypeScript compiler diagnostics via `tsrs`.
- **Plugin declaration**: Explicitly declare only the plugins required by the project in the `"plugins"` array based on their enablement conditions.
- **Categories**: Configure only the `correctness` category enabled with `"deny"` (`"correctness": "deny"`), configuring other rules individually under `"rules"` rather than enabling broad categories.
- **Severity values**: Standardize severity values across categories, rules, and overrides to `"allow"`, `"warn"`, and `"deny"` for consistency with `oxlint --print-config`. In principle, apply `"deny"` for enabled rules and categories. Do not use ESLint's alternative `"off"` or `"error"` values.
- **Development dependencies**: Install `oxlint` (and `tsrs` when type-awareness is enabled) as development dependencies.

## 1. Configuration Structure

Every project using Oxlint should define a standard `.oxlintrc.jsonc` in the project root with top-level keys sorted in alphabetical order:

```jsonc
{
  "$schema": "./node_modules/oxlint/configuration_schema.json",
  "categories": {
    "correctness": "deny",
  },
  "options": {
    "denyWarnings": true,
    "typeAware": true,
    "typeCheck": true,
  },
  "overrides": [
    // File-pattern specific rule overrides
  ],
  "plugins": [
    // Include only plugins matching project requirements
  ],
  "rules": {
    // Individual rule overrides
  },
}
```

## 2. Configuration Settings

### Options

The `"options"` block configures execution-level engine settings and compiler diagnostics:

- **`denyWarnings`**: Set to `true` to treat all warnings as errors, causing Oxlint to exit with a non-zero status code when any warnings are present.
- **`typeAware`**: Set to `true` to enable type-aware lint rules that inspect TypeScript type information (e.g., `typescript/await-thenable`, `typescript/no-floating-promises`). Requires the `tsrs` package installed.
- **`typeCheck`**: Set to `true` alongside `typeAware` to report TypeScript compiler diagnostics directly through Oxlint using a shared type-checking program.

### Plugins

Oxlint bundles native implementations of popular lint plugins. Enable only the plugins required by the project's technology stack and conventions:

- **`eslint`**:
  - **Condition**: All JavaScript and TypeScript projects.
  - **Plugin**: `"eslint"`
  - **Reference**: [ESLint Reference](rules/eslint.md)
- **`typescript`**:
  - **Condition**: Projects using TypeScript.
  - **Plugin**: `"typescript"`
  - **Reference**: [TypeScript Reference](rules/typescript.md)
- **`unicorn`**:
  - **Condition**: Projects enforcing modern JavaScript/TypeScript idioms, standard API preferences, and code clean-up.
  - **Plugin**: `"unicorn"`
  - **Reference**: [Unicorn Reference](rules/unicorn.md)
- **`oxc`**:
  - **Condition**: Projects leveraging Oxc-specific compiler rules, algorithmic performance checks, and bug detection.
  - **Plugin**: `"oxc"`
  - **Reference**: [Oxc Reference](rules/oxc.md)
- **`import`**:
  - **Condition**: Projects requiring ES module import/export validation, circular dependency prevention, or module structure hygiene.
  - **Plugin**: `"import"`
  - **Reference**: [Import Reference](rules/import.md)
- **`jsdoc`**:
  - **Condition**: Projects authoring or maintaining JSDoc documentation comments for APIs, functions, or types.
  - **Plugin**: `"jsdoc"`
  - **Reference**: [JSDoc Reference](rules/jsdoc.md)
- **`node`**:
  - **Condition**: Node.js applications, CLI utilities, server packages, or libraries targeting Node.js runtime environments.
  - **Plugin**: `"node"`
  - **Reference**: [Node.js Reference](rules/node.md)
- **`promise`**:
  - **Condition**: Projects with asynchronous control flow, Promises, or `async`/`await` patterns requiring strict error handling and chaining rules.
  - **Plugin**: `"promise"`
  - **Reference**: [Promise Reference](rules/promise.md)
- **`vitest`**:
  - **Condition**: Projects using Vitest for unit or integration testing.
  - **Plugin**: `"vitest"`
  - **Reference**: [Vitest Reference](rules/vitest.md)

### Categories & Rules

- **Categories**: Oxlint enables only the `correctness` category by default. Maintain only `correctness` enabled set to `"deny"`, and selectively configure any additional rules individually under `"rules"` rather than enabling broad categories.
- **Rules**: Specific rule declarations inside `"rules"` override category defaults. Specify plugin rules using their `<plugin>/<rule-name>` namespace (e.g., `typescript/no-floating-promises`), while ESLint core rules are specified without a prefix (e.g., `arrow-body-style`, `curly`). In principle, set rule severities to `"deny"`, or an array with options (e.g., `["deny", { ... }]`). Use `"allow"` to selectively disable rules in overrides. Refer to the respective plugin references for individual rule specifications.
- **Severity values**: Standardize all severity values across categories, rules, and overrides to `"allow"`, `"warn"`, and `"deny"` for consistency with `oxlint --print-config`. In principle, apply `"deny"` for enabled rules and categories. Do not use ESLint's alternative `"off"` or `"error"` values.

### Overrides

- **`overrides`**: Apply specific rules, severity levels, or options to matched file glob patterns (e.g., exempting certain rules in configuration files, test files, or framework entrypoints). Refer to individual plugin references under `./rules/` for plugin-specific override patterns and examples.

## 3. Dependency Installation

Install Oxlint and the type-aware engine dependency from npm as development dependencies:

```bash
bun a -dE oxlint tsrs
```

## References

Detailed rule specifications and guidelines for each plugin are documented in their respective reference guides:

- [ESLint Reference](rules/eslint.md)
- [TypeScript Reference](rules/typescript.md)
- [Unicorn Reference](rules/unicorn.md)
- [Oxc Reference](rules/oxc.md)
- [Import Reference](rules/import.md)
- [JSDoc Reference](rules/jsdoc.md)
- [Node.js Reference](rules/node.md)
- [Promise Reference](rules/promise.md)
- [Vitest Reference](rules/vitest.md)
