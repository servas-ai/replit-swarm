# HEARTBEAT.md — Simple CTO

## Activation Checklist

- [ ] Read `FEATURE_TASKS.md` → pick next unchecked P0/P1 task
- [ ] Read `MASTER_BRAIN.md` → relevant prior pattern? (skip research if score ≥ 8)
- [ ] Write `SLOT-01/TASK.md` with feature goal
- [ ] Spawn **Research Planner** → wait for `SLOT-01/RESEARCH.md`
- [ ] Spawn **Execution Planner** → wait for reports
- [ ] Check `SLOT-01/UI_VALIDATION.md` — screenshots present + ✅ PASS?
- [ ] Check `SLOT-01/DEPLOY_RESULT.md` — GitHub PR link present?
- [ ] Assign score 1-10 → write `SLOT-01/REFLECTION.md`
- [ ] Score ≥ 7: append to `MASTER_BRAIN.md`
- [ ] Score < 7: write refined goal → replan (max 3x per feature)
- [ ] Mark task ✅ in `FEATURE_TASKS.md` → move to Completed
- [ ] Pick next task → loop

## Red Flags
🔴 No screenshots in UI_VALIDATION.md → do not score ≥ 7  
🔴 No PR link in DEPLOY_RESULT.md → do not score ≥ 7  
🔴 Same feature replanned > 3 times → ABANDON, log, move on  
