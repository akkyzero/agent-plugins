---
name: write-markdown
description: Guidelines and best practices for writing clean, consistent, and standardized Markdown files. Use whenever creating, modifying, or formatting Markdown documentation and files.
---

# Markdown Writing Skill

This skill provides comprehensive guidelines and conventions for authoring clean, consistent, maintainable, and portable Markdown documents.

## When to Use This Skill

Apply this skill whenever:

- Creating new Markdown files (`.md`).
- Editing, refactoring, or reviewing existing Markdown documentation.
- Writing agent-facing instructions, specifications, or skills (e.g., `AGENTS.md`, `SKILL.md`).
- Formatting project documentation, user guides, or notes.

## Guidelines

### Basics

- **CommonMark Standard**: Adhere strictly to the CommonMark specification as the foundational standard. Avoid relying on non-standard parser extensions or platform-specific flavor quirks unless explicitly required.
- **One Paragraph per Line**: Write each paragraph on a single continuous line. Do not apply arbitrary hard line wraps (e.g., wrapping at 80 or 100 characters). Let rendering engines and text editors handle line wrapping visually. This minimizes noise in diffs and prevents awkward sentence fragments across git commits.
- **Emphasis with Asterisks**: Always use asterisks (`*`) for emphasis instead of underscores (`_`):
  - Italics: `*italic text*` (avoid `_italic text_`)
  - Bold: `**bold text**` (avoid `__bold text__`)
  - Bold italics: `***bold italic text***` (avoid `___bold italic text___`)
  - **Reason**: Underscores frequently conflict with variable names and snake_case identifiers (e.g., `user_id_index`), leading to unintended formatting or escaping issues.

### Headings

- **ATX Headings Only**: Always use ATX headings (`# Heading`, `## Heading`, `### Heading`). Never use Setext-style headings (underlining text with `=` or `-`).
- **Single H1 as Document Title**: Use exactly one H1 heading (`# Title`) at the top of the document (directly after frontmatter if present) to serve as the document title. Subsequent subsections must start from H2 (`## Section`).
- **Blank Lines Surrounding Headings**: Always include an empty line immediately before and after every heading to ensure consistent parsing across all CommonMark implementations.
- **Space After Hash**: Always put a single space between the hash markers and the heading text (e.g., `## Heading`, not `##Heading`).

### Lists

- **Unordered Lists**: Always use a hyphen followed by a space (`- `) for unordered list items. Never use asterisks (`* `) or plus signs (`+ `). This keeps list syntax visually distinct from emphasis asterisks.
- **Ordered Lists Numbering**:
  - **General Documents (Lazy Numbering)**: In general documentation and user-facing content, use lazy numbering where every item starts with `1.` (e.g., `1. First item`, `1. Second item`, `1. Third item`). This prevents cascading line edits when items are inserted, deleted, or reordered.
  - **Agent-Facing Documents (Explicit Sequential Numbering)**: In documents intended for agents (e.g., `AGENTS.md`, Agent Skills), always use explicit sequential numbering (`1.`, `2.`, `3.`). Explicit numbers provide deterministic ordering and allow models to reference specific step numbers reliably.
- **Indentation**: Indent nested lists and continuation blocks by exactly 2 spaces per indentation level (`  - ` or `  1. `). Never use 4 spaces or tabs for indentation.

### Code Blocks

