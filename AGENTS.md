# civitai-mcp — Agent Guide

Fleet MCP server (Comms / Civitai marketplace). Private until `.nopublish` lifted.

## Overview

FastMCP 3.4+ Civitai bridge — human-approved outbox for `fleet-public-relations-mcp` drafts. Ports **11124** / **11125**. Pattern sibling of discord-mcp.

## Standards

- FastMCP 3.4.4+ portmanteau + skills + prompt + Prefab card
- Dual transport: HTTP `/mcp` + REST; dry-run default
- MCPB: `just mcpb-pack` · Tauri scaffold: `src-tauri/` (icons + PyInstaller before native)
- **No** GitHub Actions while private
- Tone: FLEET_PROMOTION.md

## Key files

| Path | Role |
|------|------|
| `src/civitai_mcp/server.py` | FastAPI + FastMCP |
| `src/civitai_mcp/portmanteau.py` | civitai_models ops |
| `src/civitai_mcp/outbox.py` | SQLite outbox |
| `webapp/` | Dark UI + Playwright e2e |
| `INSTALL.md` / `llms.txt` / `llms-full.txt` | Install + LLM manifests |
| `manifest.json` / `glama.json` | MCPB + discovery metadata |

## Quick ref

```powershell
.\start.ps1
uv run pytest tests/ -q
cd webapp; npm run test:e2e
just mcpb-pack
```


## Fleet rules: line endings and branches

- Line endings are LF only (UTF-8, no BOM); only `.bat` and `.cmd` keep CRLF. The repo's
  `.gitattributes` (`* text=auto eol=lf`) and `.editorconfig` enforce this; do not remove or
  loosen them. If a tool wrote CRLF, convert your own files back to LF before committing, and
  never commit a whole-file line-ending diff.
- One trunk: work on the default branch. Do not leave `agent/*`, feature or WIP branches behind.
  If a risky change needs isolation, use a short-lived branch or worktree, rebase it onto the
  trunk, merge it and delete it before you finish.
- Before pushing, `git fetch` and rebase onto the remote trunk. Never force-push the trunk.
- Full rules: `mcp-central-docs/templates/agent_kit/AGENTS.md` and
  `mcp-central-docs/standards/GIT_AND_GITHUB.md`.
