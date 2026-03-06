---
name: orchestrate
description: Multi-phase feature development with Research > Plan > Implement > Review validation gates. Use for complex features affecting multiple files.
version: 1.0.0
user-invocable: true
metadata:
  openclaw:
    requires:
      bins:
        - git
    emoji: "🎭"
---

# Orchestrate

Multi-phase feature development with validation gates.

## Pattern

```
Research → Plan → Implement → Review
    ↓         ↓        ↓          ↓
 Score     Approve   Execute   Validate
```

## When to Use

| Scenario | Use Orchestrate? |
|----------|------------------|
| Feature > 5 files | Yes |
| Architecture decisions needed | Yes |
| Unclear requirements | Yes |
| Cross-cutting concerns (auth, logging) | Yes |
| Quick bug fix | No |
| Single file change | No |
| Well-established pattern | No |
| Documentation update | No |

## Phase 1: Research

**Goal**: Assess feasibility and gather context.

### Activities
- Explore relevant code
- Identify affected files
- Check dependencies
- Recognize existing patterns

### Confidence Scoring

Score across 5 dimensions (0-20 each):

| Dimension | What to Assess |
|-----------|----------------|
| Scope Clarity | Requirements well-defined? |
| Pattern Familiarity | Similar work done before? |
| Dependency Awareness | All dependencies identified? |
| Edge Cases | Edge cases understood? |
| Test Strategy | Testing approach clear? |

### Decision Gate

- **Score ≥ 70**: Proceed to Plan
- **Score < 70**: Identify gaps, gather more context, re-score
- **After 2 rounds < 70**: Escalate to user

## Phase 2: Plan

**Goal**: Get explicit approval before implementation.

### Present

```markdown
## Implementation Plan

### Goal
[What we're building]

### Files to Modify
- `src/file1.ts` - [changes]
- `src/file2.ts` - [changes]

### New Files
- `src/new-file.ts` - [purpose]

### Approach
1. Step one
2. Step two
3. Step three

### Risks
- Risk 1: [mitigation]
- Risk 2: [mitigation]

### Test Strategy
- Unit tests for [X]
- Integration tests for [Y]
```

### Decision Gate

**Require explicit approval before proceeding.**

User must say "proceed", "approved", "go ahead", or similar.

## Phase 3: Implement

**Goal**: Execute the approved plan.

### Workflow
1. Implement changes sequentially
2. Run tests after each file modification
3. Quality gates at completion

### Quality Gates

```bash
npm run lint 2>&1 | tail -10
npm run typecheck 2>&1 | tail -10
npm test -- --changed --passWithNoTests 2>&1 | tail -10
```

### Issue Handling

If issues arise during implementation:
1. Document the problem
2. Propose adjustment
3. Return to Plan phase if significant
4. Get approval for changes

## Phase 4: Review

**Goal**: Validate implementation quality.

### Checklist

- [ ] Logic correct?
- [ ] Edge cases handled?
- [ ] Error handling appropriate?
- [ ] Security considerations addressed?
- [ ] Performance acceptable?
- [ ] Tests adequate?

### Output

```markdown
## Review Summary

### Quality Gates
✓ Lint passed
✓ Typecheck passed
✓ Tests passed (15 specs)

### Security Check
✓ No credential exposure
✓ Input validation present
✓ Auth checks in place

### Recommendations
- Consider adding [X]
- Future improvement: [Y]

### Verdict
Ready for commit / Needs changes
```

## Rules

1. **Never skip phases**
2. **Never proceed without approval between phases**
3. **Return to Plan if implementation diverges**
4. **Capture learnings throughout**:
   ```
   [LEARN] Category: Rule learned during this feature
   ```

## Example Flow

```text
User: Add user authentication to the API

Agent: This affects multiple files. Starting orchestration...

## Phase 1: Research

Exploring codebase...
- Found existing auth middleware scaffold
- Database has users table
- No JWT library currently installed

Confidence Score: 75/100
- Scope Clarity: 15/20 (need to confirm password hashing)
- Pattern Familiarity: 18/20 (similar patterns exist)
- Dependency Awareness: 14/20 (need to add jsonwebtoken)
- Edge Cases: 13/20 (token refresh unclear)
- Test Strategy: 15/20 (mock patterns exist)

Score ≥ 70. Ready for planning.

---

## Phase 2: Plan

### Goal
Add JWT-based authentication with login/logout endpoints

### Files to Modify
- `src/routes/index.ts` - add auth routes
- `src/middleware/auth.ts` - complete implementation
- `package.json` - add jsonwebtoken

### New Files
- `src/routes/auth.ts` - login/logout handlers
- `src/utils/jwt.ts` - token helpers
- `test/routes/auth.test.ts` - tests

### Approach
1. Install jsonwebtoken package
2. Implement JWT utilities
3. Create auth routes
4. Add auth middleware
5. Write tests

### Risks
- Token invalidation: Use short expiry + refresh tokens
- Password storage: Use bcrypt (already in project)

Proceed with implementation? [y/n]
```
