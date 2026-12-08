# AGENTS.md

These rules apply across all repositories. When a rule conflicts with a project's own `AGENTS.md` or tooling config, follow the project for that specific rule and keep the rest active.

- After finishing code changes, use the `code` skill when asked to review or clean up.
- Use the `writing` skill when writing or revising docs, READMEs, and UI text.
- Do not run `git commit`, `git push`, `git tag`, or publish a release without explicit user approval.
- Before committing, stage only the files for one logical change. Do not use `git add .`, `git add -A`, or `--no-verify`.
- After modifying code, run the project's existing check scripts (such as `check`, `typecheck`, `lint`, `test`, or `build`).