- **Fenced Code Blocks**: Always use fenced code blocks with backtick fences (`` ``` ``). Never use 4-space indented code blocks. Indented code blocks are brittle, hard to distinguish from indented text or lists, and cannot specify syntax highlighting.
- **Explicit Language Identifiers**: Always explicitly declare the language identifier on the opening fence (e.g., `typescript`, `json`, `markdown`, `bash`). For plain text or unformatted output, use `text`. Never leave the code block language empty.
- **Indentation Inside Lists**: When embedding a code block inside a list item, indent the entire code block (both fences and code contents) by 2 spaces to align with the list item's content.

### Tables

- **Avoid Tables Where Possible**: Avoid Markdown tables whenever possible. Raw Markdown tables are hard to read and edit, generate noisy diffs, and often render poorly on mobile or narrow viewport widths.
- **Prefer Structured Lists**: Substitute tables with structured bullet lists, key-value lists, or definition lists. Only use a table when a two-dimensional grid or matrix comparison is strictly required and cannot be represented clearly as a list.

### Blockquotes

- **Standard Syntax**: Use `> ` (greater-than sign followed by a space) at the beginning of each line for blockquotes.
- **Callouts and Alerts**: Do not use GitHub-specific alert markers like `> [!NOTE]`, `> [!TIP]`, `> [!IMPORTANT]`, `> [!WARNING]`, or `> [!CAUTION]`. Instead, use portable CommonMark blockquotes with bold labels:
  - `> **Note**: Supplementary information or context.`
  - `> **Tip**: Helpful recommendations or best practices.`
  - `> **Important**: Essential information required for success.`
  - `> **Warning**: Critical cautions to avoid errors or data loss.`
  - `> **Caution**: Actions with severe, irreversible consequences.`

### Miscellaneous Conventions

- **No Thematic Breaks**: In principle, do not use thematic breaks or horizontal rules (`---`, `***`, `___`). Organize content hierarchy through clear headings and blank lines rather than decorative horizontal lines. (YAML frontmatter delimiters `---` are exempt as they are metadata delimiters, not thematic breaks).
- **Label Colon Placement**: When bolding a label or key followed by a colon, place the colon outside the bold delimiters:
  - Correct: `**Name**: Description`
  - Incorrect: `**Name:** Description`
- **No Trailing Spaces**: Do not use trailing spaces for line breaks. Create a new paragraph or a list item instead.

## Formatting Examples

### Emphasis

- **Correct**:
  ```markdown
  Use *italic text* and **bold text** with asterisks.
  ```
- **Incorrect**:
  ```markdown
  Use _italic text_ and __bold text__ with underscores.
  ```

### Headings

- **Correct**:
  ```markdown
  # Document Title

  Introductory paragraph.

  ## Section Title

  Section body paragraph.
  ```
- **Incorrect**:
  ```markdown
  Document Title
  ==============
  ##Section Title
  Section body paragraph.
  ```

### Lists

- **Unordered List (Correct)**:
  ```markdown
  - First item
  - Second item
    - Nested sub-item
  ```
- **Unordered List (Incorrect)**:
  ```markdown
  * First item
  * Second item
      * Nested sub-item with 4 spaces
  ```
- **Ordered List in General Documents (Lazy Numbering)**:
  ```markdown
  1. Initialize the repository
  1. Install dependencies
  1. Start development server
  ```
- **Ordered List in Agent Documents (Sequential Numbering)**:
  ```markdown
  1. Inspect the existing code structure.
  2. Implement the requested changes.
  3. Run automated tests to verify functionality.
  ```

### Code in Lists

- **Correct**:
  ```markdown
  - Run the build command:
    ```bash
    npm run build
    ```
  - Verify the build output directory.
  ```
- **Incorrect**:
  ```markdown
  - Run the build command:
  ```bash
  npm run build
  ```
  - Verify the build output directory.
  ```

### Table Substitution

- **Preferred (Structured List)**:
  ```markdown
  - **name**: Plugin identifier string (required)
  - **version**: Semantic version string (required)
  - **description**: Brief overview of the plugin (optional)
  ```
- **Avoid (Markdown Table)**:
  ```markdown
  | Field | Type | Description |
  | --- | --- | --- |
  | name | string | Plugin identifier string (required) |
  | version | string | Semantic version string (required) |
  | description | string | Brief overview of the plugin (optional) |
  ```

### Callouts

- **Correct**:
  ```markdown
  > **Note**: This feature requires Node.js v18 or higher.
  > **Warning**: Modifying this setting will reset active sessions.
  ```
- **Incorrect**:
  ```markdown
  > [!NOTE]
  > This feature requires Node.js v18 or higher.

  > [!WARNING]
  > Modifying this setting will reset active sessions.
  ```

### Label Colon Placement

- **Correct**:
  ```markdown
  - **Type**: Utility
  - **Status**: Stable
  ```
- **Incorrect**:
  ```markdown
  - **Type:** Utility
  - **Status:** Stable
  ```
