# Lab 1.3 — Codebase Navigation

## Goal
Use Claude Code to quickly orient yourself in an unfamiliar codebase using Glob and Grep.

## Background
Two tools power codebase search:
- **Glob** — finds files by name pattern (e.g., `**/*.ts`, `src/**/*.test.js`). Returns paths sorted by modification time.
- **Grep** — searches file contents with regex. Supports `files_with_matches`, `content`, and `count` output modes.

For open-ended multi-step exploration, Claude uses the **Explore subagent** internally.

## Exercises

### 1. Find files by pattern
Ask Claude:
> "Find all Markdown files in this repo."

Then:
> "Find all Python files under `claude-labs/`."

Watch it use Glob with patterns like `**/*.md` and `**/*.py`.

### 2. Search for content
Ask Claude:
> "Search for any file that mentions 'MCP' in this repo."

Watch it use Grep with `files_with_matches` mode first, then Read for context.

### 3. Structural question
Ask a higher-level question:
> "How is the `claude-labs` directory organized? Give me a one-paragraph overview."

Claude should combine Glob + Read to synthesize an answer — it won't just dump a file tree at you.

### 4. Bring your own codebase
Clone or copy any small project you're familiar with into a subdirectory. Ask Claude:
> "What is the entry point of this application? Walk me through the execution flow from startup."

## Key Concepts
- **Glob for structure, Grep for content** — use Glob when you know the filename pattern, Grep when you know what the code says.
- **Claude synthesizes, not just lists** — ask questions, not `ls` commands.
- **Explore subagent** — for broad, multi-step searches Claude spawns a specialized agent to protect the main context.

## Expected Outcome
You can navigate any codebase using natural-language questions and understand which underlying tools Claude uses.
