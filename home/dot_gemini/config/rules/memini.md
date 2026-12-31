---
trigger: always_on
description: 'Use Memini MCP for persistent cross-session memory'
---

Use the `memini` MCP server's `memory_*` tools as your persistent cross-session memory:

- **Start of non-trivial tasks or questions about my setup/preferences:** call `memory_briefing` or `memory_recall` before guessing or re-investigating.
- **Save memories proactively:** after research, exploration, or learning anything useful (facts, findings, decisions, preferences, or non-obvious fixes), save it with `memory_remember` so future sessions don't repeat the work. Use the repo/project name as the namespace (or `default` for global preferences).
- **When facts change or become obsolete:** update with `memory_update` or remove with `memory_forget`.
