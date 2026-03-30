# AI Memory Skill for Claude Code

Give Claude Code **persistent memory across conversations**. It learns who you are, how you work, what you've built, and what mistakes to never repeat. Every conversation makes the next one smarter.

## What It Does

| Without Memory | With Memory |
|---|---|
| Every conversation starts from zero | Claude remembers your preferences, stack, and patterns |
| Repeats the same mistakes you corrected | Corrections are saved and never repeated |
| Generic responses | Tailored to your role, expertise, and style |
| Forgets project context between sessions | Knows your projects, decisions, and why they were made |

## Memory Types

| Type | What Gets Saved | Example |
|---|---|---|
| **User** | Role, expertise, working style | "Senior dev, prefers terse responses" |
| **Feedback** | Corrections and confirmed approaches | "Don't mock the database in tests" |
| **Project** | Goals, status, team context | "RestoAI — restaurant SaaS, 6 AI agents" |
| **Decision** | Architectural choices and WHY | "Chose Prisma over Drizzle because..." |
| **Pattern** | Validated code/workflow templates | "Every agent file follows this structure..." |

## Install

### Option 1: Copy to User Skills (Global)

```bash
# Clone this repo
git clone https://github.com/pawan/ai-memory-skill.git

# Copy to your Claude Code skills directory
mkdir -p ~/.claude/skills/ai-memory
cp ai-memory-skill/skills/ai-memory/SKILL.md ~/.claude/skills/ai-memory/SKILL.md
```

### Option 2: Copy to Project Skills (Per Project)

```bash
# Copy into a specific project
mkdir -p ./your-project/.claude/skills/ai-memory
cp ai-memory-skill/skills/ai-memory/SKILL.md ./your-project/.claude/skills/ai-memory/SKILL.md
```

### Option 3: One-Liner

```bash
mkdir -p ~/.claude/skills/ai-memory && curl -o ~/.claude/skills/ai-memory/SKILL.md https://raw.githubusercontent.com/pawan/ai-memory-skill/main/skills/ai-memory/SKILL.md
```

## Verify Installation

Inside Claude Code:
```
/skills
```

You should see `ai-memory` in the list.

## How It Works

### Automatic Triggers
The skill activates automatically when:
- You start a new conversation (reads existing memories)
- You say "remember this" or "don't forget"
- You correct Claude's approach (saves the correction)
- You ask "what do you know about me" or "recall"

### Memory Storage Structure

```
~/.claude/memory/
├── MEMORY.md              # Index — loaded every session
├── user/                  # Who you are
├── feedback/              # How you want Claude to work
├── projects/              # What you're building
├── decisions/             # Why things were decided
└── patterns/              # Validated templates
```

### Operations

| Say This | Claude Does |
|---|---|
| "Remember that I prefer Zustand over Redux" | Saves to `decisions/` with reasoning |
| "What do you know about me?" | Reads and summarizes all memories |
| "Forget the thing about Prisma" | Deletes the relevant memory file |
| *(correct an approach)* | Silently saves the correction to `feedback/` |

## What Gets Saved vs. What Doesn't

### Saved
- Your role, expertise, and preferences
- Corrections and confirmed approaches
- Project context that isn't in the code
- Architectural decisions and the reasoning behind them
- Workflow patterns you've validated

### NOT Saved
- Code snippets or file paths (derived from codebase)
- Git history (use `git log`)
- Debugging solutions (fix is in the code)
- Anything already in CLAUDE.md
- Ephemeral task state (use todos)

## Configuration

No configuration needed. The skill uses Claude Code's built-in file system. Memories are plain Markdown files you can read, edit, or delete manually at any time.

## Tips

1. **Correct early** — The first time Claude does something wrong, say so. It saves the correction permanently.
2. **Confirm good work** — When Claude does something non-obvious correctly, say "yes, exactly." It saves that too.
3. **Review periodically** — Run `ls ~/.claude/memory/` to see what's been saved. Delete stale entries.
4. **Keep it lean** — The memory index (MEMORY.md) should stay under 200 lines for best performance.

## Compatibility

- Claude Code CLI
- Claude Code VS Code Extension
- Claude Code JetBrains Extension
- Claude Code Desktop App

## License

MIT

## Author

Built by [ScaleBull](https://github.com/pawan)
