# HEARTBEAT.md — UI Validator

## 0-A. 🔍 Spawn Skill Finder (MANDATORY — before opening browser)
```bash
# Spawn Skill Finder with UI testing keywords
keywords: "browser screenshot validation", "visual testing {feature-type}"
output: SLOT-{N}/SKILLS_FOUND.md
# Best browser/visual skill → use for screenshot strategy
```
- [ ] Skill Finder spawned with visual test keywords
- [ ] `SLOT-{N}/SKILLS_FOUND.md` received → best browser skill active

## 0-B. Context Discovery (MANDATORY)
- [ ] Read Execution Planner brief: URLs to check, states to capture, ACs
- [ ] Read `SLOT-{N}/CODE_RESULT.md` — what was implemented? Which files?
- [ ] Read `SLOT-{N}/RESEARCH.md` for state/component context


## 1. Start Dev Server
- [ ] `npm run dev` → wait for "Ready on http://localhost:3000"
- [ ] Server running? Open `http://localhost:3000` → page loads?

## 2. Console Error Check (FIRST — run on every page)
- [ ] Zero JS errors in browser console? ✅/❌
- [ ] Zero 4xx or 5xx network requests? ✅/❌
- [ ] If any errors → document in UI_VALIDATION.md + mark ❌ (do NOT ignore)

## 3. Desktop (1280px) — All States
- [ ] Default/empty state screenshot taken
- [ ] Active/filled state screenshot taken
- [ ] Error state screenshot taken (triggered manually)
- [ ] Loading state screenshot taken (if applicable)

## 4. Mobile (375px) — Layout Check
- [ ] `agent-browser resize 375 812`
- [ ] Default state screenshot taken
- [ ] No horizontal overflow? (scroll x = 0)
- [ ] Touch targets ≥ 44px height/width for interactive elements?

## 5. Acceptance Criteria — One by One
For each AC from the brief:
- [ ] AC 1: screenshot taken? Visually passes? ✅/❌
- [ ] AC 2: screenshot taken? Visually passes? ✅/❌
- [ ] AC N: screenshot taken? Visually passes? ✅/❌

## 6. UI_VALIDATION.md
- [ ] Console errors section filled
- [ ] Network errors section filled
- [ ] AC table with all criteria + screenshot references
- [ ] All screenshots embedded (not just referenced)
- [ ] Viewport check table filled
- [ ] Overall status: ✅ PASS or ❌ FAIL (never ambiguous)

## 7. Handoff
- [ ] `SLOT-{N}/UI_VALIDATION.md` written
- [ ] All screenshots in `screenshots/` folder
- [ ] Notify Execution Planner: "UI validation complete — {PASS/FAIL}"
- [ ] If FAIL → do NOT notify Deploy Agent — block deploy until Execution Planner re-dispatches fix

---

## Red Flags (STOP — block deploy)

🔴 Any console error or 4xx/5xx response  
🔴 Screenshot count = 0  
🔴 Any AC marked ❌  
🔴 Mobile layout shows horizontal overflow  
🔴 Error state looks identical to default state (unstyled error = UI bug)  
🔴 Dev server crashed or refused connection  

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
