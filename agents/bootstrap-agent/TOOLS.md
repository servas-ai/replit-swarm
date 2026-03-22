# TOOLS.md — Bootstrap Agent

## File Detection Commands

```bash
# Check if file exists and is not a placeholder
is_template() {
  local file="$1"
  local placeholder="$2"
  [ ! -f "$file" ] && echo "MISSING" && return
  grep -q "$placeholder" "$file" && echo "UNFILLED" && return
  echo "OK"
}

# Run all checks
echo "=== BOOTSTRAP CHECK ==="
echo "FEATURE_TASKS : $(is_template FEATURE_TASKS.md 'Add your first feature here')"
echo "ARCH_DOC      : $(is_template SYSTEM_ARCHITECTURE.md 'Add your first feature here')"
echo "=============================="
```

## Project Auto-Detection (for architecture-filler)

```bash
# Detect framework
cat package.json | grep -E '"next"|"react"|"vite"|"express"' | head -5

# Detect database
cat package.json | grep -E '"drizzle|prisma|supabase|postgres|mongo"' | head -5

# Directory structure
find . -maxdepth 3 -type d \
  ! -path './.git*' \
  ! -path './node_modules*' \
  ! -path './.next*' \
  | sort

# Key config files
ls -1 *.config.* *.json 2>/dev/null | grep -v node_modules
```

## Auto-Generated Feature Tasks (fallback, no user input)

If user doesn't respond in 2 minutes, write these starter tasks based on project type:

```markdown
## P0 — Urgent (auto-generated — please refine)
- [ ] Set up authentication (Supabase Auth / better-auth)
- [ ] Create main dashboard layout with navigation
- [ ] Add core data model and database schema (Drizzle + Supabase)

## P1 — Next
- [ ] Build primary CRUD feature for main entity
- [ ] Add real-time updates via Supabase Realtime

## P2 — Future
- [ ] Add user preferences and settings page
- [ ] Implement CSV/PDF export for data tables
- [ ] Add email notifications (Resend)
```

## BOOTSTRAP_STATUS.md Template

```markdown
# BOOTSTRAP_STATUS
> Created: {date} | Agent: Bootstrap Agent

## File Status
| File | Status | Action taken |
|------|--------|-------------|
| FEATURE_TASKS.md | MISSING / UNFILLED / OK | Filler spawned / Auto-generated / Skipped |
| SYSTEM_ARCHITECTURE.md | MISSING / UNFILLED / OK | Filler spawned / Auto-detected / Skipped |

## Overall: NEEDS_SETUP / COMPLETE

## Notes
{Any warnings — e.g., "auto-generated tasks, please review and refine"}

## Bootstrap: COMPLETE ✅
> CTO Orchestrator started at: {timestamp}
```
