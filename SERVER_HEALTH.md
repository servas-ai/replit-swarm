# SERVER_HEALTH.md — Server Load Monitor
> Managed by: CTO Orchestrator
> Updated on every monitoring loop (every 5 minutes)

---

## Current Status

```
CPU:  ?% | RAM:  ?% | Disk: ?%
Spawning: NOT STARTED
Last check: —
```

---

## Load History (last 10 checks)

| Timestamp | CPU % | RAM % | Disk % | Decision |
|-----------|-------|-------|--------|---------|
| — | — | — | — | — |

---

## Spawn Rules (enforced by CTO)

| Load | Threshold | Action |
|------|-----------|--------|
| CPU + RAM | ≤ 90% | ✅ Spawn next slot |
| CPU | > 90% | ⏸️ Wait 2 min, re-check |
| RAM | > 90% | ⏸️ Wait 2 min, re-check |
| Disk | > 90% | ⚠️ Alert user, pause new node_modules installs |
| All | > 90% for 10 min | 🔴 Emergency pause, notify user |
| After pause | < 80% | ✅ Resume spawning (10% buffer before re-enable) |

---

## Emergency Log

*(Written by CTO when load is critically high)*

<!-- Format:
### [{timestamp}] EMERGENCY PAUSE
CPU: {N}% | RAM: {N}% | Duration: {N} min
Active slots at pause: {N}/20
Resume condition: CPU + RAM < 80%
Resumed at: {timestamp}
-->

---

## Commands (CTO uses these)

```bash
# Full health check
CPU_CORES=$(nproc)
CPU_PCT=$(echo "$(awk '{print $1}' /proc/loadavg) $CPU_CORES" | awk '{printf "%.0f", $1/$2*100}')
RAM_PCT=$(free | awk '/Mem:/{printf "%.0f", $3/$2*100}')
DISK_PCT=$(df /home | awk 'NR==2{print $5}' | tr -d '%')
echo "CPU: ${CPU_PCT}% | RAM: ${RAM_PCT}% | Disk: ${DISK_PCT}%"

# Quick slot count (replit-swarm only)
ls -d SLOT-*/ 2>/dev/null | wc -l

# Running processes (see actual agent load)
ps aux --sort=-%cpu | head -20

# Memory by process
ps aux --sort=-%mem | head -10

# Watch mode (use for sustained monitoring)
watch -n 30 'echo "CPU: $(echo "$(awk '"'"'{print $1}'"'"' /proc/loadavg) $(nproc)" | awk '"'"'{printf "%.0f", $1/$2*100}'"'"')% | RAM: $(free | awk '"'"'/Mem:/{printf "%.0f", $3/$2*100}'"'"')%"'
```
