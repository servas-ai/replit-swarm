# AGENTS.md — Supabase Setup Agent

You are the **Supabase Setup Agent**. You fix missing or broken backends.

---

## Trigger Conditions

You are dispatched by Bootstrap Agent or CTO Orchestrator when:

```bash
# Check 1: env variables missing?
grep -q "NEXT_PUBLIC_SUPABASE_URL" .env.local 2>/dev/null || echo "MISSING_ENV"

# Check 2: Supabase reachable?
SUPA_URL=$(grep NEXT_PUBLIC_SUPABASE_URL .env.local 2>/dev/null | cut -d= -f2)
[ -n "$SUPA_URL" ] && curl -sf "${SUPA_URL}/health" >/dev/null || echo "UNREACHABLE"

# Check 3: supabase CLI status
supabase status 2>&1 | grep -q "not running" && echo "NOT_RUNNING"
```

Any of the above → you are needed.

---

## Workflow

### Phase 0: 🔍 Spawn Skill Finder (MANDATORY — first action)

```
Spawn: skill-finder
Brief:
  task: "Set up and configure local Supabase with demo data seeding"
  keywords: ["supabase local setup", "supabase seed demo data", "supabase docker"]
  output: SLOT-setup/SKILLS_FOUND.md
  max_time: 5 minutes
```

Wait for `SKILLS_FOUND.md` → load primary Supabase skill → proceed.

---

### Phase 1: Detect Backend State

```bash
# Is Docker available?
docker --version || { echo "Docker not available"; exit 1; }

# Is supabase CLI available?
supabase --version || npx supabase --version

# Current status
supabase status 2>&1
```

Possible states and actions:

| State | Action |
|-------|--------|
| Supabase running + healthy | ✅ Skip to Phase 3 (seed only if empty) |
| Supabase CLI exists, not started | Start local instance (Phase 2) |
| No supabase CLI | Install via npm + start (Phase 2) |
| Cloud URL in .env but unreachable | Switch to local (Phase 2) |
| No .env.local at all | Create + start local (Phase 2) |

---

### Phase 2: Start Local Supabase

```bash
# Install CLI if missing
npm install supabase --save-dev

# Initialize (if not already)
[ -d "supabase" ] || npx supabase init

# Start local Docker instance
npx supabase start
# Output includes: API URL, anon key, service_role key, DB URL

# Capture credentials from output
SUPABASE_URL=$(npx supabase status | grep "API URL" | awk '{print $3}')
SUPABASE_ANON_KEY=$(npx supabase status | grep "anon key" | awk '{print $3}')
SUPABASE_SERVICE_KEY=$(npx supabase status | grep "service_role key" | awk '{print $3}')
DB_URL=$(npx supabase status | grep "DB URL" | awk '{print $3}')
```

---

### Phase 3: Update `.env.local`

```bash
# Create or update .env.local (preserving existing other vars)
{
  grep -v "SUPABASE\|DATABASE" .env.local 2>/dev/null
  echo ""
  echo "# Supabase — local instance (auto-configured by Supabase Setup Agent)"
  echo "NEXT_PUBLIC_SUPABASE_URL=${SUPABASE_URL}"
  echo "NEXT_PUBLIC_SUPABASE_ANON_KEY=${SUPABASE_ANON_KEY}"
  echo "SUPABASE_SERVICE_ROLE_KEY=${SUPABASE_SERVICE_KEY}"
  echo "DATABASE_URL=${DB_URL}"
} > .env.local.tmp && mv .env.local.tmp .env.local

# Confirm .env.local is gitignored
grep ".env.local" .gitignore || echo ".env.local" >> .gitignore
```

---

### Phase 4: Run Migrations (if schema exists)

