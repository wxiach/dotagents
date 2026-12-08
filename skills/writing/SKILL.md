---
name: writing
description: >-
  Write and revise Chinese or English technical documentation, READMEs, and UI
  copy in plain, direct prose without AI clichés. Use when creating or editing
  project Markdown docs and UI text, or when rewriting robotic text. Do not use
  for personal blog posts, creative writing, or brainstorming.
---

# Technical writing

Before writing or revising text, you MUST load the language-specific rules:

- For Chinese text, read [references/chinese.md](./references/chinese.md).
- For English text, read [references/english.md](./references/english.md).
- For READMEs, also read [references/readme.md](./references/readme.md).

For longer docs or READMEs, delegate the final check to a fresh read-only subagent with the draft and the loaded language rules (to avoid author bias). If subagents are unavailable, check directly.

## Shared rules

- **Lead with the point and keep order**: Open docs and sections with the purpose or conclusion before details. Group related items together and order by usage flow or from simple to complex.
- **Split paragraphs and sections**: Keep one idea per paragraph. Fold 1-3 line notes into an existing section instead of creating standalone headings. Use lists or tables for parallel steps and comparisons, not large tables for two lines of text.
- **Keep layout plain**: Use real Markdown headings instead of bold text. Keep list nesting within two levels and label code block languages. Skip decorative emojis, excess horizontal rules, and full-sentence bolding.
- **Use concrete facts and active voice**: Use specific people or modules as subjects rather than abstract concepts. Address the reader directly as "you". State conditions and outcomes instead of vague praise.
- **Use backticks only for code and keys**: Restrict backticks to code, commands, flags, filenames, and keyboard keys, not ordinary prose words.
- **Do a final read-through**: Cut anything already obvious from the surrounding context or commands, and rewrite any phrase you would not say to a coworker in plain conversation.
