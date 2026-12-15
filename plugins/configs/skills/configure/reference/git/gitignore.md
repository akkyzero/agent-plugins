# gitignore

This reference provides guidelines and patterns for configuring `.gitignore` files.

## When to Use

Apply this reference whenever:

- Introducing Git to a project.
- Reviewing, creating, or modifying `.gitignore`.

## Target File

- `.gitignore` (located in the project root)

## Guidelines

- **Include only what is needed**: Add patterns only for the languages, frameworks, and tools actively used in the project.
- **Maintain strict ordering**: Organize `.gitignore` according to the category order below. Within each subsection or block, always list directories first in alphabetical order, followed by files in alphabetical order.

> **Warning**: If there are items that must be specified but are not included in the patterns below, warn the developer accordingly.

## 1. General Patterns

Include these common patterns when applicable to the project:

- **`.cache/`**: When tools generating local cache are used (e.g., Clangd).
- **`dist/`**: When build output directories are required (e.g., TypeScript projects).
- **`.env`**: When environment variables are managed locally.

Example:

```gitignore
# General
dist/
.env
```

## 2. Languages and Frameworks

Group patterns by programming language. Within each language, list runtimes and compilers first, followed by frameworks.

### Python

```gitignore
# Python
*.egg-info/
.venv/
__pycache__/
```

### Rust

```gitignore
# Rust
target/
```

### Swift

Include only when developing a Swift package:

```gitignore
# Swift
.build/
.swiftpm/xcode/package.xcworkspace/contents.xcworkspacedata
```

### TypeScript

#### Runtime

- **Node.js**:
  ```gitignore
  # Node.js
  node_modules/
  ```

#### Frameworks

- **SvelteKit**:
  ```gitignore
  # SvelteKit
  .svelte-kit/
  ```
- **WXT**:
  ```gitignore
  # WXT
  .wxt/
  ```

## 3. Development Tools

Add pattern blocks only when the respective development tool is present in the project:

### Lefthook

Ignore local hook configuration and directory:

```gitignore
# Lefthook
.lefthook-local/
.config/lefthook-local.yml
```

## 4. Editors

Ignore patterns by editor.

### Visual Studio Code

```gitignore
# Visual Studio Code
.vscode/*
!.vscode/*.code-snippets
!.vscode/extensions.json
!.vscode/launch.json
!.vscode/settings.json
!.vscode/tasks.json
```

### Xcode

```gitignore
# Xcode
xcuserdata/
```

## Full Example

Example for a TypeScript project:

```gitignore
# General
dist/
.env

# Node.js
node_modules/

# Lefthook
.lefthook-local/
.config/lefthook-local.yml

# Visual Studio Code
.vscode/*
!.vscode/*.code-snippets
!.vscode/extensions.json
!.vscode/launch.json
!.vscode/settings.json
!.vscode/tasks.json
```
