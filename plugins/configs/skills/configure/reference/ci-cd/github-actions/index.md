# GitHub Actions

This reference provides guidelines and workflow specifications for configuring GitHub Actions CI/CD pipelines.

## When to Use

Apply this reference whenever:

- Setting up or reviewing GitHub Actions workflows in `.github/workflows/`.
- Configuring Continuous Integration (CI) checks for pull requests and branch pushes.
- Pinning and updating GitHub Actions dependencies via `.github/workflows/actions.lock`.

## Target Files

- `.github/workflows/*.yml` (such as `.github/workflows/ci.yml`)
- `.github/workflows/actions.lock`

## Guidelines

- **JSON Schema**: Include the SchemaStore schema declaration (`# $schema: https://www.schemastore.org/github-workflow`) at the very beginning of every workflow file.
- **File naming**: Use the concise `.yml` extension (e.g., `.github/workflows/ci.yml`).
- **Permissions**: Explicitly declare `permissions` in every workflow in principle following the principle of least privilege (e.g., `contents: read` for read-only CI checks).
- **Checkout step**: Name the repository checkout step `Checkout ${{ github.repository }}` using `actions/checkout@...`.
- **Separate task definitions**: Do not hardcode project-specific check, lint, test, or build commands in workflow references. Populate verification steps from [Tasks](../../tasks/index.md), preserving canonical step `name` values and unified execution order.

## Workflows

### 1. Continuous Integration (`ci.yml`)

Configures the baseline CI workflow to run verification checks on pull requests and `main` branch pushes.

- **Reference**: [CI Workflow](workflows/ci.md)

## Workflow Lockfiles

Pin GitHub Actions dependencies across workflow files using `.github/workflows/actions.lock` to ensure reproducible and secure action versions.

Generate `.github/workflows/actions.lock` after creating workflow files, or update it when modifying workflow files if the referenced actions or their versions change:

```bash
gh actions-lock
```

## References

- [CI Workflow](workflows/ci.md)
- [Tasks](../../tasks/index.md)
