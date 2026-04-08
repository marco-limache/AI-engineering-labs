# Lab 5.4 — Agentic Pipeline

## Goal
Compose multiple Claude Code agents and scheduled triggers into an automated pipeline.

## Background
Individual Claude Code sessions are powerful, but the real leverage comes from chaining agents and scheduling them to run autonomously. This lab combines:
- **Subagents** — parallel, specialized work units.
- **Headless mode** — non-interactive execution for scripting.
- **Remote triggers / scheduling** — running agents on a cron schedule.
- **The `/schedule` skill** — creating and managing scheduled Claude Code agents.

## Exercises

### 1. Multi-agent pipeline in a single session
Design a pipeline that:
1. An `Explore` agent scans the repo for TODO comments.
2. A `Plan` agent groups them by priority and suggests an implementation order.
3. The main agent produces a formatted Markdown report.

Prompt:
> "Run this pipeline: (1) use a subagent to find all TODO comments in the codebase, (2) use another subagent to categorize them by type (bug, feature, refactor), (3) produce a prioritized list as a Markdown table. Run steps 1 and 2 in parallel."

### 2. Shell script pipeline
Create `scripts/daily-report.sh`:
```bash
#!/bin/bash
# Generates a daily engineering report

echo "# Daily Engineering Report - $(date)" > /tmp/report.md

# Parallel: git activity + TODO count
claude --print --allowedTools "Bash,Read,Glob,Grep" \
  "Summarize git activity from the last 24 hours: commits, authors, files changed." \
  >> /tmp/report.md &

claude --print --allowedTools "Glob,Grep" \
  "Count all TODO/FIXME/HACK comments by file. Return a Markdown table." \
  >> /tmp/report.md &

wait  # wait for both to finish

cat /tmp/report.md
```

### 3. Schedule a recurring agent
Use the `/schedule` skill to set up an automated task:
```
/schedule
```
Follow the prompts to create a daily agent that:
- Runs every morning at 9am.
- Checks for new commits since yesterday.
- Posts a summary to a Slack channel (or writes to a file if no Slack integration).

### 4. Remote trigger
Use the `/schedule` skill to create a webhook-triggered agent:
> "Set up a remote trigger that, when called, runs a security scan on the latest code and returns the results."

### 5. Reflection: design your own pipeline
Think about your actual workflow. Design a pipeline that would save you real time:
- A pre-deploy checklist agent?
- A weekly "what did we ship" report?
- An automated PR description generator triggered on push?

Document your design in `lab-20-agentic-pipeline/my-pipeline.md` and implement one step of it.

## Key Concepts
- **Parallel background agents** — use `&` and `wait` in shell scripts to run agents concurrently.
- **`/schedule` skill** — the Claude Code interface for creating cron-scheduled remote agents.
- **Remote triggers** — webhook-triggered agents that can be called from CI, Slack bots, or other systems.
- **Composability** — small, focused agents are more reliable than one giant agent trying to do everything.

## Expected Outcome
You have built and run a multi-agent pipeline, understand scheduling options, and have designed a real automation that fits your workflow.
