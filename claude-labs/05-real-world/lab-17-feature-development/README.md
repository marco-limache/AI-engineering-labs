# Lab 5.1 — Feature Development End-to-End

## Goal
Use Claude Code to drive a complete feature from initial exploration to merged PR.

## Background
This lab simulates a real feature request on a real (or realistic) codebase. You will use Claude Code at every stage of the development cycle, not just for writing code.

The cycle: **Explore → Plan → Implement → Test → Review → PR**

## Setup
Use the sample Flask app from Module 2, or bring your own project. The feature to implement:
> **Add rate limiting to the API** — limit each IP to 100 requests per hour. Return HTTP 429 with a `Retry-After` header when the limit is exceeded.

## Exercises

### Stage 1: Explore
Ask Claude:
> "Understand the current architecture of `sample-app/`. What are all the entry points, what middleware exists, and where would rate limiting best be implemented?"

Let Claude use the Explore or Plan agent. Take notes on its findings.

### Stage 2: Plan
Ask Claude:
> "Design the rate limiting implementation. Consider: where to add it, what library to use, how to configure the limit, and what tests to write. Give me a step-by-step plan — no code yet."

Review the plan. Push back on anything you disagree with. Get alignment before coding.

### Stage 3: Implement
> "Execute the plan. Implement rate limiting step by step."

Watch Claude work through the files. After each significant step, review the diff before saying "continue."

### Stage 4: Test
> "Write tests for the rate limiting feature. Cover: normal requests under the limit, requests that hit the limit (expect 429), and the Retry-After header value."

Run the tests:
> "Run the test suite and tell me if everything passes."

### Stage 5: Review
> "Review the implementation. Are there any edge cases we missed? Security issues? Performance concerns?"

Iterate on any issues found.

### Stage 6: Commit and PR
```
/commit
```
Then:
> "Create a pull request for this feature. Include what was added, why, and how to test it."

## Reflection
After completing the lab, answer:
1. At which stage did Claude Code add the most value?
2. Where did you need to intervene or correct Claude?
3. What would you put in CLAUDE.md to make the next feature faster?

## Expected Outcome
You have driven a full feature cycle with Claude Code and developed intuition for where it helps and where human judgment is essential.
