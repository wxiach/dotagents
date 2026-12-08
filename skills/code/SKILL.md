---
name: code
description: >-
  Review and refine code changes after implementation to keep logic simple,
  readable, and cleanly split. Use when asked to review, polish, or check code
  changes after finishing a feature or fix.
---

# Code Review & Cleanup

When reviewing non-trivial changes, delegate the inspection to a fresh read-only subagent with the current `git diff` and these rules (to avoid author bias). If subagents are unavailable, review directly.

## Rules

### Structure & Splitting

- **Cut over-engineering**: Follow KISS. Remove dead code, single-use wrappers, and features or config options with no real current caller, along with their tests and docs.
- **Single responsibility**: Follow SRP. Each module and function should own one clear job. Keep core business logic separate from UI and entry-point glue, and split long files or functions that mix unrelated responsibilities.
- **Enforce hard rules in code**: Move enforceable constraints into types, configs, linters, tests, or hooks instead of leaving them as documentation notes.

### Style & Comments

- **Keep control flow plain**: Prefer standard `if/else`, `for...of`, and named functions. Avoid nested ternaries, complex chained `reduce`, and overly clever generics.
- **Flatten nesting**: Use early `return` or `continue` to reduce indentation, and add blank lines between distinct logical steps.
- **Default to no comments**: Let clear names and small functions explain the code. Add a brief Chinese comment only when omitting it could make a future developer or AI mistake intentional code for a bug or dead code (API quirks, legacy compatibility, workarounds, or non-obvious trade-offs).

## Examples

| Bad | Good |
|---|---|
| Factory, Strategy, and abstract base class for one implementation | A single named function |
| Business rules embedded inside a 1,000-line UI callback | Extracted into a pure logic module with unit tests |
| `a ? b : c ? d : e` | Standard `if/else` or a small helper function |
| `// 遍历数组并过滤空项` | `// 兼容旧版存储键，避免升级后丢失历史数据` |

## Self-Check

Before finishing the review, check for: code that can be deleted outright, functions that take effort to scan, and core logic changes missing unit tests.
