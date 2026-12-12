# Changelog

All notable changes to `FlicLabs/awesome-mcp-and-skills` and the `mcp-ledger-blitz` Agent Skill are documented in this file.

## [1.0.0] - 2026-12-12

### Added
- Initial public release of the **Open MCP Servers, Agent Skills & HTTP x402 Ledger** (`README.md`, `data/entries.json`, `CONTRIBUTING.md`, GitHub Issue submission template, and GitHub Actions schema validator).
- Seeded 16 real, verified open-source MCP servers, Agent Skills repositories, and HTTP x402 infrastructure projects in `data/entries.json`.
- Published the installable **`mcp-ledger-blitz`** Agent Skill (`skills/mcp-ledger-blitz/`) featuring:
  - Full 5-phase auto-discovery, canonical registry, GitHub PR blitz, free web directory, and CI verification protocol (`SKILL.md`).
  - `references/github-ledgers.json` (158 empirically audited GitHub repositories across 7 ecosystem lanes).
  - `references/web-directories.json` (55 audited open-web registries & directories separated cleanly by tier, CAPTCHA gate, and spend policy).
  - `scripts/preflight_audit.py` (zero-dependency Python 3 manifest auditor, live GitHub eligibility checker, and direct MCPMails Open Directory submitter).
- Added multi-client plugin manifests: `.claude-plugin/{marketplace,plugin}.json`, `.codex-plugin/plugin.json`, `.cursor-plugin/{marketplace,plugin}.json`, and Open Agent Plugins 1.0.0 `plugin.json`.
