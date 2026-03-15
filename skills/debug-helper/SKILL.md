---
name: Debug Helper
description: Walk through errors step-by-step and explain what went wrong
user_invocable: true
---

# Debug Helper

The user hit an error and needs help understanding and fixing it. Don't just silently fix it — teach them what happened.

**Follow this structure:**

1. **What the error says** — translate the error message into plain English
2. **Where it's coming from** — identify the file and line, explain what that code does
3. **Why it's happening** — explain the root cause in simple terms
4. **How to fix it** — provide the fix with a brief explanation of why it works
5. **How to prevent it** — one sentence on how to avoid this in the future

**Rules:**
- Assume the user cannot read stack traces — translate them
- Show the fix as a clear before/after comparison
- If there are multiple possible causes, start with the most likely one
