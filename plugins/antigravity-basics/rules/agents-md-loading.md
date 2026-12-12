---
trigger: always_on
description: Enforce discovery and hierarchical precedence of nested AGENTS.md files.
---

# Hierarchical AGENTS.md Guidelines

When operating within or inspecting any subdirectory, package, or module:

- **Read on Discovery**: When working with files in a specific subdirectory, if an `AGENTS.md` is present when first inspecting the directory structure (traversing from the target directory up to the workspace root), read and follow it.
- **Hierarchical Precedence**: Guidelines in nested `AGENTS.md` files complement root guidelines. For subtree-specific patterns, conventions, or constraints, the nearest nested `AGENTS.md` takes precedence within its directory.
- **Compliance & Boundaries**: Strictly respect local architectural boundaries, naming conventions, and validation workflows defined in nested `AGENTS.md` files without violating workspace safety rules.
- **Keep AGENTS.md Updated**: Whenever changes to the codebase require updates to the contents of an `AGENTS.md` file (such as project structure, conventions, commands, or boundaries), always update the relevant `AGENTS.md` file accordingly.
