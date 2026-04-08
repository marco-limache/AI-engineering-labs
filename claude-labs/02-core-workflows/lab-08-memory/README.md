# Lab 2.4 — Persistent Memory

## Goal
Understand Claude Code's memory system: what it stores, the four memory types, and how memories influence future sessions.

## Background
Claude Code has a file-based memory system stored in `~/.claude/projects/<project-slug>/memory/`. Unlike `CLAUDE.md` (which you write), the memory system is written and read by Claude itself. There are four types:

| Type | What it stores |
|------|---------------|
| **user** | Your role, expertise, preferences — personalizes responses |
| **feedback** | Corrections and confirmations — prevents repeating mistakes |
| **project** | Ongoing work context: goals, decisions, deadlines |
| **reference** | Pointers to external systems (Jira projects, Grafana dashboards, etc.) |

An index file `MEMORY.md` is always loaded into context as a pointer list.

## Exercises

### 1. Trigger a user memory
Tell Claude something about yourself:
> "I'm a backend engineer with 5 years of Python experience but I'm new to TypeScript."

Then ask:
> "Did you save anything about me? Show me the memory file."

Find and read the memory file Claude created.

### 2. Trigger a feedback memory
Ask Claude to do something, then correct it:
1. Ask Claude to write a function.
2. If it adds a `# Returns:` comment you don't like, say: "Don't add return-type comments to functions, the type annotations are enough."
3. Ask: "Did you save that feedback?"

Check the memory file. In a new session, ask for another function — the comment should be absent.

### 3. Save a project memory
Tell Claude about an ongoing piece of work:
> "We're building a REST API for user management. The deadline is April 15th and we're using FastAPI + PostgreSQL."

Ask Claude to save this as a project memory.

### 4. Ask Claude to recall memories
Start a new session and ask:
> "What do you know about me and this project from previous sessions?"

Claude should read MEMORY.md and load relevant memory files to answer.

### 5. Delete a stale memory
If any memory is outdated, tell Claude:
> "Forget that I'm new to TypeScript — I've been writing it for two years now."

Claude should find and update or remove the relevant memory file.

## Key Concepts
- **Memory vs CLAUDE.md** — memory is Claude-maintained and session-learned; CLAUDE.md is human-maintained and intentional.
- **Four types** — user, feedback, project, reference. Each has a specific purpose.
- **MEMORY.md index** — always in context; individual memory files are loaded on demand.
- **Verification** — always verify memories are accurate before relying on them.

## Expected Outcome
You understand the memory system, can inspect what Claude has remembered about you, and can correct or extend it.
