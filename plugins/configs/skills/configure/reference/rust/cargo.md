# Cargo

This reference provides guidelines and configuration patterns for Rust projects using `Cargo.toml` and `.cargo/config.toml`.

## When to Use

Apply this reference whenever:

- Initializing or setting up a Rust project or Cargo workspace.
- Reviewing, creating, or modifying `Cargo.toml` manifests.
- Reviewing, creating, or modifying `.cargo/config.toml` build and tooling configurations.

## Target Files

- `Cargo.toml` (located in the project root or workspace member directories)
- `.cargo/config.toml` (located in the project root `.cargo/` directory)

## Guidelines

- **Include only what is needed**: Include only sections, metadata fields, and settings actively required by the project. Avoid repeating Cargo defaults unless required for clarity.
- **Explicit extension for Cargo config**: Always use `.cargo/config.toml` instead of the legacy extensionless `.cargo/config`.
- **JSON Schema**: Declare the SchemaStore schema at the very beginning of each file using `#:schema`:
  - `Cargo.toml`: `#:schema https://www.schemastore.org/cargo`
  - `.cargo/config.toml`: `#:schema https://www.schemastore.org/cargo-config`
- **Strict ordering**: Maintain deterministic section ordering and sort dependency tables (`[dependencies]`, `[dev-dependencies]`, `[build-dependencies]`, `[workspace.dependencies]`) alphabetically by crate name.
- **Explicit relative paths**: Prefix relative paths with `./` (e.g., `path = "./crates/core"`, `members = ["./crates/*"]`).

## 1. Package Manifest (`Cargo.toml`)

Organize `Cargo.toml` sections in canonical order: `[workspace]` (for workspace roots), `[package]`, targets (`[lib]`, `[[bin]]`), `[features]`, `[dependencies]`, `[dev-dependencies]`, `[build-dependencies]`, `[lints]`, and `[profile.*]`.

### `[package]`

Configure core package metadata under `[package]`:

- **`name`**: Use lowercase kebab-case (e.g., `"my-crate"`).
- **`version`**: Follow Semantic Versioning (e.g., `"0.1.0"`).
- **`edition`**: Use the latest stable Rust edition (e.g., `"2024"`).
- **`rust-version`**: Specify the Minimum Supported Rust Version (MSRV) when the project maintains compatibility guarantees (e.g., `"1.85"`).
- **`publish`**: Set `publish = false` for private applications, services, internal tools, and crates not intended for crates.io. Omit for publishable crates.
- **`license`**: Specify a valid SPDX license expression (e.g., `"MIT"`, `"Apache-2.0"`, `"MIT OR Apache-2.0"`). Omit for unpublished internal projects when no license is granted.

### Dependencies

Order crates alphabetically within each dependency table (`[dependencies]`, `[dev-dependencies]`, `[build-dependencies]`):

- **Minimal features**: Disable default features when only a subset is needed (`default-features = false`) and list only required features.
- **Workspace inheritance**: In workspace members, prefer `workspace = true` to inherit versions and features from `[workspace.dependencies]`.
- **Local path dependencies**: Prefix relative crate paths with `./` (e.g., `my-core = { path = "./crates/core" }`).

### Workspaces (`[workspace]`)

For multi-crate repositories, configure a virtual or root `[workspace]` in the top-level `Cargo.toml`:

- **`resolver`**: Explicitly set `resolver = "3"` (or `"2"` for Edition 2021) on virtual workspace roots that have no `[package]` table.
- **`members`**: List member paths prefixed with `./` and sorted alphabetically (e.g., `["./crates/*"]`).
- **`[workspace.package]`**: Centralize shared metadata (`edition`, `license`, `repository`, `rust-version`) and inherit via `<field>.workspace = true` in member manifests.
- **`[workspace.dependencies]`**: Centralize shared crate versions and feature flags in alphabetical order.
- **`[workspace.lints]`**: Define repository-wide compiler and Clippy lints and inherit them in members with `[lints] workspace = true`.

### Lints (`[lints]`)

Configure `rustc` and `clippy` lints declaratively in `Cargo.toml` instead of scattering crate-level `#![warn(...)]` attributes:

```toml
[lints.rust]
unsafe_code = "forbid"

[lints.clippy]
all = { level = "warn", priority = -1 }
pedantic = { level = "warn", priority = -1 }
```

## 2. Cargo Configuration (`.cargo/config.toml`)

Use `.cargo/config.toml` to configure the dependency cooldown under `[registry]`:

- **`global-min-publish-age`**: Set to `"3 days"` to require crate versions to be published for at least 3 days before Cargo resolves them, mitigating supply chain risks from recently published releases.

```toml
#:schema https://www.schemastore.org/cargo-config

[registry]
global-min-publish-age = "3 days"
```

## 3. CLI Invocations

Follow concise Cargo CLI conventions in Git hooks, CI/CD workflows, and documentation:

- **Use short subcommand aliases**: Prefer `cargo b` (`build`), `cargo c` (`check`), `cargo r` (`run`), and `cargo t` (`test`).
- **Group short flags**: Combine single-character flags where supported (e.g., `cargo b -r` for release builds, `cargo t -q` for quiet output).
- **Bind option values with `=`**: Connect options to their values with `=` (e.g., `cargo b --package=my-crate`, `cargo c --features=serde`).

## Configuration Examples

### Single-Package `Cargo.toml`

```toml
#:schema https://www.schemastore.org/cargo

[package]
name = "my-app"
version = "0.1.0"
edition = "2024"
publish = false

[dependencies]
anyhow = "1.0"
serde = { version = "1.0", features = ["derive"] }
tokio = { version = "1.0", features = ["macros", "rt-multi-thread"] }

[dev-dependencies]
tempfile = "3.0"

[lints.rust]
unsafe_code = "forbid"

[lints.clippy]
all = { level = "warn", priority = -1 }
pedantic = { level = "warn", priority = -1 }
```

### Virtual Workspace `Cargo.toml`

```toml
#:schema https://www.schemastore.org/cargo

[workspace]
resolver = "3"
members = ["./crates/*"]

[workspace.package]
edition = "2024"
license = "MIT"
rust-version = "1.85"

[workspace.dependencies]
anyhow = "1.0"
my-core = { path = "./crates/core" }
serde = { version = "1.0", features = ["derive"] }

[workspace.lints.rust]
unsafe_code = "forbid"

[workspace.lints.clippy]
all = { level = "warn", priority = -1 }
```

### Project `.cargo/config.toml`

```toml
#:schema https://www.schemastore.org/cargo-config

[registry]
global-min-publish-age = "3 days"
```
