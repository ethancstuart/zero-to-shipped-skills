---
name: Ship Checklist
description: Pre-deployment checklist for shipping safely
user_invocable: true
---

# Ship Checklist

Run through this checklist before deploying. Report pass/fail for each item.

**Checklist:**

- [ ] **Build passes** — run `npm run build` (or equivalent) with zero errors
- [ ] **No TypeScript errors** — all type checks pass
- [ ] **No hardcoded secrets** — no API keys, passwords, or tokens in source code
- [ ] **Environment variables set** — all required env vars documented and configured
- [ ] **Auth checks in place** — protected routes require authentication
- [ ] **Input validation** — user-facing forms validate input before submission
- [ ] **Error handling** — API routes return proper error responses, not stack traces
- [ ] **No console.log debris** — remove debugging logs before shipping
- [ ] **Database migrations applied** — schema changes are committed and ready to run
- [ ] **README updated** — setup instructions reflect current state of the project

**Rules:**
- Actually run the build and tests — don't just check the code
- For each failing item, explain what's wrong and how to fix it
- Mark items as PASS, FAIL, or SKIP (with reason)
