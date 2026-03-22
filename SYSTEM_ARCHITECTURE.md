# SYSTEM_ARCHITECTURE.md — Replit-Swarm Agent System

> Built on: Paperclip + OpenCode
> Inspired by: Replit Agent Bronze/Silver/Gold autonomy tiers

---

## Full Architecture Diagram

```mermaid
graph TD
    USER["👤 User / Board<br/><i>Provides Feature Backlog</i>"]
    CTO["🏭 CTO Orchestrator<br/><b>Platinum Tier</b><br/>Maintains 20 active Planner Slots<br/>Scores 1-10 · Reflection Loop"]
    BRAIN["📚 MASTER_BRAIN.md<br/><i>Accumulated Knowledge</i>"]

    subgraph Slot["🔄 Planner Slot (×20 parallel)"]
        direction TB
        RP["🔬 Research Planner<br/><b>Silver Tier</b><br/>skills.sh · Context7 · Web<br/>→ RESEARCH.md"]
        EP["⚙️ Execution Planner<br/><b>Silver Tier</b><br/>Task Graph · Dispatch<br/>→ PLANNER_REPORT.md"]
    end

    subgraph Gold["🥇 Gold-Tier Agents (×2-3 per slot)"]
        direction LR
        TA["📦 Tool Agent<br/>npm install · dry-run · verify"]
        CA["💻 Code Agent<br/>TDD: RED→GREEN→REFACTOR<br/>Context7 · skills"]
        UI["📸 UI Validator<br/>Browser screenshots<br/>All states · Mobile + Desktop"]
        DA["🐛 Debug Agent<br/>4-Phase Protocol<br/>Root Cause → Fix"]
        DEP["🚀 Deploy Agent<br/>git push feature branch<br/>GitHub PR · CI check"]
    end

    USER -->|"Feature Backlog"| CTO
    CTO -->|"Feature Task"| RP
    RP -->|"RESEARCH.md"| EP

    EP -->|"1. Install brief"| TA
    EP -->|"2. Code brief + RESEARCH.md + docs/"| CA
    TA -.->|"TOOL_RESULT.md ✅ → unblock"| CA
    CA -->|"CODE_RESULT.md"| EP

    EP -->|"3. Validate brief + URLs"| UI
    UI -->|"UI_VALIDATION.md + screenshots"| EP

    EP -->|"on failure"| DA
    DA -->|"ROOT_CAUSE.md + fix"| EP

    EP -->|"4. Deploy brief (after UI ✅)"| DEP
    DEP -->|"DEPLOY_RESULT.md + PR link"| EP

    EP -->|"PLANNER_REPORT.md"| CTO
    UI -->|"UI_VALIDATION.md"| CTO
    DEP -->|"DEPLOY_RESULT.md"| CTO

    CTO -->|"Score ≥ 7 → merge"| BRAIN
    CTO -->|"Score < 7 → replan"| RP
    CTO -->|"Score 1-3 → new task"| CTO

    style CTO fill:#1a1a2e,color:#e0e0ff
    style RP fill:#16213e,color:#a0c4ff
    style EP fill:#0f3460,color:#a0c4ff
    style TA fill:#2d1b69,color:#d4aaff
    style CA fill:#2d1b69,color:#d4aaff
    style UI fill:#1b3a1b,color:#afffaf
    style DA fill:#3a1b1b,color:#ffaaaa
    style DEP fill:#3a2d1b,color:#ffd4aa
    style BRAIN fill:#1b2d3a,color:#aacfff
    style USER fill:#2d2d2d,color:#ffffff
```

---

## Sequence Diagram — One Planner Slot Lifecycle

```mermaid
sequenceDiagram
    participant CTO as 🏭 CTO Orchestrator
    participant RP as 🔬 Research Planner
    participant EP as ⚙️ Execution Planner
    participant TA as 📦 Tool Agent
    participant CA as 💻 Code Agent
    participant UI as 📸 UI Validator
    participant DA as 🐛 Debug Agent
    participant DEP as 🚀 Deploy Agent

    CTO->>RP: Feature Task (TASK.md)
    RP->>RP: skills.sh search
    RP->>RP: Context7 fetch docs
    RP->>RP: Compare 3 libraries
    RP->>EP: RESEARCH.md

    EP->>EP: Build TASK_GRAPH.md

    par Parallel batch
        EP->>TA: Install brief
        EP->>CA: Write failing tests (RED)
    end

    TA-->>CA: TOOL_RESULT.md ✅ (unblock)
    CA->>CA: Implement (GREEN → REFACTOR)
    CA-->>EP: CODE_RESULT.md

    EP->>UI: Validate brief (URLs, ACs)
    UI->>UI: Browser screenshots × 5 states
    UI-->>EP: UI_VALIDATION.md ✅

    alt UI ❌
        EP->>DA: Debug brief + error
        DA-->>EP: ROOT_CAUSE.md + fix
        EP->>UI: Re-validate
    end

    EP->>DEP: Deploy brief
    DEP->>DEP: git push feature/{slug}
    DEP->>DEP: gh pr create
    DEP-->>EP: DEPLOY_RESULT.md + PR link

    EP->>CTO: PLANNER_REPORT.md (confidence 1-10)
    CTO->>CTO: Score + Reflect
    CTO-->>CTO: Score ≥ 7 → MASTER_BRAIN.md
    CTO-->>RP: Score < 7 → Replan
```

