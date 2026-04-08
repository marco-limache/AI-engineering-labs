# Lab 1.2 — File Operations

## Goal
Understand how Claude Code reads, writes, and edits files — and how to prompt effectively for each.

## Background
Claude Code has three dedicated file tools:
- **Read** — reads a file (or range of lines) by absolute path.
- **Write** — creates or completely overwrites a file.
- **Edit** — performs an exact string replacement in an existing file (preferred for modifications).

Claude must read a file before editing it. This is enforced by the tool itself.

## Exercises

### 1. Ask Claude to read a specific file
Point Claude at a file in this repo and ask it to explain what it does:
> "Read `claude-labs/README.md` and summarize the learning path."

Notice it calls the Read tool with the absolute path.

### 2. Create a new file
Ask Claude to create a small sample file:
> "Create a file at `claude-labs/01-foundations/lab-02-file-operations/sample.py` with a Python function that calculates the factorial of a number."

Inspect the created file. Ask: did it use Write or Edit?

### 3. Edit an existing file
Ask Claude to modify the file it just created:
> "Add a docstring to the factorial function in `sample.py`."

Watch it use the Edit tool (not Write). The Edit tool sends only a diff, not the full file — this is important for large files.

### 4. Partial file read
Ask Claude to read only a specific line range:
> "Show me lines 1–10 of the root `README.md`."

Claude uses `offset` and `limit` parameters on the Read tool for large files.

## Key Concepts
- **Edit over Write** — always prefer Edit for modifications; Write is for new files or full rewrites.
- **Absolute paths** — Claude Code always uses absolute paths internally.
- **Read before edit** — Claude cannot edit a file it hasn't read in the current session.

## Expected Outcome
You can direct Claude to read, create, and modify files, and you understand which tool it uses and why.
