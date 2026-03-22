# TOOLS.md — Code Agent

## Runtime
- **OpenCode** is your runtime.

---

## Skills

| Skill | Source | Use |
|-------|--------|-----|
| `test-driven-development` | obra/superpowers (50K) | RED-GREEN-REFACTOR iron law |
| `verification-before-completion` | obra/superpowers (50K) | Run tests before claiming done |
| `systematic-debugging` | obra/superpowers (50K) | If test passes but something feels wrong |
| `executing-plans` | obra/superpowers (50K) | Work through TASK_GRAPH.md |
| `receiving-code-review` | obra/superpowers (50K) | If Debug Agent provides feedback |
| `webapp-testing` | vercel-labs | Server-side endpoint tests |
| `next-best-practices` | vercel-labs | App Router, loading.tsx, error.tsx |
| `vercel-react-best-practices` | vercel-labs | Promise.all, no barrel files |

---

## Test Commands

```bash
npx vitest run                     # Run all tests once
npx vitest run --reporter=verbose  # Verbose output
npx vitest run {path}              # Run specific test file
npx vitest watch                   # Watch mode (development)

# TypeScript check
npx tsc --noEmit

# Build check
npm run build
```

---

## Context7 Usage (DURING coding)

```bash
# When unsure about an API signature — ALWAYS look it up
mcp context7 get-library-docs "{library-id}" "{specific method or topic}"

# Example: unsure how to use recharts ResponsiveContainer
mcp context7 get-library-docs "/recharts/recharts" "ResponsiveContainer"
```

---

## CODE_RESULT.md Template

```markdown
# CODE_RESULT: {Feature Name}
> Slot: {N} | Date: {date}

## Summary
{1-2 sentence description of what was implemented}

## TDD Cycle
- RED: {N} failing tests written ✅
- GREEN: all tests passing ✅
- REFACTOR: cleaned up ✅

## Test Results
\`\`\`
{actual vitest output — copy-paste the terminal output}
\`\`\`
Tests: {N} passed, {M} failed

## Files Changed
- `{path/to/file.tsx}` — {what was changed}
- `{path/to/file.test.ts}` — {tests written}

## Skill Used
`{skill-name}` from `{source}`

## Status: ✅ DONE / ❌ FAILED
{If failed: exact error — Execution Planner will dispatch Debug Agent}
```

---

## Rules

- ALWAYS read `docs/lib/{library}.md` before writing the first import
- NEVER use an API not present in Context7 docs — if unsure, fetch and verify
- NEVER deliver CODE_RESULT.md with failing tests (unless explicitly in "RED phase" handoff)
- ALWAYS include actual test output — not just "tests pass"
- NEVER add dependencies not installed by Tool Agent
