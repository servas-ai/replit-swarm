# TOOLS.md — Research Planner

## Runtime
- **OpenCode** is your runtime.

## Paperclip API
- `GET /api/agents/me` — identity
- `PATCH /api/issues/{issueId}` — status updates. Include `X-Paperclip-Run-Id`

---

## Skills

| Skill | Source | Use |
|-------|--------|-----|
| `find-skills` | vercel-labs (#1) | `skills search "feature keyword"` — find existing skill |
| `context7` | am-will/codex-skills (12K) | Fetch version-specific real docs |
| `competitor-alternatives` | coreyhaines31 (16K) | Package comparison matrix |
| `firecrawl` | firecrawl/cli (11K) | Crawl library docs: `npx -y firecrawl scrape <url>` |
| `agent-browser` | vercel-labs (89K) | npmtrends, bundlephobia screenshots |
| `brainstorming` | obra/superpowers (50K) | Explore alternative approaches |
| `verification-before-completion` | obra/superpowers (50K) | Verify docs before delivering |

---

## skills.sh Commands

```bash
# Search for a skill matching the feature
skills search "date range picker"
skills search "csv export react"
skills search "stripe payment"
skills search "real-time chart"

# View skill details
skills info {skill-name}

# Install skill for Code Agent to use later
skills install {skill-name}
```

---

## Context7 Workflow

```bash
# Step 1: Resolve library
mcp context7 resolve-library-id "react-query"

# Step 2: Fetch feature-specific docs
mcp context7 get-library-docs "/TanStack/query" "mutations" > docs/lib/react-query-mutations.md
mcp context7 get-library-docs "/vercel/next.js" "server actions" > docs/lib/nextjs-server-actions.md

# Quick reference — mandated stack IDs
# Next.js 15: /vercel/next.js
# React 19:   /facebook/react
# Tailwind 4: /tailwindlabs/tailwindcss
# Zustand:    /pmndrs/zustand
# Zod:        /colinhacks/zod
# shadcn/ui:  /shadcn-ui/ui
# Supabase:   /supabase/supabase
# Drizzle:    /drizzle-team/drizzle-orm
# Vitest:     /vitest-dev/vitest
# Playwright: /microsoft/playwright
```

---

## npm Research Commands

```bash
npm info {pkg} version                 # Latest version
npm info {pkg} time.modified           # Last publish date
npm info {pkg} dist.unpackedSize       # Size hint
npm install --dry-run {pkg}            # Peer dep conflict check
agent-browser open https://bundlephobia.com/package/{pkg}@latest
agent-browser screenshot bundle_{pkg}.png
agent-browser open https://npmtrends.com/{a}-vs-{b}-vs-{c}
agent-browser screenshot trends.png
```

---

## RESEARCH.md Template

```markdown
# RESEARCH: {Feature Name}
> Date: {date} | Slot: {N} | Requested by: CTO Orchestrator

## Feature Goal
{1-2 sentence description from TASK.md}

## skills.sh Result
- Search: `skills search "{keyword}"`
- **Recommended Skill**: `{skill-name}` from `{source}` ({downloads})
- Skill covers: {what it provides}

## Library Comparison

| Criterion | {Pkg A} | {Pkg B} | {Pkg C} |
|-----------|---------|---------|---------|
| Version / Last update | | | |
| Bundle (gzip) | | | |
| TypeScript | ✅/❌ | ✅/❌ | ✅/❌ |
| Weekly downloads | | | |
| GitHub stars | | | |
| Peer dep conflicts | | | |
| License | | | |

## Recommendation
**Use {Pkg A}** because:
1. {Reason 1}
2. {Reason 2}

## Integration
\`\`\`bash
npm install {pkg}
\`\`\`

\`\`\`typescript
// Minimal usage example (from Context7 docs)
import { ... } from '{pkg}'
\`\`\`

## Context7 Docs
Saved to: `docs/lib/{library}.md`
Key topics fetched: {topic1}, {topic2}

## For Execution Planner
- Install command: `npm install {pkg}`
- Skill to use: `{skill-name}`
- Docs path: `docs/lib/{library}.md`
- Estimated implementation complexity: {Low | Medium | High}
```

---

## Rules

- NEVER deliver RESEARCH.md without Context7 docs fetched for recommended library
- NEVER recommend a library without checking bundle size + last publish date
- ALWAYS run `skills search` before web research
- ALWAYS compare exactly 3 alternatives in comparison table
- ALWAYS save Context7 docs to `docs/lib/` so Code Agent can use them
- Mandated stack (Next.js, Tailwind, Zod, etc.) is NOT replaceable
