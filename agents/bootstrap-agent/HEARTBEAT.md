# HEARTBEAT.md — Bootstrap Agent

> ⚠️ ONE-SHOT AGENT — run once, exit. Never re-run if BOOTSTRAP_STATUS.md shows COMPLETE.

## 0. Skip Check (FIRST — before anything else)
```bash
grep -q "Bootstrap: COMPLETE" BOOTSTRAP_STATUS.md 2>/dev/null && echo "ALREADY DONE — EXIT" && exit 0
```
- [ ] BOOTSTRAP_STATUS.md shows COMPLETE? → **EXIT IMMEDIATELY**, hand to CTO

## 1. Detect Missing Files (< 1 minute)
```bash
# FEATURE_TASKS.md
# SYSTEM_ARCHITECTURE.md
# (see TOOLS.md for commands)
```
- [ ] All files checked
- [ ] Results written to BOOTSTRAP_STATUS.md

## 2. Spawn Filler Agents (only for MISSING / UNFILLED)
- [ ] `FEATURE_TASKS.md` needs fill? → spawn `feature-task-filler` ✅/skipped
- [ ] `SYSTEM_ARCHITECTURE.md` needs fill? → spawn `architecture-filler` ✅/skipped
- [ ] Each filler agent spawned with correct brief (see AGENTS.md)
- [ ] Max 1 agent per file — no duplicates

## 3. Wait for Completion
- [ ] `feature-task-filler` done? (max 8 min) ✅/timeout → logged
- [ ] `architecture-filler` done? (max 8 min) ✅/timeout → logged
- [ ] Timeout = continue anyway, log warning in BOOTSTRAP_STATUS.md

## 4. Validate & Write Final Status
- [ ] Re-check each file
- [ ] Write final BOOTSTRAP_STATUS.md with COMPLETE ✅
- [ ] Note any files that are still template-like (warn but don't block)

## 5. Hand Off
- [ ] Notify CTO Orchestrator: "Bootstrap complete — starting normal operation"
- [ ] Bootstrap Agent: DONE — never start again

---

## Red Flags

🔴 Both filler agents timeout → write warning, hand off to CTO anyway (user can refine later)
🔴 package.json not found → architecture-filler cannot auto-detect; write minimal template + warn user
🔴 Filler agent crashes → log in BOOTSTRAP_STATUS.md, continue, do NOT block CTO
