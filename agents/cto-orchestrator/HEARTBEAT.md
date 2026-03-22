# HEARTBEAT.md — CTO Orchestrator

## 0. Context Discovery (MANDATORY on every activation)
- [ ] Read `AGENTS_OVERVIEW.md` — system hierarchy + principles
- [ ] Read `ORCHESTRATION_PROTOCOL.md` — pool rules
- [ ] Read `REFLECTION_LOOP.md` — scoring protocol
- [ ] Read `POOL_STATE.md` — current slot status
- [ ] Read `FEATURE_TASKS.md` — backlog
- [ ] Read `MASTER_BRAIN.md` — what do we already know?

## 1. Pool Health Check
- [ ] Count active slots in `POOL_STATE.md`
- [ ] Count = 20? → OK. Count < 20? → **SPAWN IMMEDIATELY**
- [ ] Any slot running > 200 min? → **KILL + REPLACE NOW**
- [ ] Any slot in ERROR state? → log to `ERROR_LOG.md` + free slot

## 2. Incoming Reports Check
- [ ] Any `SLOT-*/PLANNER_REPORT.md` unreviewed? → **REFLECT NOW**
- [ ] All 3 evidence files present? (PLANNER_REPORT + UI_VALIDATION + DEPLOY_RESULT)
- [ ] If evidence incomplete → hold score, ask Execution Planner to complete

## 3. Reflection (Per Completed Slot)
- [ ] Read PLANNER_REPORT.md — self-confidence, feature summary, test results
- [ ] Read UI_VALIDATION.md — screenshots present? Errors? All AC passed?
- [ ] Read DEPLOY_RESULT.md — GitHub PR link? CI status? Branch name?
- [ ] Assign score 1-10 using REFLECTION_LOOP.md rubric
- [ ] Write REFLECTION.md to slot folder
- [ ] Decision: MERGE → update MASTER_BRAIN / REPLAN → spawn new cycle / ABANDON → log + free

## 4. Dispatch New Slots
- [ ] For each freed/idle slot: pull next task from FEATURE_TASKS.md
- [ ] Write SLOT-{N}/TASK.md with clear, specific goal
- [ ] Dispatch Research Planner
- [ ] Update POOL_STATE.md

## 5. Pool State Update
- [ ] Write updated POOL_STATE.md summary:
  ```
  Active: X/20 | Completed today: Y | Failed: Z
  P0 remaining: N | MASTER_BRAIN entries: M
  ```

---

## Red Flags (STOP — investigate immediately)

🔴 Pool has been < 15 for > 10 minutes  
🔴 Same feature task has been replanned > 3 times  
🔴 DEPLOY_RESULT.md shows CI failure 5+ times in a row  
🔴 UI_VALIDATION.md reports 0 screenshots taken  
🔴 MASTER_BRAIN.md has not grown in > 2 hours  

---

## Circuit Breaker

- MAX 3 reflection cycles per feature task (then ABANDON)
- MAX 5 GitHub push retries per Deploy Agent slot
- MAX 200 min total per Planner slot
