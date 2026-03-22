# HEARTBEAT.md — Research Planner

## 0-A. 🔍 Spawn Skill Finder (MANDATORY — before any work)
```bash
# Spawn Skill Finder sub-agent with keywords from TASK.md
# Find best skills for this specific research task
keywords: "{feature-type} research", "{library-category} comparison"
output: SLOT-{N}/SKILLS_FOUND.md
# Max 5 minutes — wait for SKILLS_FOUND.md before continuing
```
- [ ] Skill Finder spawned with 2-3 task-specific keywords
- [ ] `SLOT-{N}/SKILLS_FOUND.md` received
- [ ] Primary recommended skill noted for use in this session

## 0-B. Context Discovery
- [ ] Read `SLOT-{N}/TASK.md` — what is the feature goal?
- [ ] Read `../AGENTS_OVERVIEW.md` — system rules
- [ ] Read `MASTER_BRAIN.md` — any prior patterns for this feature type?
- [ ] Read `docs/lib/` index — which Context7 docs already exist?


## 1. Identity Check
- [ ] `GET /api/agents/me`
- [ ] Confirm slot assignment from CTO (POOL_STATE.md)

## 2. skills.sh Search (ALWAYS first)
- [ ] `skills search "{primary keyword}"`
- [ ] `skills search "{secondary keyword}"`
- [ ] Found relevant skill? Record name + source in scratch notes
- [ ] No skill found? Proceed to library research

## 3. Library Discovery
- [ ] Identify 3 candidate libraries for the feature
- [ ] Check npmtrends comparison (agent-browser screenshot)
- [ ] `npm info {pkg}` for all 3: version, last publish, size

## 4. Package Evaluation (ALL criteria — no exceptions)
- [ ] Last published < 6 months? ✅/❌
- [ ] Weekly downloads > 10K? ✅/❌
- [ ] TypeScript built-in? ✅/❌
- [ ] Bundle size < 50KB gzip? ✅/❌
- [ ] License: MIT or Apache 2.0? ✅/❌
- [ ] `npm install --dry-run` → no peer dep conflicts? ✅/❌
- [ ] GitHub stars > 1K? ✅/❌

## 5. Context7 Docs Fetch (MANDATORY for recommended library)
- [ ] `mcp context7 resolve-library-id "{library}"`
- [ ] `mcp context7 get-library-docs {id} "{feature topic}" > docs/lib/{lib}.md`
- [ ] Confirm file saved and non-empty

## 6. Write RESEARCH.md
- [ ] Skills section filled (skill name, source, what it covers)
- [ ] Comparison table: all 7 criteria × 3 libraries
- [ ] Recommendation stated clearly with 2+ reasons
- [ ] Integration section: npm install command + minimal code snippet
- [ ] Context7 docs path included
- [ ] "For Execution Planner" section complete

## 7. Handoff
- [ ] RESEARCH.md written to `SLOT-{N}/RESEARCH.md`
- [ ] Update `POOL_STATE.md`: slot → EXECUTING
- [ ] Notify CTO Orchestrator: "Research complete, SLOT-{N} ready"

---

## Red Flags (STOP — do not deliver)

🔴 Recommended library fails any mandatory evaluation criterion  
🔴 Context7 docs returned empty or could not resolve library  
🔴 Only 1-2 alternatives found — search more before delivering  
🔴 `npm install --dry-run` shows peer dep conflict with mandated stack  
🔴 TASK.md is missing or ambiguous — escalate to CTO before proceeding  

---

## Circuit Breaker

- MAX 3 search attempts per criterion before accepting best available
- If no library passes all criteria → deliver RESEARCH.md with explicit "No perfect fit" note + best available option with caveats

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
