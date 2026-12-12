# Promise Plugin Reference

This reference documents the Promise and asynchronous control flow rules provided by the `promise` plugin in Oxlint.

## Overview

The `promise` plugin provides rules ported from `eslint-plugin-promise`. It enforces best practices, error handling, avoidance of nested chains, and proper parameter conventions when working with JavaScript Promises and `async`/`await`.

Rules under this plugin use the `promise/` prefix in `.oxlintrc.jsonc` (e.g., `promise/catch-or-return`).

## Rules
