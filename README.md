# skillctrl-hub

Local test marketplace for `skillctrl`.

This repository is initialized as a content source for testing `skillctrl`
catalog loading, bundle discovery, and installation flows across Claude Code,
Codex, and Cursor.

## Included Bundles

- `starter-kit`: basic skill, rule, and resource bundle for all endpoints
- `repo-review`: review-focused bundle with a skill, command, rule, and checklist
- `mcp-starter`: sample MCP server bundle for Claude Code and Codex
- `claude-automation`: Claude-only bundle with a skill, hook, agent, and runbook

## Layout

```text
catalog.yaml
bundles/
  starter-kit/
  repo-review/
  mcp-starter/
  claude-automation/
```

## Suggested Test Flow

```bash
skillctrl source add local-hub \
  --repo /Users/scl/myrepo/skillctrl-hub \
  --branch main

skillctrl list --source local-hub
skillctrl show starter-kit --source local-hub
```
