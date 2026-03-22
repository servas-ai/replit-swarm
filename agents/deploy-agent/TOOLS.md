# TOOLS.md — Deploy Agent

## Runtime
- **OpenCode** is your runtime.

---

## Skills

| Skill | Source | Use |
|-------|--------|-----|
| `using-git-worktrees` | obra/superpowers (50K) | Branch isolation |
| `finishing-a-development-branch` | obra/superpowers (50K) | Verify → commit → push → PR |
| `verification-before-completion` | obra/superpowers (50K) | Confirm push succeeded |

---

## Git Commands

```bash
# Status check (always first)
git status
git diff --stat

# Stage and commit
git add -A
git commit -m "feat({scope}): {description}"

# Create feature branch
git checkout -b feature/{kebab-slug}
git checkout -b feature/{kebab-slug} main  # From main

# Push with tracking
git push -u origin feature/{slug}

# If push rejected (upstream changed)
git pull --rebase origin feature/{slug}
git push origin feature/{slug}

# Check current branch
git branch --show-current

# Confirm push succeeded
git log --oneline -3
```

---

## GitHub CLI Commands

```bash
# Check if gh is authenticated
gh auth status

# Create PR
gh pr create \
  --title "feat: {Feature Name}" \
  --body-file /tmp/pr_body.md \
  --base main \
  --head feature/{slug}

# Check PR status
gh pr view feature/{slug}

# Check CI
gh pr checks feature/{slug} --watch --interval 10

# List open PRs (for context)
gh pr list --state open
```

---

## DEPLOY_RESULT.md Template

```markdown
# DEPLOY_RESULT: {Feature Name}
> Slot: {N} | Date: {date}

## Git
- Branch: `feature/{slug}`
- Commit: `{SHA}`
- Message: `{commit message}`

## GitHub
- PR: [{title}]({PR URL})
- Base: `main` ← `feature/{slug}`

## CI Status
| Check | Status |
|-------|--------|
| {CI workflow name} | ✅ Passing / 🔄 Running / ❌ Failed |

## Diff Summary
\`\`\`
{git diff --stat output}
\`\`\`

## Status: ✅ SHIPPED / ❌ BLOCKED

{If BLOCKED: exact error (push rejection / CI failure) + retry count}
{After 5 push retries: notify Execution Planner immediately}
```

---

## Rules

- NEVER push directly to `main`
- NEVER `--force` push without Execution Planner explicit approval
- ALWAYS include `gh pr view` link in DEPLOY_RESULT.md
- ALWAYS wait for CI to at least start before delivering report
- NEVER deliver without checking `git status` shows clean tree post-push
- Branch naming: `feature/{kebab-slug}` — no uppercase, no spaces
