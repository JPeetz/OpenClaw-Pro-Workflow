# Installation Guide

## Prerequisites

- OpenClaw installed and configured
- Git installed
- Node.js (for quality gate commands)

## Quick Install

### Option 1: ClawHub (Recommended)

```bash
clawhub install openclaw-pro-workflow
```

### Option 2: Manual Installation

1. Clone or copy the repository:
   ```bash
   git clone https://github.com/yourusername/openclaw-pro-workflow.git
   cd openclaw-pro-workflow
   ```

2. Copy skills to your OpenClaw skills directory:
   ```bash
   cp -r skills/* ~/.openclaw/skills/
   ```

3. Copy workspace files:
   ```bash
   cp -r workspace/* ~/.openclaw/workspace/
   ```

4. Update your OpenClaw configuration to enable skills.

### Option 3: Project-Level Installation

For per-project use:

1. Copy the `skills/` directory to your project:
   ```bash
   cp -r skills/ ./skills/
   ```

2. Copy workspace files:
   ```bash
   cp -r workspace/ ./.openclaw/
   ```

3. Add `openclaw.json` to your project root.

## Verification

Run the doctor check:
```bash
openclaw
# Then: /smart-commit --dry-run
```

You should see the skill load without errors.

## Configuration

### Enable/Disable Skills

Edit `openclaw.json`:

```json
{
  "skills": {
    "entries": {
      "skill-name": {
        "enabled": true
      }
    }
  }
}
```

### Customize Workspace

Edit the workspace files in `workspace/` or `~/.openclaw/workspace/`:

- `AGENTS.md` - Workflow rules
- `SOUL.md` - Agent personality
- `MEMORY.md` - Persistent learnings
- `USER.md` - Your preferences

## Updating

### ClawHub
```bash
clawhub update openclaw-pro-workflow
```

### Manual
```bash
cd openclaw-pro-workflow
git pull
cp -r skills/* ~/.openclaw/skills/
```

## Uninstalling

### ClawHub
```bash
clawhub uninstall openclaw-pro-workflow
```

### Manual
```bash
rm -rf ~/.openclaw/skills/{pro-workflow,smart-commit,wrap-up,learn-rule,parallel-worktrees,replay-learnings,session-handoff,insights,deslop,context-optimizer,orchestrate}
```
