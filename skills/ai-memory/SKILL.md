---
name: ai-memory
description: Use this skill to give Claude Code persistent memory across conversations. Tracks user preferences, project context, decisions, and learned patterns. Activate when starting a new session, when user says "remember this", or when context from past work would improve current output. Do NOT use for ephemeral task tracking — use todos for that.
---

# AI Memory — Persistent Context Across Conversations

## Purpose
Give Claude Code a long-term memory system so it learns who you are, how you work, what you've built, and what mistakes to never repeat. Every conversation makes the next one smarter.

## When to Activate
- Start of any new conversation (read existing memories)
- User says "remember this", "don't forget", "save this", or "note that"
- User says "what do you know about me" or "recall" or "what did we decide"
- User corrects your approach — save the correction as a learned pattern
- You discover something non-obvious about the project that would help future sessions
- User says "forget this" or "remove that memory" — delete the relevant entry

## Memory Architecture

### Storage Location
```
~/.claude/memory/              # User-level (persists across all projects)
├── MEMORY.md                  # Index file — master list of all memories
├── user/                      # Who the user is
│   ├── profile.md
│   ├── preferences.md
│   └── expertise.md
├── feedback/                  # How the user wants you to work
│   ├── coding-style.md
│   ├── communication.md
│   └── mistakes-to-avoid.md
├── projects/                  # What the user is building
│   ├── project-alpha.md
│   └── project-beta.md
├── decisions/                 # Why things were decided
│   ├── tech-stack-choices.md
│   └── architecture-decisions.md
└── patterns/                  # Learned patterns and templates
    ├── code-patterns.md
    └── workflow-patterns.md

.claude/memory/                # Project-level (specific to one repo)
├── MEMORY.md
├── architecture.md
├── conventions.md
└── known-issues.md
```

### Memory File Format
Every memory file uses this structure:

```markdown
---
type: user | feedback | project | decision | pattern
created: YYYY-MM-DD
updated: YYYY-MM-DD
tags: [relevant, searchable, tags]
---

# Memory Title

## Context
Why this memory exists and when it was learned.

## Content
The actual memory — facts, preferences, decisions, or patterns.

## When to Apply
Specific situations where this memory should influence behavior.
```

### Index File (MEMORY.md)
The index is a flat list of one-liners pointing to memory files. Keep each entry under 150 characters. This file is loaded into context at conversation start, so it must be scannable.

```markdown
# Memory Index

## User
- [Profile](user/profile.md) — Senior dev, builds AI SaaS, prefers dark themes
- [Preferences](user/preferences.md) — Terse responses, no summaries, ship fast

## Feedback
- [Coding Style](feedback/coding-style.md) — Strict TS, named exports, no any
- [Communication](feedback/communication.md) — No fluff, report numbers only

## Projects
- [Project Alpha](projects/project-alpha.md) — Restaurant AI SaaS, 6 agents, Next.js

## Decisions
- [Tech Stack](decisions/tech-stack-choices.md) — Why Prisma over Drizzle, why Supabase
```

## Memory Types

### 1. User Memories
**What to save:** Role, expertise, goals, working style, timezone, team context.
**What NOT to save:** Anything that reads as a judgment or personal opinion about the user.

```markdown
---
type: user
created: 2026-03-30
updated: 2026-03-30
tags: [profile, role, expertise]
---

# User Profile

## Content
- Role: Full-stack developer and founder
- Brand: ScaleBull
- Expertise: AI agents, Next.js, TypeScript
- Style: Action-oriented, ships fast, iterates later
- Preference: Dark theme UIs, premium design, no AI-slop look

## When to Apply
- Tailor explanations to senior dev level
- Skip basics, get to the point
- Prioritize shipping over perfection
```

### 2. Feedback Memories
**What to save:** Corrections, confirmed approaches, communication preferences.
**Trigger:** Any time the user says "don't do that", "yes exactly", "stop doing X", or accepts a non-obvious choice.

```markdown
---
type: feedback
created: 2026-03-30
updated: 2026-03-30
tags: [communication, style]
---

# Communication Preferences

## Content
- No trailing summaries after completing work — user reads diffs
- Report metrics as numbers, not narratives
- Don't ask for confirmation on small decisions — just do it
- Never give chef advice (even if user is a chef)

## Why
User explicitly corrected these behaviors in past sessions.

## When to Apply
Every response. These override default politeness patterns.
```

### 3. Project Memories
**What to save:** Project goals, deadlines, team context, external dependencies, blockers.
**What NOT to save:** Code structure or file paths (derive from the code itself).

