# Lab 2.2 — Multi-File Editing

## Goal
Direct Claude Code to make coordinated changes across multiple files simultaneously.

## Background
Claude Code can hold multiple files in context and apply consistent changes across all of them in a single session. This is where it significantly outperforms manually editing files one by one — it understands the relationships between files and keeps changes coherent.

## Setup
Create a small sample project to work with:
```bash
mkdir -p claude-labs/02-core-workflows/lab-06-multi-file-editing/sample-app
```
Then ask Claude to scaffold it:
> "Create a minimal Python Flask app in `sample-app/` with: `app.py` (main app), `models.py` (a User model), `routes.py` (user CRUD routes), and `requirements.txt`."

## Exercises

### 1. Rename a field across files
Ask Claude:
> "Rename the `username` field to `handle` across all files in `sample-app/`. Make sure every reference is updated consistently."

Claude should read all relevant files first, then apply Edit operations to each one. Verify the changes are consistent.

### 2. Add a feature that touches multiple files
Ask Claude:
> "Add an `email` field to the User model and update the routes and any relevant tests to include it."

Observe how Claude plans the change across files before executing it.

### 3. Refactor a shared concern
Ask Claude:
> "Extract the database connection logic from `app.py` into a new `db.py` module and update all imports."

This requires: creating a new file, modifying an existing one, and verifying nothing breaks.

### 4. Verify consistency
After any multi-file change, ask:
> "Are there any remaining references to `username` in the `sample-app/` directory?"

Claude will use Grep to verify the rename is complete.

## Key Concepts
- **Read before edit** — Claude always reads files before changing them; don't try to shortcut this.
- **Grep for verification** — after a rename or refactor, always ask Claude to grep for leftover references.
- **Single session advantage** — Claude holds all file context in one session; splitting into multiple sessions loses this.

## Expected Outcome
You can direct Claude to make coherent, cross-file changes and verify them with follow-up searches.
