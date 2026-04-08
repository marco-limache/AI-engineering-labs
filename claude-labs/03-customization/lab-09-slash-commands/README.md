# Lab 3.1 — Custom Slash Commands & Skills

## Goal
Use built-in slash commands effectively and create your own custom commands for repeated workflows.

## Background
Claude Code has two layers of commands:
- **Built-in slash commands** — `/help`, `/context`, `/model`, `/commit`, `/clear`, `/compact`, etc. These are hardcoded into the CLI.
- **Skills** — richer commands defined as Markdown files in `.claude/commands/` (project-level) or `~/.claude/commands/` (global). They get expanded into full prompts when invoked.

Custom skills are plain `.md` files. The filename becomes the command name.

## Exercises

### 1. Explore built-in commands
In an interactive session, try each of these and note what they do:
```
/help          — list all commands
/context       — show token usage breakdown
/model         — show or change the active model
/clear         — clear conversation history (keeps tool access)
/compact       — summarize and compress conversation to save tokens
/cost          — show session token cost
/skills        — list available skills
```

### 2. Use the /commit skill
Make a small change to any file, then run:
```
/commit
```
This skill automates: status → diff → log → draft message → stage → commit.

### 3. Create a project-level custom command
Create the commands directory and a new skill:
```bash
mkdir -p .claude/commands
```

Create `.claude/commands/review.md`:
```markdown
Review the code changes in the current git diff. For each change:
1. Check for security issues (injection, unvalidated input, hardcoded secrets)
2. Check for obvious bugs or edge cases
3. Suggest improvements if warranted

Be concise — flag real issues, don't nitpick style that's handled by the linter.
```

Now test it by making a code change and running:
```
/review
```

### 4. Create a global command
Create `~/.claude/commands/standup.md` with a prompt that:
- Reads recent git commits (`git log --since=yesterday`)
- Summarizes what was done in standup format (bullet points, past tense)

Test with `/standup`.

### 5. Parameterized commands
Skills can reference `$ARGUMENTS`. Create `.claude/commands/explain.md`:
```markdown
Explain the following in simple terms, assuming the reader is new to this codebase: $ARGUMENTS
```

Test with:
```
/explain the authentication middleware
```

## Key Concepts
- **Skills are Markdown prompts** — they get expanded into the conversation as if you typed them.
- **Project vs global** — `.claude/commands/` is project-specific; `~/.claude/commands/` is available everywhere.
- **`$ARGUMENTS`** — everything after the command name is passed as `$ARGUMENTS` in the skill body.

## Expected Outcome
You have at least two custom slash commands and know how to create more for any repeated workflow.
