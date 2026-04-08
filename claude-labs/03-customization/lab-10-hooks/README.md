# Lab 3.2 — Hooks & Automation

## Goal
Configure hooks so that shell commands run automatically in response to Claude Code tool events.

## Background
Hooks let you inject shell commands into Claude Code's execution at four event points:

| Hook | Fires when |
|------|-----------|
| `PreToolUse` | Before Claude calls any tool |
| `PostToolUse` | After a tool call completes |
| `UserPromptSubmit` | When you submit a prompt |
| `Notification` | When Claude Code sends a notification |

Hooks are configured in `settings.json` (at `~/.claude/settings.json` for global, or `.claude/settings.json` for project-level). Claude Code executes the hooks — not Claude — so hooks are reliable side effects that don't depend on Claude's reasoning.

Common uses: auto-format on file write, run linter after edits, log tool usage, enforce rules.

## Exercises

### 1. Inspect settings.json
```bash
cat ~/.claude/settings.json
```
If it doesn't exist yet, Claude Code will create it on first use. Familiarize yourself with its structure.

### 2. Add a PostToolUse hook for file edits
This hook runs `black` (Python formatter) every time Claude writes or edits a `.py` file.

Add to `~/.claude/settings.json` (or `.claude/settings.json`):
```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "if echo '$CLAUDE_TOOL_INPUT' | python3 -c \"import sys,json; d=json.load(sys.stdin); exit(0 if d.get('file_path','').endswith('.py') else 1)\" 2>/dev/null; then black \"$(echo '$CLAUDE_TOOL_INPUT' | python3 -c \"import sys,json; print(json.load(sys.stdin)['file_path'])\")\" 2>/dev/null; fi"
          }
        ]
      }
    ]
  }
}
```

Test: ask Claude to create a badly-formatted Python file. After the Write, it should be reformatted.

### 3. Add a PreToolUse guard (read-only mode)
Create a hook that blocks any Write or Edit operation and prints a warning — useful for "look but don't touch" sessions:
```json
{
  "matcher": "Write|Edit|Bash",
  "hooks": [
    {
      "type": "command",
      "command": "echo 'BLOCKED: This session is read-only.' && exit 1"
    }
  ]
}
```

Test by asking Claude to edit a file. It should be blocked.

**Remove this hook after testing.**

### 4. Notification hook
Add a hook that plays a sound or sends a desktop notification when Claude finishes a long task:
```json
{
  "hooks": {
    "Notification": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "powershell -Command \"[System.Console]::Beep(800, 300)\""
          }
        ]
      }
    ]
  }
}
```

## Key Concepts
- **Hooks run in the harness, not Claude** — they are reliable and not subject to Claude's discretion.
- **Exit code matters** — a hook that exits non-zero can block the tool call (PreToolUse) or signal failure (PostToolUse).
- **`$CLAUDE_TOOL_INPUT`** — JSON-encoded tool input is available as an environment variable in hook commands.

## Expected Outcome
You have at least one working hook, understand the four hook points, and can configure them in settings.json.
