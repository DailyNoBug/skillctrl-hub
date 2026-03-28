# Contributing to skillctrl-hub

This repository is a root-level component source for `skillctrl`. Each catalog
entry maps directly to a component stored under a top-level folder.

## Repository Layout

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

Use these folders for each component kind:

- `skills/`: one directory per skill, with `SKILL.md` inside
- `rules/`: one Markdown file per rule
- `resources/`: one Markdown or text file per resource
- `mcps/`: one JSON file per MCP server definition
- `commands/`: one Markdown file per command
- `hooks/`: one JSON file per hook definition
- `agents/`: one directory per agent, typically with `agent.md` plus optional helper files

## Add a New Component

1. Choose a globally unique component ID.
2. Create the component under the matching top-level folder.
3. Add an entry to [`catalog.yaml`](/Users/scl/myrepo/skillctrl-hub/catalog.yaml).
4. Verify the `path` points to the real file or directory.
5. Keep `summary` short and user-facing.
6. Set `targets` to the actual supported endpoints only.

Example catalog entry:

```yaml
- id: architecture-review
  kind: skill
  version: 0.1.0
  path: skills/architecture-review/SKILL.md
  summary: Review architectural changes and tradeoffs
  targets:
    - claude-code
    - codex
    - cursor
  display_name: Architecture Review
  description: Analyze architectural changes, risks, and rollout concerns.
```

## Authoring Tips

- `skill`, `rule`, `resource`, and `command` content should stay concise and reusable.
- `mcp-server` and `hook` entries must be valid JSON.
- `agent` components can be directories; keep `agent.md` as the main entry and put helper files next to it.
- Prefer ASCII unless the component already uses another character set intentionally.
- Do not reintroduce a `bundles/` directory. This repo now uses root-level component folders only.

## Local Validation

If this repo is already registered locally as `hub-local`, update and inspect it with:

```bash
skillctrl source update hub-local
skillctrl list --source hub-local
skillctrl show <component-id> --source hub-local
```

You can also dry-run an install:

```bash
skillctrl install <component-id> \
  --source hub-local \
  --target codex \
  --scope project \
  --project /path/to/project \
  --dry-run
```

For directory-style components such as agents, export is a useful extra check:

```bash
skillctrl export <component-id> \
  --source hub-local \
  --target claude-code \
  --out /tmp/skillctrl-export-check \
  --format native
```

## Change Checklist

- The component path exists and matches `catalog.yaml`
- The component ID is unique across the whole repository
- The declared targets are correct
- `skillctrl list --source hub-local` can see the component
- `skillctrl show <component-id> --source hub-local` shows the expected metadata
