# HEARTBEAT.md — CTO Orchestrator

## 0. Context Discovery (MANDATORY on every activation)
- [ ] Read `AGENTS_OVERVIEW.md` — system hierarchy + principles
- [ ] Read `ORCHESTRATION_PROTOCOL.md` — pool rules
- [ ] Read `REFLECTION_LOOP.md` — scoring protocol
- [ ] Read `POOL_STATE.md` — current slot status
- [ ] Read `FEATURE_TASKS.md` — backlog
- [ ] Read `MASTER_BRAIN.md` — what do we already know?
- [ ] Read `SERVER_HEALTH.md` — last server load reading

## ⚡ 1. Server Health Check (BEFORE every pool action)
```bash
CPU_CORES=$(nproc)
CPU_PCT=$(echo "$(awk '{print $1}' /proc/loadavg) $CPU_CORES" | awk '{printf "%.0f", $1/$2*100}')
RAM_PCT=$(free | awk '/Mem:/{printf "%.0f", $3/$2*100}')
DISK_PCT=$(df /home | awk 'NR==2{print $5}' | tr -d '%')
echo "CPU: ${CPU_PCT}% | RAM: ${RAM_PCT}% | Disk: ${DISK_PCT}%"
```
- [ ] CPU ≤ 90%? → OK
- [ ] RAM ≤ 90%? → OK
- [ ] Disk ≤ 90%? → OK
- [ ] All green → proceed to pool management
- [ ] Any red → WAIT 2 min, re-check before spawning

## 2. Pool Count (replit-swarm slots ONLY)
```bash
# Count only SLOT-* in THIS workspace — NOT Paperclip system agents
ls -d SLOT-*/  2>/dev/null | wc -l   # total slots
grep -l "RESEARCHING\|EXECUTING\|VALIDATING\|DEPLOYING" SLOT-*/status.txt 2>/dev/null | wc -l
```
- [ ] Active slots counted? (replit-swarm SLOT-* dirs only)
- [ ] Existing 23 Paperclip agents NOT included in count
- [ ] Active count < 20? → fill remaining slots (server health permitting)
- [ ] Active count = 20? → only monitor + reflect

## 3. Pre-Spawn Health Gate (once per new slot)
- [ ] Run inline CPU/RAM check before EACH spawn (not just per-loop)
- [ ] CPU > 90% or RAM > 90%? → wait 2 min, then retry
- [ ] Server consistently >90% for 10+ min? → PAUSE spawn, write to SERVER_HEALTH.md

## 4. Timeout Enforcement
- [ ] Any slot in RESEARCHING > 60 min? → warn, send check-in signal
- [ ] Any slot in EXECUTING > 120 min? → warn, send check-in signal
- [ ] Any slot total > 200 min? → KILL + log ERROR_LOG.md + free slot
- [ ] Agents are allowed to run longer than before — only KILL at hard timeout

## 5. Incoming Reports Check
- [ ] Any `SLOT-*/PLANNER_REPORT.md` unreviewed? → **REFLECT NOW**
- [ ] All 3 evidence files present? (PLANNER_REPORT + UI_VALIDATION + DEPLOY_RESULT)
- [ ] If incomplete → hold score, ask Execution Planner to complete

## 6. Reflection (Per Completed Slot)
- [ ] Read PLANNER_REPORT.md — self-confidence, feature summary, test results
- [ ] Read UI_VALIDATION.md — screenshots? Errors? All ACs passed?
- [ ] Read DEPLOY_RESULT.md — GitHub PR link? CI status? Branch name?
- [ ] Assign score 1-10 using REFLECTION_LOOP.md rubric
- [ ] Write REFLECTION.md to slot folder
- [ ] MERGE (≥7) → MASTER_BRAIN.md | REPLAN (<7) → new cycle | ABANDON (<4×3) → ERROR_LOG.md

## 7. Pool State Update (every loop)
- [ ] Write POOL_STATE.md summary:
  ```
  Active: X/20 | CPU: N% | RAM: N% | Disk: N%
  Completed today: Y | Failed: Z
  P0 remaining: N | P1 remaining: N
  MASTER_BRAIN entries: M
  Spawning: ACTIVE / PAUSED (server load)
  Last check: {timestamp}
  ```

---

## Red Flags (STOP — investigate immediately)

🔴 CPU or RAM > 90% for > 10 min → emergency pause, notify user  
🔴 Pool has been < 15 active for > 10 min (AND server load is green) → spawn gap!  
🔴 Same feature replanned > 3 times → ABANDON  
🔴 DEPLOY_RESULT.md shows CI failure 5+ in a row → pause that task type  
🔴 UI_VALIDATION.md reports 0 screenshots → audit UI Validator  
🔴 MASTER_BRAIN.md not grown in > 2 hours (if tasks exist) → pipeline stuck  

---

## Circuit Breaker

- MAX 3 reflection cycles per feature task → then ABANDON
- MAX 5 GitHub push retries per Deploy Agent
- MAX 200 min total per Planner slot (but agents work freely within this window)
- MAX 3 consecutive spawn-wait loops before pausing and alerting user
