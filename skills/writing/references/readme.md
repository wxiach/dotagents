# README rules

## Structure

Scale the README to the project size:

1. Optional 1-3 minimal, factual shields.io badges for version, platform, or stack (avoid redundant labels).
2. A short plain-language opening (1-3 sentences) stating what the project is and, when helpful, how its core flow works.
3. Optional focused table or short list for key mechanisms or controls when it genuinely helps understanding. Keep one consistent perspective per list or table (never mix click instructions with feature summaries).
4. Install or run steps only when non-obvious. Skip boilerplate commands already obvious from `package.json`/`pom.xml`, and skip directory trees on small repos.

## Content and tone

- **Lead with what it is, not the stack or a feature dump**: Do not open with tech-stack qualifiers ("Built with pure C11 and raylib") unless the stack is the project's defining point, and do not tack a comma-separated feature list onto the opening sentence.
- **Skip negative boasting**: Do not emphasize what the project omits ("zero dependencies", "no external assets") unless it removes a real user constraint (such as working offline without an API key).
- **Write like a human, not a spec sheet**: Explain the main idea in natural prose. Cut nitpicky internal parameters and edge cases that belong in code.
- **Keep formatting practical**: Avoid redundant comments on self-explanatory commands, present multi-key shortcuts in a Markdown table, and use natural Chinese headings (such as "安装与运行", "操作说明", or "项目结构") instead of terse two-character labels.
