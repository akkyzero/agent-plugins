# Unicorn Plugin Reference

This reference documents the modern JavaScript and code hygiene rules provided by the `unicorn` plugin in Oxlint.

## Overview

The `unicorn` plugin provides rules ported from `eslint-plugin-unicorn`. These rules encourage idiomatic JavaScript/TypeScript conventions, modern web APIs, clean control flow, and safety enhancements.

Rules under this plugin use the `unicorn/` prefix in `.oxlintrc.jsonc` (e.g., `unicorn/prefer-node-protocol`).

## Rules

- **`unicorn/no-null`**: `"deny"`
