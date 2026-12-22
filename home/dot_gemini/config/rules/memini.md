---
trigger: always_on
description: 'Use Memini MCP for persistent cross-session memory'
---

Use the `toolhive` MCP server's `memini_memory_*` tools as your persistent cross-session memory:

- **Start of non-trivial tasks or questions about my setup/preferences:** call `memini_memory_briefing` or `memini_memory_recall` before guessing or re-investigating.
- **After learning durable facts, preferences, decisions, or non-obvious fixes:** save them with `memini_memory_remember` (use the repo/project name as the namespace when project-specific, or `default` for global preferences).
- **When facts change or become obsolete:** update with `memini_memory_update` or remove with `memini_memory_forget`.
