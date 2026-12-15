# GitHub Actions

This reference provides guidelines and workflow specifications for configuring GitHub Actions CI/CD pipelines.

## When to Use

Apply this reference whenever:

- Setting up or reviewing GitHub Actions workflows in `.github/workflows/`.
- Configuring Continuous Integration (CI) checks for pull requests and branch pushes.

## Target Files

- `.github/workflows/*.yml` (such as `.github/workflows/ci.yml`)
- `.github/workflows/actions.lock` (planned future migration; currently omitted until `actions-lock` supports Dependency Cooldown)

## Guidelines

- **JSON Schema**: Include the SchemaStore schema declaration (`# $schema: https://www.schemastore.org/github-workflow`) at the very beginning of every workflow file.
- **File naming**: Use the concise `.yml` extension (e.g., `.github/workflows/ci.yml`).
- **Permissions**: Explicitly declare `permissions` in every workflow in principle following the principle of least privilege (e.g., `contents: read` for read-only CI checks).
- **Runner (`runs-on`)**: Default to a version-pinned Ubuntu runner (e.g., `ubuntu-26.04`), using other OS runners (e.g., `macos-26`) only when required. Always pin an explicit OS version instead of `*-latest` so updates are managed automatically by Renovate.
- **Checkout step & action references**: Name the repository checkout step `Checkout ${{ github.repository }}` using a version tag (`actions/checkout@v...`), and rely on Renovate's automated PRs (`config:best-practices`) for commit SHA digest pinning.
- **Separate task definitions**: Do not hardcode project-specific check, lint, test, or build commands in workflow references. Populate verification steps from [Tasks](../../tasks/index.md), preserving canonical step `name` values and unified execution order.

## Workflows

### 1. Continuous Integration (`ci.yml`)

Configures the baseline CI workflow to run verification checks on pull requests and `main` branch pushes.

- **Reference**: [CI Workflow](workflows/ci.md)

## Workflow Lockfiles (Planned Migration)

> **Note**: `actions-lock` does not currently support Dependency Cooldown (minimum release age). Do not generate `.github/workflows/actions.lock` yet; migrate to `actions-lock` in the future once Dependency Cooldown is supported.

Until `actions-lock` supports Dependency Cooldown, manage GitHub Actions version updates and the 3-day release age cooldown using [Renovate](../renovate.md).

Once `actions-lock` supports Dependency Cooldown, `.github/workflows/actions.lock` is planned to pin GitHub Actions dependencies across workflow files via:

```bash
gh actions-lock
```

## References

- [CI Workflow](workflows/ci.md)
- [Renovate](../renovate.md)
- [Tasks](../../tasks/index.md)
