# Skills Reference

Complete reference for all 11 skills in openclaw-pro-workflow.

## Core Skill

### pro-workflow

The foundational skill containing workflow patterns and philosophy.

**Invoke**: Loaded automatically when other skills reference it.

**Key Concepts**:
- Self-correction loop
- Parallel sessions
- 80/20 review pattern
- Context discipline
- Orchestration pattern

---

## User-Invocable Skills

### smart-commit

Quality-gated git commits with conventional format.

**Invoke**: `/smart-commit`

**Triggers**: "commit", "save changes", "push this"

**Features**:
- Runs lint, typecheck, tests
- Scans for console.log, TODOs, secrets
- Drafts conventional commit message
- Requires approval before committing

---

### wrap-up

End-of-session ritual.

**Invoke**: `/wrap-up`

**Triggers**: "done for now", "wrapping up", "ending session", "goodbye"

**Features**:
- Changes audit
- Quality check
- Learning capture
- Next session context
- Summary generation

---

### learn-rule

Capture corrections as persistent learnings.

**Invoke**: `/learn-rule`

**Triggers**: "remember this", "add to rules", "don't forget", "learn from this"

**Features**:
- Structured learning format
- Category organization
- Approval before persisting
- Memory integration

---

### parallel-worktrees

Git worktree management for parallel work.

**Invoke**: `/parallel-worktrees`

**Triggers**: "blocked on tests", "work on something else", "parallel"

**Features**:
- Create isolated worktrees
- List active worktrees
- Clean up after completion
- Zero dead time workflow

---

### replay-learnings

Surface past learnings before starting tasks.

**Invoke**: `/replay-learnings`

**Triggers**: "what do I know about", "previous mistakes", "remind me about", "replay"

**Features**:
- Keyword extraction
- Memory search
- Relevance ranking
- Session history analysis

---

### session-handoff

Create handoff documents for session continuation.

**Invoke**: `/session-handoff`

**Triggers**: "handoff", "continue later", "pass to next session"

**Features**:
- Current state capture
- Decisions documentation
- Resume command generation
- Next session ready format

---

### insights

Session analytics and patterns.

**Invoke**: `/insights`

**Triggers**: "stats", "analytics", "insights", "progress"

**Features**:
- Session statistics
- Learning analytics
- Correction heatmaps
- Productivity trends
- Stale/hot pattern detection

---

### deslop

Remove AI code slop before committing.

**Invoke**: `/deslop`

**Triggers**: "clean up", "simplify", "remove boilerplate"

**Features**:
- Branch diff analysis
- Slop pattern detection
- Minimal edits
- Behavior verification

---

### context-optimizer

Token management and context efficiency.

**Invoke**: `/context-optimizer`

**Triggers**: "context", "tokens", "usage", "slow"

**Features**:
- Usage diagnosis
- Optimization strategies
- Delegation recommendations
- Budget planning

---

### orchestrate

Multi-phase feature development.

**Invoke**: `/orchestrate`

**Triggers**: "complex feature", "multi-file change", "orchestrate"

**Features**:
- Research phase with confidence scoring
- Plan phase with approval gate
- Implement phase with quality gates
- Review phase with checklist
