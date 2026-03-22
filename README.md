# 🏭 Replit Swarm — Multi-Tier AI Agent Orchestration

> **11 specialized agents · 20 parallel slots · Paperclip Issues API · Reflection loop · GitHub deploy**
> Built on Paperclip + OpenCode · Inspired by Replit Agent architecture

---

## Architecture Overview

```mermaid
graph TD
    USER(["👤 User\nFeature Backlog\n(Paperclip Issues)"])
    CTO["🏭 CTO Orchestrator\n━━━━━━━━━━━━━━\nPlatinum Tier\nPolls Issues API\n20 parallel slots\nScores 1–10\nUpdates README"]
    BRAIN[("📚 MASTER_BRAIN.md\nAccumulated Knowledge")]
    ERROR[("📋 ERROR_LOG.md")]
    API[("🔌 Paperclip\nIssues API")]

    subgraph SETUP["🔧 First-Launch Setup"]
        BA["⚙️ Bootstrap Agent\nFills missing files\nOne-shot, never repeats"]
        SU["🗄️ Supabase Setup\nLocal Docker\n.env.local + seed"]
        BA --> SU
    end

    subgraph SLOT["🔄 Planner Slot ×20 (parallel)"]
        direction TB
        SF1["🔍 Skill Finder\n5-min · skills search"]
        RP["🔬 Research Planner\nContext7 · Web\nSKILS_FOUND→RESEARCH.md"]
        SF2["🔍 Skill Finder\n5-min · skills search"]
        EP["⚙️ Execution Planner\nTask Graph · Dispatch\nPLANNER_REPORT.md"]
        SF1 --> RP --> SF2 --> EP
    end

    subgraph GOLD["🥇 Gold-Tier Agents"]
        direction LR
        TA["📦 Tool Agent\nnpm install\ndry-run"]
        CA["💻 Code Agent\nTDD RED→GREEN\nContext7 API"]
        UI["📸 UI Validator\nBrowser screenshots\nAll states"]
        DA["🐛 Debug Agent\n4-Phase\nMax 3 attempts"]
        DEP["🚀 Deploy Agent\ngit push feature/\ngh pr create"]
    end

    USER -->|"Feature Issues"| API
    API -->|"Inbox poll\nevery 5 min"| CTO
    CTO -->|"First launch only"| BA
    CTO -->|"spawn_agent()\nwith skill assigned"| SF1

    EP -->|"Install"| TA
    EP -->|"Code brief + docs/"| CA
    TA -.->|"TOOL_RESULT ✅"| CA
    CA -->|"CODE_RESULT.md"| EP
    EP -->|"Validate"| UI
    UI -->|"UI_VALIDATION ✅"| EP
    EP -->|"on failure"| DA
    DA -->|"fix"| EP
    EP -->|"Deploy"| DEP
    DEP -->|"DEPLOY_RESULT + PR"| EP
    EP -->|"PLANNER_REPORT"| CTO

    CTO -->|"score ≥ 7\nPATCH done"| API
    CTO -->|"score ≥ 7\nMerge"| BRAIN
    CTO -->|"score < 7\nPATCH todo\nReplan"| SF1
    CTO -->|"score < 4 ×3\nAbandon"| ERROR
    CTO -->|"after every\nreflection"| README["📄 README.md\n(always updated)"]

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
    style API fill:#1b2d1b,color:#afffaf,stroke:#00cc44
    style BA fill:#2d2d2d,color:#cccccc,stroke:#888
    style SU fill:#2d2d2d,color:#cccccc,stroke:#888
    style README fill:#1b1b2d,color:#ccaaff,stroke:#8855ff
```

---

## How It Works — Paperclip Issues API

The CTO Orchestrator runs a **continuous loop** driven by the real Paperclip Issues API — not file polling:

