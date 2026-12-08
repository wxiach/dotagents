# README rules

## Structure

Follow one progression and scale it to the project size:

1. Optional 1-3 factual two-part `flat` (small rounded) shields.io badges using official product logos (`logo=...&logoColor=white&logoSize=auto`) and brand colors for version, platform, runtime, or stack. When a badge includes a logo, leave the left label empty and set `labelColor=555` so the icon stands alone without redundant label text beside it.
2. A short plain-language opening (1-3 sentences) stating what the project is and, when helpful, how its core flow works in everyday words.
3. Optional focused table or short list for key mechanisms or controls when it genuinely helps understanding. Keep one consistent perspective per list or table (all mechanisms, all features, or all controls—never mix click instructions with feature summaries).
4. Install or run steps only when non-obvious (skip boilerplate commands like `pnpm install` or `mvn test` that already live in `package.json` or `pom.xml`, and skip directory trees on small repos where GitHub's file list is already clear).

## Summary and tone

- **State what it is, not the tech stack**: Do not lead the opening sentence with stack qualifiers ("Built with pure C11 and raylib", "A React + TypeScript app") unless the language or framework is the project's defining point. Put stack details in badges or install steps.
- **Skip negative boasting**: Do not emphasize what the project omits ("zero dependencies" or "no external assets") unless it directly removes a real user constraint (such as running offline without an API key).
- **Write like a human, not a spec sheet**: Explain the main idea and core flow in natural, conversational prose. Cut nitpicky parameters (such as exact cache counts, default UI steps, or secondary edge cases) that belong in code rather than the README.
- **Keep one perspective per group**: Do not mix UI click steps, configuration conditions, and high-level capabilities inside the same bullet list or table.
- **Reject opening feature lists**: Do not append 3+ comma- or enumeration-separated items after verbs like "supports", "includes", "features", "provides", "支持", "包含", "提供", or "内置" in the opening paragraph.

## Formatting

- **Command blocks**: Skip comments on a single self-explanatory command. When a block shows parallel commands or scopes (such as global and single-repo installs, or macOS and Linux), group related lines under one short comment instead of repeating the same verb above every line.
- **Controls and shortcuts**: Wrap keyboard keys in backticks (such as `` `Space` ``, `` `Esc` ``) and present multiple controls in a Markdown table.
- **Directory layout**: Use a fenced `text` directory tree (`├──`, `└──`) with brief aligned comments when documenting project structure instead of a flat bullet list.
- **Chinese headings**: Use natural Chinese section headings (such as "安装与运行", "操作说明", or "项目结构") instead of terse two-character literal translations ("运行", "操作", or "结构").

## Examples

| Bad | Good |
|---|---|
| Pure C11 + raylib Snake with zero external files. Supports input buffering, smooth interpolation, win detection, and high scores. | C11 and raylib badges, then: Desktop Snake game. |
| Vertical pixel plane shooter, including enemy waves, power-ups, and boss fights. | Vertical pixel plane shooter. |
| `# Install globally` / `cmd --global` / `# Install for one repo` / `cmd /repo` | `# Install (all repos or one repo)` / `cmd --global` / `cmd /repo` |
| `## Usage (macOS)` | `## Usage` with macOS and Linux install commands inside |
| `` `P` pause · `M` mute · `R` restart · `Esc` quit `` | A Markdown table with each key wrapped in backticks |
