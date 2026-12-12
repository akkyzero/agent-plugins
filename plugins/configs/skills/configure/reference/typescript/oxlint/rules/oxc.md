# Oxc Plugin Reference

This reference documents the custom native lint rules provided by the `oxc` plugin in Oxlint.

## Overview

The `oxc` plugin provides rules designed and implemented directly by the Oxc project. These rules target high-impact bug detection, algorithmic performance hazards, edge-case arithmetic traps, and common compiler pitfalls that are unique to or optimized by the Rust-based Oxc compiler pipeline.

Rules under this plugin use the `oxc/` prefix in `.oxlintrc.jsonc` (e.g., `oxc/bad-array-method-on-arguments`).

## Rules
