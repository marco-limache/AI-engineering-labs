# Lab 5.2 — Code Review Workflow

## Goal
Use Claude Code to review pull requests systematically and produce actionable feedback.

## Background
Claude Code is effective at code review because it can: read the full diff, understand the surrounding context, check consistency across files, and flag security or correctness issues. It does not replace human review but significantly speeds up the mechanical parts.

## Exercises

### 1. Review a PR from the command line
Given a PR number:
> "Review PR #1 in this repo. Read the diff, understand what changed, and give me structured feedback: (1) correctness issues, (2) security concerns, (3) missing tests, (4) style issues that the linter wouldn't catch."

Claude will use `gh pr view` and `gh pr diff` to pull the PR content.

### 2. Deep-dive on security
For any PR that touches authentication, authorization, or data handling:
> "Focus only on security. Check for: input validation gaps, injection risks, authentication bypasses, sensitive data exposure, and insecure dependencies."

### 3. Review your own code before pushing
Before creating a PR, ask Claude to review your branch:
> "Review the changes in my current branch vs main. Pretend you're a senior engineer doing a first pass — be honest and direct."

```bash
claude --print "Review the output of 'git diff main...HEAD' and flag any issues."
```

### 4. Create a /review slash command
Build a reusable review command at `.claude/commands/review-pr.md`:
```markdown
Review the pull request described by these changes: $ARGUMENTS

Structure your review as:
## Blockers
(things that must be fixed before merge)

## Suggestions
(improvements worth making, not blocking)

## Nitpicks
(minor style issues, low priority)

## Questions
(things you'd want clarified by the author)
```

Test with:
```
/review-pr <paste diff or PR number>
```

### 5. Leave comments on a GitHub PR
> "For PR #1, add a review comment on line 42 of `app.py` asking why the timeout is hardcoded instead of configurable."

Claude uses `gh api` to post the comment. **Only do this on a PR you own or in a test repo.**

## Expected Outcome
You can run structured code reviews using Claude Code, either interactively or as a repeatable slash command.
