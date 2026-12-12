# gitattributes

This reference provides guidelines and patterns for configuring `.gitattributes` files across projects.

## When to Use

Apply this reference whenever:

- Introducing Git to a project.
- Reviewing, creating, or modifying `.gitattributes`.

## Purpose

Enforce consistent line endings (`LF`) across all platforms (Windows, macOS, Linux) to prevent cross-platform newline conflicts and spurious diffs.

## Target File

- `.gitattributes` (located in the project root)

## Configuration

All projects must include the following baseline setting in `.gitattributes`:

```gitattributes
* text=auto eol=lf
```

This ensures that Git automatically handles text files and normalizes their line endings to `LF`.

> **Warning**: If any files in the project require CRLF line endings (e.g., Windows batch scripts such as `*.bat` or `*.cmd`), warn the developer accordingly.
