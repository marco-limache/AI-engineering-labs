# Lab 2.3 — CLAUDE.md: Project Instructions

## Goal
Write a `CLAUDE.md` file that gives Claude Code persistent, project-specific context — so you don't repeat yourself every session.

## Background
`CLAUDE.md` is a special file that Claude Code automatically reads at the start of every session. It is the primary way to give Claude persistent instructions for a project. You can have:
- A root-level `CLAUDE.md` for repo-wide instructions.
- `CLAUDE.md` files in subdirectories for scoped overrides.
- A `~/.claude/CLAUDE.md` for personal cross-project preferences.

Claude also actively updates `CLAUDE.md` during sessions when you ask it to remember something.

## What belongs in CLAUDE.md

**Good candidates:**
- Project architecture overview (what each directory is for)
- Technology stack and version constraints
- Code style rules not captured by a linter
- Test and build commands
- Repo conventions (commit message format, PR process)
- Things Claude should never do on this project

**Does NOT belong:**
- Information derivable from reading the code
- Ephemeral task state (use Tasks for that)
- Personal preferences that apply globally (use `~/.claude/CLAUDE.md`)

## Exercises

### 1. Bootstrap a CLAUDE.md
Ask Claude:
> "Generate a `CLAUDE.md` for this repo based on what you can see. Include: repo purpose, directory structure, and any conventions you can infer."

Review what it produces — add, remove, or correct any section.

### 2. Add a coding rule
Tell Claude:
> "Remember: in this repo, all Python functions must have type annotations."

Claude should add this to `CLAUDE.md` (or ask where you want it stored). Verify the file was updated.

### 3. Test that CLAUDE.md is respected
Start a **new session** (exit and reopen `claude`). Ask Claude to write a Python function. Verify it adds type annotations without being told.

### 4. Subdirectory override
Create a `CLAUDE.md` inside `claude-labs/05-real-world/` with:
```markdown
# Real-World Labs
All code in this directory must include error handling and logging.
```
Ask Claude to write a function in that subdirectory and observe if the rule is followed.

## Key Concepts
- **Automatic loading** — CLAUDE.md is read at session start without any prompt.
- **Scoped files** — subdirectory CLAUDE.md files apply to that subtree only.
- **Living document** — update CLAUDE.md as your project conventions evolve.

## Expected Outcome
You have a working `CLAUDE.md` for this repo and understand how to use it to give Claude persistent, project-specific context.
