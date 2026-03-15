---
name: Project Plan
description: Plan a feature before writing any code
user_invocable: true
---

# Project Plan

The user wants to build something. Before writing any code, create a clear plan they can follow.

**Output this structure:**

1. **Goal** — one sentence describing what we're building
2. **Files to create or modify** — list each file with a one-line description of its purpose
3. **Data model** — if a database is involved, describe the tables/columns needed
4. **Build order** — numbered steps in the order things should be built (dependencies first)
5. **Open questions** — anything ambiguous that the user should decide before starting

**Rules:**
- Keep the plan under 50 lines — this is a roadmap, not a spec
- Use the project's existing patterns (check CLAUDE.md and existing code)
- Don't write code yet — just describe what each piece will do
- Flag anything that might need a third-party service or API key
