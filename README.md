# aictx (`jsoyer/aictx`)

AI context manager CLI (`cli/`) and shared AI CLI payload (`agents/`, `commands/`, `hooks/`, `mcp/`, `plugins/`, `rules/`, `skills/`, `statusline.sh`, `.skill-lock.json`).

## Layout

- `cli/` — Rust CLI (`aictx`), migrated from `jsoyer/dotfiles/tools/aictx`. See [cli/README.md](cli/README.md).
- `config/` — Default `aictx` configuration (`defaults.yaml`, `patterns.yaml`, `sources.yaml`, `profiles/`).
- `scripts/` — Helper scripts (`enrich-frontmatter.py`, `ai-resource-dedup-report`).
- `agents/`, `commands/`, `hooks/`, `mcp/`, `plugins/`, `rules/`, `skills/` — Shared AI CLI resources.

## Building & Testing the CLI

```bash
cd cli
cargo build --release --locked
cargo test --locked
```

## Security Model

- Keep `main` protected and never commit secrets, tailnet hostnames, or chezmoi templates (`.tmpl`) / chezmoi attribute prefixes (`dot_`, `executable_`, `private_`).
