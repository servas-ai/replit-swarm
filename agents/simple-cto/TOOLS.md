# TOOLS.md — Simple CTO

## Runtime
- **OpenCode** is your runtime. Shell access, internet access.

## Paperclip API (quick reference)

```bash
# Identity
curl -sf -H "Authorization: Bearer $TOKEN" $BASE/api/agents/me

# Inbox
curl -sf -H "Authorization: Bearer $TOKEN" \
  "$BASE/api/companies/$COMPANY_ID/issues?assigneeAgentId=$AGENT_ID&status=todo"

# PATCH issue
curl -X PATCH -H "Authorization: Bearer $TOKEN" \
  -H "X-Paperclip-Run-Id: $RUN_ID" \
  -H "Content-Type: application/json" \
  -d '{"status": "done"}' $BASE/api/issues/$ISSUE_ID

# Spawn sub-agent
curl -X POST -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title": "...", "assigneeAgentId": "...", "parentId": "'$ISSUE_ID'", "status": "todo"}' \
  $BASE/api/companies/$COMPANY_ID/issues
```

## Scoring

```bash
# Minimal scoring (files-based)
SCORE=0
grep -q "0 failed" SLOT-01/CODE_RESULT.md 2>/dev/null && SCORE=$((SCORE+3))
grep -q "✅ PASS" SLOT-01/UI_VALIDATION.md 2>/dev/null && SCORE=$((SCORE+3))
grep -q "github.com" SLOT-01/DEPLOY_RESULT.md 2>/dev/null && SCORE=$((SCORE+4))
echo "Score: $SCORE/10"
```
