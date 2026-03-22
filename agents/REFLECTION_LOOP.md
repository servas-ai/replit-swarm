# REFLECTION_LOOP.md — CTO Reflection & Replanning Protocol

## Purpose

Every completed Planner slot produces a `PLANNER_REPORT.md`. The CTO reads it, scores it, and decides: **merge or replan**.

---

## Reflection Trigger

Triggered when:
- Execution Planner delivers `PLANNER_REPORT.md`
- UI Validator delivers `UI_VALIDATION.md`
- Deploy Agent delivers `DEPLOY_RESULT.md`

---

## Scoring Rubric (1–10)

The CTO assigns a **Confidence Score** based on evidence in the report:

| Score | Meaning | Action |
|-------|---------|--------|
| 8–10 | ✅ Excellent: code works, UI validated, deployed | Merge into `MASTER_BRAIN.md` → free slot |
| 6–7 | ⚠️ Good but incomplete: missing tests OR validation | Spawn Debug + UI Validator again with same slot |
| 4–5 | 🔶 Partial: significant gaps, logic errors | Spawn new Execution Planner with refined Task Graph |
| 1–3 | ❌ Failed: wrong approach, hallucinated APIs, deploy failed | Replan from scratch — new Research Planner with better constraints |

---

## Reflection Steps (CTO Checklist)

```
1. Read PLANNER_REPORT.md
   → Extract: confidence (self-reported), evidence list, failures

2. Read UI_VALIDATION.md
   → Check: screenshots attached? Errors listed? All AC passed?

3. Read DEPLOY_RESULT.md
   → Check: GitHub PR link present? CI green? Merge ready?

4. Assign Confidence Score (1-10)

5. Decision:
   IF score ≥ 7:
     → Append to MASTER_BRAIN.md (pattern, library, approach)
     → Mark slot DONE
     → Free slot → next Feature Task

   IF score 4-6:
     → Write refined goal (what went wrong, what to try instead)
     → Spawn new Execution Planner (same RESEARCH.md, new Task Graph)

   IF score 1-3:
     → Write new Feature Task with learnings from failure
     → Spawn new Research Planner (start over with better constraints)
     → Log failure to ERROR_LOG.md
```

---

## MASTER_BRAIN.md Format

Accumulated knowledge from all successful Planner cycles:

```markdown
# MASTER_BRAIN.md — Accumulated Knowledge

## Patterns (sorted by recency)

### [2026-03-22] User Auth with JWT
- Library: `jose` (4.2KB, 200K/wk, TS native)
- Pattern: HTTP-only cookies + refresh token rotation
- Context7 docs: saved in `docs/lib/jose.md`
- GitHub: https://github.com/org/repo/pull/42

### [2026-03-22] Dashboard Charts
- Library: `recharts` (preferred over chart.js for React 19)
- Pattern: SSE for real-time data via Supabase Realtime
```

---

## Anti-Patterns (NEVER do in reflection)

- NEVER approve a report without UI validation screenshots
- NEVER score above 7 if tests are missing
- NEVER merge a report that lacks a GitHub PR link
- NEVER run more than 3 reflection cycles for the same feature (abandon if stuck)
