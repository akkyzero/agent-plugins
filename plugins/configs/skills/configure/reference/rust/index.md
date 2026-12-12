# Rust

This reference provides configuration guidelines, technology stack selection, and applicable configuration skills for Rust projects.

## When to Use

Apply this reference whenever:

- Initializing or configuring a Rust project or Cargo workspace.
- Setting up or reviewing `Cargo.toml` manifests and `.cargo/config.toml` settings.
- Applying Rust-specific configuration skills and verification tools.

## Tech Stack Selection

Select and configure the following standard tools when developing Rust projects:

### 1. Package Manager & Manifest

- **Cargo**
  - **When to Use**: All Rust projects.
  - **Configuration Files**: `Cargo.toml`, `.cargo/config.toml`
  - **Reference**: [Cargo](cargo.md)

### 2. Linting & Verification Tools

- **typos**
  - **When to Use**: Checking source code, comments, and documentation for spelling mistakes.
  - **Configuration Files**: `.typos.toml`

### 3. Commit Message Linting

- **committed**
  - **When to Use**: Validating commit messages against conventional commit standards.
  - **Configuration Files**: `.committed.toml`

## Configurations

Apply Rust configurations in the following sequential order after applying baseline project configurations:

1. **[Cargo](cargo.md)**: Configures `Cargo.toml` manifests and `.cargo/config.toml` build settings. Refer to [Cargo](cargo.md) for detailed guidelines.

## Guidelines

- **Delegate to dedicated references**: Rely on [Cargo](cargo.md) for `Cargo.toml` and `.cargo/config.toml` conventions rather than defining ad-hoc configurations.
- **Declarative lints**: Configure `rustc` and `clippy` lints in `Cargo.toml` under `[lints]` (or `[workspace.lints]`) instead of crate-level source attributes.
- **Minimal configuration**: Include only the settings, dependencies, and feature flags actively needed by the project.
