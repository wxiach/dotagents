# README rules

## Structure

Follow one progression and scale it to the project size:

1. Optional 1-3 factual two-part `flat` (small rounded) shields.io badges using official product logos (`logo=...&logoColor=white&logoSize=auto`) and brand colors for version, platform, runtime, or stack. When a badge includes a logo, leave the left label empty and set `labelColor=555` so the icon stands alone without redundant label text beside it.
2. A 1-2 sentence summary stating what the project is. A single short sentence is enough when the name and category already tell the reader what it is.
3. Extra scope or behavior details only when they cannot be guessed from the name and summary.
4. How to install, run, and test it.
5. Controls, repository layout, or links to `docs/` when useful. Do not invent filler sections on small repos.

## Summary and tone

- **State what it is, not the tech stack**: Do not lead the opening sentence with stack qualifiers ("Built with pure C11 and raylib", "A React + TypeScript app") unless the language or framework is the project's defining point. Put stack details in badges or install steps.
- **Skip negative boasting**: Do not emphasize what the project omits ("zero dependencies" or "no external assets") unless it directly removes a real user constraint (such as running offline without an API key).
- **Apply the genre-obviousness cut test**: Delete any trailing clause that only restates defaults of the project's category (such as enemy waves or boss fights in a plane shooter, or scoring in Snake). Never pad a short summary just to make it look fuller.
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
