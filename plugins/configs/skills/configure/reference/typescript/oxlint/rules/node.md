# Node.js Plugin Reference

This reference documents the Node.js runtime and module constraint rules provided by the `node` plugin in Oxlint.

## Overview

The `node` plugin provides rules ported from `eslint-plugin-n` (formerly `eslint-plugin-node`). It enforces Node.js best practices, validates published file references, disallows unsupported runtime features, and encourages modern promise-based APIs.

Rules under this plugin use the `node/` prefix in `.oxlintrc.jsonc` (e.g., `node/no-path-concat`).

## Rules
