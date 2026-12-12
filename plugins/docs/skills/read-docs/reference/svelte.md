# Svelte

The Svelte MCP server provides official documentation access, automated code validation, and playground generation for Svelte and SvelteKit applications.

## Available Tools

- `list-sections`: Discovers available documentation sections, returning titles, use cases, and topic paths.
- `get-documentation`: Retrieves complete documentation content for specified sections.
- `svelte-autofixer`: Analyzes Svelte code for syntax errors, deprecated patterns, and runtime issues.
- `playground-link`: Generates a shareable Svelte Playground URL for standalone code snippets.

## Tool Details and Usage Rules

### 1. `list-sections`

- **Purpose**: Discovers all available Svelte and SvelteKit documentation topics and sections.
- **When to Use**: Always call this tool first at the start of any Svelte or SvelteKit task before attempting to answer or fetch documentation.
- **Output**: Returns a structured list containing section titles, `use_cases`, and section paths.

### 2. `get-documentation`

- **Purpose**: Fetches the full documentation content for one or more specific sections.
- **When to Use**: Call immediately after `list-sections`. Analyze the returned documentation sections (especially their `use_cases` field) and fetch all sections relevant to the user's inquiry.
- **Parameters**: Accepts single or multiple section paths.

### 3. `svelte-autofixer`

- **Purpose**: Analyzes Svelte code and detects issues, anti-patterns, Runes migration discrepancies, or syntax errors.
- **When to Use**: You must run this tool whenever authoring or modifying Svelte code before delivering it to the user.
- **Requirement**: Keep running this tool iteratively, fixing flagged issues until no errors, warnings, or suggestions remain.

### 4. `playground-link`

- **Purpose**: Generates an interactive Svelte Playground link containing the provided component code.
- **When to Use**:
  - After completing code implementation, ask the user if they would like a playground link.
  - Only invoke this tool after receiving explicit user confirmation.
- **Constraint**: Never call this tool if code was written directly to files within the user's project workspace.

## Workflows

### Documentation Retrieval Workflow

Follow these sequential steps when researching Svelte or SvelteKit features:

1. **Discover Relevant Sections**
   - Call `list-sections` to retrieve the current table of contents and use-case mappings.
2. **Select and Fetch Relevant Documentation**
   - Review the `use_cases` properties in the returned section list.
   - Call `get-documentation` with all relevant section paths in a single call or batch.
3. **Incorporate into Response**
   - Apply official Svelte 5 / SvelteKit paradigms, referencing the retrieved guidelines.

### Code Authoring Workflow

Follow these sequential steps when writing Svelte components:

1. **Draft Component Code**
   - Write the Svelte code following modern conventions (e.g., Svelte 5 Runes `$state`, `$derived`, `$props`).
2. **Run Autofixer Verification**
   - Pass the code to `svelte-autofixer`.
   - Inspect any reported diagnostics, suggestions, or deprecations.
   - Refactor the code and repeat `svelte-autofixer` until clean.
3. **Offer Interactive Playground**
   - If the code is provided as a standalone example in chat, ask if the user wants an interactive playground link.
   - If confirmed, call `playground-link` and share the generated URL.

## Guidelines

- **Always inspect `list-sections` first**: Do not guess section paths; discover them using `list-sections` at the start of any Svelte inquiry.
- **Fetch all pertinent sections**: Analyze `use_cases` thoroughly and retrieve all sections needed to provide a complete answer.
- **Zero-issue rule for Svelte code**: Never provide Svelte code without validating it via `svelte-autofixer` until all warnings and errors are resolved.
- **Respect playground constraints**: Only generate playground links upon user request, and never for workspace-committed project files.
