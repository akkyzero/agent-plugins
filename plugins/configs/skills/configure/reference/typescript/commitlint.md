# commitlint

This reference provides guidelines and configuration patterns for commitlint using `.commitlintrc.json` across JavaScript and TypeScript projects.

## When to Use

Apply this reference whenever:

- Introducing commitlint to a JavaScript or TypeScript project.
- Reviewing, creating, or modifying `.commitlintrc.json`.
- Configuring commitlint with `@commitlint/config-conventional`.

## Target File

- `.commitlintrc.json` (located in the project root)

## Guidelines

- **Official naming**: Always write the tool name as `commitlint` (lowercase), not `Commitlint`.
- **JSON Schema**: Include the local schema declaration (`"$schema": "./node_modules/@commitlint/config-validator/lib/commitlint.schema.json"`) at the top of `.commitlintrc.json` for editor autocompletion and schema validation.
- **File format and naming**: Use `.commitlintrc.json` (standard JSON format with dotfile naming).
- **Strict ordering**: Order top-level keys consistently (`"$schema"` followed by `"extends"`).
- **Conventional Commits**: Extend `@commitlint/config-conventional` to enforce Conventional Commits rules.
- **Development dependencies**: Install `@commitlint/cli`, `@commitlint/config-conventional`, and `@commitlint/config-validator` as development dependencies.
- **Separate task definitions**: Do not hardcode project-specific task lists in this reference. Configure the `commit-msg` Git hook command in `.config/lefthook.yml` according to [TypeScript Tasks](../tasks/typescript.md).

## 1. Configuration Structure

Every project using commitlint should define a standard `.commitlintrc.json` in the project root:

```json
{
  "$schema": "./node_modules/@commitlint/config-validator/lib/commitlint.schema.json",
  "extends": ["@commitlint/config-conventional"]
}
```

## 2. Configuration Settings

- **`$schema`**: References `./node_modules/@commitlint/config-validator/lib/commitlint.schema.json` provided by `@commitlint/config-validator` for local schema validation and editor autocompletion.
- **`extends`**: Specifies `["@commitlint/config-conventional"]` to apply the standard Conventional Commits ruleset.

## 3. Dependency Installation

Install `@commitlint/cli`, `@commitlint/config-conventional`, and `@commitlint/config-validator` from npm as development dependencies:

```bash
bun a -dE @commitlint/cli @commitlint/config-conventional @commitlint/config-validator
```

## References

- [Lefthook](../git/lefthook.md)
- [TypeScript Tasks](../tasks/typescript.md)
