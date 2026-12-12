# MDN Web Docs

The MDN Web Docs MCP server provides official and authoritative documentation for core web standards, technologies, and browser extensions, including JavaScript language features, CSS properties, HTML elements, Web APIs, and WebExtensions APIs.

## Available Tools

- `search`: Searches MDN documentation using keywords, returning page summaries, document paths, and compatibility keys (`compat-key`).
- `get-doc`: Retrieves complete MDN documentation as formatted Markdown for a given document path.
- `get-compat`: Retrieves detailed Browser Compatibility Data (BCD) as JSON across major desktop and mobile browsers for a given compatibility key.

## Tool Details and Usage Rules

### 1. `search`

- **Purpose**: Performs a keyword search across MDN Web Docs.
- **Output**: Returns summaries of relevant documents, each with a `path` (usable with `get-doc`) and optional `compat-key(s)` (usable with `get-compat`).
- **Query Guidelines**:
  - Re-phrase queries into specific web-technology keywords (e.g., `'fetch'`, `'flexbox'`, `'Array.prototype.toReversed'`).
  - When querying for browser support or compatibility, search strictly for the feature name (e.g., `'popover'`) rather than appending terms like `'browser compatibility'`.

### 2. `get-doc`

- **Purpose**: Retrieves the full, formatted Markdown content of an MDN document.
- **When to Use**: Call after running `search` when complete specifications, syntax details, parameter definitions, code examples, or in-depth conceptual explanations are needed.
- **Parameters**: Accepts the `path` string obtained from `search` results.

### 3. `get-compat`

- **Purpose**: Retrieves official Browser Compatibility Data (BCD) for a web platform feature.
- **Output**: Returns JSON containing a version support matrix across all major browsers (Chrome, Firefox, Safari, Edge, and mobile counterparts).
- **Requirement**: Use only after obtaining an exact `compat-key` from `search` or `get-doc` results. Never guess or fabricate BCD keys.

## Workflows

### Documentation and API Lookup Workflow

Follow these sequential steps when researching web standards, browser APIs, or extension development:

1. **Formulate Technology Keywords**
   - Extract the specific API, property, element, or extension API name from the user's inquiry (e.g., `ResizeObserver`, `subgrid`, `<dialog>`, `browser.tabs`, `browser.runtime`).
2. **Search MDN**
   - Call `search` with the formulated keyword query.
   - Review returned result summaries and note the relevant document `path`.
3. **Fetch Complete Documentation**
   - Call `get-doc` with the document `path`.
   - Inspect API signatures, parameters, usage guidelines, and official code examples.
4. **Synthesize Response**
   - Provide answers grounded in the official MDN documentation, citing authoritative MDN links where helpful.

### Browser Compatibility Verification Workflow

Follow these sequential steps when verifying cross-browser support:

1. **Search for the Feature**
   - Call `search` with the feature name itself (do not include "browser compatibility" in the query string).
2. **Obtain Compatibility Key**
   - Extract the `compat-key` from the `search` result or the `get-doc` document metadata.
3. **Fetch Compatibility Matrix**
   - Call `get-compat` with the exact `compat-key`.
4. **Summarize Browser Support**
   - Report browser version support, noting any baseline availability, flags, or mobile differences.

## Guidelines

- **Search by feature name**: Keep search queries focused on the specific standard or feature name.
- **Never guess compatibility keys**: Only supply `compat-key` values directly extracted from `search` or `get-doc`.
- **Provide authoritative links**: When answering web technology questions, include links to the authoritative MDN sources.
- **Prefer MDN over general memory**: Always fetch MDN docs for bleeding-edge web features, newly standardized ECMAScript proposals, or subtle CSS layout interactions.
