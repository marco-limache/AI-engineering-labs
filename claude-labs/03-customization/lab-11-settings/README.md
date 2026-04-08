# Lab 3.3 — Settings & Permission Modes

## Goal
Understand Claude Code's settings file, permission modes, and how to control which tools Claude can use.

## Background
Claude Code has a layered settings system:
1. `~/.claude/settings.json` — global user settings
2. `.claude/settings.json` — project-level settings (checked into repo, shared with team)
3. `.claude/settings.local.json` — project-level, personal overrides (not committed)

**Permission modes** control how aggressively Claude Code asks for confirmation:
- **Default** — prompts for risky or destructive operations.
- **Auto-approve** (`--dangerously-skip-permissions`) — approves everything; for trusted automated contexts only.

You can also explicitly allow or deny specific tools.

## Exercises

### 1. Inspect your current settings
```bash
cat ~/.claude/settings.json
```
Note: if empty or missing, Claude Code uses all defaults.

### 2. Deny a specific tool globally
Add this to `~/.claude/settings.json`:
```json
{
  "permissions": {
    "deny": ["Bash(rm*)"]
  }
}
```
Now ask Claude to delete a file. It should be blocked at the permission layer.

**Remove after testing.**

### 3. Allow a tool without prompting
```json
{
  "permissions": {
    "allow": ["Bash(git *)"]
  }
}
```
This pre-approves all `git` commands without requiring confirmation.

### 4. Project-level settings
Create `.claude/settings.json` in this repo:
```json
{
  "permissions": {
    "allow": ["Read", "Glob", "Grep"],
    "deny": ["Bash(rm*)"]
  }
}
```
This is safe to commit — it expresses the project's intent for how Claude should behave.

### 5. Check permission mode in session
Run `/permissions` in an interactive session to see the current effective permissions (global + project merged).

## Key Concepts
- **Three-layer hierarchy** — global → project → local, each layer can extend or override.
- **Allow list** — tools on the allow list are used without prompting.
- **Deny list** — tools on the deny list are blocked entirely, even if Claude tries to use them.
- **Pattern matching** — `Bash(git *)` matches any Bash command starting with `git`.

## Expected Outcome
You understand the settings file structure, can configure tool permissions, and know when each permission mode is appropriate.