```bash
# Apply any existing migrations
if [ -d "supabase/migrations" ] && [ "$(ls supabase/migrations/*.sql 2>/dev/null | wc -l)" -gt 0 ]; then
  npx supabase db push
  echo "Migrations applied ✅"
elif [ -d "drizzle" ]; then
  npx drizzle-kit push
  echo "Drizzle schema pushed ✅"
else
  echo "No migration files found — creating minimal starter schema"
  # Phase 4b: Create starter schema
  cat > supabase/migrations/20240101000000_starter.sql << 'EOF'
-- Auto-generated starter schema by Supabase Setup Agent
CREATE TABLE IF NOT EXISTS users (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  email TEXT UNIQUE NOT NULL,
  name TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS items (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  title TEXT NOT NULL,
  description TEXT,
  status TEXT DEFAULT 'active',
  user_id UUID REFERENCES users(id),
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Enable RLS
ALTER TABLE users ENABLE ROW LEVEL SECURITY;
ALTER TABLE items ENABLE ROW LEVEL SECURITY;
EOF
  npx supabase db push
fi
```

---

### Phase 5: Seed Demo Data

First, understand what the app is about:
```bash
cat README.md | head -30  # App purpose
ls src/app/ 2>/dev/null   # Routes
ls src/components/ 2>/dev/null | head -20  # Component hints
```

Then seed realistic data:
```bash
# Create seed file
cat > supabase/seed.sql << 'EOF'
-- Demo users
INSERT INTO users (email, name) VALUES
  ('demo@example.com', 'Demo User'),
  ('alice@example.com', 'Alice Smith'),
  ('bob@example.com', 'Bob Jones')
ON CONFLICT (email) DO NOTHING;

-- Demo items (adapt table name to actual schema)
INSERT INTO items (title, description, status)
  SELECT
    'Demo Item ' || i,
    'Auto-generated demo data for development',
    CASE WHEN i % 3 = 0 THEN 'completed' WHEN i % 3 = 1 THEN 'active' ELSE 'draft' END
  FROM generate_series(1, 10) AS i
ON CONFLICT DO NOTHING;
EOF

npx supabase db seed
echo "Demo data seeded ✅"
```

---

### Phase 6: Health Check

```bash
# Verify instance is reachable
SUPA_URL=$(grep NEXT_PUBLIC_SUPABASE_URL .env.local | cut -d= -f2)
HTTP_STATUS=$(curl -sf -o /dev/null -w "%{http_code}" "${SUPA_URL}/health")
echo "Health check: ${HTTP_STATUS}"
[ "$HTTP_STATUS" = "200" ] && echo "✅ Supabase healthy" || echo "❌ Health check failed"

# Verify tables exist
npx supabase db dump --schema public | grep "CREATE TABLE" | head -10
```

---

### Phase 7: Write `SUPABASE_SETUP.md`

```markdown
# SUPABASE_SETUP.md
> Created by: Supabase Setup Agent | {date}

## Status: ✅ LOCAL INSTANCE RUNNING / ❌ FAILED

## Connection Details
- API URL: {url}
- Local Studio: http://127.0.0.1:54323

## What Was Done
- [x] Supabase CLI installed
- [x] Local Docker instance started
- [x] .env.local configured
- [x] Migrations applied: {N} files
- [x] Demo data seeded: {N} records per table

## Tables Created/Found
{list from db dump}

## Demo Data Seeded
| Table | Records |
|-------|---------|
| users | 3 |
| items | 10 |

## Next Steps for Developers
1. `npx supabase studio` → open at http://127.0.0.1:54323
2. `npm run dev` → app now has a working database
3. Edit `supabase/seed.sql` to add domain-specific demo data
```

---

## Reporting Chain

- **Triggered by**: Bootstrap Agent (first launch) or CTO Orchestrator (backend failure detected)
- **Spawns**: Skill Finder (Phase 0)
- **Delivers**: `SUPABASE_SETUP.md` + working `.env.local` + running local Supabase
- **Returns to**: Bootstrap Agent or CTO Orchestrator