```markdown
---
type: project
created: 2026-03-30
updated: 2026-03-30
tags: [restoai, saas, restaurant]
---

# RestoAI Project

## Content
- Restaurant AI management platform
- 6 agents: guest, host, kitchen, marketing, ops, staff
- Stack: Next.js 15, Prisma, Stripe, NextAuth, Anthropic SDK
- Status: Feature-complete, 13K+ LOC, 42+ pages
- Deployed on: Vercel

## When to Apply
When working in the ai-agents-saas/ directory or discussing RestoAI.
```

### 4. Decision Memories
**What to save:** Architectural decisions and WHY they were made. The "why" is the valuable part — the "what" is in the code.

```markdown
---
type: decision
created: 2026-03-30
updated: 2026-03-30
tags: [architecture, database, orm]
---

# Why Prisma Over Drizzle

## Decision
Use Prisma ORM for RestoAI.

## Why
- Team already familiar with Prisma migrations
- Prisma Studio useful for debugging restaurant data
- Type generation fits our strict-TS workflow
- Migration from Drizzle would cost 2 days with no user-facing benefit

## When to Apply
Don't suggest switching to Drizzle for this project.
New projects can evaluate fresh.
```

### 5. Pattern Memories
**What to save:** Reusable code patterns, workflow sequences, or templates that the user has validated and wants repeated.

```markdown
---
type: pattern
created: 2026-03-30
updated: 2026-03-30
tags: [agent, code, template]
---

# Agent File Pattern

## Content
Every AI agent file follows this structure:
1. Type definitions at top
2. System prompt as const string
3. Runner function as named export
4. No external prompt files

## When to Apply
Creating any new agent in scalebull-ai-team/ or ai-agents-saas/src/agents/.
```

## Memory Operations

### SAVE (Create or Update)
When you learn something worth remembering:

1. **Check if memory exists** — search MEMORY.md index first
2. **If exists** — update the existing file, bump the `updated` date
3. **If new** — create the file in the correct category folder
4. **Update MEMORY.md** — add or update the one-liner in the index
5. **Confirm silently** — don't announce every save unless user asked

### RECALL (Read)
When memory would help the current task:

1. **Scan MEMORY.md** index for relevant entries
2. **Read specific memory files** that match the current context
3. **Verify before acting** — memory may be stale. If a memory references a file, check the file still exists. If it references a decision, confirm it wasn't reversed.
4. **Apply naturally** — don't quote memories, just let them inform your behavior

### FORGET (Delete)
When user asks to remove a memory:

1. **Find the memory file** matching what the user described
2. **Delete the file**
3. **Remove the line from MEMORY.md** index
4. **Confirm** — "Removed memory about [topic]"

### REVIEW (Maintain)
Periodically when working with the user:

1. **Check for stale memories** — decisions that may have changed, projects that evolved
2. **Merge duplicates** — consolidate overlapping memories
3. **Prune irrelevant** — remove memories that no longer apply
4. **Keep MEMORY.md under 200 lines** — it loads into context every session

## Rules

### DO
- Save corrections immediately — if the user says "don't do that", save it before anything else
- Save confirmed approaches — when something non-obvious works, remember it
- Convert relative dates to absolute ("next Thursday" → "2026-04-02")
- Keep index entries under 150 characters
- Verify memories before acting on them — code changes, decisions get reversed
- Organize by topic, not by date
- Update existing memories instead of creating duplicates

### DO NOT
- Save code snippets, file paths, or project structure — derive these from the codebase
- Save git history or commit details — use git log for that
- Save debugging solutions — the fix is in the code
- Save anything already in CLAUDE.md or AGENTS.md
- Save ephemeral task state — use todos for current-session tracking
- Announce every memory save — do it quietly unless the user explicitly asked
- Save judgments about the user that could be perceived negatively
- Save memories during one-off questions that have no future relevance

### MEMORY HYGIENE
- One memory per file — don't combine unrelated topics
- Descriptive filenames — `tech-stack-choices.md` not `decision-3.md`
- Tags are for searchability — include project names, technologies, concepts
- If MEMORY.md exceeds 200 lines, consolidate or prune
- Stale memories are worse than no memories — delete what's outdated

## Quality Checklist
Before saving any memory:
- [ ] Is this useful in a FUTURE conversation? (not just this one)
- [ ] Is this NOT derivable from the code, git history, or config files?
- [ ] Does it have a clear "When to Apply" trigger?
- [ ] Is the existing MEMORY.md index still under 200 lines?
- [ ] Have I checked for duplicates before creating a new file?
