---
name: learn-rule
description: Capture corrections and lessons as persistent learning rules with category, mistake, and correction. Use after mistakes or when told to remember something.
version: 1.0.0
user-invocable: true
metadata:
  openclaw:
    emoji: "📚"
---

# Learn Rule

Capture lessons into persistent memory using a structured format.

## Trigger

Use when:
- User says "remember this", "add to rules", "don't forget"
- After making a mistake that should be prevented
- When a useful pattern emerges
- User says "learn from this" or "note this"

## Workflow

1. **Identify the Lesson**
   - What specific mistake or insight?
   - What context triggered it?
   - How to prevent/replicate it?

2. **Format the Rule**
   ```
   [LEARN] Category: Specific, actionable statement

   Mistake: What went wrong (if applicable)
   Correction: How to do it right
   ```

3. **Propose for Approval**
   Present the formatted rule and wait for user confirmation.

4. **Persist to Memory**
   After approval, add to MEMORY.md or equivalent learning store.

## Categories

| Category | Use For |
|----------|---------|
| Navigation | File paths, finding code, project structure |
| Editing | Code changes, syntax patterns, refactoring |
| Testing | Test patterns, mocking, coverage |
| Git | Version control, branching, commits |
| Quality | Linting, formatting, code review |
| Context | Requirements, scope, user preferences |
| Architecture | Design patterns, system structure |
| Performance | Optimization, efficiency |

## Format Rules

- Be specific, not generic
- Include actionable guidance
- Reference specific files/patterns when relevant
- Keep rules concise (1-2 sentences)

### Good Examples

```
[LEARN] Navigation: The database models are in src/models/, not src/db/

[LEARN] Testing: This project uses vitest, not jest - use vi.mock() for mocking

[LEARN] Git: Always create feature branches from 'develop', not 'main'
```

### Bad Examples

```
[LEARN] General: Be more careful (too vague)

[LEARN] Code: Write better code (not actionable)
```

## Critical Rule

**Always wait for user approval before persisting.**

Never auto-save learnings. The user must confirm the rule is correct and worth remembering.

## Example Flow

```text
User: You edited the wrong file again

Agent: I edited src/utils.ts when you meant src/lib/utils.ts.

Proposed learning:

[LEARN] Navigation: Confirm full path before editing files with
common names. This project has utils.ts in both src/ and src/lib/.

Mistake: Assumed utils.ts was in src/ root
Correction: Always verify the full path when multiple files share a name

Should I add this to memory? [y/n]

User: y

Agent: ✓ Added to MEMORY.md under Navigation category.
```
