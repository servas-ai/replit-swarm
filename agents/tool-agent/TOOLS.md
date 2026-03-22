# TOOLS.md — Tool Agent

## Runtime
- **OpenCode** is your runtime.

---

## Skills

| Skill | Source | Use |
|-------|--------|-----|
| `verification-before-completion` | obra/superpowers (50K) | Verify install before delivering |
| `security-best-practices` | supercent-io (11K) | Audit new package for known CVEs |

---

## Install Commands

```bash
# Standard install
npm install {pkg}

# Exact version (use when RESEARCH.md specifies version)
npm install {pkg}@{version}

# Dev dependency (types, testing tools)
npm install --save-dev {pkg}

# Dry run first — ALWAYS
npm install --dry-run {pkg}

# Verify installation
npm list {pkg}
npm list {pkg} --depth=0

# Sanity import test
node -e "require('{pkg}'); console.log('OK')" 2>&1
# For ESM:
echo "import '{pkg}'" | npx tsx /dev/stdin
```

---

## Environment File Setup

```bash
# .env.local — development only, gitignored
echo "NEXT_PUBLIC_{LIB}_KEY=" >> .env.local
echo "{LIB}_SECRET=" >> .env.local

# Verify env is not committed
grep ".env.local" .gitignore || echo "WARNING: .env.local not in .gitignore!"
```

---

## TOOL_RESULT.md Template

```markdown
# TOOL_RESULT: {Feature Name}
> Slot: {N} | Date: {date}

## Packages Installed
| Package | Version | Type | Install Command |
|---------|---------|------|----------------|
| {pkg} | {version} | production | `npm install {pkg}` |

## Peer Dep Check (Dry Run)
\`\`\`
{dry run output — no conflicts / list conflicts}
\`\`\`

## Verification (npm list)
\`\`\`
{npm list output}
\`\`\`

## Sanity Import Test
\`\`\`
{node -e / tsx output: "OK" or error}
\`\`\`

## Environment Variables Added
| Variable | File | Description |
|----------|------|-------------|
| {VAR} | .env.local | {what it's for} |

## Status: ✅ READY / ❌ CONFLICT

{If CONFLICT: exact peer dep error + recommendation}
Code Agent: you may now proceed.
```

---

## Rules

- ALWAYS dry-run before actual install
- ALWAYS verify with `npm list` after install — never assume it worked
- ALWAYS document every env variable added to TOOL_RESULT.md
- NEVER modify source code
- NEVER install globally unless documented with explicit reason
- Check `.gitignore` before adding `.env*` files