---

## Bronze / Silver / Gold / Platinum Tiers

| Tier | Agent | Pool | Autonomy Duration |
|------|-------|------|-----------------|
| 🏭 Platinum | CTO Orchestrator | 1 eternal | Infinite loop |
| 🥈 Silver | Research Planner | ≤20 parallel | ~30-60 min |
| 🥈 Silver | Execution Planner | ≤20 parallel | ~60-120 min |
| 🥇 Gold | Code Agent | 1-2 per EP | ~30-60 min |
| 🥇 Gold | Tool Agent | 1 per EP | ~5-10 min |
| 🥇 Gold | UI Validator | 1 per EP | ~15-30 min |
| 🥇 Gold | Debug Agent | on-demand | ~10-20 min per attempt |
| 🥇 Gold | Deploy Agent | 1 per cycle | ~5-15 min |

---

## Pool Management Rules

| Rule | Value |
|------|-------|
| Target active planners | 20 |
| Max slot duration | 200 min |
| Max Debug Agent attempts | 3 |
| Max Deploy retries | 5 |
| Reflection scoring | 1-10 |
| Replan threshold | score < 7 |
| Abandon threshold | score < 4 (after 3 cycles) |

---

## Integration with Existing 23-Agent Paperclip Swarm

The existing 23-agent swarm handles **deep feature development** (UX research, design, full QA pipeline, security audits, kubernetes). The Replit Swarm handles **high-throughput feature shipping** with 20 simultaneous lightweight build cycles.

```
Existing Paperclip Swarm (depth)
  CEO → Gatekeeper → Feature Orchestrator → (23 specialists)
  Use for: complex features, architecture decisions, full design cycles

Replit Swarm (velocity)
  CTO Orchestrator → 20 Planner Slots → Gold agents
  Use for: shipping features fast, parallel exploration, rapid iteration
```

The two systems are **complementary**: Replit Swarm can escalate to the Paperclip Architecture Gatekeeper for complex decisions, and the Paperclip CEO can delegate rapid-iteration tasks to the Replit CTO Orchestrator.

---

## File Structure

```
replit-swarm/
├── SYSTEM_ARCHITECTURE.md      ← This file
├── README.md                   ← Quick start
├── MASTER_BRAIN.md             ← Accumulated knowledge (grows over time)
├── FEATURE_TASKS.md            ← Feature backlog (P0/P1/P2)
├── POOL_STATE.md               ← Live pool status (20 slots)
├── ERROR_LOG.md                ← Failed/abandoned slots
│
├── agents/
│   ├── AGENTS_OVERVIEW.md      ← Tier model + hierarchy
│   ├── ORCHESTRATION_PROTOCOL.md  ← Pool rules
│   ├── REFLECTION_LOOP.md         ← Scoring protocol
│   │
│   ├── cto-orchestrator/       ← Platinum tier
│   ├── research-planner/       ← Silver tier
│   ├── execution-planner/      ← Silver tier
│   ├── code-agent/             ← Gold tier
│   ├── tool-agent/             ← Gold tier
│   ├── ui-validator/           ← Gold tier
│   ├── debug-agent/            ← Gold tier
│   └── deploy-agent/           ← Gold tier
│
└── SLOT-{N}/                   ← Per-slot working directory (×20)
    ├── TASK.md                 ← Feature task card
    ├── RESEARCH.md             ← Research Planner output
    ├── TASK_GRAPH.md           ← Execution Planner task plan
    ├── TOOL_RESULT.md          ← Tool Agent output
    ├── CODE_RESULT.md          ← Code Agent output
    ├── UI_VALIDATION.md        ← UI Validator output + screenshots
    ├── DEPLOY_RESULT.md        ← Deploy Agent output
    ├── PLANNER_REPORT.md       ← Execution Planner summary
    ├── REFLECTION.md           ← CTO scoring + decision
    └── screenshots/            ← UI Validator screenshots
```
