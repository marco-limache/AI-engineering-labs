# Lab 2.1 — Git Integration

## Goal
Use Claude Code for the full git workflow: inspecting state, making commits, and creating pull requests.

## Background
Claude Code does not have a dedicated git tool — it uses the **Bash tool** to run standard `git` and `gh` commands. However, it has built-in safety rails:
- Never force-pushes to main/master without explicit confirmation.
- Never skips hooks (`--no-verify`).
- Never amends a published commit unless asked.
- Prefers staging specific files over `git add -A`.

The `/commit` skill automates the commit workflow.

## Exercises

### 1. Inspect current state
Ask Claude:
> "What is the current git status of this repo? Are there any uncommitted changes?"

Claude will run `git status` and `git diff` and summarize the findings.

### 2. Make a commit
Make a small change to any file in the repo, then ask:
> "Commit my changes with an appropriate message."

Observe the process:
- `git status` — see what changed
- `git diff` — read the actual diff
- `git log --oneline -5` — match the project's commit style
- `git add <specific files>` — stage selectively
- `git commit -m "..."` — commit with a Co-Authored-By trailer

### 3. Use the `/commit` skill
Instead of the above, try the shortcut:
```
/commit
```
This triggers the built-in commit skill which handles the full process automatically.

### 4. Create a pull request
Push a branch and ask:
> "Create a pull request for this branch. The PR should explain what changed and why."

Claude uses `gh pr create` and writes a structured PR body with Summary and Test plan sections.

### 5. Review a PR
Given a PR number, ask:
> "Summarize PR #1 — what does it change and what should I check in review?"

Claude will use `gh pr view` and `gh pr diff` to pull the information.

## Key Concepts
- **`gh` CLI** — Claude uses the GitHub CLI for all GitHub operations (PRs, issues, checks).
- **Commit safety** — Claude is conservative: specific file staging, no force operations without confirmation.
- **`/commit` skill** — the fastest path to a well-formed commit.

## Expected Outcome
You can use Claude Code as your git assistant for the full commit-to-PR workflow.
