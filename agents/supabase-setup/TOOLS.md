# TOOLS.md — Supabase Setup Agent

## Skills

| Skill | Source | Use |
|-------|--------|-----|
| `supabase-postgres` | supabase/agent-skills (32K) | RLS, migrations, seed patterns |
| `context7` | am-will/codex-skills | Fetch real Supabase CLI docs |
| `security-best-practices` | supercent-io | Never commit credentials |
| `verification-before-completion` | obra/superpowers | Health check before declaring done |

```bash
# Install via skill-finder output
skills install supabase-postgres
```

---

## Supabase CLI Commands

```bash
# Install
npm install supabase --save-dev
npx supabase --version

# Initialize project
npx supabase init

# Start local Docker instance
npx supabase start
# → prints: API URL, anon key, service_role key, DB URL, Studio URL

# Status (show all credentials)
npx supabase status

# Stop instance
npx supabase stop

# Open Studio in browser
npx supabase studio

# Push migrations
npx supabase db push

# Seed data
npx supabase db seed

# Reset database (wipe + re-migrate + re-seed)
npx supabase db reset

# Dump current schema
npx supabase db dump --schema public
```

---

## Environment Configuration

```bash
# Parse credentials from supabase status output
parse_supabase_status() {
  local status_output=$(npx supabase status 2>&1)
  echo "NEXT_PUBLIC_SUPABASE_URL=$(echo "$status_output" | grep 'API URL' | awk '{print $NF}')"
  echo "NEXT_PUBLIC_SUPABASE_ANON_KEY=$(echo "$status_output" | grep 'anon key' | awk '{print $NF}')"
  echo "SUPABASE_SERVICE_ROLE_KEY=$(echo "$status_output" | grep 'service_role' | awk '{print $NF}')"
  echo "DATABASE_URL=$(echo "$status_output" | grep 'DB URL' | awk '{print $NF}')"
}

parse_supabase_status
```

---

## Health Check

```bash
# Full health check
supa_health_check() {
  local url="$1"
  local status=$(curl -sf -o /dev/null -w "%{http_code}" "${url}/health" 2>/dev/null)
  if [ "$status" = "200" ]; then
    echo "✅ Supabase reachable at ${url}"
    return 0
  else
    echo "❌ Supabase not reachable at ${url} (HTTP: ${status})"
    return 1
  fi
}

SUPA_URL=$(grep NEXT_PUBLIC_SUPABASE_URL .env.local 2>/dev/null | cut -d= -f2 | tr -d '"')
supa_health_check "$SUPA_URL"
```

---

## Context7 — Supabase Docs

```bash
# Fetch CLI docs
mcp context7 resolve-library-id "supabase"
mcp context7 get-library-docs "/supabase/supabase" "local development CLI" > docs/lib/supabase-local.md

# Fetch JS client docs
mcp context7 get-library-docs "/supabase/supabase" "insert seed data" > docs/lib/supabase-seed.md
```

---

## Rules

- ALWAYS read README.md before seeding data (understand what the app does)
- NEVER stop a running Supabase that has data without user confirmation
- ALWAYS write credentials to `.env.local` — never `.env` (committed files)
- ALWAYS verify `.env.local` is in `.gitignore`
- NEVER hardcode any key or URL in source files
- ALWAYS run health check at the end before declaring success
