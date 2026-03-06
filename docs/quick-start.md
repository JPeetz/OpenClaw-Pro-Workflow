# Quick Start Guide

Get productive with openclaw-pro-workflow in 5 minutes.

## Minimal Setup

Add these patterns to your OpenClaw workspace (AGENTS.md):

```markdown
## Pro Workflow

### Self-Correction
When corrected, propose rule → add to MEMORY.md after approval.

### Planning
Multi-file tasks: plan first, wait for "proceed".

### Quality
After edits: lint, typecheck, test.

### MEMORY
[Learnings added here]
```

## Essential Commands

| Command | Purpose |
|---------|---------|
| `/smart-commit` | Quality-gated commits |
| `/wrap-up` | End session properly |
| `/learn-rule` | Capture a correction |
| `/orchestrate` | Multi-phase development |
| `/deslop` | Clean up code before commit |

## Core Workflow

### Starting a Session

1. Agent loads learnings from MEMORY.md
2. Use `/replay-learnings` for relevant past patterns
3. Begin work

### During Work

Simple tasks:
- Just do them directly

Complex tasks (>5 files, architecture decisions):
- Use `/orchestrate` for phased approach
- Research → Plan → Implement → Review

### When Corrected

1. Agent acknowledges mistake
2. Proposes `[LEARN] Category: Rule`
3. You approve
4. Rule saved to MEMORY.md

### Before Committing

```
/deslop      # Clean up AI artifacts
/smart-commit  # Quality gates + commit
```

### Ending a Session

```
/wrap-up
```

Captures:
- Changes made
- Quality status
- Learnings
- Next session context

## Learning Categories

Use these categories for corrections:

| Category | Examples |
|----------|----------|
| Navigation | File paths, project structure |
| Editing | Code patterns, syntax |
| Testing | Test setup, mocking |
| Git | Branching, commits |
| Quality | Linting, formatting |
| Context | Requirements, scope |
| Architecture | Design patterns |
| Performance | Optimization |

## Tips for Success

1. **Correct specifically** - "You edited the wrong file" is better than "that's wrong"
2. **Approve learnings** - Build up your MEMORY.md over time
3. **Use orchestration** - Complex features benefit from phases
4. **End sessions properly** - `/wrap-up` captures context
5. **Review diffs** - `/deslop` before committing

## Example Session

```
User: Let's add user authentication

Agent: This will affect multiple files. Starting orchestration...

## Phase 1: Research
[Explores codebase, scores confidence 75/100]

## Phase 2: Plan
[Presents implementation plan]

Proceed? [y/n]

User: y

## Phase 3: Implement
[Makes changes, runs quality gates]

## Phase 4: Review
[Validates implementation]

Ready to commit. Use /smart-commit?

User: /smart-commit

Agent: [Runs gates, drafts message, commits]

User: /wrap-up

Agent: [Generates session summary with learnings]
```
