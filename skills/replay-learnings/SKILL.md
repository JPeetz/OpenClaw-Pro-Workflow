---
name: replay-learnings
description: Surface past learnings relevant to the current task before starting work. Searches memory, recalls past mistakes, and applies prior patterns.
version: 1.0.0
user-invocable: true
metadata:
  openclaw:
    emoji: "🔁"
---

# Replay Learnings

Surface relevant past learnings before starting a new task - "muscle memory" for coding sessions.

## Trigger

Use when:
- Starting a new task
- User asks "what do I know about..."
- User says "previous mistakes", "lessons learned"
- User says "remind me about..." or "replay"
- Before implementing something that might have prior patterns

## Workflow

### 1. Extract Keywords
Parse the task description for relevant terms.

Example: "auth refactor" → `auth`, `middleware`, `refactor`, `authentication`

### 2. Search Memory
Look for matches in:
- MEMORY.md (learnings store)
- Session history files
- Previous correction logs

```bash
grep -i "auth\|middleware\|refactor" ~/.openclaw/workspace/MEMORY.md
```

### 3. Review History
Check for similar past work:
- Previous sessions involving these files
- Correction rates for similar tasks
- Patterns that emerged

### 4. Rank and Surface
Present top learnings by relevance, not recency.

### 5. Suggest Exploration
If no learnings found, recommend investigating first.

## Output Format

```text
## REPLAY BRIEFING

### Relevant Learnings (3 found)

1. **[Navigation]** Auth middleware is in src/middleware/auth.ts,
   not src/auth/middleware.ts
   - Correction rate: Applied 3 times

2. **[Testing]** Auth tests require mock JWT tokens from
   test/fixtures/tokens.ts
   - Last used: 2 days ago

3. **[Architecture]** This project uses refresh token rotation -
   don't store tokens in localStorage
   - Original mistake: Suggested localStorage, user corrected

### Session History
- Last auth work: 5 sessions ago (8 corrections, 12 learnings)
- Similar refactors: 3 sessions (avg 4 corrections each)

### Suggested Approach
Based on past patterns, start by:
1. Read existing auth middleware
2. Check test fixtures for mock setup
3. Review token rotation implementation
```

## Rules

- Rank by relevance, not just recency
- Include original mistake context for understanding
- Flag high correction-rate sessions (might indicate tricky areas)
- If no learnings match, say so explicitly - don't force irrelevant results
- Suggest exploration if the topic is unfamiliar

## Example

```text
User: Let's refactor the payment processing

Agent: Let me replay relevant learnings...

## REPLAY BRIEFING

### Relevant Learnings (2 found)

1. **[Architecture]** Payment processing uses the Strategy pattern -
   each provider (Stripe, PayPal) is a separate class implementing
   PaymentProvider interface.
   - Source: Session 3 days ago

2. **[Testing]** Payment tests require sandbox API keys in .env.test,
   not production keys.
   - Original mistake: Used production keys in tests

### No History Found
This is your first refactor of payment code in recent sessions.
Recommend reading through src/payments/ first.

Ready to proceed with the refactor?
```
