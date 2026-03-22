# AGENTS_OVERVIEW.md — Replit-Swarm Agent System

> Version: 1.0 · 2026-03-22
> 8 Agents · 4 Tiers · Reflection Loop · 20 parallel Planner slots

---

## Tier Model

| Tier | Agent | Parallel Slots | Autonomy |
|------|-------|---------------|----------|
| 🏭 Platinum | CTO Orchestrator | 1 (eternal loop) | Maintains pool, scores, replans |
| 🥈 Silver | Research Planner | up to 10 per CTO slot | Multi-step research pipeline |
| 🥈 Silver | Execution Planner | up to 10 per CTO slot | Task Graph + Gold dispatch |
| 🥇 Gold | Code Agent | 1-2 per Execution Planner | Write code, TDD |
| 🥇 Gold | Tool Agent | 1 per Execution Planner | Install packages, provision |
| 🥇 Gold | Debug Agent | on-demand | 4-phase root cause |
| 🥇 Gold | UI Validator | 1 per Execution Planner (after code) | Browser screenshots + validation |
| 🥇 Gold | Deploy Agent | 1 per cycle | Git push to GitHub |

---

## Hierarchy

```
CTO Orchestrator (Platinum)
  └─ [×20 parallel Planner Slots]
       ├─ Research Planner (Silver)
       │    ├─ context7 → library docs
       │    ├─ skills.sh → best skill per feature
       │    └─ web search → compare alternatives
       │         └─▶ RESEARCH.md
       └─ Execution Planner (Silver)
            ├─ reads RESEARCH.md
            ├─ builds TASK_GRAPH.md
            └─ dispatches Gold agents
                 ├─ Tool Agent      → installs packages
                 ├─ Code Agent      → writes code + tests (TDD)
                 ├─ UI Validator    → browser screenshots + checks
                 ├─ Debug Agent     → on failure: root cause + fix
                 └─ Deploy Agent    → git push to GitHub
                      └─▶ PLANNER_REPORT.md (confidence 1-10)
                            └─▶ CTO Orchestrator
                                  ├─ score ≥ 7 → merge MASTER_BRAIN.md
                                  └─ score < 7 → replan + new slot
```

---

## Feature Lifecycle (Per Planner Slot)

```
 1. CTO emits Feature Task → Research Planner
 2. Research Planner → skills.sh search
 3. Research Planner → context7 fetch docs
 4. Research Planner → web compare top 3
 5. Research Planner → RESEARCH.md
 6. Execution Planner reads RESEARCH.md
 7. Execution Planner builds TASK_GRAPH.md
 8. Tool Agent installs packages
 9. Code Agent writes code + tests (TDD)
10. UI Validator → browser screenshots → UI_VALIDATION.md
11. Debug Agent → ROOT_CAUSE.md (if failures)
12. Deploy Agent → git push feature branch to GitHub
13. Execution Planner → PLANNER_REPORT.md (confidence 1-10)
14. CTO scores → merge/replan
```

---

## Agent Config (4 Files Each)

| File | Contents |
|------|----------|
| `SOUL.md` | Persona, posture, voice, anti-patterns |
| `AGENTS.md` | Role, workflow, reporting chain |
| `TOOLS.md` | Skills (inline), commands, deliverable templates |
| `HEARTBEAT.md` | Execution checklist, red flags, circuit breaker |

---

## Core Principles

1. **Research before code** — no execution without RESEARCH.md
2. **TDD Iron Law** — no production code without a failing test
3. **UI Validation mandatory** — screenshots before deploy
4. **Evidence first** — confidence score + proof in every PLANNER_REPORT.md
5. **Circuit Breaker** — max 3 debug iterations per failure, then escalate to CTO
6. **Anti-Hallucination** — STOP-CHECK-DELIVER before every handoff
