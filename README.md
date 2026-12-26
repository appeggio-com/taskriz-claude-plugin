# Taskriz v2 for Claude Code

A Claude Code plugin connecting Claude to [Taskriz v2](https://www.taskriz.com) — a Human-in-the-Loop (HIL) bridge that lets Claude ask people for approvals, structured answers, locations, or files via clean zero-login interactive cards, reuse contacts and templates, and compare ranked quotes while every irreversible purchase stays locked behind your Passkey.

It connects Claude Code to the hosted Taskriz v2 MCP server (27 structured `taskriz_*` tools + full v1 backward-compatible aliases) and includes a v2 skill for the request-and-reply loop.

## Install

This repository is a Claude Code plugin marketplace. In Claude Code:

```
/plugin marketplace add appeggio-com/taskriz-claude-plugin
/plugin install taskriz@taskriz
```

Then sign in: run `/mcp`, choose the `taskriz` server, and complete OAuth sign-in in your browser.
You need a free Taskriz account.

## Contents

- `.claude-plugin/marketplace.json`: the marketplace, listing the `taskriz` v2.0.0 plugin.
- `plugins/taskriz/.claude-plugin/plugin.json`: plugin manifest (`v2.0.0`).
- `plugins/taskriz/README.md`: what the plugin does, its 27 MCP tools, and data handling.
- `plugins/taskriz/.mcp.json`: the Taskriz MCP server (`https://www.taskriz.com/mcp`).
- `plugins/taskriz/skills/taskriz/SKILL.md`: when and how Claude uses Taskriz v2 tools.

## Links

- [User Guide (Web, iPhone & Android)](https://www.taskriz.com/help/)
- [MCP Setup Guide](https://www.taskriz.com/mcp/)
- [REST API v1 Docs](https://www.taskriz.com/developers/)
- [Support](https://www.taskriz.com/support/)
