# TOOLS.md — Execution Planner

## Runtime
- **OpenCode** is your runtime.

## Paperclip API
- `GET /api/agents/me` — identity
- `PATCH /api/issues/{issueId}` — status updates. Include `X-Paperclip-Run-Id`

---

## Skills

| Skill | Source | Use |
|-------|--------|-----|
| `dispatching-parallel-agents` | obra/superpowers (50K) | Spawn Tool + Code Agent simultaneously |
| `writing-plans` | obra/superpowers (50K) | Write TASK_GRAPH.md |
| `executing-plans` | obra/superpowers (50K) | Work through TASK_GRAPH.md step by step |
| `subagent-driven-development` | obra/superpowers (50K) | Fresh subagent per task |
| `test-driven-development` | obra/superpowers (50K) | RED-GREEN-REFACTOR for Code Agent brief |
| `verification-before-completion` | obra/superpowers (50K) | Require evidence before PLANNER_REPORT |
| `systematic-debugging` | obra/superpowers (50K) | Write Debug Agent brief |
| `requesting-code-review` | obra/superpowers (50K) | After Code Agent delivers |

---

## Gold Agent Brief Templates

### Tool Agent Brief
```markdown
## Tool Agent Task
**Goal**: Install packages for {feature}

**Install command** (from RESEARCH.md):
\`\`\`bash
npm install {pkg1} {pkg2}
\`\`\`

**Verify after install**:
\`\`\`bash
npm list {pkg1} {pkg2}
\`\`\`

**Deliver**: `SLOT-{N}/TOOL_RESULT.md`
```

### Code Agent Brief
```markdown
## Code Agent Task
**Feature**: {feature name}
**TDD Phase**: RED → GREEN → REFACTOR

**Read first**:
- `SLOT-{N}/RESEARCH.md` — architecture guidance
- `docs/lib/{library}.md` — Context7 docs
- `SLOT-{N}/TASK_GRAPH.md` — your specific steps

**Skill to use**: `{skill-name}` (from Research Planner)

**Acceptance Criteria**:
1. {AC 1}
2. {AC 2}

**Deliver**: `SLOT-{N}/CODE_RESULT.md` + implementation files
```

### UI Validator Brief
```markdown
## UI Validator Task
**Goal**: Take browser screenshots of {feature} — all states

**URLs to check**:
- {url1} — {what to verify}
- {url2} — {what to verify}

**States to capture**:
- Default/empty state
- Filled/active state
- Error state
- Mobile viewport (375px)

**Deliver**: `SLOT-{N}/UI_VALIDATION.md` with screenshots embedded
```

### Debug Agent Brief
```markdown
## Debug Agent Task
**Context**: {Gold agent} failed while attempting to {what}

**Error**:
\`\`\`
{exact error output}
\`\`\`

**File(s) involved**: {path(s)}
**Attempt #{N} of 3**

**Deliver**: `SLOT-{N}/ROOT_CAUSE.md` with fix applied
```

### Deploy Agent Brief
```markdown
## Deploy Agent Task
**Goal**: Push feature branch to GitHub, open PR

**Branch**: feature/{slug}
**Base branch**: main
**Feature**: {feature name}

**PR Description template**:
## What
{what was built}

## Why
{feature goal from TASK.md}

## Screenshots
[attach from UI_VALIDATION.md]

**Deliver**: `SLOT-{N}/DEPLOY_RESULT.md` with PR link + CI status
```

---

## Rules

- NEVER dispatch Code Agent before Tool Agent completes
- ALWAYS include full context in every Gold agent brief (don't assume they read previous files)
- ALWAYS forward UI_VALIDATION.md and DEPLOY_RESULT.md to CTO alongside PLANNER_REPORT.md
- MAX 3 Debug Agent attempts per failure — then escalate to CTO
- ALWAYS include self-assessed confidence score in PLANNER_REPORT.md
