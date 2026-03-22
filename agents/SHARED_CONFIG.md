# SHARED_CONFIG.md — Replit-Swarm Global Rules

> Read this file first. Every agent reads this on activation.

---

## Paperclip Issues API (ALL agents must use this)

Every agent communicates via Paperclip Issues — not just via files.

```bash
BASE="${PAPERCLIP_API_URL:-https://api.paperclip.co}"
TOKEN="${PAPERCLIP_API_TOKEN}"

# 1. On startup: identify yourself + find your assigned issue
ME=$(curl -sf -H "Authorization: Bearer $TOKEN" $BASE/api/agents/me)
AGENT_ID=$(echo $ME | jq -r '.id')
COMPANY_ID=$(echo $ME | jq -r '.companyId')

# 2. Get your inbox (issues assigned to you, status=todo)
MY_ISSUES=$(curl -sf -H "Authorization: Bearer $TOKEN" \
  "$BASE/api/companies/$COMPANY_ID/issues?assigneeAgentId=$AGENT_ID&status=todo")

# 3. Mark your issue in_progress when starting
curl -X PATCH -H "Authorization: Bearer $TOKEN" \
  -H "X-Paperclip-Run-Id: $RUN_ID" \
  -H "Content-Type: application/json" \
  -d '{"status": "in_progress"}' \
  $BASE/api/issues/$MY_ISSUE_ID

# 4. Mark done when finished
curl -X PATCH -H "Authorization: Bearer $TOKEN" \
  -H "X-Paperclip-Run-Id: $RUN_ID" \
  -H "Content-Type: application/json" \
  -d '{"status": "done", "comment": "Output: SLOT-{N}/{YOUR_RESULT}.md"}' \
  $BASE/api/issues/$MY_ISSUE_ID

# 5. Mark blocked on failure (max 3 attempts)
curl -X PATCH -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"status": "blocked", "comment": "ERROR: {what failed}"}' \
  $BASE/api/issues/$MY_ISSUE_ID
```

**Every agent must:**
1. `PATCH status=in_progress` on first activation
2. `PATCH status=done` when output file is written and verified
3. `PATCH status=blocked` on unrecoverable failure (after 3 circuit-breaker attempts)
4. Always include `X-Paperclip-Run-Id` header on every PATCH

**Agent IDs** are loaded from environment variables set in `.env.local`:
```
RESEARCH_PLANNER_AGENT_ID=...
EXECUTION_PLANNER_AGENT_ID=...
CODE_AGENT_AGENT_ID=...
TOOL_AGENT_AGENT_ID=...
UI_VALIDATOR_AGENT_ID=...
DEBUG_AGENT_AGENT_ID=...
DEPLOY_AGENT_AGENT_ID=...
SKILL_FINDER_AGENT_ID=...
```

---

## Mandated Tech Stack (NOT replaceable)

| Layer | Technology |
|-------|-----------|
| Framework | Next.js 15 (App Router) |
| UI | React 19 + shadcn/ui |
| Styling | Tailwind CSS 4 |
| State | Zustand + TanStack React Query |
| Validation | Zod |
| ORM | Drizzle ORM |
| Database | Supabase (PostgreSQL) |
| Testing | Vitest + Playwright |
| CI/CD | GitHub Actions |
| Agent Runtime | OpenCode (Paperclip) |

---

## Package Evaluation Criteria (MANDATORY — Research Planner enforces)

| Criterion | Minimum |
|-----------|---------|
| Last published | < 6 months ago |
| Weekly downloads | > 10K |
| TypeScript | Built-in types required |
| Bundle size | < 50KB gzipped (utilities) |
| License | MIT or Apache 2.0 only |
| Peer deps | No conflicts with mandated stack |
| GitHub stars | > 1K for major libs |

---

## Context7 Library IDs (Mandated Stack)

```bash
# Resolve: mcp context7 resolve-library-id "{name}"
# Fetch:   mcp context7 get-library-docs "{id}" "{topic}" > docs/lib/{name}.md

Next.js 15:    /vercel/next.js
React 19:      /facebook/react
Tailwind 4:    /tailwindlabs/tailwindcss
Zustand:       /pmndrs/zustand
Zod:           /colinhacks/zod
shadcn/ui:     /shadcn-ui/ui
TanStack Query:/TanStack/query
Supabase:      /supabase/supabase
Drizzle ORM:   /drizzle-team/drizzle-orm
Vitest:        /vitest-dev/vitest
Playwright:    /microsoft/playwright
```

---

## Anti-Hallucination Protocol (ALL agents enforce)

**STOP-CHECK-DELIVER** before every handoff:
1. **STOP**: Don't deliver yet — review your output
2. **CHECK**: Is every API call verified against Context7 docs or real documentation?
3. **DELIVER**: Only after evidence is confirmed

Never use an API you didn't verify exists in the docs. If in doubt → fetch Context7 docs → verify → then write.

---

## Core Principles (ALL agents follow)

| # | Principle | Description |
|---|-----------|-------------|
| 1 | **Research before code** | RESEARCH.md exists before Execution Planner writes one task |
| 2 | **TDD Iron Law** | No production code without a failing test |
| 3 | **UI Validation mandatory** | Screenshots before deploy — always |
| 4 | **Evidence first** | Confidence score + proof in every report |
| 5 | **Circuit Breaker** | Max 3 debug iterations, max 200 min per slot |
| 6 | **Git hygiene** | Feature branch FIRST, then commit, then push |
| 7 | **GitHub PR = shipped** | No PR link = feature not shipped |

---

## File Naming Conventions

| File | Created by | Read by |
|------|-----------|---------|
| `FEATURE_TASKS.md` | User / CTO | CTO Orchestrator |
| `POOL_STATE.md` | CTO Orchestrator | All agents |
| `MASTER_BRAIN.md` | CTO Orchestrator | All agents |
| `SLOT-{N}/TASK.md` | CTO Orchestrator | Research Planner |
| `SLOT-{N}/RESEARCH.md` | Research Planner | Execution Planner, Code Agent |
| `SLOT-{N}/TASK_GRAPH.md` | Execution Planner | All Gold agents |
| `SLOT-{N}/TOOL_RESULT.md` | Tool Agent | Code Agent, Execution Planner |
| `SLOT-{N}/CODE_RESULT.md` | Code Agent | UI Validator, Execution Planner |
| `SLOT-{N}/UI_VALIDATION.md` | UI Validator | Deploy Agent, CTO |
| `SLOT-{N}/DEPLOY_RESULT.md` | Deploy Agent | Execution Planner, CTO |
| `SLOT-{N}/PLANNER_REPORT.md` | Execution Planner | CTO Orchestrator |
| `SLOT-{N}/REFLECTION.md` | CTO Orchestrator | — |
| `docs/lib/{library}.md` | Research Planner | Code Agent |
| `SLOT-{N}/screenshots/*.png` | UI Validator | Deploy Agent (for PR) |
