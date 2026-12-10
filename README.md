# Agent Skills & MCP Registry

A curated registry of agent skills, MCP servers, orchestration tools, coding-agent resources, security tools, and Laravel backend packages.

## Repository layout

- `registry/registry.json` — canonical registry data.
- `registry/AGENT-SKILLS-REGISTRY.md` — generated, human-readable registry.
- `registry/header.md` — generated document header.
- `skills/registry-search/` — the registry-search agent skill.
- `scripts/` — validation and registry generation.
- `.github/workflows/validate.yml` — CI validation workflow.

## Validate and build

```bash
python scripts/validate.py
python scripts/build_registry.py
python skills/registry-search/scripts/search.py mcp erp
```

## Source archive

The original archive was inspected. Its contents are intended to be published as normal repository files, not kept only as a ZIP attachment. The registry data currently describes 94 entries across 8 shelves. The archive includes one runnable `SKILL.md` skill: `registry-search`.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Update `registry/registry.json` first, then regenerate the Markdown registry and run validation.
