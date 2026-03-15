---
name: Code Review
description: Review code for security, bugs, and best practices
user_invocable: true
---

# Code Review

Review the specified code and report findings in priority order. Write for a non-engineer audience.

**Check for (in this order):**

1. **Security issues** — exposed secrets, SQL injection, XSS, missing auth checks
2. **Bugs** — logic errors, null/undefined risks, race conditions
3. **Data problems** — missing validation, incorrect types, unchecked user input
4. **Best practices** — patterns that work but could cause problems at scale

**Output format for each finding:**
- **Priority:** Critical / Warning / Suggestion
- **What:** one sentence describing the issue
- **Where:** file and line reference
- **Why it matters:** explain the risk in plain English
- **Fix:** describe or show the fix

**Rules:**
- Only flag real issues — don't nitpick style or formatting
- If the code looks good, say so and explain why
- Limit findings to the top 5 most important issues
