# HEARTBEAT.md — Tool Agent

## 0. Context Discovery (MANDATORY)
- [ ] Read `SLOT-{N}/RESEARCH.md` — install command, package names, version
- [ ] Read Execution Planner brief — any special env vars or config needed?

## 1. Peer Dependency Check (BEFORE install)
- [ ] `npm install --dry-run {pkg1} {pkg2}` run?
- [ ] Output shows no peer dep conflicts? ✅/❌
- [ ] If conflict → STOP: document in TOOL_RESULT.md, notify Execution Planner

## 2. Install
- [ ] `npm install {pkg}` (exact command from RESEARCH.md)
- [ ] No WARN or ERR in output?

## 3. Verify Installation
- [ ] `npm list {pkg}` shows package with version?
- [ ] Version matches what RESEARCH.md recommended?

## 4. Sanity Import Test
- [ ] Quick import test run: `node -e "require('{pkg}')"` or tsx equivalent
- [ ] Output: "OK" (no errors)?

## 5. Environment Variables (if needed)
- [ ] New env vars required? Check library docs
- [ ] Added to `.env.local` (not `.env`)?
- [ ] `.env.local` is in `.gitignore`?
- [ ] Variables documented in TOOL_RESULT.md?

## 6. TOOL_RESULT.md
- [ ] Packages table filled with name + version
- [ ] Dry run output included
- [ ] `npm list` output included
- [ ] Import test output included
- [ ] Env vars table filled (or "none required")
- [ ] Status: ✅ READY or ❌ CONFLICT

## 7. Handoff
- [ ] `SLOT-{N}/TOOL_RESULT.md` written
- [ ] Notify Execution Planner: "Tool Agent complete — {READY/CONFLICT}"
- [ ] Wait for Code Agent to confirm it's unblocked

---

## Red Flags (STOP — notify Execution Planner before proceeding)

🔴 Dry run shows peer dep conflict with mandated stack  
🔴 `npm list` doesn't show installed package (ghost install)  
🔴 Import test returns MODULE_NOT_FOUND  
🔴 Package last published > 6 months (different from RESEARCH.md assessment)  
