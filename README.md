# skillctrl-hub

Root-level test source for `skillctrl`.

This repository stores installable content directly under top-level folders such
as `skills/`, `rules/`, `resources/`, `mcps/`, `commands/`, `hooks/`, and
`agents/`. `catalog.yaml` indexes those components and `skillctrl` converts each
entry into an installable bundle at load time.

## Layout

```text
catalog.yaml
skills/
rules/
resources/
mcps/
commands/
hooks/
agents/
```

## Included Components

- `daily-dev-assistant`: cross-endpoint workflow skill
- `review-pr`: review-focused skill
- `incident-triage`: Claude-oriented incident handling skill
- `engineering-baseline`: general engineering rule set
- `review-policy`: review-specific policy
- `handoff-template`: short implementation handoff template
- `review-checklist`: review checklist resource
- `incident-runbook`: incident response runbook
- `mcp-usage`: MCP usage notes
- `filesystem-tools`: sample filesystem MCP server
- `fetch-docs`: sample fetch MCP server
- `review-pr-command`: Claude command for PR review
- `session-guard`: Claude hook example
- `repo-analyst`: Claude agent directory example

## Suggested Test Flow

```bash
skillctrl source add local-hub \
  --repo /Users/scl/myrepo/skillctrl-hub \
  --branch main

skillctrl list --source local-hub
skillctrl show daily-dev-assistant --source local-hub
skillctrl install daily-dev-assistant \
  --source local-hub \
  --target codex \
  --scope project \
  --project /path/to/project \
  --dry-run
```

## Contributing

Contribution instructions are documented in [CONTRIBUTING.md](/Users/scl/myrepo/skillctrl-hub/CONTRIBUTING.md).
