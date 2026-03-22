# HEARTBEAT.md — Supabase Setup Agent

## 0-A. 🔍 Spawn Skill Finder (MANDATORY — before any Supabase work)
```bash
# Spawn Skill Finder with Supabase-specific keywords
keywords: "supabase local setup", "supabase seed demo", "supabase docker"
output: SLOT-setup/SKILLS_FOUND.md
max_time: 5 minutes
```
- [ ] Skill Finder spawned
- [ ] SKILLS_FOUND.md received → `supabase-postgres` skill loaded

## 0-B. Context Discovery
- [ ] Read `README.md` (first 30 lines) — what kind of app is this?
- [ ] Check for existing `supabase/` directory
- [ ] Check for existing `.env.local` with Supabase vars
- [ ] Check for `drizzle/` or Prisma schema (affects migration approach)

## 1. Detect Backend State
```bash
# Run all 3 checks from AGENTS.md Phase 1
docker --version
supabase status 2>&1 | head -5
grep "NEXT_PUBLIC_SUPABASE_URL" .env.local 2>/dev/null
```
- [ ] Docker available? ✅/❌ (if ❌ → SUPABASE_SETUP.md: ERROR, notify user)
- [ ] Current state identified: RUNNING / NOT_STARTED / MISSING_ENV / UNREACHABLE
- [ ] If RUNNING + healthy → skip to Phase 5 (seed check only)

## 2. Start Local Instance (if needed)
- [ ] `npx supabase init` (if no `supabase/` dir)
- [ ] `npx supabase start` → wait for "Started supabase local development setup"
- [ ] Credentials captured from `npx supabase status`

## 3. Configure `.env.local`
- [ ] Credentials written to `.env.local`
- [ ] Existing non-Supabase vars preserved
- [ ] `.env.local` confirmed in `.gitignore`

## 4. Run Migrations
- [ ] Migration source identified: `supabase/migrations/` | `drizzle/` | none
- [ ] `npx supabase db push` OR `npx drizzle-kit push` run
- [ ] If no schema: starter schema created + pushed

## 5. Seed Demo Data
- [ ] README read → app domain understood
- [ ] Realistic demo data written to `supabase/seed.sql` (not lorem ipsum)
- [ ] `npx supabase db seed` run successfully

## 6. Health Check
```bash
curl -sf "${SUPABASE_URL}/health" → HTTP 200?
```
- [ ] Health check returns 200? ✅/❌
- [ ] `npx supabase studio` accessible at 54323?

## 7. Write SUPABASE_SETUP.md
- [ ] Status: ✅ RUNNING or ❌ FAILED
- [ ] Connection details included
- [ ] Tables + seed counts documented
- [ ] Next steps for dev written

## 8. Hand Off
- [ ] Notify caller (Bootstrap Agent or CTO): "Supabase ready — {URL}"

---

## Red Flags

🔴 Docker not installed → cannot start local Supabase → log ERROR, notify user immediately
🔴 `supabase start` takes > 3 min → Docker image pulling, just wait (max 10 min)
🔴 Port 54321/54323 already in use → existing Supabase running, don't stop, use existing
🔴 Migration fails → skip seeding, log schema error, deliver partial SUPABASE_SETUP.md
🔴 `.env.local` would expose keys in git → STOP, check .gitignore before writing
