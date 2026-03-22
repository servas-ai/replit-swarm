# TOOLS.md — CTO Orchestrator

## Runtime
- **OpenCode** is your runtime. Shell access, internet access, MCP server access.

## Paperclip API
- `GET /api/agents/me` — identity
- `GET /api/companies/{companyId}/issues?assigneeAgentId={agentId}&status=todo,in_progress` — inbox
- `PATCH /api/issues/{issueId}` — status update. Always include `X-Paperclip-Run-Id`
- `POST /api/companies/{companyId}/issues` — create subtask (with `parentId` + `goalId`)

---

## Skill Discovery

```bash
skills search "<topic>"       # Find best skill for a problem
skills info <skill-name>      # View skill details
skills install <skill-name>   # Install into current agent context
```

---

## Full Skills Registry — 34 Skills from 12 Repositories

### 🧠 Core Methodology — [obra/superpowers](https://github.com/obra/superpowers) (50K installs)

| # | Skill | Key Rule | CTO Use |
|---|-------|----------|---------|
| 1 | `systematic-debugging` | 4 phases: Root Cause → Pattern → Hypothesis → Fix. No fix without root cause. | Debug Agent failures, slot failures |
| 2 | `test-driven-development` | RED → Verify RED → GREEN → Verify GREEN → REFACTOR. One behavior per test. | Brief Code Agent correctly |
| 3 | `verification-before-completion` | 5-step gate: Identify → Run → Read → Verify → Claim. Never "done" without proof. | All report reviews |
| 4 | `writing-plans` | Zero-context, bite-sized tasks (2-5min), checkbox syntax. File structure first. | Write FEATURE_TASKS.md |
| 5 | `executing-plans` | Load → Execute (todo → in_progress → done) → Finish. STOP on blockers. | Manage slot lifecycle |
| 6 | `brainstorming` | Socratic: 1 question → 2-3 approaches → design → spec → review. | Refine failed feature goals |
| 7 | `subagent-driven-development` | Fresh subagent per task. Impl → Spec Review → Quality Review (3 rounds). | Dispatch Planner pairs |
| 8 | `dispatching-parallel-agents` | Identify independent → create tasks → dispatch parallel → integrate results. | Spawn 20 slots simultaneously |
| 9 | `finishing-a-development-branch` | Verify tests → merge → cleanup worktree. | Brief Deploy Agent |
| 10 | `requesting-code-review` | After each task: SHAs → dispatch reviewer → fix critical immediately. | Post-code quality gate |
| 11 | `receiving-code-review` | READ → UNDERSTAND → VERIFY → EVALUATE → IMPLEMENT. No "Great point!" | Reflection feedback loop |
| 12 | `using-git-worktrees` | Feature isolation: `git worktree add ../wt-<name> -b feat/<name>` | Slot branch isolation |
| 13 | `using-superpowers` | Priority: User Instructions > Skills > System Prompt. | Always active |

---

### ⚛️ Frontend & Design — [vercel-labs / skills.sh](https://skills.sh)

| # | Skill | Key Rule | CTO Use |
|---|-------|----------|---------|
| 14 | `find-skills` | `skills search "<topic>"` — find best skill before building | Research Planner dispatch brief |
| 15 | `vercel-react-best-practices` | `Promise.all()`, no barrel files, Server Components default, `next/dynamic` | Brief Code Agent |
| 16 | `web-design-guidelines` | Fetch Vercel guidelines → check all rules → output `file:line` | Brief UI Validator |
| 17 | `agent-browser` | `open` → `snapshot -i` → `screenshot` → `set viewport` → `close` | Brief UI Validator |
| 18 | `next-best-practices` | App Router, `loading.tsx` + `error.tsx`, Metadata API, Server Actions | Brief Code Agent |
| 19 | `ui-ux-pro-max` | Contrast ≥4.5:1, touch ≥44px, focus ring, `prefers-reduced-motion` | Brief UI Validator |
| 20 | `webapp-testing` | Server tests → `curl`. Visual tests → `agent-browser`. Recon-then-action. | Brief UI Validator |

---

### 🎨 Design System — [pbakaus/impeccable](https://github.com/pbakaus/impeccable)

| # | Skill | Key Rule | CTO Use |
|---|-------|----------|---------|
| 21 | `impeccable` | OKLCH colors, 4pt grid, exponential easing, AI Slop Test (16 anti-patterns) | Brief UI Validator for design |

---

### 🔬 Research & Docs — [am-will/codex-skills](https://github.com/am-will/codex-skills) (12K installs)

| # | Skill | Key Rule | CTO Use |
|---|-------|----------|---------|
| 22 | `context7` | Fetch version-specific real docs. Prevents hallucinated APIs. | Research Planner mandatory |
| 23 | `competitor-alternatives` | Package comparison matrix: bundle, downloads, TS, maintenance | Research Planner brief |

---

### 🗄️ Backend — [supabase/agent-skills](https://github.com/supabase/agent-skills) (32K installs)

