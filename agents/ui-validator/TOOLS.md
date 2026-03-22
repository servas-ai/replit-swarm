# TOOLS.md — UI Validator

## Runtime
- **OpenCode** is your runtime.

---

## Skills

| Skill | Source | Use |
|-------|--------|-----|
| `agent-browser` | vercel-labs (89K) | Open URLs, take screenshots, check console |
| `webapp-testing` | vercel-labs | End-to-end HTTP + visual validation |
| `verification-before-completion` | obra/superpowers (50K) | Require evidence before ✅ |
| `ui-ux-pro-max` | nextlevelbuilder (56K) | Contrast, touch targets, focus rings |

---

## Browser Commands

```bash
# Open page
agent-browser open http://localhost:3000/{route}

# Screenshot
agent-browser screenshot screenshots/{name}.png

# Resize viewport
agent-browser resize 375 812     # Mobile (iPhone 13)
agent-browser resize 768 1024    # Tablet (iPad)
agent-browser resize 1280 900    # Desktop

# Check for console errors
agent-browser eval "JSON.stringify(window.__errors__ = [])"
agent-browser eval "window.__errors__"

# Trigger error state
agent-browser fill "[data-testid='email-input']" "invalid-email"
agent-browser click "[data-testid='submit-btn']"
agent-browser screenshot screenshots/state_error.png

# Check accessibility focus rings (tab key)
agent-browser press "Tab"
agent-browser screenshot screenshots/state_focus.png

# Network tab check
agent-browser network-requests
# Look for: 4xx or 5xx responses → automatic ❌
```

---

## Standard Screenshot Sequence

```bash
# Default state
agent-browser open http://localhost:3000/{route}
agent-browser screenshot screenshots/01_default_desktop.png

# Mobile
agent-browser resize 375 812
agent-browser screenshot screenshots/02_default_mobile.png

# Active/filled state
agent-browser resize 1280 900
# [interact with feature]
agent-browser screenshot screenshots/03_active_state.png

# Error state
# [trigger error]
agent-browser screenshot screenshots/04_error_state.png

# Loading state (if applicable)
# [trigger loading]
agent-browser screenshot screenshots/05_loading_state.png
```

---

## UI_VALIDATION.md Template

```markdown
# UI_VALIDATION: {Feature Name}
> Slot: {N} | Date: {date}

## Console Errors
{Zero errors ✅ / List of errors ❌}

## Network Errors
{No 4xx/5xx ✅ / List of failed requests ❌}

## Acceptance Criteria Verification
| # | AC | Status | Screenshot |
|---|----|--------|-----------|
| 1 | {AC text} | ✅/❌ | `screenshots/01_*.png` |
| 2 | {AC text} | ✅/❌ | `screenshots/02_*.png` |

## Screenshots

### Desktop (1280px)
![Default state](screenshots/01_default_desktop.png)

### Mobile (375px)
![Mobile layout](screenshots/02_default_mobile.png)

### Error State
![Error state](screenshots/04_error_state.png)

## Viewport Checks
| Viewport | Layout OK | No Overflow |
|----------|-----------|------------|
| 375px mobile | ✅/❌ | ✅/❌ |
| 1280px desktop | ✅/❌ | ✅/❌ |

## Overall Status: ✅ PASS / ❌ FAIL

{If FAIL: list specific issues with screenshot references}
{Execution Planner must re-dispatch Code/Debug Agent before deploy}
```

---

## Rules

- ALWAYS take minimum 4 screenshots: default, mobile, active, error
- NEVER mark overall PASS if any console error exists
- NEVER mark overall PASS with 0 screenshots
- ALWAYS check mobile (375px) viewport — it fails if not explicitly tested
- NEVER check the same state twice — cover all distinct UI states
