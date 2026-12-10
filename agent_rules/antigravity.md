---
trigger: always_on
description: "Guidelines specific to Antigravity"
---

# Antigravity Guidelines

## Shell Command Execution

- **Use short command names**: Invoke tools by their bare command name (e.g., `rg`, `git`) rather than full binary paths (e.g., `/opt/homebrew/bin/rg`). Antigravity's permission checker matches command prefixes literally, so full paths or wrapper binaries (like `env` or `timeout`) bypass allowlisted prefixes.
- **Prefer standard pre-approved tools**: Check available tools from your existing context before searching the filesystem for binaries (note: `~/.gemini/config/config.json` is protected by system boundaries and cannot be read directly).
