# Lab 4.2 — Extended Thinking

## Goal
Understand when extended thinking helps, how to prompt for it, and what to expect from the output.

## Background
**Extended thinking** is a mode where Claude reasons through a problem step-by-step before producing its final answer. It is especially valuable for:
- Complex architectural decisions with many trade-offs
- Hard debugging problems with unclear root causes
- Mathematical or algorithmic problems
- Tasks where the first-pass answer is often wrong

Extended thinking uses more tokens and takes longer. It is not always better — for simple tasks it is overkill.

In Claude Code, extended thinking is triggered by the `/think` or `/think harder` commands, or by prompting Claude to "think carefully" / "think step by step" before answering.

## Exercises

### 1. Simple comparison: with and without thinking
Ask the same question twice.

Without thinking:
> "What is the best way to structure a REST API for a multi-tenant SaaS application?"

With thinking:
> "Think carefully before answering: what is the best way to structure a REST API for a multi-tenant SaaS application? Consider the trade-offs between different approaches."

Compare the depth and nuance of the two responses.

### 2. Use `/think` command
In an interactive session:
```
/think
```
This sets extended thinking mode for the session. Then ask a complex question.

### 3. Architecture problem
> "I have a monorepo with a Python backend, a React frontend, and a mobile app. I need to add real-time notifications (WebSocket) that work across all three clients. Think step by step through the architecture — what are the options, what are the trade-offs, and what would you recommend?"

This is the kind of question where extended thinking pays off.

### 4. Debugging with thinking
Given a complex bug, ask:
> "Here's a stack trace and the relevant code. Think through all possible root causes before suggesting a fix." [paste your bug]

### 5. Know when NOT to use it
These do NOT benefit from extended thinking:
- "Rename this variable"
- "Add a docstring to this function"
- "What does `git status` do?"

For simple, well-defined tasks: just ask directly.

## Key Concepts
- **Thinking is not always better** — use it for problems where the solution space is large or the first answer is likely to be incomplete.
- **`/think` command** — enables extended thinking for the session.
- **Token cost** — thinking uses significantly more tokens; be mindful in long sessions.
- **Thinking is shown** — Claude Code shows the thinking process, which can be valuable for understanding the reasoning.

## Expected Outcome
You know when extended thinking is appropriate, how to invoke it, and how to interpret the reasoning output.
