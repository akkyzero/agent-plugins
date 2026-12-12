# Renovate

This reference provides guidelines and configuration patterns for Renovate using `.renovaterc.jsonc` to automate dependency updates.

## When to Use

Apply this reference whenever:

- Introducing Renovate to a project or repository.
- Reviewing, creating, or modifying `.renovaterc.jsonc`.
- Configuring dependency cooldown (`minimumReleaseAge`), automerge behavior, and vulnerability alerts.

## Target File

- `.renovaterc.jsonc` (located in the project root)

## Guidelines

- **JSON Schema**: Include the official schema declaration (`"$schema": "https://docs.renovatebot.com/renovate-schema.json"`) at the top of `.renovaterc.jsonc` for editor autocompletion and schema validation.
- **File format and naming**: Use `.renovaterc.jsonc` (dotfile naming with the explicit `.jsonc` extension to support comments and trailing commas).
- **Strict ordering**: Order top-level keys consistently (`"$schema"`, `"extends"`, `"packageRules"`). Inside `"extends"`, place `"config:best-practices"` first, followed by colon-prefixed presets in alphabetical order, and ecosystem-specific `security:*` presets in alphabetical order when applicable.
- **Dependency cooldown**: Enforce a 3-day minimum release age across ecosystems to mitigate supply chain risks:
  - `config:best-practices` already includes `security:minimumReleaseAgeNpm`, so do **not** specify `security:minimumReleaseAgeNpm` redundantly.
  - Add `security:minimumReleaseAgeCrate` for Rust projects and `security:minimumReleaseAgePypi` for Python projects when applicable.
  - Configure `"minimumReleaseAge": "3 days"` for `github-actions` via `packageRules` when the repository uses GitHub Actions.
- **CI integration with `:automergeBranch`**: Because `:automergeBranch` pushes commits to `renovate/**` branches before merging without opening pull requests, configure `.github/workflows/ci.yml` to trigger on `renovate/**` pushes as described in [CI Workflow](github-actions/workflows/ci.md).

## 1. Configuration Structure

Define `.renovaterc.jsonc` in the project root with the official schema, baseline presets, and GitHub Actions cooldown rule:

```jsonc
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "config:best-practices",
    ":automergeBranch",
    ":automergeMinor",
    ":enableVulnerabilityAlertsWithAdditionalLabel(security)",
    ":label(dependencies)",
    ":semanticCommits",
  ],
  "packageRules": [{ "matchManagers": ["github-actions"], "minimumReleaseAge": "3 days" }],
}
```

## 2. Configuration Settings

- **`$schema`**: References `https://docs.renovatebot.com/renovate-schema.json` for schema validation and editor autocompletion.
- **`extends`**:
  - **`config:best-practices`**: Applies Renovate's recommended best practices, including `security:minimumReleaseAgeNpm` (3-day cooldown for npm packages) and digest pinning.
  - **`:automergeBranch`**: Automerges approved updates by pushing commits directly to the base branch without creating a pull request.
  - **`:automergeMinor`**: Automatically merges minor and patch updates once required CI status checks pass.
  - **`:enableVulnerabilityAlertsWithAdditionalLabel(security)`**: Enables vulnerability alert pull requests and adds the `security` label alongside existing labels.
  - **`:label(dependencies)`**: Applies the `dependencies` label to Renovate pull requests.
  - **`:semanticCommits`**: Enables Conventional Commits prefixes (e.g., `chore(deps):`, `fix(deps):`) for commit messages and PR titles.
- **`packageRules`**:
  - **`github-actions` cooldown**: Sets `"minimumReleaseAge": "3 days"` for `"matchManagers": ["github-actions"]` to enforce a 3-day release age on GitHub Actions updates. Omit this rule if the repository does not use GitHub Actions.

## 3. Ecosystem-Specific Presets

Include the following presets in `extends` only when the corresponding ecosystem is used in the project (do not add `security:minimumReleaseAgeNpm`, as `config:best-practices` already includes it):

- **`security:minimumReleaseAgeCrate`**:
  - **Condition**: Rust projects using Cargo (`crates.io`).
  - **Purpose**: Enforces a 3-day minimum release age for Rust crates.
- **`security:minimumReleaseAgePypi`**:
  - **Condition**: Python projects using PyPI.
  - **Purpose**: Enforces a 3-day minimum release age for Python packages.

### Example (with Rust and Python)

When both Rust and Python ecosystems are present, append `security:minimumReleaseAgeCrate` and `security:minimumReleaseAgePypi` to `extends`:

```jsonc
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "config:best-practices",
    ":automergeBranch",
    ":automergeMinor",
    ":enableVulnerabilityAlertsWithAdditionalLabel(security)",
    ":label(dependencies)",
    ":semanticCommits",
    "security:minimumReleaseAgeCrate",
    "security:minimumReleaseAgePypi",
  ],
  "packageRules": [{ "matchManagers": ["github-actions"], "minimumReleaseAge": "3 days" }],
}
```

## References

- [GitHub Actions](github-actions/index.md)
- [CI Workflow](github-actions/workflows/ci.md)
