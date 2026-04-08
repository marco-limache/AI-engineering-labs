# Lab 1.1 — Installation & First Session

## Goal
Get Claude Code installed and run your first interactive session.

## Background
Claude Code is a CLI tool that runs in your terminal and talks to Claude models via the Anthropic API. It is separate from claude.ai and Claude Desktop — it is designed for engineering workflows directly in your development environment.

## Setup

1. Install Node.js 18+ if not already installed.
2. Install Claude Code globally:
   ```bash
   npm install -g @anthropic-ai/claude-code
   ```
3. Authenticate:
   ```bash
   claude
   # Follow the OAuth prompt on first run
   ```

## Exercises

### 1. Start a session and explore the interface
```bash
claude
```
- Run `/help` — read through the available commands.
- Run `/context` — understand what the context display shows.
- Run `/model` — see which model is active.
- Type `exit` or press `Ctrl+C` to quit.

### 2. Ask a simple question
Start a session in this repo's root and ask:
> "What files are in this repo and what are they for?"

Observe which tools Claude uses (Glob, Read) and in what order.

### 3. One-off headless command
Without entering an interactive session:
```bash
claude --print "List the top-level directories in the current folder and describe each one in one sentence."
```

## Key Concepts
- **Interactive mode** — persistent session, full tool access, conversation context.
- **Headless mode (`--print`)** — single-turn, no interactivity, useful for scripting.
- **Tool calls** — Claude doesn't just generate text; it calls tools (Read, Glob, Bash, etc.) and uses the results.

## Expected Outcome
You can start a session, ask basic questions, and understand the difference between interactive and headless mode.
