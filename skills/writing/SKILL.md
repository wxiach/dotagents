---
name: writing
description: >-
  Write and revise Chinese or English technical documentation, READMEs, UI copy,
  and notes in plain, direct prose without AI clichés. Use when creating or
  editing Markdown docs, UI text, or rewriting robotic text.
---

# Technical Writing

Before writing or revising text, you MUST load the language-specific rules:

- For Chinese text, read [references/chinese.md](./references/chinese.md).
- For English text, read [references/english.md](./references/english.md).

## Shared Rules

- **Lead with the point and keep order**: Open docs and sections with the purpose or conclusion before details. Group related items together and order by usage flow or from simple to complex. For READMEs, follow a fixed order: optional 2-3 factual `for-the-badge` shields.io badges (with product icons and official brand colors for version, runtime, or CI), 1-2 sentence summary, what it does, how to install and use, and (for larger projects) links to `docs/` for architecture, configuration, or development guides. Fold 1-3 line notes into an existing section instead of creating standalone headings.
- **Paragraphs and sections**: Keep one idea per paragraph. Do not split single-sentence notes into separate sections. Use lists or tables for parallel steps and comparisons, not large tables for two lines of text.
- **Keep layout plain**: Use real Markdown headings instead of bold text. Keep list nesting within two levels, label code block languages, and avoid decorative emojis, excess horizontal rules, and bolding whole sentences.
- **Use concrete facts and active voice**: Use specific people or modules as subjects rather than abstract concepts. Address the reader directly as "you". State conditions and outcomes instead of vague praise.
- **Use backticks only for code**: Restrict backticks to code, commands, flags, and filenames, not ordinary prose words.

## Self-Check

For longer docs or READMEs, delegate the check to a fresh read-only subagent with the draft and the loaded language rules (to avoid author bias); if subagents are unavailable, review directly. Cut anything already obvious from the surrounding context or commands, and rewrite any phrase you would not say to a coworker in plain conversation.
