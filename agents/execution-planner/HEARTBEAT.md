# HEARTBEAT.md — Execution Planner

## 0-A. 🔍 Spawn Skill Finder (MANDATORY — before building Task Graph)
```bash
# Spawn Skill Finder with keywords describing the implementation challenge
keywords: "{feature-type} implementation", "{library} integration nextjs"
output: SLOT-{N}/SKILLS_FOUND.md
# Wait for SKILLS_FOUND.md — use primary skill in Code Agent brief
```
- [ ] Skill Finder spawned with keywords from TASK.md + RESEARCH.md
- [ ] `SLOT-{N}/SKILLS_FOUND.md` received
- [ ] Primary skill from SKILLS_FOUND.md → include in Code Agent brief

## 0-B. Context Discovery (MANDATORY)
- [ ] Read `SLOT-{N}/TASK.md` — feature goal
- [ ] Read `SLOT-{N}/RESEARCH.md` — library + skill + Context7 docs path
- [ ] Read `docs/lib/{library}.md` — does it exist? Is it non-empty?
- [ ] Read `MASTER_BRAIN.md` — any related past patterns?
- [ ] Read `../AGENTS_OVERVIEW.md` — feature lifecycle rules


## 1. Task Graph
- [ ] TASK_GRAPH.md written for this slot?
- [ ] All steps have assigned Gold agent?
- [ ] Parallel vs sequential batches identified?
- [ ] Acceptance criteria listed for Code Agent?

## 2. Phase 1 — Install (Tool Agent)
- [ ] Tool Agent received brief with install command from RESEARCH.md?
- [ ] TOOL_RESULT.md received? → packages installed without conflicts?
- [ ] If conflict → Debug Agent dispatched?

## 3. Phase 2 — Code (Code Agent)
- [ ] Code Agent received brief with: RESEARCH.md + docs/lib/ + skill + Acceptance Criteria?
- [ ] TDD order: failing tests first (RED) → implement (GREEN) → refactor?
- [ ] CODE_RESULT.md received? → tests passing?
- [ ] If failures → Debug Agent dispatched (attempt {N}/3)?

## 4. Phase 3 — UI Validation (UI Validator) — after Code ✅
- [ ] UI Validator received brief with: URLs, states to capture, viewport?
- [ ] UI_VALIDATION.md received?
- [ ] Screenshots present in report? (count > 0)
- [ ] All UI states captured: default, active, error, mobile?
- [ ] All Acceptance Criteria passed? ✅/❌
- [ ] If failures → Debug Agent or Code Agent dispatched?

## 5. Phase 4 — Deploy (Deploy Agent) — after UI Validation ✅
- [ ] Deploy Agent received brief with: branch name, PR template?
- [ ] DEPLOY_RESULT.md received?
- [ ] GitHub PR link in report?
- [ ] CI status: green/pending/red?
- [ ] If CI red → Debug Agent dispatched?

## 6. PLANNER_REPORT.md
- [ ] Summary written (2-3 sentences)?
- [ ] Self-confidence score (1-10) assigned?
- [ ] Evidence section complete: test count, screenshot count, PR link, CI status?
- [ ] Libraries used listed?
- [ ] Issues encountered documented?
- [ ] All 3 evidence files present: PLANNER_REPORT + UI_VALIDATION + DEPLOY_RESULT?

## 7. Handoff to CTO
- [ ] PLANNER_REPORT.md delivered to SLOT-{N}/
- [ ] UI_VALIDATION.md present in SLOT-{N}/
- [ ] DEPLOY_RESULT.md present in SLOT-{N}/
- [ ] CTO notified: "SLOT-{N} complete, ready for reflection"
- [ ] POOL_STATE.md updated: slot → REFLECTING

---

## Red Flags (STOP — investigate immediately)

🔴 RESEARCH.md missing or empty — cannot proceed, notify CTO  
🔴 Tool Agent install failed with unresolvable peer dep conflict  
🔴 Code Agent failed after 3 Debug Agent cycles — escalate to CTO  
🔴 UI Validator returned 0 screenshots — rejected, re-run validation  
🔴 Deploy Agent GitHub push rejected 5 times — notify CTO immediately  
🔴 CI is red and no fix path exists — escalate with evidence  

---

## Circuit Breaker

- MAX 3 Debug Agent iterations per Gold agent failure
- MAX 5 GitHub push retries in Deploy Agent
- Total slot time budget: 120 minutes (notify CTO at 100 min if not deployed)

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
