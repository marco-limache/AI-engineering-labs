# Lab 3.4 — MCP Servers

## Goal
Understand the Model Context Protocol, connect an MCP server to Claude Code, and use its tools in a session.

## Background
**MCP (Model Context Protocol)** is an open standard that lets Claude connect to external data sources and tools beyond its built-in set. An MCP server exposes:
- **Tools** — callable functions (like built-in tools, but from the server)
- **Resources** — readable content (files, database records, API responses)
- **Prompts** — reusable prompt templates

MCP servers are configured in `settings.json` under the `mcpServers` key. Claude Code ships with zero MCP servers by default — you add the ones you need.

In this environment you already have two MCP servers configured:
- `mcp__atlassian__*` — Jira and Confluence tools
- `mcp__chrome-devtools__*` — Chrome browser automation tools

## Exercises

### 1. List available MCP tools
In a session, run:
```
/mcp
```
This shows all currently connected MCP servers and their tools.

### 2. Use an MCP tool
Try using the Chrome DevTools MCP to take a screenshot:
> "Open a new browser tab, navigate to example.com, and take a screenshot."

Claude will use `mcp__chrome-devtools__new_page`, `mcp__chrome-devtools__navigate_page`, and `mcp__chrome-devtools__take_screenshot`.

### 3. Add a new MCP server
Add the **filesystem** MCP server (gives Claude structured access to the filesystem via MCP):
```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/allowed/dir"]
    }
  }
}
```
Add this to `~/.claude/settings.json`. Restart Claude Code and run `/mcp` to confirm it loaded.

### 4. Explore MCP resources
Some MCP servers expose resources (not just tools). Ask Claude:
> "What MCP resources are available? List them."

Claude will use `ListMcpResourcesTool` and `ReadMcpResourceTool`.

### 5. Build intuition: when to use MCP
Think through these scenarios and decide: built-in tool or MCP?
- Read a file from disk → **built-in Read tool**
- Query a Jira ticket → **MCP (atlassian)**
- Search the web → **MCP (brave-search or similar)**
- Run a git command → **built-in Bash tool**
- Take a screenshot of a web page → **MCP (chrome-devtools)**

## Key Concepts
- **MCP extends Claude's reach** — any external system can be an MCP server.
- **Configuration in settings.json** — `mcpServers` key, project or global.
- **Tools vs Resources vs Prompts** — tools are called, resources are read, prompts are templates.
- **Security** — MCP servers run with the permissions of the process that starts them; be careful with what you connect.

## Expected Outcome
You understand what MCP is, have used at least one MCP tool, and can add a new MCP server to your configuration.
