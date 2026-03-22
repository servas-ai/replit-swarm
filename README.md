# 🏭 Replit Swarm — Multi-Tier AI Agent Orchestration

> **9 specialized agents · 20 parallel slots · Reflection loop · GitHub deploy**
> Built on Paperclip + OpenCode · Inspired by Replit Agent architecture

---

## Architecture Overview

```mermaid
graph TD
    USER(["👤 User\nFeature Backlog"])
    CTO["🏭 CTO Orchestrator\n━━━━━━━━━━━━━━\nPlatinum Tier\nMaintains 20 slots\nScores 1–10\nReflection Loop"]
    BRAIN[("📚 MASTER_BRAIN.md\nAccumulated Knowledge")]
    ERROR[("📋 ERROR_LOG.md")]

    subgraph SLOT["🔄 Planner Slot ×20 (parallel)"]
        direction TB
        SF1["🔍 Skill Finder\n5-min sub-agent\nskills search → install"]
        RP["🔬 Research Planner\nSilver Tier\nskills.sh · Context7 · Web\n→ RESEARCH.md"]
        SF2["🔍 Skill Finder\n5-min sub-agent"]
        EP["⚙️ Execution Planner\nSilver Tier\nTask Graph · Dispatch\n→ PLANNER_REPORT.md"]
        SF1 --> RP --> SF2 --> EP
    end

    subgraph GOLD["🥇 Gold-Tier Agents"]
        direction LR
        TA["📦 Tool Agent\nnpm install\ndry-run · verify"]
        CA["💻 Code Agent\nTDD\nRED→GREEN→REFACTOR\nContext7 API"]
        UI["📸 UI Validator\nBrowser screenshots\nAll states\nMobile + Desktop"]
        DA["🐛 Debug Agent\n4-Phase Protocol\nRoot Cause\nMax 3 attempts"]
        DEP["🚀 Deploy Agent\ngit push feature/…\ngh pr create\nCI check"]
    end

    USER -->|"Feature Task"| CTO
    CTO -->|"SLOT-N/TASK.md"| SF1

    EP -->|"1. Install brief"| TA
    EP -->|"2. Code brief + docs/"| CA
    TA -.->|"TOOL_RESULT ✅"| CA
    CA -->|"CODE_RESULT.md"| EP
    EP -->|"3. Validate brief"| UI
    UI -->|"UI_VALIDATION.md ✅"| EP
    EP -->|"on failure"| DA
    DA -->|"ROOT_CAUSE.md + fix"| EP
    EP -->|"4. Deploy brief"| DEP
    DEP -->|"DEPLOY_RESULT.md + PR"| EP
    EP -->|"PLANNER_REPORT.md"| CTO

    CTO -->|"Score ≥ 7\nMerge"| BRAIN
    CTO -->|"Score < 7\nReplan"| SF1
    CTO -->|"Score < 4 ×3\nAbandon"| ERROR

    style CTO fill:#1a1a2e,color:#e0e0ff,stroke:#7070ff
    style RP fill:#16213e,color:#a0c4ff,stroke:#4488ff
    style EP fill:#0f3460,color:#a0c4ff,stroke:#4488ff
    style SF1 fill:#2d2d1b,color:#ffffa0,stroke:#cccc00
    style SF2 fill:#2d2d1b,color:#ffffa0,stroke:#cccc00
    style TA fill:#2d1b69,color:#d4aaff,stroke:#8855ff
    style CA fill:#2d1b69,color:#d4aaff,stroke:#8855ff
    style UI fill:#1b3a1b,color:#afffaf,stroke:#44ff44
    style DA fill:#3a1b1b,color:#ffaaaa,stroke:#ff4444
    style DEP fill:#3a2d1b,color:#ffd4aa,stroke:#ff8844
    style BRAIN fill:#1b2d3a,color:#aacfff,stroke:#4488ff
    style ERROR fill:#2d1b1b,color:#ffaaaa,stroke:#ff4444
    style USER fill:#2d2d2d,color:#ffffff,stroke:#888
```

---

## Feature Lifecycle (per Slot)

```mermaid
sequenceDiagram
    participant CTO as 🏭 CTO
    participant SF as 🔍 Skill Finder
    participant RP as 🔬 Research Planner
    participant EP as ⚙️ Execution Planner
    participant TA as 📦 Tool Agent
    participant CA as 💻 Code Agent
    participant UI as 📸 UI Validator
    participant DA as 🐛 Debug Agent
    participant DEP as 🚀 Deploy Agent

    CTO->>SF: Spawn (with keywords)
    SF-->>RP: SKILLS_FOUND.md ✅
    RP->>RP: Context7 + Web research
    RP-->>EP: RESEARCH.md

    EP->>SF: Spawn (implementation keywords)
    SF-->>EP: SKILLS_FOUND.md ✅
    EP->>EP: Build TASK_GRAPH.md

    par Parallel
        EP->>TA: Install brief
        EP->>CA: Write failing tests (RED)
    end
    TA-->>CA: TOOL_RESULT.md ✅
    CA->>CA: GREEN → REFACTOR
    CA-->>EP: CODE_RESULT.md

    EP->>UI: Validate brief
    UI->>UI: Screenshots × 5 states
    UI-->>EP: UI_VALIDATION.md ✅

    alt UI ❌ — fails
        EP->>DA: Debug brief + error
        DA-->>EP: ROOT_CAUSE.md + fix
        EP->>UI: Re-validate
    end

    EP->>DEP: Deploy brief
    DEP->>DEP: git checkout -b feature/…
    DEP->>DEP: gh pr create
    DEP-->>CTO: DEPLOY_RESULT.md + PR link

    CTO->>CTO: Score 1-10
    alt Score ≥ 7
        CTO-->>CTO: Merge → MASTER_BRAIN.md
    else Score < 7
        CTO-->>RP: Replan with refined goal
    end
```

