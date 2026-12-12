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
- **Triggers and concurrency**:
  - **Standard configuration**: Trigger on `pull_request` and `push` to `branches: [main]`, canceling in-progress runs only on pull requests (`cancel-in-progress: ${{ github.event_name == 'pull_request' }}`).
  - **With Renovate `:automergeBranch`**: Include `renovate/**` in `push.branches` (`[main, renovate/**]`) and set `cancel-in-progress: ${{ github.ref != 'refs/heads/main' }}` so superseded runs on `renovate/**` and PR branches are canceled while `main` runs always complete.
- **Verification steps**: After checking out the repository and setting up required toolchains, populate dependency installation, verification, check, test, and build steps from [Tasks](../../../tasks/index.md) using each task's canonical step `name` and unified execution order.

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
    runs-on: ubuntu-latest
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

Populate the verification `steps` under `jobs.check` according to the project's verified stack in [Tasks](../../../tasks/index.md), applying each task's GitHub Actions command, exact step `name`, and unified execution order.

## References

- [GitHub Actions](../index.md)
- [Renovate](../../renovate.md)
- [Tasks](../../../tasks/index.md)
