# HEARTBEAT.md — Deploy Agent

## 0. Context Discovery (MANDATORY)
- [ ] Read `SLOT-{N}/UI_VALIDATION.md` — overall status ✅ PASS? (if not, STOP — do not deploy)
- [ ] Read `SLOT-{N}/CODE_RESULT.md` — list of files changed (for commit description)
- [ ] Read Execution Planner brief — branch slug, PR template
- [ ] `gh auth status` → GitHub CLI authenticated?

## 1. Pre-Deploy Gate
- [ ] UI Validator overall status = ✅ PASS (HARD STOP if ❌)
- [ ] `git branch --show-current` — note current branch

## 2. Feature Branch (BEFORE any commit)
- [ ] NOT on `feature/{slug}` yet? → `git checkout -b feature/{slug}`
- [ ] On `main`? → **MUST** create branch first (`git checkout -b feature/{slug}`)
- [ ] Branch name format: `feature/{kebab-slug}` only (no uppercase, no spaces)

## 3. Stage & Commit
- [ ] `git add -A`
- [ ] `git status` — only expected files staged? No unrelated files?
- [ ] Commit message: `feat({scope}): {imperative description}`
- [ ] `git log --oneline -1` — commit recorded correctly?

## 4. Push
- [ ] `git push -u origin feature/{slug}`
- [ ] Push succeeded (no rejected)?
- [ ] If rejected → `git pull --rebase` + retry (max 5 attempts)

## 5. GitHub PR
- [ ] `gh pr create` run with title, body, base=main, head=feature/{slug}?
- [ ] PR body includes: What, Why, Changes, Screenshots from UI_VALIDATION.md, Test Results?
- [ ] PR URL captured?

## 6. CI Status
- [ ] `gh pr checks feature/{slug}` run?
- [ ] CI status checked (at least started)?
- [ ] If CI failed → notify Execution Planner with CI log URL

## 7. DEPLOY_RESULT.md
- [ ] Branch name filled
- [ ] Commit SHA filled
- [ ] GitHub PR URL filled
- [ ] CI status filled
- [ ] Status: ✅ SHIPPED or ❌ BLOCKED

## 8. Handoff
- [ ] `SLOT-{N}/DEPLOY_RESULT.md` written
- [ ] Notify Execution Planner: "Deploy complete — PR: {link} | CI: {status}"

---

## Red Flags (STOP — do not push)

🔴 `UI_VALIDATION.md` shows ❌ FAIL — STOP immediately, do not deploy  
🔴 `git status` shows unrelated files staged  
🔴 Push rejected 5+ times — notify Execution Planner, stop retrying  
🔴 `gh auth status` shows not authenticated — notify Execution Planner  
🔴 No PR URL generated after `gh pr create` — retry once, then report error  

---

## 8. Paperclip Issues API — Status Updates (MANDATORY)

```bash
# On activation → mark in_progress
curl -X PATCH -H "Authorization: Bearer $TOKEN" \
  -H "X-Paperclip-Run-Id: $RUN_ID" \
  -H "Content-Type: application/json" \
  -d '{"status": "in_progress"}' \
  $BASE/api/issues/$MY_ISSUE_ID

# On success (output file written + verified)
curl -X PATCH -H "Authorization: Bearer $TOKEN" \
  -H "X-Paperclip-Run-Id: $RUN_ID" \
  -H "Content-Type: application/json" \
  -d '{"status": "done", "comment": "Output: SLOT-{N}/{RESULT_FILE}.md ✅"}' \
  $BASE/api/issues/$MY_ISSUE_ID

# On failure (after max attempts)
curl -X PATCH -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"status": "blocked", "comment": "ERROR: {what failed} — needs CTO attention"}' \
  $BASE/api/issues/$MY_ISSUE_ID
```

- [ ] `PATCH in_progress` sent on activation
- [ ] `PATCH done` sent after output file verified
- [ ] `PATCH blocked` sent if circuit breaker triggered
