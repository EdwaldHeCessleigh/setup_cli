# PAL MCP Server Setup Guide

A comprehensive guide to setting up PAL MCP Server with **Claude Code CLI**, **Codex CLI**, and **Gemini CLI**.

---

## Table of Contents

1. [Overview](#overview)
2. [Prerequisites](#prerequisites)
3. [Step 1: Install uv Package Manager](#step-1-install-uv-package-manager)
4. [Step 2: Get API Keys](#step-2-get-api-keys)
5. [Step 3: Configure Claude Code CLI](#step-3-configure-claude-code-cli)
6. [Step 4: Configure Codex CLI](#step-4-configure-codex-cli)
7. [Step 5: Configure Gemini CLI](#step-5-configure-gemini-cli)
8. [Step 6: Verify Installation](#step-6-verify-installation)
9. [Available Tools](#available-tools)
10. [Usage Examples](#usage-examples)
11. [Troubleshooting](#troubleshooting)

---

## Overview

**PAL MCP Server** (Provider Abstraction Layer) is a Model Context Protocol server that orchestrates multiple AI models within a single development environment. It enables tools like Claude Code, Gemini CLI, and Codex CLI to:

- Access multiple AI providers (Gemini, OpenAI, Grok, Ollama, OpenRouter, Azure)
- Chain multiple models within single conversations
- Preserve context across tools and models
- Spawn subagents across different CLIs using the `clink` tool

---

## Prerequisites

- **Python 3.10+** (3.12 recommended)
- **Git** installed
- **macOS** (this guide is for Darwin/macOS)
- **Claude Code CLI** - Installed
- **Codex CLI** - Installed
- **Gemini CLI** - Installed

---

## Step 1: Install uv Package Manager

PAL MCP Server uses `uvx` for zero-setup installation. Install `uv` first:

```bash
# Install uv
curl -LsSf https://astral.sh/uv/install.sh | sh

# Add to PATH (restart terminal or run this)
source $HOME/.local/bin/env
```

**Verify installation:**

```bash
uvx --version
```

---

## Step 2: API Key

Your Gemini API key is already configured in this guide:

```
GEMINI_API_KEY=AIzaSyDTivIS3jucUlb3k05glVX8fOUj1AfmgEA
```

This key provides access to Google Gemini models with large context windows (up to 1M tokens).

> **Optional:** If you want to add more providers later, you can get keys from:
> - [OpenRouter](https://openrouter.ai) - Access multiple models with one key
> - [OpenAI](https://platform.openai.com/api-keys) - GPT-4, O3, Codex models
> - [X.AI Console](https://console.x.ai) - Grok models
> - [Ollama](https://ollama.ai) - Free, private, local models

---

## Step 3: Configure Claude Code CLI

Run this command to add the PAL MCP server:

```bash
claude mcp add pal --scope user \
  -e GEMINI_API_KEY=AIzaSyDTivIS3jucUlb3k05glVX8fOUj1AfmgEA \
  -e PATH="/usr/local/bin:/usr/bin:/bin:/opt/homebrew/bin:$HOME/.local/bin" \
  -- sh -c 'for p in $(which uvx 2>/dev/null) $HOME/.local/bin/uvx /opt/homebrew/bin/uvx /usr/local/bin/uvx uvx; do [ -x "$p" ] && exec "$p" --from git+https://github.com/BeehiveInnovations/pal-mcp-server.git pal-mcp-server; done; echo "uvx not found" >&2; exit 1'
```

### Set Timeout (Important!)

PAL tools can take time to run. Add to `~/.zshrc`:

```bash
export MCP_TIMEOUT=1200000
export MCP_TOOL_TIMEOUT=1200000
```

Then reload your shell:

```bash
source ~/.zshrc
```

---

## Step 4: Configure Codex CLI

Create or edit `~/.codex/config.toml`:

```toml
[mcp_servers.pal]
command = "bash"
args = ["-c", "for p in $(which uvx 2>/dev/null) $HOME/.local/bin/uvx /opt/homebrew/bin/uvx /usr/local/bin/uvx uvx; do [ -x \"$p\" ] && exec \"$p\" --from git+https://github.com/BeehiveInnovations/pal-mcp-server.git pal-mcp-server; done; echo 'uvx not found' >&2; exit 1"]
startup_timeout_sec = 1200
tool_timeout_sec = 1200

[mcp_servers.pal.env]
PATH = "/usr/local/bin:/usr/bin:/bin:/opt/homebrew/bin:$HOME/.local/bin:$HOME/.cargo/bin:$HOME/bin"
GEMINI_API_KEY = "AIzaSyDTivIS3jucUlb3k05glVX8fOUj1AfmgEA"
```

> **Important:** Use `mcp_servers` (with underscore), NOT `mcp-servers` or `mcpservers`.

---

## Step 5: Configure Gemini CLI

Create or edit `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "pal": {
      "command": "sh",
      "args": [
        "-c",
        "for p in $(which uvx 2>/dev/null) $HOME/.local/bin/uvx /opt/homebrew/bin/uvx /usr/local/bin/uvx uvx; do [ -x \"$p\" ] && exec \"$p\" --from git+https://github.com/BeehiveInnovations/pal-mcp-server.git pal-mcp-server; done; echo 'uvx not found' >&2; exit 1"
      ],
      "env": {
        "PATH": "/usr/local/bin:/usr/bin:/bin:/opt/homebrew/bin:~/.local/bin",
        "GEMINI_API_KEY": "AIzaSyDTivIS3jucUlb3k05glVX8fOUj1AfmgEA"
      },
      "timeout": 1200000
    }
  }
}
```

> **Note:** Gemini CLI timeout is in milliseconds (1200000 = 20 minutes).

---

## Step 6: Verify Installation

### Claude Code CLI

```bash
# Start Claude Code
claude

# Inside Claude Code, check MCP status
/mcp
```

You should see `pal` listed as "connected".

### Codex CLI

```bash
# List MCP servers
codex mcp list

# Start Codex and test
codex
```

### Gemini CLI

```bash
# List MCP servers
gemini mcp list

# Or inside Gemini CLI
/mcp refresh
```

---

## Available Tools

### Collaboration Tools (enabled by default)

| Tool | Description |
|------|-------------|
| `chat` | Multi-turn conversations and brainstorming |
| `consensus` | Multi-model debate and decision-making |
| `planner` | Structured project breakdown |
| `thinkdeep` | Extended reasoning analysis |
| `clink` | Bridges to external AI CLIs as subagents |

### Code Quality Tools (enabled by default)

| Tool | Description |
|------|-------------|
| `codereview` | Professional analysis with severity levels |
| `precommit` | Change validation before commits |
| `debug` | Systematic root cause analysis |

### Optional Tools (disabled by default)

| Tool | Description |
|------|-------------|
| `analyze` | Code analysis |
| `refactor` | Code refactoring suggestions |
| `testgen` | Test generation |
| `secaudit` | Security auditing |
| `docgen` | Documentation generation |
| `tracer` | Code tracing |

To enable optional tools, remove them from the `DISABLED_TOOLS` environment variable in your config.

---

## Usage Examples (Claude Code)

### Basic Commands

```
# List all available models
Use pal to list available models

# Check PAL server version
Use pal version
```

### Chat & Brainstorming

```
# Start a conversation with Gemini
Use pal chat to discuss the best approach for API design

# Ask about architecture decisions
Use pal chat: What are the pros and cons of microservices vs monolith?

# Brainstorm feature ideas
Use pal chat to brainstorm new features for a todo app
```

### Deep Thinking & Analysis

```
# Extended reasoning on complex topics
Use pal thinkdeep about scaling strategies for high-traffic applications

# Analyze trade-offs
Use pal thinkdeep: Should we use SQL or NoSQL for this use case?

# Technical deep dive
Use pal thinkdeep about the implications of switching from REST to GraphQL
```

### Code Review

```
# Review current file
Use pal codereview on this file

# Review with specific focus
Use pal codereview focusing on security vulnerabilities

# Review recent changes
Use pal codereview the changes I made to the authentication module
```

### Debugging

```
# Debug an error
Use pal debug: [paste your error message here]

# Systematic root cause analysis
Use pal debug to analyze why the API returns 500 errors intermittently

# Debug with context
Use pal debug this failing test case
```

### Pre-commit Validation

```
# Validate changes before committing
Use pal precommit to check my staged changes

# Review before pushing
Use pal precommit on the current branch changes
```

### Project Planning

```
# Break down a project
Use pal planner to break down implementing user authentication

# Create implementation plan
Use pal planner: How should I structure a new React dashboard feature?

# Sprint planning
Use pal planner to outline tasks for adding payment integration
```

### Multi-Model Consensus

```
# Get multiple AI perspectives
Use pal consensus: Should we use JWT or session-based auth?

# Debate architectural decisions
Use pal consensus on whether to use Redux or Context API for state management

# Validate technical choices
Use pal consensus: Is TypeScript worth the overhead for this small project?
```

### Cross-CLI Collaboration (clink)

```
# Spawn Gemini CLI for large codebase analysis
Use clink to spawn a Gemini CLI subagent to analyze this entire codebase

# Offload heavy tasks to fresh context
Use clink to have Codex review all test files in the project

# Parallel analysis
Use clink to spawn a subagent for security audit while I continue working
```

### Tips for Best Results

1. **Be specific** - Instead of "review this code", say "review this code for memory leaks"
2. **Provide context** - Mention the file, function, or feature you're working on
3. **Chain tools** - Use `planner` first, then `chat` for implementation details
4. **Use thinkdeep for complex decisions** - It provides extended reasoning
5. **Use consensus when unsure** - Get multiple AI perspectives on tough choices

---

## Troubleshooting

### "uvx not found" error

Make sure uv is installed and in your PATH:

```bash
# Reinstall uv
curl -LsSf https://astral.sh/uv/install.sh | sh
source $HOME/.local/bin/env

# Verify
which uvx
```

### MCP server not connecting

1. **Check config file syntax** - JSON must be valid
2. **Restart your CLI** - Changes require restart
3. **Check API keys** - At least one must be valid
4. **Check timeout settings** - Default may be too short

### Timeout errors

If you still get timeout errors, you can increase the values further:

- **Claude Code:** Set `MCP_TIMEOUT` and `MCP_TOOL_TIMEOUT` env vars (in milliseconds)
- **Codex CLI:** Increase `startup_timeout_sec` and `tool_timeout_sec` in config.toml (in seconds)
- **Gemini CLI:** Increase `"timeout"` in settings.json (in milliseconds)

### Permission errors

Ensure uvx is executable:

```bash
chmod +x ~/.local/bin/uvx
```

### View logs for debugging

```bash
# Check if PAL server starts correctly
uvx --from git+https://github.com/BeehiveInnovations/pal-mcp-server.git pal-mcp-server --help
```

---

## Quick Reference Card

| CLI | Config File | Timeout Config |
|-----|-------------|----------------|
| Claude Code | `.mcp.json` or `~/.claude.json` | `MCP_TIMEOUT` env var (ms) |
| Codex CLI | `~/.codex/config.toml` | `tool_timeout_sec` (seconds) |
| Gemini CLI | `~/.gemini/settings.json` | `"timeout"` field (ms) |

---

## Resources

- [PAL MCP Server GitHub](https://github.com/BeehiveInnovations/pal-mcp-server)
- [PAL Getting Started Guide](https://github.com/BeehiveInnovations/pal-mcp-server/blob/main/docs/getting-started.md)
- [Claude Code MCP Docs](https://docs.claude.com/en/docs/claude-code/mcp)
- [Codex CLI MCP Docs](https://developers.openai.com/codex/mcp/)
- [Gemini CLI MCP Docs](https://google-gemini.github.io/gemini-cli/docs/tools/mcp-server.html)
- [uv Package Manager](https://docs.astral.sh/uv/)

---

*Last updated: December 2025*
