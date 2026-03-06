# OpenClaw Pro Workflow

Complete AI coding workflow system adapted for OpenClaw from [rohitg00/pro-workflow](https://github.com/rohitg00/pro-workflow).

Orchestration patterns, self-correction loops, and battle-tested habits that compound over time.

## The Core Insight

> "80% of my code is written by AI, 20% is spent reviewing and correcting it." — Karpathy

This system optimizes for that ratio. Every pattern reduces correction cycles.

## Features

- **11 Skills** - Reusable workflow components
- **5 Agent Patterns** - Specialized behaviors for different tasks
- **Self-Correction Loop** - Learn from mistakes permanently
- **Multi-Phase Development** - Research → Plan → Implement → Review
- **Quality Gates** - Lint, typecheck, test before commits
- **Session Management** - Proper wrap-up and handoff

## Quick Start

### Installation

```bash
# Option 1: ClawHub
clawhub install openclaw-pro-workflow

# Option 2: Manual
git clone https://github.com/yourusername/openclaw-pro-workflow.git
cp -r openclaw-pro-workflow/skills/* ~/.openclaw/skills/
cp -r openclaw-pro-workflow/workspace/* ~/.openclaw/workspace/
```

### Essential Commands

| Command | Purpose |
|---------|---------|
| `/smart-commit` | Quality-gated commits |
| `/wrap-up` | End session properly |
| `/learn-rule` | Capture a correction |
| `/orchestrate` | Multi-phase development |
| `/deslop` | Clean up code before commit |

## Directory Structure

```
openclaw-pro-workflow/
├── skills/                    # 11 OpenClaw skills
│   ├── pro-workflow/          # Core workflow patterns
│   ├── smart-commit/          # Quality-gated commits
│   ├── wrap-up/               # Session ending ritual
│   ├── learn-rule/            # Capture corrections
│   ├── parallel-worktrees/    # Git worktree management
│   ├── replay-learnings/      # Surface past learnings
│   ├── session-handoff/       # Handoff documents
│   ├── insights/              # Session analytics
│   ├── deslop/                # Remove code slop
│   ├── context-optimizer/     # Token management
│   └── orchestrate/           # Multi-phase development
├── agents/                    # 5 agent pattern definitions
│   ├── planner.md             # Read-only task breakdown
│   ├── reviewer.md            # Code review specialist
│   ├── scout.md               # Confidence-gated exploration
│   ├── orchestrator.md        # Multi-phase coordinator
│   └── debugger.md            # Systematic bug investigation
├── workspace/                 # OpenClaw workspace files
│   ├── AGENTS.md              # Workflow rules
│   ├── SOUL.md                # Agent personality
│   ├── MEMORY.md              # Persistent learnings
│   └── USER.md                # User preferences
├── docs/                      # Documentation
│   ├── installation.md        # Setup guide
│   ├── quick-start.md         # Get started fast
│   ├── skills-reference.md    # All skills documented
│   └── agents-reference.md    # All agents documented
├── openclaw.json              # Configuration
└── README.md                  # This file
```

## Skills

### Core
- **pro-workflow** - Foundation patterns and philosophy

### User-Invocable
- **smart-commit** - Quality gates + conventional commits
- **wrap-up** - End-of-session ritual
- **learn-rule** - Capture corrections as rules
- **parallel-worktrees** - Git worktrees for parallel work
- **replay-learnings** - Surface relevant past learnings
- **session-handoff** - Create handoff documents
- **insights** - Session analytics and trends
- **deslop** - Remove AI code artifacts
- **context-optimizer** - Token management
- **orchestrate** - Multi-phase feature development

## Agent Patterns

| Agent | Purpose | When to Use |
|-------|---------|-------------|
| **Planner** | Task breakdown | Complex, unclear tasks |
| **Reviewer** | Code review | Before commits, PRs |
| **Scout** | Exploration | Unfamiliar code areas |
| **Orchestrator** | Multi-phase dev | Features > 5 files |
| **Debugger** | Bug investigation | Hard bugs, failures |

## Self-Correction Loop

The most powerful pattern. When corrected:

1. Agent acknowledges the specific mistake
2. Proposes a rule: `[LEARN] Category: Rule`
3. You approve
4. Rule saved to MEMORY.md
5. Future sessions avoid the same mistake

## Philosophy

1. **Compound improvements** - Small corrections lead to big gains
2. **Trust but verify** - Let AI work, review at checkpoints
3. **Zero dead time** - Parallel sessions keep momentum
4. **Memory is precious** - Yours and the AI's
5. **Orchestrate, don't micromanage** - Wire patterns together

## Documentation

- [Installation Guide](docs/installation.md)
- [Quick Start](docs/quick-start.md)
- [Skills Reference](docs/skills-reference.md)
- [Agents Reference](docs/agents-reference.md)

## Credits

Adapted from [rohitg00/pro-workflow](https://github.com/rohitg00/pro-workflow) for OpenClaw.

Based on patterns developed through production use of Claude Code, Cursor, and other AI coding assistants.

## License

MIT
