# dotagents

Shared agent rules and skills used across repositories.

## Contents

- `AGENTS.md`: Always-on rules for skill triggers, Git actions, and post-edit checks.
- `skills/code/SKILL.md`: Code review and cleanup rules applied when asked after implementation.
- `skills/writing/SKILL.md`: Technical writing rules for Chinese and English docs.

## Usage

Copy or link `AGENTS.md` and `skills/` into the global config directory of your agent tool:

- **Antigravity**: `~/.gemini/config/AGENTS.md`, `~/.gemini/config/skills/`
- **Claude Code**: `~/.claude/CLAUDE.md`, `~/.claude/skills/`
- **Codex**: `~/.codex/AGENTS.md`, `~/.codex/skills/`

Pair with [git-fence](https://github.com/wxiach/git-fence) to enforce commit size, commit message format, and protected-branch push checks via Git hooks.
