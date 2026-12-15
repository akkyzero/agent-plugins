# swift-format

This reference provides guidelines and configuration patterns for `swift-format` using `.swift-format` across Swift projects.

## When to Use

Apply this reference whenever:

- Introducing `swift-format` to a Swift project (including Swift packages, iOS, macOS, and Apple platform projects).
- Reviewing, creating, or modifying `.swift-format`.
- Configuring `swift-format` formatting options, import ordering, and lint rules.

## Target File

- `.swift-format` (located in the project root)

## Guidelines

- **Standard JSON**: Write `.swift-format` as standard JSON without comments or trailing commas, as `swift-format` parses the configuration using strict JSON decoding.
- **Minimal overrides**: Include `"version": 1` and specify only the options and rules that differ from `swift-format` defaults.
- **Strict safety and documentation**: Enable rules that prevent unsafe force unwrapping or force `try`, enforce early exits, and require documentation comments on public declarations.
- **Toolchain integration**: `swift-format` is bundled with the Swift toolchain rather than an external package registry, so no separate package installation is required and tasks invoke `swift format` / `swift format lint` directly.

## Configuration Structure

Every project using `swift-format` should define a standard `.swift-format` in the project root:

```json
{
  "version": 1,
  "respectsExistingLineBreaks": false,
  "lineBreakBeforeEachArgument": true,
  "lineBreakBeforeEachGenericRequirement": true,
  "lineBreakAroundMultilineExpressionChainComponents": true,
  "multilineTrailingCommaBehavior": "alwaysUsed",
  "reflowMultilineStringLiterals": "always",
  "orderedImports": {
    "includeConditionalImports": true,
    "shouldGroupImports": true
  },
  "rules": {
    "AllPublicDeclarationsHaveDocumentation": true,
    "AlwaysUseLiteralForEmptyCollectionInit": true,
    "BeginDocumentationCommentWithOneLineSummary": true,
    "NeverForceUnwrap": true,
    "NeverUseForceTry": true,
    "NeverUseImplicitlyUnwrappedOptionals": true,
    "NoEmptyLinesOpeningClosingBraces": true,
    "NoLeadingUnderscores": true,
    "OmitExplicitReturns": true,
    "UseEarlyExits": true,
    "UseWhereClausesInForLoops": true,
    "ValidateDocumentationComments": true
  }
}
```

## References

- [Tasks](../tasks/index.md)
- [Swift Tasks](../tasks/swift.md)