```mermaid
sequenceDiagram
    participant U as 👤 User
    participant API as 🔌 Issues API
    participant CTO as 🏭 CTO
    participant RP as 🔬 Research Planner
    participant EP as ⚙️ Execution Planner
    participant G as 🥇 Gold Agents

    U->>API: Create Issue "Build X feature"
    loop Every 5 min
        CTO->>API: GET /issues?assigneeAgentId=me&status=todo
        API-->>CTO: [feature issues]
        CTO->>CTO: Server health check (CPU+RAM ≤ 90%)
        CTO->>CTO: Count active SLOT issues
        par Fill up to 20 slots (parallel spawn)
            CTO->>API: POST issue → Research Planner (with skill assigned)
            CTO->>API: POST issue → Research Planner (with skill assigned)
            CTO->>API: POST issue → Research Planner (...)
        end
        RP->>API: PATCH status=in_progress
        RP->>RP: Skill Finder → RESEARCH.md
        RP->>API: PATCH status=done
        EP->>API: PATCH status=in_progress
        EP->>G: Sub-issues for Tool/Code/UI/Deploy
        G-->>EP: Results via files
        EP->>API: PATCH status=done
        CTO->>CTO: Score 1–10 (shell calculate_score)
        alt score ≥ 7
            CTO->>API: PATCH parent issue = done
            CTO->>CTO: Append MASTER_BRAIN.md
            CTO->>CTO: Update README.md → commit
        else score < 7
            CTO->>API: PATCH parent issue = todo (replan)
        end
    end
```

---

## First-Launch Bootstrap

On first run, the CTO detects missing files and spawns setup agents automatically:

```mermaid
graph LR
    CTO["🏭 CTO\n(Phase 0)"]
    CHECK{"Files ready?"}
    FT["📝 Feature Task Filler\nauto-generates P0/P1/P2\nfrom README"]
    SA["🏗️ Architecture Filler\nscans package.json\nbuilds real diagram"]
    SU["🗄️ Supabase Setup\nDocker local\n.env.local + seed"]
    GO["✅ Normal Operation\n20 slots active"]

    CTO --> CHECK
    CHECK -->|"FEATURE_TASKS.md empty"| FT
    CHECK -->|"SYSTEM_ARCHITECTURE.md empty"| SA
    CHECK -->|"Backend unreachable"| SU
    FT --> GO
    SA --> GO
    SU --> GO
```

After `BOOTSTRAP_STATUS.md` shows `COMPLETE`, this never runs again.

---

## Server Load Guard

The CTO checks CPU and RAM **before every spawn**. Agents run freely — only new spawns are throttled:

| CPU + RAM | Action |
|-----------|--------|
| ≤ 90% | ✅ Spawn next slot |
| > 90% | ⏸️ Wait 2 min, retry |
| > 90% for 10+ min | 🔴 Emergency pause, notify user |
| After pause, < 80% | ✅ Resume (10% buffer) |

---

## Agent Overview

| Tier | Agent | Job | Triggered By |
|------|-------|-----|-------------|
| 🏭 Platinum | **CTO Orchestrator** | Pool · score · README · replan | Paperclip Issues (user) |
| 🔧 Setup | **Bootstrap Agent** | Fill missing files on first launch | CTO (once) |
| 🔧 Setup | **Supabase Setup** | Local Docker + .env.local + seed | Bootstrap / CTO |
| 🔍 Scout | **Skill Finder** | `skills search` → SKILLS_FOUND.md | Any agent (spawn) |
| 🥈 Silver | **Research Planner** | skills.sh + Context7 + Web | CTO Issue spawn |
| 🥈 Silver | **Execution Planner** | Task Graph + Gold dispatch | Research Planner Issue |
| 🥇 Gold | **Tool Agent** | `npm install` dry-run + verify | Execution Planner |
| 🥇 Gold | **Code Agent** | TDD RED→GREEN→REFACTOR | Execution Planner |
| 🥇 Gold | **UI Validator** | Browser screenshots all states | Execution Planner |
| 🥇 Gold | **Debug Agent** | 4-phase root cause, max 3 attempts | Execution Planner |
| 🥇 Gold | **Deploy Agent** | `git push feature/` + `gh pr create` | Execution Planner |

---

## Skill Assignment at Spawn

Every agent the CTO spawns receives a **pre-assigned skill** in its issue brief:

| Feature type | Pre-assigned skill |
|-------------|-------------------|
| Charts / Dashboards | `vercel-react-best-practices` + `context7` |
| Auth / Login | `supabase-postgres` + `security-best-practices` |
| Forms / Validation | `test-driven-development` + `zod` patterns |
| Payments | `security-best-practices` + `context7` |
| Export (CSV/PDF) | `verification-before-completion` + `context7` |
| Real-time | `supabase-postgres` + `webapp-testing` |
| UI / Design | `impeccable` + `ui-ux-pro-max` |
| Any unknown type | `find-skills` → Skill Finder picks best |

