---
name: session-handoff
description: Generate handoff documents for session continuation. Creates context for the next session to resume seamlessly.
version: 1.0.0
user-invocable: true
metadata:
  openclaw:
    requires:
      bins:
        - git
    emoji: "📋"
---

# Session Handoff

Create handoff documentation for seamless session continuation.

## Purpose

Unlike wrap-up (personal checklist), handoff is **written for the next session** - whether that's you later or another developer.

## Trigger

Use when:
- Pausing work mid-task
- User says "handoff", "continue later", "pass to next session"
- Ending session with intent to resume
- Switching contexts temporarily

## Workflow

### 1. Gather Current State

```bash
git status
git branch --show-current
git log --oneline -5
git diff --stat
```

### 2. Document Work Status

List:
- **Completed**: Finished tasks with commit references
- **In Progress**: Current work with specific locations
- **Pending**: Planned but not started

### 3. Capture Decisions

Record key decisions made and their reasoning:
- Why this approach over alternatives
- Trade-offs considered
- User preferences noted

### 4. Note Learnings

Any insights that would help the next session.

### 5. Generate Resume Context

Create a summary the next session can quickly parse.

## Output Format

```markdown
## Session Handoff

### Branch Status
- Current branch: `feature/user-auth`
- Base: `main` (up to date)
- Commits ahead: 3

### Committed Changes
1. `abc123` - feat: add login endpoint
2. `def456` - feat: add JWT token generation
3. `ghi789` - test: add auth endpoint tests

### Test Status
- 45 passing, 0 failing
- Coverage: 82%

### Completed
- [x] Login endpoint implementation
- [x] JWT token generation
- [x] Input validation

### In Progress
- [ ] Logout endpoint
  - Location: `src/routes/auth.ts:45`
  - Status: Handler scaffolded, needs session invalidation
  - Next step: Implement token blacklist

### Pending
- [ ] Password reset flow
- [ ] Rate limiting on auth endpoints
- [ ] API documentation update

### Decisions Made
1. **JWT over sessions**: Chose JWT for stateless scaling
   - Trade-off: Harder to invalidate, using short expiry + refresh tokens
2. **bcrypt over argon2**: Project already uses bcrypt elsewhere

### Learnings
- Auth middleware expects `Authorization: Bearer <token>` format
- Test fixtures in `test/fixtures/auth.ts` have valid mock tokens

### Files Touched
- `src/routes/auth.ts` (modified)
- `src/middleware/auth.ts` (new)
- `src/utils/jwt.ts` (new)
- `test/routes/auth.test.ts` (new)

### Potential Gotchas
- Token secret must be set in `.env` (see `.env.example`)
- Tests fail without `NODE_ENV=test` due to mock detection

### Resume Command
To continue this work:
\`\`\`bash
git checkout feature/user-auth
# Open src/routes/auth.ts:45 - logout handler
# Next: implement token blacklist in src/utils/jwt.ts
\`\`\`
```

## Key Principle

> Write for the reader (next session), not the writer.

Include specific file paths, line numbers, and actionable next steps.
