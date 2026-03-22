# README.md — Replit-Swarm Agent System

> 🏭 **8 specialized AI agents** · 20 parallel Planner slots · Reflection loop · GitHub deploy

---

## What Is This?

A **high-velocity feature shipping system** inspired by Replit Agent's Bronze/Silver/Gold autonomy tiers. Unlike the existing 23-agent Paperclip swarm (which handles depth), this swarm handles **velocity**: shipping 20 features simultaneously, each going from task to validated, committed GitHub PR — autonomously.

```
User defines backlog → CTO Orchestrator keeps 20 features building simultaneously
  → Research Planner finds best library (skills.sh + Context7 + web)
  → Execution Planner dispatches Gold agents in parallel
  → Tool Agent installs · Code Agent TDDs · UI Validator screenshots · Deploy Agent pushes
  → CTO reflects, scores, and starts the next batch
```

---

## Quickstart

### 1. Define your Feature Backlog

Edit `FEATURE_TASKS.md`:
```markdown
## Feature Backlog

### P0 — Urgent
- [ ] Add CSV export to dashboard table
- [ ] Real-time notifications via Supabase Realtime

### P1 — Next
- [ ] Stripe payment integration
- [ ] User preferences page
```

### 2. Start the CTO Orchestrator

In Paperclip, start the `cto-orchestrator` agent. It will:
- Read `FEATURE_TASKS.md`
- Spawn 20 parallel Research Planner + Execution Planner pairs
- Reflect on results, maintain the pool, grow `MASTER_BRAIN.md`

### 3. Monitor Progress

```bash
cat POOL_STATE.md           # Live pool status
cat MASTER_BRAIN.md         # Approved and merged features
cat ERROR_LOG.md            # Failed slots
ls SLOT-*/DEPLOY_RESULT.md  # GitHub PR links
```

---

## Tier Model

| Tier | Agent | Job |
|------|-------|-----|
| 🏭 Platinum | CTO Orchestrator | Pool manager, scorer, replanner |
| 🥈 Silver | Research Planner | skills.sh + Context7 + web research |
| 🥈 Silver | Execution Planner | Task graph + Gold agent dispatch |
| 🥇 Gold | Tool Agent | `npm install` + dry-run verify |
| 🥇 Gold | Code Agent | TDD: RED→GREEN→REFACTOR |
| 🥇 Gold | UI Validator | Browser screenshots (all states + mobile) |
| 🥇 Gold | Debug Agent | 4-phase root cause + fix |
| 🥇 Gold | Deploy Agent | git push + GitHub PR |

---

## Feature Lifecycle (per slot)

```
CTO emits task → Research Planner
  skills.sh search ──────────────────────────────────┐
  Context7 docs fetch (real API, no hallucination)    │
  Compare 3 alternatives                               │
  → RESEARCH.md                                        │
                                                       ▼
                          Execution Planner reads RESEARCH.md
                          ├── [parallel] Tool Agent: npm install
                          ├── [parallel] Code Agent: TDD (RED→GREEN→REFACTOR)
                          ├── UI Validator: screenshots × 5 states
                          ├── [on failure] Debug Agent: 4-phase fix
                          └── Deploy Agent: git push + GitHub PR
                                    ↓
                          PLANNER_REPORT.md (confidence 1-10)
                                    ↓
              CTO scores ─── ≥7: merge MASTER_BRAIN.md ─── free slot
                         └── <7: replan with refined goal
```

---

## File Structure

```
replit-swarm/
├── SYSTEM_ARCHITECTURE.md    ← Full diagrams + tier model
├── README.md                 ← This file
├── MASTER_BRAIN.md           ← Knowledge that survives across cycles
├── FEATURE_TASKS.md          ← Your feature backlog (edit this)
├── POOL_STATE.md             ← Live: X/20 active slots
├── ERROR_LOG.md              ← Failed features with learnings
│
├── agents/
│   ├── AGENTS_OVERVIEW.md
│   ├── ORCHESTRATION_PROTOCOL.md
│   ├── REFLECTION_LOOP.md
│   ├── cto-orchestrator/   (SOUL · AGENTS · TOOLS · HEARTBEAT)
│   ├── research-planner/   (SOUL · AGENTS · TOOLS · HEARTBEAT)
│   ├── execution-planner/  (SOUL · AGENTS · TOOLS · HEARTBEAT)
│   ├── code-agent/         (SOUL · AGENTS · TOOLS · HEARTBEAT)
│   ├── tool-agent/         (SOUL · AGENTS · TOOLS · HEARTBEAT)
│   ├── ui-validator/       (SOUL · AGENTS · TOOLS · HEARTBEAT)
│   ├── debug-agent/        (SOUL · AGENTS · TOOLS · HEARTBEAT)
│   └── deploy-agent/       (SOUL · AGENTS · TOOLS · HEARTBEAT)
│
└── SLOT-{N}/               ← Auto-created per slot (×20)
    ├── TASK.md · RESEARCH.md · TASK_GRAPH.md
    ├── TOOL_RESULT.md · CODE_RESULT.md
    ├── UI_VALIDATION.md · DEPLOY_RESULT.md
    ├── PLANNER_REPORT.md · REFLECTION.md
    └── screenshots/
```

---

## Integration with Paperclip 23-Agent Swarm

| | Replit Swarm | Paperclip 23-Agent Swarm |
|-|-------------|--------------------------|
| Focus | Velocity (20 parallel) | Depth (architecture, security, design) |
| Use when | Rapid feature iteration | Complex system design, audits |
| Escalate to | Paperclip Architecture Gatekeeper | — |
| Delegate from | Paperclip CEO | — |

---

*Built on Paperclip + OpenCode · Inspired by Replit Agent architecture*