---

## Tier Model

```mermaid
graph LR
    P["🏭 Platinum\nCTO Orchestrator\n1 eternal instance\nPool of 20 slots"]
    S["🥈 Silver\nResearch Planner\nExecution Planner\n≤20 parallel pairs"]
    SF["🔍 Skill Scout\nSkill Finder\nSub-agent, spawned\nby any agent"]
    G["🥇 Gold\nCode · Tool · UI Validator\nDebug · Deploy\n2-3 per active slot"]

    P -->|"dispatches"| S
    S -->|"spawns first"| SF
    S -->|"dispatches"| G
    SF -.->|"returns\nSKILLS_FOUND.md"| S

    style P fill:#1a1a2e,color:#e0e0ff
    style S fill:#16213e,color:#a0c4ff
    style SF fill:#2d2d1b,color:#ffffa0
    style G fill:#2d1b69,color:#d4aaff
```

---

## Quickstart

### 1. Define your Feature Backlog

Edit `FEATURE_TASKS.md`:
```markdown
## P0 — Urgent
- [ ] Real-time dashboard with Supabase Realtime
- [ ] Stripe payment integration

## P1 — Next
- [ ] CSV export for data tables
- [ ] User preferences page
```

### 2. Start the CTO Orchestrator in Paperclip

The CTO will automatically:
- Fill up to 20 parallel Planner Slots
- At each slot: Spawn Skill Finder → Research Planner → Execution Planner → Gold Agents
- Score each result 1-10, merge to `MASTER_BRAIN.md` if  ≥ 7, else replan

### 3. Monitor

```bash
cat POOL_STATE.md                        # Live pool status
cat MASTER_BRAIN.md                      # Shipped & approved features
ls SLOT-*/DEPLOY_RESULT.md              # GitHub PR links
cat ERROR_LOG.md                         # Failed/abandoned slots
```

---

## Agent Overview

| Tier | Agent | Job | Max Time |
|------|-------|-----|---------|
| 🏭 Platinum | CTO Orchestrator | Pool manager · scorer · replanner | ∞ |
| 🥈 Silver | Research Planner | skills.sh + Context7 + Web → RESEARCH.md | 60 min |
| 🥈 Silver | Execution Planner | Task Graph + Gold dispatch → PLANNER_REPORT.md | 120 min |
| 🔍 Scout | Skill Finder | `skills search` → SKILLS_FOUND.md | **5 min** |
| 🥇 Gold | Tool Agent | `npm install` dry-run + verify | 10 min |
| 🥇 Gold | Code Agent | TDD: RED→GREEN→REFACTOR + Context7 API | 60 min |
| 🥇 Gold | UI Validator | Browser screenshots all states + mobile | 30 min |
| 🥇 Gold | Debug Agent | 4-phase root cause, max 3 attempts | 20 min |
| 🥇 Gold | Deploy Agent | `git push feature/…` + `gh pr create` | 15 min |

---

## Pool Rules

| Rule | Value |
|------|-------|
| Active planner pairs (target) | **20** |
| Slot timeout | 200 min |
| Debug Agent max attempts | 3 |
| Deploy push retries | 5 |
| Merge threshold | score ≥ 7 |
| Replan threshold | score 4–6 |
| Abandon threshold | score < 4 × 3 cycles |

---

## File Structure

```
replit-swarm/
├── README.md                     ← This file
├── SYSTEM_ARCHITECTURE.md        ← Detailed Mermaid diagrams
├── FEATURE_TASKS.md              ← Your feature backlog ✏️
├── POOL_STATE.md                 ← Live: X/20 active slots
├── MASTER_BRAIN.md               ← Approved features + patterns
├── ERROR_LOG.md                  ← Failed slots + learnings
│
├── agents/
│   ├── SHARED_CONFIG.md          ← Stack, rules, Context7 IDs
│   ├── AGENTS_OVERVIEW.md        ← Hierarchy + lifecycle
│   ├── ORCHESTRATION_PROTOCOL.md ← Pool management rules
│   ├── REFLECTION_LOOP.md        ← Scoring rubric
│   ├── cto-orchestrator/         ← SOUL · AGENTS · TOOLS · HEARTBEAT
│   ├── research-planner/
│   ├── execution-planner/
│   ├── skill-finder/             ← 🔍 Spawned by any agent on start
│   ├── code-agent/
│   ├── tool-agent/
│   ├── ui-validator/
│   ├── debug-agent/
│   └── deploy-agent/
│
└── SLOT-{N}/                     ← Auto-created per feature (×20)
    ├── TASK.md · RESEARCH.md · TASK_GRAPH.md
    ├── SKILLS_FOUND.md           ← Skill Finder output
    ├── TOOL_RESULT.md · CODE_RESULT.md
    ├── UI_VALIDATION.md · DEPLOY_RESULT.md
    ├── PLANNER_REPORT.md · REFLECTION.md
    └── screenshots/
```

---

*Built on [Paperclip](https://paperclip.ai) + OpenCode · Inspired by [Replit Agent](https://replit.com/ai) architecture*