---

## Quickstart

### 1. Set up environment variables

```bash
# .env.local — never commit this
PAPERCLIP_API_TOKEN=your-token-here
PAPERCLIP_API_URL=https://api.paperclip.co  # or self-hosted

# Agent IDs (copy from Paperclip after importing agents)
RESEARCH_PLANNER_AGENT_ID=...
EXECUTION_PLANNER_AGENT_ID=...
CODE_AGENT_AGENT_ID=...
TOOL_AGENT_AGENT_ID=...
UI_VALIDATOR_AGENT_ID=...
DEBUG_AGENT_AGENT_ID=...
DEPLOY_AGENT_AGENT_ID=...
SKILL_FINDER_AGENT_ID=...
```

### 2. Import agents into Paperclip

Copy each `agents/{name}/` folder into your Paperclip workspace.

### 3. Add features to your backlog

Create Paperclip Issues assigned to the CTO Orchestrator:
```
Title: "Add real-time chart with Supabase Realtime"
Assignee: CTO Orchestrator
Status: todo
```

### 4. Activate the CTO

The CTO Orchestrator picks up its inbox, spawns 20 slots in parallel, and runs the full pipeline — research → code → validate → deploy — automatically.

### 5. Monitor

```bash
cat POOL_STATE.md          # Active slots + CPU/RAM
cat SERVER_HEALTH.md       # Load history
cat MASTER_BRAIN.md        # Shipped features
cat ERROR_LOG.md           # Failed slots
```

---

## Pool Rules

| Rule | Value |
|------|-------|
| Active planner pairs | **20** |
| Slot timeout | 200 min |
| Debug Agent max attempts | 3 |
| Deploy push retries | 5 |
| Merge threshold | score ≥ 7 |
| Replan threshold | score 4–6 |
| Abandon threshold | score < 4 × 3 cycles |
| Spawn guard | CPU + RAM ≤ 90% |
| README update | After every MERGE |

---

## File Structure

```
replit-swarm/
├── README.md                     ← This file (auto-updated by CTO after each MERGE)
├── SYSTEM_ARCHITECTURE.md        ← Detailed architecture diagrams
├── FEATURE_TASKS.md              ← Feature backlog ✏️
├── POOL_STATE.md                 ← Live: X/20 active, CPU%, RAM%
├── MASTER_BRAIN.md               ← Approved features + patterns
├── ERROR_LOG.md                  ← Failed slots + learnings
├── SERVER_HEALTH.md              ← CPU/RAM history + spawn decisions
├── BOOTSTRAP_STATUS.md           ← First-launch completion flag
├── SUPABASE_SETUP.md             ← Local Supabase credentials + seed info
│
├── agents/
│   ├── SHARED_CONFIG.md          ← Stack, rules, Issues API patterns
│   ├── AGENTS_OVERVIEW.md        ← Hierarchy + lifecycle
│   ├── ORCHESTRATION_PROTOCOL.md ← Pool management rules
│   ├── REFLECTION_LOOP.md        ← Scoring rubric (1–10)
│   ├── cto-orchestrator/
│   ├── research-planner/
│   ├── execution-planner/
│   ├── skill-finder/             ← 🔍 Spawned by any agent on start
│   ├── simple-cto/               ← Lightweight single-feature variant
│   ├── bootstrap-agent/          ← 🔧 First-launch setup
│   ├── supabase-setup/           ← 🗄️ Backend rescue + local Docker
│   ├── code-agent/
│   ├── tool-agent/
│   ├── ui-validator/
│   ├── debug-agent/
│   └── deploy-agent/
│
└── SLOT-{N}/                     ← Auto-created per feature (×20)
    ├── TASK.md · RESEARCH.md · TASK_GRAPH.md
    ├── SKILLS_FOUND.md           ← Skill Finder output (×2 per slot)
    ├── TOOL_RESULT.md · CODE_RESULT.md
    ├── UI_VALIDATION.md · DEPLOY_RESULT.md
    ├── PLANNER_REPORT.md · REFLECTION.md
    └── screenshots/
```

---

*Built on [Paperclip](https://paperclip.co) + OpenCode · Inspired by [Replit Agent](https://replit.com/ai) · [github.com/servas-ai/replit-swarm](https://github.com/servas-ai/replit-swarm)*
