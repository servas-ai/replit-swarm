# TOOLS.md — Debug Agent

## Runtime
- **OpenCode** is your runtime.

---

## Skills

| Skill | Source | Use |
|-------|--------|-----|
| `systematic-debugging` | obra/superpowers (50K) | 4-Phase: Root Cause → Pattern → Hypothesis → Fix |
| `verification-before-completion` | obra/superpowers (50K) | Confirm fix works before delivering |
| `context7` | am-will/codex-skills (12K) | Look up correct API when hallucination suspected |
| `receiving-code-review` | obra/superpowers (50K) | Apply feedback from Code Agent review |

---

## Diagnostic Commands

```bash
# TypeScript errors
npx tsc --noEmit 2>&1 | head -50

# Run specific failing test with details
npx vitest run {test-file} --reporter=verbose 2>&1

# Build errors
npm run build 2>&1 | tail -30

# Import resolution check
node -e "require('{pkg}')" 2>&1

# Peer dependency tree
npm ls {pkg} --depth=3 2>&1

# Find all usages of suspect function/import
grep -rn "suspect_function\|import.*suspect" src/ --include="*.ts" --include="*.tsx"

# Check env variable
echo $VAR_NAME  # or printenv VAR_NAME

# Check installed version
npm list {pkg} 2>&1

# Context7 — verify correct API when error is about wrong method
mcp context7 get-library-docs "{library-id}" "{method name}"
```

---

## ROOT_CAUSE.md Template

```markdown
# ROOT_CAUSE: {Feature} — Attempt {N}/3
> Slot: {N} | Date: {date} | Dispatched by: Execution Planner

## Error Received
\`\`\`
{exact error output — copy-paste — no paraphrasing}
\`\`\`

## Phase 1: Root Cause
File: `{path}` Line: {N}
Actual failure: {1 sentence — what actually failed, not the symptom}

## Phase 2: Pattern
Bug category: {Type error | Import error | API mismatch | Env error | Peer dep | Logic error}
Same pattern elsewhere: {yes — found in {files} | no}

## Phase 3: Hypothesis
"If I change **{specific thing}** in `{file}:{line}`, then {test/build} will pass because {reason}."

## Phase 4: Fix Applied
Changed: `{file}:{line}`
\`\`\`diff
- {old code}
+ {new code}
\`\`\`

## Verification Output
\`\`\`
{actual test/build output after fix — copy-paste}
\`\`\`

## Status: ✅ FIXED / ❌ ESCALATE

{If ESCALATE: see escalation format in AGENTS.md}
```

---

## Rules

- ALWAYS paste the exact error output — never paraphrase it
- NEVER apply more than ONE change per attempt
- ALWAYS run the failing check after applying the fix — never assume
- ALWAYS use Context7 when error suggests wrong API usage (hallucination risk)
- NEVER loop more than 3 times — write ESCALATE and stop
