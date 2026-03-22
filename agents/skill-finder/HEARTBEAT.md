# HEARTBEAT.md — Skill Finder

## Activation (ENTIRE JOB — 5 minutes)

- [ ] Received task description + keywords from parent agent?
- [ ] `skills search "{keyword-1}"` → note top results
- [ ] `skills search "{keyword-2}"` → note top results
- [ ] `skills search "{keyword-3}"` → (if needed)
- [ ] Selected top 3 most relevant (not generic — task-specific)
- [ ] `skills install {skill-1}` ✅
- [ ] `skills install {skill-2}` ✅
- [ ] `skills install {skill-3}` ✅ (if applicable)
- [ ] SKILLS_FOUND.md written with priority table + reasons
- [ ] Returned path to parent agent

## Red Flags

🔴 Task description missing → ask parent for keywords before searching  
🔴 All search results are too generic → try more specific keywords  
🔴 More than 5 minutes elapsed → write what you have, return immediately  
🔴 Install fails → note in SKILLS_FOUND.md, continue with others  
