# Lab 5.3 — Debugging Complex Issues

## Goal
Use Claude Code to systematically diagnose and fix bugs that are not immediately obvious.

## Background
Claude Code is a strong debugging partner because it can:
- Read all relevant files in one context window.
- Search for where a variable, function, or error message is used.
- Reason about execution paths across multiple files.
- Suggest hypotheses and test them.

Effective debugging with Claude requires structured prompting: give it the full context (error, stack trace, reproduction steps) and ask for hypotheses before solutions.

## Exercises

### 1. The "give me full context" prompt
When you hit a bug, start with:
> "Here is the error I'm seeing: [paste full stack trace]. Here's how to reproduce it: [steps]. I want you to: (1) read all relevant files, (2) generate 3 hypotheses for the root cause ranked by likelihood, (3) suggest how to verify each hypothesis before picking a fix."

This forces Claude to diagnose before it fixes.

### 2. Introduce a bug (intentionally)
In the sample Flask app, introduce a subtle bug:
- A route that fails only when a query parameter is missing.
- A model method that returns incorrect data for empty strings.
- A race condition in a shared counter.

Write down the symptom but not the cause. Then ask Claude to debug it using only the symptom:
> "My `/users` endpoint returns 500 when I don't include the `?page=` parameter. Find the root cause and fix it."

### 3. Trace an execution path
For unfamiliar code, ask:
> "Trace the execution path from when a POST request hits `/users` to when the response is returned. Show me every function call and file involved."

This is useful for understanding where to add logging or where a bug might hide.

### 4. Add strategic logging
When a bug is hard to reproduce:
> "Add temporary debug logging to the request handler so we can see the exact values flowing through when the 500 occurs. I'll run it, capture the output, and share it with you."

After sharing the logs:
> "Here are the logs from the failing request. What do they tell us about the root cause?"

### 5. Regression check
After fixing a bug:
> "Write a regression test that would have caught this bug before it shipped. The test should fail on the broken version and pass on the fixed version."

## Key Concepts
- **Hypotheses before fixes** — always ask for possible causes before jumping to a solution.
- **Full context up front** — paste the full stack trace, not just the last line.
- **Verify, don't assume** — ask Claude to search for evidence of each hypothesis.
- **Regression test every fix** — the final step of every bug fix.

## Expected Outcome
You have a repeatable debugging workflow with Claude Code and know how to prompt for systematic diagnosis rather than quick guesses.