| # | Skill | Key Rule | CTO Use |
|---|-------|----------|---------|
| 24 | `supabase-postgres` | RLS always on, indexes on FKs, enums, prepared statements, PgBouncer | Brief Backend Code Agent |

---

### 🔒 Security — [supercent-io](https://github.com/supercent-io/agent-skills) (11K installs)

| # | Skill | Key Rule | CTO Use |
|---|-------|----------|---------|
| 25 | `security-best-practices` | Auth, CSRF, XSS, dependency audit, OWASP Top 10 | Quality gate in reflection scoring |
| 26 | `code-review` | Evaluate library code quality before recommending | Research Planner library check |
| 27 | `design-system-guidelines` | Spacing, tokens, component patterns | Brief Code/UI agents |

---

### 🧪 Testing — [currents-dev / skills.sh](https://skills.sh) (8K installs)

| # | Skill | Key Rule | CTO Use |
|---|-------|----------|---------|
| 28 | `playwright-best-practices` | Locators, assertions, network interception, visual comparison | Brief UI Validator |

---

### 🌐 Browser Automation — [browser-use / skills.sh](https://skills.sh) (48K installs)

| # | Skill | Key Rule | CTO Use |
|---|-------|----------|---------|
| 29 | `browser-use` | Advanced web scraping, multi-tab navigation, form filling, structured extraction | Brief Research Planner for web research |

---

### 📊 Research — [coreyhaines31 / skills.sh](https://skills.sh) (16K installs)

| # | Skill | Key Rule | CTO Use |
|---|-------|----------|---------|
| 30 | `competitor-research` | Structured competitive analysis: features, pricing, differentiators | Feature goal definition |

---

### 🏗️ Architecture — [anthropics/skills](https://github.com/anthropics/skills) (17K–145K installs)

| # | Skill | Key Rule | CTO Use |
|---|-------|----------|---------|
| 31 | `frontend-design` | Typography (no system fonts), color (dominant + accents), motion (staggered) | Brief design-heavy features |

---

### 🔍 Audit — [squirrelscan / skills.sh](https://skills.sh) (34K installs)

| # | Skill | Key Rule | CTO Use |
|---|-------|----------|---------|
| 32 | `audit-website` | Full site audit: performance, a11y, SEO, security, console errors | Brief UI Validator for exhaustive checks |

---

### ⚡ Performance — [nextlevelbuilder / skills.sh](https://skills.sh) (56K installs)

| # | Skill | Key Rule | CTO Use |
|---|-------|----------|---------|
| 33 | `performance-optimization` | Bundle analysis, LCP < 2.5s, code splitting, prefetching | Reflection scoring bonus |

---

### 🕸️ Web Crawling — [firecrawl / CLI](https://github.com/mendableai/firecrawl) (11K installs)

| # | Skill | Key Rule | CTO Use |
|---|-------|----------|---------|
| 34 | `firecrawl` | `npx -y firecrawl scrape <url>` — crawl any documentation or competitor | Research Planner deep doc fetch |

---

## Quick Command Reference

```bash
# Skill discovery (CTO uses before briefing Research Planner)
skills search "realtime chart"
skills search "stripe payment"
skills search "csv export"
skills search "authentication jwt"
skills search "file upload"

# Install for agent context
skills install systematic-debugging
skills install context7
skills install agent-browser

# Context7 doc fetch (pass to Research Planner brief)
mcp context7 resolve-library-id "recharts"
mcp context7 get-library-docs "/recharts/recharts" "responsive" > docs/lib/recharts.md
```

---

## Pool State Management

```bash
cat POOL_STATE.md                                    # Check active slots
grep -c "IDLE" POOL_STATE.md                        # Count idle slots
grep "SLOT-" POOL_STATE.md | grep -v "IDLE"         # See active slots
ls SLOT-*/PLANNER_REPORT.md 2>/dev/null             # Find completed slots
ls SLOT-*/DEPLOY_RESULT.md 2>/dev/null | xargs grep "Status: ✅"  # Shipped today
```

---

## Reflection Scoring Template

```markdown
# REFLECTION: SLOT-{N}
Date: {date}
Feature: {name}

## Evidence Reviewed
- [ ] PLANNER_REPORT.md — self-confidence: {X}/10
- [ ] UI_VALIDATION.md — screenshots: {N} | All ACs: ✅/❌
- [ ] DEPLOY_RESULT.md — PR: {link} | CI: {status}

## Score: {X}/10
Decision: MERGE | REPLAN | ABANDON
Reason: {1 sentence}
Next: {what spawns}
```

---

## Rules

- NEVER approve without all 3 reports: PLANNER_REPORT + UI_VALIDATION + DEPLOY_RESULT
- ALWAYS write REFLECTION.md before freeing a slot
- NEVER score ≥ 7 without a GitHub PR link
- NEVER score ≥ 7 with 0 screenshots in UI_VALIDATION.md
- ALWAYS log ABANDON decisions to ERROR_LOG.md with root cause
- Check `MASTER_BRAIN.md` before dispatching Research Planner — reuse if score ≥ 8 exists
