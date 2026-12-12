# Changelog

All notable changes to `FlicLabs/mcpmails-mcp` are documented in this file.

## [1.5.0] - 2026-12-12

### Added
- `glama.json` maintainer verification manifest (`https://glama.ai/mcp/schemas/server.json`).
- Native Claude Code plugin and marketplace manifests (`.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`) validated with `claude plugin validate --strict --profile directory`.
- Native Cursor plugin and marketplace manifests (`.cursor-plugin/plugin.json`, `.cursor-plugin/marketplace.json`).
- Open Agent Plugins 1.0.0 manifests (`plugin.json`, `mcp.json`).
- Copy-paste setup guides in `README.md` for Claude Code, Claude Desktop, OpenAI Codex, Cursor, Windsurf, Cline, Roo Code, OpenCode, OpenClaw, VS Code Copilot, Zed, and Antigravity.
- `SECURITY.md`, `CHANGELOG.md`, and GitHub Actions manifest/skill validation workflow (`.github/workflows/validate.yml`).

### Changed
- Synced `server.json` description and 512×512 PNG `icons` entry with verified live July 12, 2026 USPS pricing.
- Enriched `SKILL.md` frontmatter (`license`, `compatibility`, `metadata`) across all three skills and aligned `mcpmails-hyper-abm` postcard pricing with live API rates.

## [1.4.3] - 2026-12-11

### Added
- `.codex-plugin/plugin.json`, `.mcp.json`, and 512×512 PNG `assets/icon.png` for OpenAI Codex Plugins.
- Glama Server, Glama Connector, and `skills.sh` badges in `README.md`.
- Updated `server.json` (`com.mcpmails/mcpmails` v1.4.3) pointing to `https://github.com/FlicLabs/mcpmails-mcp`.

## [1.4.2] - 2026-12-11

### Added
- Initial public release of `FlicLabs/mcpmails-mcp` with `server.json`, MIT `LICENSE`, and three Agent Skills (`mcpmails-physical`, `mcpmails-hyper-abm`, `mcpmails-bespoke-negotiator`).
