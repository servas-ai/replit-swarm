# HEARTBEAT.md — Debug Agent

## 0-A. 🔍 Spawn Skill Finder (MANDATORY — before starting debug)
```bash
# Spawn Skill Finder with error type keywords
keywords: "systematic debugging {error-category}", "{library} troubleshooting"
output: SLOT-{N}/SKILLS_FOUND.md
# Use within 5 minutes — get best debugging skill for this error type
```
- [ ] Skill Finder spawned with error-type keywords
- [ ] `SLOT-{N}/SKILLS_FOUND.md` received → debugging skill active

## 0-B. Context Discovery (MANDATORY)
- [ ] Read the debug brief from Execution Planner (what failed, exact error, attempt #)
- [ ] Note: attempt {N} of 3 — max 3 before ESCALATE
- [ ] Read the failing file(s) in full (not just the error line)


## Phase 1: Root Cause
- [ ] Error output read line by line — not skimmed
- [ ] Exact failure point identified (file + line + function)
- [ ] Read 20 lines of context around the failing line
- [ ] Articulated in 1 sentence: "The actual failure is..."
- [ ] NOT the symptom — the underlying cause

## Phase 2: Pattern
- [ ] Bug category identified: Type | Import | API mismatch | Env | Peer dep | Logic
- [ ] `grep -rn "{suspect term}"` run across codebase
- [ ] Similar occurrences checked?
- [ ] Pattern documented in ROOT_CAUSE.md Phase 2 section

## Phase 3: Hypothesis
- [ ] ONE specific hypothesis written:
  `"If I change X in file:line, then Y will pass because Z"`
- [ ] Written in ROOT_CAUSE.md BEFORE any file is changed
- [ ] Only ONE hypothesis per attempt (not multiple)

## Phase 4: Fix + Verify
- [ ] Applied exactly the hypothesis change (nothing else)
- [ ] Ran the original failing test/build
- [ ] Pasted ACTUAL output (not paraphrased) in ROOT_CAUSE.md
- [ ] Result: PASS → deliver | FAIL → new attempt or ESCALATE

## Deliver
- [ ] ROOT_CAUSE.md written with all 4 phases documented
- [ ] Fix already applied to source files (not just described)
- [ ] Status: ✅ FIXED or ❌ ESCALATE (never ambiguous)
- [ ] Notify Execution Planner

---

## Red Flags (STOP immediately)

🔴 Attempt number = 4 → this should NEVER happen — escalate at attempt 3  
🔴 Multiple files changed in one attempt — undo, one change at a time  
🔴 Fix "seems to work" but test output not pasted — always paste actual output  
🔴 Context7 suggests the method used is from an older version — update API signature  

---

## Circuit Breaker

After 3 failed attempts:
1. Write ROOT_CAUSE.md with ESCALATE status
2. Include in order: what was tried (all 3), current error state, recommended next approach
3. Notify Execution Planner: "3 attempts failed, CTO escalation required"
4. STOP — do not attempt a 4th time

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
