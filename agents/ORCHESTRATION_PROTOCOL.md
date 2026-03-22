# ORCHESTRATION_PROTOCOL.md — CTO Orchestrator Pool Management

## Goal: Maintain Exactly 20 Active Planner Slots at All Times

---

## Slot States

| State | Meaning |
|-------|---------|
| `IDLE` | Slot available — spawn a new Planner immediately |
| `RESEARCHING` | Research Planner running in this slot |
| `EXECUTING` | Execution Planner running, Gold agents active |
| `VALIDATING` | UI Validator running — awaiting screenshots |
| `DEPLOYING` | Deploy Agent pushing to GitHub |
| `REFLECTING` | CTO reviewing PLANNER_REPORT.md |
| `DONE` | Slot complete — move to REFLECTING then reset to IDLE |

---

## Pool Management Rules

1. **Startup**: Spawn 20 Planner pairs (Research + Execution) simultaneously, each with a unique Feature Task from the backlog.
2. **On slot completion**: Slot transitions DONE → REFLECTING → IDLE within 60 seconds.
3. **On slot failure**: If a Planner exceeds max duration (200 min) without delivering PLANNER_REPORT.md → kill slot, mark `TIMEOUT`, spawn replacement immediately.
4. **Never idle**: If no features remain in backlog → spawn Research Planner in "explore mode" (search for improvements to existing codebase).
5. **Max parallel** per CTO: 20 Planner slots. Each slot runs one Research + one Execution Planner sequentially.

---

## Slot Lifecycle

```
IDLE
  └─▶ CTO emits Feature Task
        └─▶ RESEARCHING (Research Planner active)
              └─▶ RESEARCH.md delivered
                    └─▶ EXECUTING (Execution Planner + Gold agents)
                          ├─▶ VALIDATING (UI Validator)
                          └─▶ DEPLOYING (Deploy Agent)
                                └─▶ DONE
                                      └─▶ REFLECTING (CTO scores)
                                            └─▶ IDLE (next task)
```

---

## Spawn Command (Pseudo)

```bash
# CTO dispatches a new planner pair
paperclip dispatch research-planner \
  --goal "$(cat FEATURE_TASKS.md | head -1)" \
  --slot $SLOT_ID \
  --timeout 200min

# Execution Planner starts automatically when RESEARCH.md is delivered
```

---

## Circuit Breaker

- Max **3 Debug Agent iterations** per task before escalating to CTO
- Max **200 minutes** per Planner slot
- Max **5 retries** for Deploy Agent (GitHub push conflicts)
- On CTO score < 4 → **abandon task**, log to ERROR_LOG.md, free slot

---

## Backlog Format (`FEATURE_TASKS.md`)

```markdown
## Feature Backlog (ordered by priority)

### P0 — In Progress
- [SLOT-01] User authentication flow (JWT + refresh tokens)

### P1 — Queued
- [ ] Dashboard chart component (real-time updates)
- [ ] CSV export functionality

### P2 — Research Phase
- [ ] Payment integration (Stripe Elements)
```
