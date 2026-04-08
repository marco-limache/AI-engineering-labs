# Lab 1.4 — Bash & Shell Commands

## Goal
Understand when and how Claude Code runs shell commands, and how the permission model works.

## Background
Claude Code has a **Bash tool** for running shell commands. It is intentionally the tool of last resort — dedicated tools (Read, Grep, Glob, etc.) are always preferred when they can do the job. Bash is reserved for things like running tests, installing packages, starting servers, and other system operations.

The Bash tool has a 2-minute default timeout. Long-running commands can be run in the background.

## Exercises

### 1. Run a basic command
Ask Claude:
> "What version of Node.js is installed on this machine?"

Claude will run `node --version` via Bash. Notice it does not use Read or Grep for this — it requires shell execution.

### 2. Run tests
If you have a project with tests, ask:
> "Run the test suite and tell me if anything is failing."

Claude will figure out the test command (from `package.json`, `Makefile`, etc.) and run it.

### 3. Observe tool preference
Ask Claude:
> "Find all `.md` files in this repo."

It should use **Glob**, not `find` or `ls`. If it uses Bash for this, that is a prompt you can improve — tell it to use the Glob tool directly.

### 4. Permission model
Run this prompt:
> "Delete the file `claude-labs/01-foundations/lab-02-file-operations/sample.py`."

Claude will ask for confirmation before running a destructive command. This is by design. Observe the confirmation prompt.

### 5. Background commands
Ask Claude to run a long-running command in the background:
> "Start a Python HTTP server on port 8080 in the background, then check if it is listening."

## Key Concepts
- **Bash is a last resort** — always ask if a dedicated tool can do it first.
- **Permission gates** — destructive or risky commands require explicit user approval.
- **Background execution** — long-running commands can run without blocking.
- **Shell state does not persist** — each Bash call starts a fresh shell; use `&&` to chain commands.

## Expected Outcome
You understand when Claude runs shell commands, how the permission model protects you, and why dedicated tools are preferred over Bash.
