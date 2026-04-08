# Lab 4.3 — Headless / CI Mode

## Goal
Run Claude Code non-interactively in scripts, pipelines, and CI/CD environments.

## Background
Claude Code's **headless mode** (`--print` flag) runs a single-turn task and exits. Combined with `--no-interactive`, it is suitable for CI pipelines, pre-commit hooks, scheduled jobs, and shell scripting.

Key flags:
- `--print` / `-p` — print the response and exit (non-interactive).
- `--output-format json` — output structured JSON instead of text.
- `--allowedTools` — restrict which tools Claude can use.
- `--model` — specify the model for this invocation.
- `--max-turns` — limit the number of tool-call rounds.

## Exercises

### 1. Basic headless invocation
```bash
claude --print "What is the purpose of this repository?"
```

### 2. JSON output
```bash
claude --print --output-format json "List the top-level directories and their purpose."
```

Parse the JSON with `jq`:
```bash
claude --print --output-format json "List the top-level directories." | jq '.result'
```

### 3. Restrict tools
Run Claude in read-only mode — no file writing or bash commands:
```bash
claude --print --allowedTools "Read,Glob,Grep" "Summarize the project structure."
```

### 4. CI code review script
Create `scripts/ci-review.sh`:
```bash
#!/bin/bash
# Run a quick security check on staged changes
DIFF=$(git diff --staged)
if [ -z "$DIFF" ]; then
  echo "No staged changes."
  exit 0
fi

echo "$DIFF" | claude --print \
  --allowedTools "Read,Glob,Grep" \
  "Review this git diff for security issues only (no style feedback). If you find a real issue, exit with a non-zero code and describe it. If clean, say 'LGTM'."
```

Make it executable and test it on a staged change.

### 5. Pre-commit hook integration
Add Claude Code as a git pre-commit hook:
```bash
# .git/hooks/pre-commit
#!/bin/bash
claude --print \
  --allowedTools "Read,Glob,Grep" \
  --max-turns 3 \
  "Check the staged diff for any hardcoded secrets, API keys, or credentials. Output PASS or FAIL with reason."
```

## Key Concepts
- **`--print` exits after one response** — no interactive session, no persistent context.
- **Pipe-friendly** — `--output-format json` makes output scriptable.
- **`--allowedTools` for safety** — restrict to read-only tools in automated contexts.
- **`--max-turns`** — prevents runaway tool-call loops in CI.

## Expected Outcome
You can use Claude Code in non-interactive shell scripts and CI pipelines, with appropriate tool restrictions.
