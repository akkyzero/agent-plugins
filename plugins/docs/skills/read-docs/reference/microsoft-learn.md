# Microsoft Learn

Microsoft Learn is an MCP server that provides access to official Microsoft documentation, architectural guides, tutorials, configuration references, API signatures, and verified code samples across Azure, .NET, Windows, Microsoft 365, Power Platform, and related Microsoft technologies.

## Available Tools

- `microsoft_docs_search`: Searches official documentation for concepts, architecture overviews, tutorials, configuration options, limits, and API methods.
- `microsoft_docs_fetch`: Fetches the full content of a documentation page using a URL retrieved from `microsoft_docs_search`.
- `microsoft_code_sample_search`: Searches official, verified code samples and snippets by task description and programming language.

## When to Use Which Tool

- **`microsoft_docs_search`**:
  - Finding conceptual overviews, architecture guides, and tutorials.
  - Reviewing configuration settings, limits, quotas, and security best practices.
  - Verifying the existence of classes, interfaces, methods, or package names (e.g., NuGet, PyPI).
- **`microsoft_docs_fetch`**:
  - Retrieving full step-by-step tutorial instructions when search excerpts are truncated.
  - Examining complete configuration tables and exhaustive setting options.
  - Inspecting detailed API reference pages with complex parameter lists and method overloads.
- **`microsoft_code_sample_search`**:
  - Finding working, end-to-end code patterns before writing code.
  - Comparing local code against official samples during debugging.
  - Checking client SDK initialization and authentication patterns (e.g., Azure Identity / `DefaultAzureCredential`).

## Workflows

### 1. Conceptual and Architectural Research

Follow these steps to research concepts, services, or configuration options:

1. **Formulate a Specific Query**
   - Provide concrete keywords including product name, service, platform, and task intent (e.g., `quickstart`, `best practices`, `limits`).
   - Good query patterns:
     - Specific feature: `"Azure Functions Python v2 programming model"`
     - Best practices: `"Cosmos DB partition key design best practices"`
     - Scaling & limits: `"Container Apps scaling rules KEDA"`, `"Azure OpenAI rate limits"`
2. **Search the Documentation**
   - Call `microsoft_docs_search` with the formulated query.
   - Review snippet excerpts to locate the relevant article and URL.
3. **Fetch Full Page When Necessary**
   - Call `microsoft_docs_fetch` with the article URL if search snippets are insufficient to cover full steps, complete configuration matrices, or deep-dive details.

### 2. Code Generation and API Verification

Before generating or refactoring code touching Microsoft SDKs or libraries, follow this validation workflow to avoid hallucinations:

1. **Confirm Method or Package Exists**
   - Call `microsoft_docs_search` with namespace and member names (e.g., `"BlobClient UploadAsync Azure.Storage.Blobs"`, `"DefaultAzureCredential class Azure.Identity"`).
2. **Fetch Full Details for Overloads and Signatures**
   - If multiple overloads exist or parameter details are ambiguous, call `microsoft_docs_fetch` on the API reference URL.
3. **Find Working Code Samples**
   - Call `microsoft_code_sample_search` with:
     - `query`: The task description (e.g., `"upload blob managed identity"`, `"send message service bus"`).
     - `language`: Target programming language (e.g., `csharp`, `python`, `javascript`, `typescript`).
4. **Synthesize Verified Code**
   - Align code with the verified SDK version patterns and official conventions (e.g., Azure SDK modern track packages).

### 3. Error Troubleshooting

When debugging SDK errors or runtime exceptions:

- **Method not found**:
  - Search query: `"[ClassName] methods [Namespace]"`
- **Type not found**:
  - Search query: `"[TypeName] NuGet package namespace"`
- **Wrong signature or overload mismatch**:
  - Search query: `"[ClassName] [MethodName] overloads"` and fetch the full page with `microsoft_docs_fetch`.
- **Deprecated warnings**:
  - Search query: `"[OldType] migration v12"` to locate migration guides.
- **Authentication or permission failures**:
  - Search query: `"DefaultAzureCredential troubleshooting"` or `"[ServiceName] RBAC permissions"`

## Guidelines

- **Search with specificity**: Avoid broad one- or two-word queries (e.g., avoid `"Azure Functions"`, use `"Azure Functions Python v2 programming model"`).
- **Include version and context**: Specify runtime or package versions (`.NET 8`, `EF Core 8`, `Azure SDK v12`) and operating systems when applicable.
- **Verify before writing**: Double-check SDK method names, package identifiers, and initialization patterns against official documentation to eliminate hallucinated APIs.
