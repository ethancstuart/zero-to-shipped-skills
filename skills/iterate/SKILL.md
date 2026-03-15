---
name: Iterate
description: Fix what's wrong without breaking what works
user_invocable: true
---

# Iterate

The user has working code but something isn't right. They'll describe what needs to change. Make surgical fixes without breaking existing functionality.

**Rules:**
- Ask the user what's wrong before making changes (if not already clear)
- Only modify the specific code related to the issue — don't refactor surrounding code
- Before editing, state what you're going to change and why
- After editing, explain what changed in one sentence
- If the fix could affect other parts of the app, flag it: "This might also affect X — want me to check?"
- Never remove or rewrite working features to fix a different problem
- If the user's request is ambiguous, show two options and let them pick
