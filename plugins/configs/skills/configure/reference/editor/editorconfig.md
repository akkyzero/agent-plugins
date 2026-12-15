# EditorConfig

This reference provides guidelines and patterns for configuring `.editorconfig` files across projects.

## When to Use

Apply this reference whenever:

- Introducing EditorConfig to a project.
- Reviewing, creating, or modifying `.editorconfig`.

## Target File

- `.editorconfig` (located in the project root)

## Guidelines

- **Include only what is needed**: Only include rules for file extensions, languages, and tools actively present in the project.
- **Strict ordering**:
  - Place `root = true` and the baseline `[*]` configuration at the top.
  - Follow with indent size rules ordered by ascending size (e.g., indent size 2 before indent size 4).
  - Place exclusions for generated files at the end of the file.
- **Group patterns by indent size**: Consolidate file extensions sharing the same indent size into a single brace-expanded pattern `[*.{...}]` sorted alphabetically.

> **Warning**: If there are items that must be specified but are not included in the configurations below, warn the developer accordingly.

## 1. Baseline Configuration

Every project must define `root = true` at the top and specify standard defaults under `[*]`:

```editorconfig
root = true

[*]
indent_style = space
end_of_line = lf
charset = utf-8
trim_trailing_whitespace = true
insert_final_newline = true
```

## 2. Indent Sizes

Group file patterns by their required indent size, and order the sections in ascending order of indent size. Within glob braces, list extensions in alphabetical order.

### Indent Size: 2

Common 2-space indented file types:

- `*.astro`
- `*.css`
- `*.gql`
- `*.graphql`
- `*.html`
- `*.json{,c}`
- `*.md`
- `*.svelte`
- `*.swift`
- `*.toml`
- `*.ts`
- `*.y{,a}ml`
- `.clang-format`
- `.clangd`
- `.swift-format`

Example section (include only the file types relevant to the project):

```editorconfig
[*.{json{,c},md,toml,ts,yml}]
indent_size = 2
```

When specific dotfiles are included:

```editorconfig
[{*.{json{,c},toml,ts,yml},.clang-format}]
indent_size = 2
```

### Indent Size: 4

Common 4-space indented file types:

- `*.c{,c}`
- `*.h`
- `*.m{,m}`
- `*.py{,i}`
- `*.rs`

Example section:

```editorconfig
[*.py{,i}]
indent_size = 4
```

## 3. Excluding Generated Files

Files tracked in Git that are automatically generated or managed by tools (such as lockfiles) must have editor formatting rules reset to `unset` to prevent unintentional changes.

Reset all formatting properties with `unset`:

```editorconfig
[*.lock]
indent_style = unset
indent_size = unset
end_of_line = unset
charset = unset
trim_trailing_whitespace = unset
insert_final_newline = unset
```

Common generated files to exclude:

- `*.lock` (e.g., `actions.lock`, `bun.lock`, `Cargo.lock`, `uv.lock`)
- `Package.resolved`

## Full Example

Example for a TypeScript project:

```editorconfig
root = true

[*]
indent_style = space
end_of_line = lf
charset = utf-8
trim_trailing_whitespace = true
insert_final_newline = true

[*.{json{,c},md,toml,ts,yml}]
indent_size = 2

[*.lock]
indent_style = unset
indent_size = unset
end_of_line = unset
charset = unset
trim_trailing_whitespace = unset
insert_final_newline = unset
```
