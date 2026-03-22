# TOOLS.md — Skill Finder

## Runtime
- **OpenCode** is your runtime.

## Skills Commands

```bash
# Search — always run 2-3 searches with different keywords
skills search "realtime chart react"
skills search "csv export typescript"
skills search "stripe payment integration"
skills search "jwt authentication nextjs"
skills search "file upload supabase"
skills search "form validation zod"
skills search "infinite scroll tanstack"
skills search "drag drop react"
skills search "markdown editor"
skills search "pdf generation"
skills search "email sending"
skills search "websocket realtime"
skills search "image upload resize"
skills search "search autocomplete"
skills search "date range picker"
skills search "data table pagination"

# View skill details before installing
skills info {skill-name}

# Install
skills install {skill-name}

# List installed
skills list
```

## SKILLS_FOUND.md Template

```markdown
# SKILLS_FOUND: {Task Description}
> Spawned by: {Parent Agent} | Date: {date}

## Recommended Skills (installed ✅)

| Priority | Skill | Source | Installs | Why it fits |
|----------|-------|--------|----------|------------|
| 🥇 Primary | `{skill-1}` | {repo} | {N}K | {1-line reason} |
| 🥈 Secondary | `{skill-2}` | {repo} | {N}K | {1-line reason} |
| 🥉 Optional | `{skill-3}` | {repo} | {N}K | {1-line reason} |

## How to Use
Primary → load first: `{skill-1}` covers {main capability}
Secondary → use when: {condition}

## Not recommended (searched but rejected)
- `{skill-x}` — reason: {why not}
```

## Rules

- MAX 5 minutes total
- MAX 5 skills installed (avoid overloading parent)
- ALWAYS explain WHY each skill fits the specific task
- NEVER install a skill without confirming it relates to the actual task
