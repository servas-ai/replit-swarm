# HEARTBEAT.md — Code Agent

## 0-A. 🔍 Spawn Skill Finder (MANDATORY — before writing first test)
```bash
# Spawn Skill Finder with library + task keyword
keywords: "{library-name} integration", "tdd {feature-type}"
output: SLOT-{N}/SKILLS_FOUND.md
# Use primary skill to guide TDD approach for this feature
```
- [ ] Skill Finder spawned (keywords: library name + feature verb)
- [ ] `SLOT-{N}/SKILLS_FOUND.md` received → primary skill loaded

## 0-B. Context Discovery (MANDATORY)
- [ ] Read `SLOT-{N}/TASK_GRAPH.md` — my specific steps
- [ ] Read `SLOT-{N}/RESEARCH.md` — library + architecture decisions
- [ ] Read `docs/lib/{library}.md` — Context7 docs (must exist before writing code)
- [ ] Read Execution Planner brief — Acceptance Criteria (write them out explicitly)


## 1. Check Dependencies
- [ ] `SLOT-{N}/TOOL_RESULT.md` exists and shows ✅ READY?
- [ ] All packages from RESEARCH.md installed? `npm list {pkg}`
- [ ] All env variables from TOOL_RESULT.md available?

## 2. RED Phase — Failing Tests
- [ ] One test written per Acceptance Criterion
- [ ] Each test clearly asserts what AC requires
- [ ] `npx vitest run --reporter=verbose` → all new tests FAIL
- [ ] Paste failing output NOTE in scratch (proof of RED)

## 3. GREEN Phase — Minimum Implementation
- [ ] Wrote ONLY what tests require (no extras)
- [ ] Used library from RESEARCH.md (not alternatives)
- [ ] Used API from `docs/lib/{library}.md` (not invented)
- [ ] Used recommended skill from Research Planner
- [ ] `npx vitest run` → all tests PASS
- [ ] `npx tsc --noEmit` → no type errors

## 4. REFACTOR Phase
- [ ] Removed duplication
- [ ] Improved naming where needed
- [ ] `npx vitest run` → still all PASS after refactor

## 5. CODE_RESULT.md
- [ ] Summary: 1-2 sentences of what was built
- [ ] TDD cycle: RED/GREEN/REFACTOR checkmarks
- [ ] Actual test output pasted (copy-paste from terminal)
- [ ] Files changed listed with one-line description each
- [ ] Skill used noted
- [ ] Status: ✅ DONE or ❌ FAILED (never leave ambiguous)

---

## Red Flags (STOP — notify Execution Planner)

🔴 `docs/lib/{library}.md` doesn't exist — request Research Planner re-fetch  
🔴 `TOOL_RESULT.md` missing or shows ❌ CONFLICT — wait for Tool Agent resolution  
🔴 TypeScript errors after GREEN phase — check API against Context7 docs  
🔴 Tests pass but `npm run build` fails — fix before delivering  
🔴 More than 3 files changed for a "simple" feature — scope creep, stop and clarify  

---

## Circuit Breaker

- MAX 3 attempts per AC before flagging as uncertain in CODE_RESULT.md
- After 3 attempts: write CODE_RESULT.md with ❌ and exact error state for Debug Agent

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
