---
name: pro-workflow
description: Complete AI coding workflow system with orchestration patterns, self-correction loops, and searchable learnings. The core skill that powers the entire workflow.
version: 1.0.0
homepage: https://github.com/rohitg00/pro-workflow
metadata:
  openclaw:
    requires:
      bins:
        - git
    emoji: "🔄"
    primaryEnv: null
---

# Pro Workflow

Complete AI coding workflow system from production use. Orchestration patterns, reference guides, and battle-tested habits that compound over time.

## The Core Insight

> "80% of my code is written by AI, 20% is spent reviewing and correcting it." — Karpathy

This skill optimizes for that ratio. Every pattern here reduces correction cycles.

## 1. The Self-Correction Loop

**The single most powerful pattern.** Your workspace trains itself through corrections.

### How It Works

When you correct the agent:
1. Agent acknowledges the mistake
2. Proposes a rule to prevent it
3. You approve → rule goes into memory
4. Future sessions avoid the same mistake

### Trigger Phrases

- "Add that to your rules"
- "Remember this"
- "Don't do that again"

### Example Flow

```text
User: You edited the wrong file
Agent: I edited src/utils.ts when you meant src/lib/utils.ts.

[LEARN] Navigation: Confirm full path before editing files with common names.

Should I add this?
```

## 2. Parallel Sessions

**Zero dead time.** While one task runs, work on something else.

### When to Parallelize

| Scenario | Action |
|----------|--------|
| Waiting on tests | Start new feature |
| Long build | Debug issue in parallel |
| Exploring approaches | Try 2-3 simultaneously |

## 3. The Wrap-Up Ritual

End sessions with intention. Capture learnings, verify state.

### Checklist

1. **Changes Audit** - List modified files, uncommitted changes
2. **State Check** - Run `git status`, tests, lint
3. **Learning Capture** - What mistakes? What worked?
4. **Next Session** - What's next? Any blockers?
5. **Summary** - One paragraph of what was accomplished

## 4. Split Memory Architecture

For complex projects, modularize agent memory.

### Structure

```text
workspace/
├── AGENTS.md        # Workflow rules
├── SOUL.md          # Style preferences
├── MEMORY.md        # Long-term learnings
└── USER.md          # User preferences
```

## 5. The 80/20 Review Pattern

Batch reviews at checkpoints, not every change.

### Review Points

1. After plan approval
2. After each milestone
3. Before destructive operations
4. At wrap-up

## 6. Context Discipline

Token context is precious. Manage it.

### Rules

1. Read before edit
2. Summarize explorations
3. Use focused prompts
4. Delegate heavy operations to sub-tasks

## 7. Orchestration: Research > Plan > Implement > Review

The most powerful pattern for complex features. Four phases with validation gates.

### When to Orchestrate

| Scenario | Pattern |
|----------|---------|
| Feature > 5 files | Full orchestration |
| Bug investigation | Debugger workflow |
| Quick exploration | Scout pattern |
| Code review | Reviewer workflow |
| Simple task | Just do it directly |

## 8. Learning Categories

Organize corrections into categories:

- **Navigation** - File paths, project structure
- **Editing** - Code changes, syntax
- **Testing** - Test patterns, coverage
- **Git** - Version control operations
- **Quality** - Linting, formatting
- **Context** - Scope, requirements
- **Architecture** - Design patterns
- **Performance** - Optimization

## Philosophy

1. **Compound improvements** - Small corrections lead to big gains
2. **Trust but verify** - Let AI work, review at checkpoints
3. **Zero dead time** - Parallel sessions keep momentum
4. **Memory is precious** - Yours and the AI's
5. **Orchestrate, don't micromanage** - Wire patterns together, let agents execute
