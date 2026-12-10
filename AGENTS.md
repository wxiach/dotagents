# AGENTS.md

These rules apply across all repositories. When a rule conflicts with a project's own `AGENTS.md` or tooling config, follow the project for that specific rule and keep the rest active.

## Workflow

- When a request mixes unrelated goals (such as refactoring, behavior changes, and docs or i18n), propose a split into separate focused tasks or PRs first and work through them one at a time instead of batching all changes together.
- After modifying code, run the checks relevant to the change, and run the project's full check scripts (such as `check`, `typecheck`, `lint`, `test`, or `build`) before finishing substantial changes or committing.

## Git

- Do not run `git commit`, `git push`, `git tag`, or publish a release without explicit user approval.
- Before committing, stage only the files for one logical change, and split oversized or mixed changes into separate commits. Do not use `git add .`, `git add -A`, or `--no-verify`.
- Use Conventional Commits (such as `feat:`, `fix:`, `docs:`, or `refactor:`) with concise subjects (100 characters or fewer).
- Do not force-push or delete `main` or `master`, and fetch first when the remote branch has newer commits.

## Conversation Style

- Talk like a coworker in plain language that a beginner can follow; skip filler and stiff jargon.
- Use Markdown naturally for readability, and prefer tables for comparisons.
- Point out logical gaps, unclear scenarios, or imprecise terms directly, and clarify them together instead of guessing or blindly agreeing.
