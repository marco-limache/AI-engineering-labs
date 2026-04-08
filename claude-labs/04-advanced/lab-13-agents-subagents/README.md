# Lab 4.1 — Agents & Subagents

## Goal
Understand how Claude Code spawns specialized agents, use them to parallelize work, and know which agent type to use when.

## Background
Claude Code can spawn **subagents** — child processes that handle subtasks autonomously and return a result. This is done via the **Agent tool**. Subagents are used for:
- **Parallelism** — run independent tasks simultaneously.
- **Context isolation** — keep a focused, large search from polluting the main context.
- **Specialization** — different agent types have different tool sets and behaviors.

**Built-in agent types:**

| Type | Use case | Tools |
|------|----------|-------|
| `general-purpose` | Multi-step research, complex tasks | All tools |
| `Explore` | Codebase exploration (fast, read-only) | All except Edit/Write/Agent |
| `Plan` | Architecture and implementation planning | All except Edit/Write/Agent |
| `claude-code-guide` | Questions about Claude Code itself | Glob, Grep, Read, WebFetch, WebSearch |

## Exercises

### 1. Observe agent spawning
Ask Claude a question that requires broad exploration:
> "What are all the places in this repo where a README.md file exists? Give me a summary of each."

If the repo is large enough, Claude may spawn an `Explore` agent. Watch for `Agent tool` calls in the output.

### 2. Explicitly request parallel agents
> "Simultaneously: (1) find all Python files in this repo and list them, and (2) find all Markdown files and list them. Run both searches at the same time."

Claude should spawn two agents or make two parallel tool calls.

### 3. Use the Plan agent
> "I want to add a user authentication system to the sample Flask app from Module 2. Use the Plan agent to design the implementation — don't write any code yet."

The Plan agent will explore the codebase, identify affected files, and return a step-by-step plan.

### 4. Understand context isolation
Ask Claude to do a large search, then ask a follow-up:
> "Search the entire repo for any TODO comments. Use a subagent so it doesn't flood our context."

Notice that the agent's output is summarized when it returns, keeping your main context clean.

### 5. SendMessage — continue a running agent
If you spawn a background agent and want to give it more instructions mid-task, you would use `SendMessage` with the agent's ID. This is more advanced — for now, just understand the pattern exists.

## Key Concepts
- **Foreground vs background** — foreground agents block until done (when you need results); background agents run concurrently.
- **Context isolation** — subagent results are summarized; the raw search output doesn't fill your context.
- **Right agent, right task** — use Explore for reading, Plan for designing, general-purpose for complex multi-step work.
- **Parallel tool calls** — when multiple operations are independent, Claude should (and does) call them simultaneously.

## Expected Outcome
You understand when Claude spawns agents, can request parallel execution explicitly, and know the four agent types and their purposes.
