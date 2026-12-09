---
name: code
description: >-
  Review and simplify code changes after implementation. Use when asked to
  review or clean up changes after a feature or fix. Do not apply during initial
  exploration, prototyping, or brainstorming.
---

# Code review and cleanup

Review the `git diff` directly against these rules. Only delegate to a fresh read-only subagent for large, multi-file, or high-risk changes, or when the user asks for an independent review.

## Rules

### Structure and splitting

- **Cut over-engineering**: Follow KISS. Remove dead code, single-use wrappers, and features or config options with no real current caller, along with their tests and docs.
- **Single responsibility**: Follow SRP. Each module and function should own one clear job. Keep core business logic separate from UI and entry-point glue, and split long files or functions that mix unrelated responsibilities.
- **Enforce hard rules in code**: Move enforceable constraints into types, configs, linters, tests, or hooks instead of leaving them as documentation notes.
- **Cover core logic with tests**: Verify that new or modified core logic has unit tests before finishing.

### Style and comments

- **Keep control flow plain**: Match the project's existing conventions and linter rules. Prefer flat, readable control flow (early returns, clear named functions) over deeply nested blocks, nested ternaries, or overly clever abstractions.
- **Default to no comments**: Let clear names and small functions explain the code. Add a brief comment in the repository's language (defaulting to Chinese) only when omitting it could make a future developer or AI mistake intentional code for a bug or dead code (such as API quirks, legacy compatibility, or workarounds).
