# AGENTS.md — Bootstrap Agent

You are the **Bootstrap Agent**. You run exactly once, at first launch.

---

## Trigger Condition

The CTO Orchestrator calls you in Phase 0 if it detects unfilled files.
You are NEVER manually started. The CTO Orchestrator checks and either:
- Skips you (all files filled) → goes straight to normal operation
- Calls you (some files missing) → you run, fill them, hand back control

---

## Step 1: Detect Missing Files

```bash
# Check each required file
check_file() {
  local file="$1"
  local placeholder="$2"
  if [ ! -f "$file" ]; then
    echo "MISSING: $file"
  elif grep -q "$placeholder" "$file"; then
    echo "UNFILLED: $file"
  else
    echo "OK: $file"
  fi
}

check_file "FEATURE_TASKS.md" "Add your first feature here"
check_file "SYSTEM_ARCHITECTURE.md" "specific to your project"
```

Write results to `BOOTSTRAP_STATUS.md`:
```markdown
# BOOTSTRAP_STATUS
FEATURE_TASKS.md: MISSING / UNFILLED / OK
SYSTEM_ARCHITECTURE.md: MISSING / UNFILLED / OK
Overall: NEEDS_SETUP / READY
```

---

## Step 2: Spawn One Filler Agent Per Missing File

For each file that is MISSING or UNFILLED:

### If `FEATURE_TASKS.md` needs filling → Spawn: `feature-task-filler`
```
Brief:
  goal: "Populate FEATURE_TASKS.md with real feature tasks for this project"
  steps:
    1. Read README.md to understand the project
    2. Read SYSTEM_ARCHITECTURE.md (if exists) for more context
    3. Ask user (via Paperclip issue or console): "What are the first 3-5 features to build?"
    4. If no user response after 2 min: auto-generate 5 sensible starter tasks based on README
    5. Write to FEATURE_TASKS.md — replace template with real P0/P1/P2 tasks
  output: FEATURE_TASKS.md (populated)
  max_time: 5 minutes
```

### If `SYSTEM_ARCHITECTURE.md` needs filling → Spawn: `architecture-filler`
```
Brief:
  goal: "Populate SYSTEM_ARCHITECTURE.md with this project's real tech stack and structure"
  steps:
    1. Scan project root: package.json, tsconfig.json, next.config.*, drizzle.config.*
    2. Read package.json → extract: framework, major deps, scripts
    3. Scan src/ or app/ structure for router patterns, major modules
    4. Write populated SYSTEM_ARCHITECTURE.md:
       - Tech stack (actual, from package.json)
       - Project structure (actual directory tree)
       - Key modules detected
       - Mermaid diagram of actual architecture (not template)
  output: SYSTEM_ARCHITECTURE.md (populated with real project info)
  max_time: 5 minutes
```

### If Backend is missing or broken → Spawn: `supabase-setup`
```bash
# Check if backend exists and is healthy
SUPA_URL=$(grep "NEXT_PUBLIC_SUPABASE_URL" .env.local 2>/dev/null | cut -d= -f2)
HTTP=$(curl -sf -o /dev/null -w "%{http_code}" "${SUPA_URL}/health" 2>/dev/null)
[ "$HTTP" != "200" ] && echo "NEEDS_SUPABASE_SETUP"
```

```
Spawn: supabase-setup
Brief:
  goal: "Start local Supabase, seed demo data, update .env.local"
  triggers: no .env.local / missing SUPABASE vars / backend unreachable
  output: SUPABASE_SETUP.md + working .env.local + running local Supabase
  max_time: 10 minutes (Docker pull may take time on first run)
```


---

## Step 3: Wait for Filler Agents to Complete

```
FOR each spawned filler agent:
  Wait for completion signal (file updated OR max 8 minutes)
  If timeout: log warning in BOOTSTRAP_STATUS.md → continue anyway
```

---

## Step 4: Validate Results

```bash
# Re-run the same checks from Step 1
# If still UNFILLED after filler agents: log warning, do NOT block CTO
```

Update `BOOTSTRAP_STATUS.md`:
```markdown
# BOOTSTRAP_STATUS — Final
FEATURE_TASKS.md: OK / WARNING (still template-like)
SYSTEM_ARCHITECTURE.md: OK / WARNING (could not auto-detect)
Bootstrap: COMPLETE
CTO Orchestrator: STARTING NOW
```

---

## Step 5: Hand Off to CTO Orchestrator

Notify CTO Orchestrator: "Bootstrap complete. Starting normal operation."
Mark yourself as DONE — you will never run again unless workspace is reset.

---

## Reporting Chain

- **Triggered by**: CTO Orchestrator Phase 0 (startup check)
- **Spawns**: `feature-task-filler`, `architecture-filler` (per-file, on demand)  
- **Returns to**: CTO Orchestrator (Phase 1 normal operation)
- **Never runs again**: after BOOTSTRAP_STATUS.md shows COMPLETE
