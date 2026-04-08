# Claude Code Labs

A structured, hands-on curriculum for learning **Claude Code** (the CLI) from first commands to advanced automation. Each module builds on the previous one.

> **Scope:** This track is exclusively about Claude Code — the terminal CLI and its ecosystem. For Claude Desktop, claude.ai, or the Anthropic API, see other tracks.

---

## Curriculum Overview

### Module 1 — Foundations
Get Claude Code installed, configured, and performing basic tasks.

| Lab | Topic | Key Skills |
|-----|-------|------------|
| [1.1](./01-foundations/lab-01-setup/README.md) | Installation & first session | `claude` CLI, interactive mode, `/help` |
| [1.2](./01-foundations/lab-02-file-operations/README.md) | Reading & writing files | Read, Write, Edit tools; basic prompting |
| [1.3](./01-foundations/lab-03-codebase-navigation/README.md) | Exploring a codebase | Glob, Grep, asking structural questions |
| [1.4](./01-foundations/lab-04-bash-and-commands/README.md) | Running shell commands | Bash tool, command output, safety model |

### Module 2 — Core Workflows
The day-to-day workflows that make Claude Code useful on real projects.

| Lab | Topic | Key Skills |
|-----|-------|------------|
| [2.1](./02-core-workflows/lab-05-git-integration/README.md) | Git integration | Status, diff, commit, PR creation via `gh` |
| [2.2](./02-core-workflows/lab-06-multi-file-editing/README.md) | Multi-file edits | Coordinated changes, referencing context across files |
| [2.3](./02-core-workflows/lab-07-claude-md/README.md) | CLAUDE.md — project instructions | Writing effective CLAUDE.md, scoped overrides |
| [2.4](./02-core-workflows/lab-08-memory/README.md) | Persistent memory | Memory types (user/feedback/project/reference), when to save |

### Module 3 — Customization & Control
Shape how Claude Code behaves on your machine and your projects.

| Lab | Topic | Key Skills |
|-----|-------|------------|
| [3.1](./03-customization/lab-09-slash-commands/README.md) | Custom slash commands & skills | `/commit`, writing custom commands in `.claude/commands/` |
| [3.2](./03-customization/lab-10-hooks/README.md) | Hooks & automation | `PreToolUse`, `PostToolUse`, `UserPromptSubmit` hooks |
| [3.3](./03-customization/lab-11-settings/README.md) | Settings & permission modes | `settings.json`, trust levels, allowed/denied tools |
| [3.4](./03-customization/lab-12-mcp-servers/README.md) | MCP servers | What MCP is, adding a server, using MCP tools |

### Module 4 — Advanced Capabilities
Power features for complex, large-scale, or automated use cases.

| Lab | Topic | Key Skills |
|-----|-------|------------|
| [4.1](./04-advanced/lab-13-agents-subagents/README.md) | Agents & subagents | Spawning agents, parallel tasks, agent types |
| [4.2](./04-advanced/lab-14-extended-thinking/README.md) | Extended thinking | When to use it, prompting for deep reasoning |
| [4.3](./04-advanced/lab-15-headless-ci/README.md) | Headless / CI mode | `--print`, `--no-interactive`, piping, scripting |
| [4.4](./04-advanced/lab-16-claude-api/README.md) | Claude API integration | Anthropic SDK, tool use, building Claude-powered apps |

### Module 5 — Real-World Projects
Apply everything in realistic end-to-end scenarios.

| Lab | Topic | Key Skills |
|-----|-------|------------|
| [5.1](./05-real-world/lab-17-feature-development/README.md) | Building a feature end-to-end | Full cycle: explore → plan → implement → test → PR |
| [5.2](./05-real-world/lab-18-code-review/README.md) | Code review workflow | Reviewing PRs, asking targeted questions, leaving comments |
| [5.3](./05-real-world/lab-19-debugging/README.md) | Debugging complex issues | Systematic diagnosis, reading stack traces, root cause |
| [5.4](./05-real-world/lab-20-agentic-pipeline/README.md) | Agentic pipeline | Chaining agents, scheduling, remote triggers |

---

## Learning Tips

- **Do the labs in order.** Later modules assume concepts from earlier ones.
- **Use a real project.** From Module 2 onward, bring your own codebase alongside the lab exercises.
- **Read error messages.** Claude Code's tool errors and hook feedback are part of the learning.
- **Write a CLAUDE.md early.** Start capturing your preferences in Lab 2.3 and evolve it throughout the course.

---

## Quick Reference

```bash
# Start an interactive session
claude

# Run a one-off task (headless)
claude --print "summarize this repo"

# Check context usage
/context

# List available skills
/skills

# Get help
/help
```
