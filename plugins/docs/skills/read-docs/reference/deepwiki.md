# DeepWiki

DeepWiki is an MCP server that provides structured documentation, architectural overviews, topic structures, and AI-powered question answering for open-source GitHub repositories.

## Available Tools

- `read_wiki_structure`: Retrieves a structured list of documentation topics and table of contents for a specified GitHub repository.
- `read_wiki_contents`: Retrieves and displays full documentation contents for a specified GitHub repository.
- `ask_question`: Submits arbitrary questions about a GitHub repository's codebase and architecture to receive AI-powered answers grounded in its documentation context.

## How to Explore and Fetch Documentation

Follow these sequential steps to explore repository architecture, inspect documentation, and query codebases using DeepWiki:

1. **Identify the Target Repository**
   - Determine the GitHub repository identifier in `owner/repo` format (e.g., `facebook/react`, `tiangolo/fastapi`, `astral-sh/uv`).

2. **Inspect the Wiki Structure**
   - Call `read_wiki_structure` with:
     - `repoName`: The GitHub repository identifier in `owner/repo` format.
   - Use the returned topic list to understand the project's documentation hierarchy and identify relevant architectural components.

3. **Read Specific Documentation Contents**
   - Call `read_wiki_contents` with:
     - `repoName`: The GitHub repository identifier in `owner/repo` format.
   - Review detailed explanations, architectural patterns, design rationales, and internal module relationships.

4. **Ask Targeted Questions About the Codebase**
   - Call `ask_question` with:
     - `repoName`: The GitHub repository identifier in `owner/repo` format (or a list of repositories when comparing cross-project architectures).
     - `question`: A clear, context-specific question regarding implementation mechanisms, design patterns, or API usage.
   - Synthesize the AI-generated response grounded in the repository's verified DeepWiki context.

## Guidelines

- **Use canonical `owner/repo` format**: Always supply the repository name in standard `owner/repo` format (e.g., `vercel/next.js`, never just `next.js` or a full web URL).
- **Inspect structure before querying**: For large or unfamiliar codebases, start with `read_wiki_structure` to discover available topics before reading full contents or asking questions.
- **Formulate focused questions**: When calling `ask_question`, provide explicit technical context and ask focused questions (e.g., "How does request middleware routing work in this codebase?" instead of generic queries).
- **Ground responses in repository architecture**: Leverage DeepWiki to explain high-level system architecture, design decisions, and component relationships that extend beyond simple API signatures.
