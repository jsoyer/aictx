# aictx-content (`jsoyer/aictx`)

AI context payload (skills, agents, commands, hooks, MCP definitions, plugins, rules, `statusline.sh`, `.skill-lock.json`) deployed to `~/.aictx` on managed hosts via `chezmoi` (`jsoyer/dotfiles`).

## Deployment & Security Model

- This repository is pulled by `jsoyer/dotfiles` via `.chezmoiexternal.toml.tmpl` as a **pinned release tarball** (`type = "archive"` with `stripComponents = 1` and `checksum.sha256`).
- **Bump the pin in `jsoyer/dotfiles` to deploy:** changes pushed here do **not** reach hosts until a tag (e.g. `v1.0.0`) is created and a reviewed PR in `jsoyer/dotfiles` updates the tag URL and `checksum.sha256`.
- Hooks and scripts under `~/.aictx` execute on managed hosts: keep `main` protected, never commit secrets, tailnet hostnames, or chezmoi templates (`.tmpl`) / chezmoi attribute prefixes (`dot_`, `executable_`, `private_`).
