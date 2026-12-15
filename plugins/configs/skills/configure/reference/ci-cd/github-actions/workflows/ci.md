# CI Workflow

This reference provides the structure and configuration guidelines for the baseline Continuous Integration workflow (`.github/workflows/ci.yml`).

## When to Use

Apply this reference whenever:

- Creating, reviewing, or modifying `.github/workflows/ci.yml`.
- Configuring workflow triggers, concurrency controls, and verification steps for CI.

## Target File

- `.github/workflows/ci.yml`

## Guidelines

- **JSON Schema**: Start `.github/workflows/ci.yml` with `# $schema: https://www.schemastore.org/github-workflow`.
- **Permissions**: Declare read-only permissions (`contents: read`) at the workflow level between `on` and `concurrency`.
- **Runner (`runs-on`)**: Default to a version-pinned Ubuntu runner (e.g., `ubuntu-26.04`), switching to another OS runner (e.g., `macos-26` for Apple / Swift projects) only when required. Always specify an explicit OS version rather than `*-latest` so runner versions stay deterministic and are updated automatically by Renovate.
- **Action references**: Reference actions by version tag (e.g., `actions/checkout@v...`) when authoring workflows, and rely on Renovate's automated PRs (`config:best-practices`) to pin actions to commit SHAs.
- **Triggers and concurrency**:
  - **Standard configuration**: Trigger on `pull_request` and `push` to `branches: [main]`, canceling in-progress runs only on pull requests (`cancel-in-progress: ${{ github.event_name == 'pull_request' }}`).
  - **With Renovate `:automergeBranch`**: Include `renovate/**` in `push.branches` (`[main, renovate/**]`) and set `cancel-in-progress: ${{ github.ref != 'refs/heads/main' }}` so superseded runs on `renovate/**` and PR branches are canceled while `main` runs always complete.
- **Verification steps**: After checking out the repository and setting up required toolchains, read [Tasks](../../../tasks/index.md) and the stack-specific task catalog ([Rust](../../../tasks/rust.md), [Swift](../../../tasks/swift.md), or [TypeScript](../../../tasks/typescript.md)) and populate dependency installation, verification, check, test, and build steps using the exact commands (including runner prefixes such as `bun run -b`), canonical step `name` values, and unified execution order defined there.

## 1. Workflow Structure

Define `.github/workflows/ci.yml` with the SchemaStore schema header, triggers, read-only permissions, concurrency group, and `check` job:

```yaml
# $schema: https://www.schemastore.org/github-workflow

name: CI

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

concurrency:
  group: ${{ github.workflow }}-${{ github.head_ref || github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  check:
    name: Check
    runs-on: ubuntu-26.04
    steps:
      - name: Checkout ${{ github.repository }}
        uses: actions/checkout@v...
      # Add toolchain setup steps, then dependency installation and verification steps from Tasks
```

## 2. Renovate `:automergeBranch` Configuration

When the project uses Renovate with `:automergeBranch`, update `on` and `concurrency` so CI runs on `renovate/**` branch pushes and cancels superseded non-`main` runs:

```yaml
on:
  pull_request:
  push:
    branches: [main, renovate/**]

concurrency:
  group: ${{ github.workflow }}-${{ github.head_ref || github.ref }}
  cancel-in-progress: ${{ github.ref != 'refs/heads/main' }}
```

## 3. Verification Steps

Populate the verification `steps` under `jobs.check` by reading the project's verified stack catalog under [Tasks](../../../tasks/index.md) ([Rust](../../../tasks/rust.md), [Swift](../../../tasks/swift.md), or [TypeScript](../../../tasks/typescript.md)), applying each task's exact GitHub Actions command, canonical step `name`, and unified execution order.

## References

- [GitHub Actions](../index.md)
- [Renovate](../../renovate.md)
- [Tasks](../../../tasks/index.md)
- [Rust Tasks](../../../tasks/rust.md)
- [Swift Tasks](../../../tasks/swift.md)
- [TypeScript Tasks](../../../tasks/typescript.md)
