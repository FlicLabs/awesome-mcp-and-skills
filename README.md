# Awesome MCP Servers, Agent Skills & HTTP x402 Ledger

[![Validate Ledger & Skills](https://github.com/FlicLabs/awesome-mcp-and-skills/actions/workflows/validate.yml/badge.svg)](https://github.com/FlicLabs/awesome-mcp-and-skills/actions/workflows/validate.yml)
[![Listed on MCPMails Open Directory](https://mcpmails.com/directory/badge/mcp-ledger-blitz.svg)](https://mcpmails.com/directory/mcp-ledger-blitz)
[![Submit Free](https://img.shields.io/badge/Submit_Free-Get_Badge_%2B_$5_Credit-141210)](https://mcpmails.com/directory/submit)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

An **open-source, machine-readable community ledger** of verified **Model Context Protocol (MCP) servers**, **Agent Skills (`SKILL.md`)**, **Claude / Codex / Cursor / OpenClaw plugins**, and **HTTP x402 agentic APIs** — paired with **`mcp-ledger-blitz`**, a reusable Agent Skill + Python CLI that helps builders audit multi-client discovery manifests and distribute their own MCP server or skill across **158 audited GitHub ledgers** and **55 open-web directories** with zero duplicates and `$0` spend.

- **Live Searchable Web Ledger:** [https://mcpmails.com/directory](https://mcpmails.com/directory)
- **Instant Free Submission (+ SVG Badge):** [https://mcpmails.com/directory/submit](https://mcpmails.com/directory/submit)
- **Agent-Readable Feeds:** [`/directory/feed.json`](https://mcpmails.com/directory/feed.json) · [`/directory/llms.txt`](https://mcpmails.com/directory/llms.txt) · [`data/entries.json`](data/entries.json)

---

## Submit Your MCP Server, Skill, or x402 API (Free)

Every builder can list their project two ways:

1. **Instant Online / API Submission (Recommended — live in 10 seconds):**
   - Submit via [https://mcpmails.com/directory/submit](https://mcpmails.com/directory/submit) (1-click GitHub Auto-Fill) or `POST https://mcpmails.com/api/directory/submit`.
   - You immediately receive a dedicated listing page (`/directory/<slug>`), an embeddable README SVG badge (`/directory/badge/<slug>.svg`), automatic inclusion in `/directory/feed.json` and `/directory/llms.txt`, and an optional free **$5 MCPMails physical mail agent credit**.
2. **Open-Source GitHub PR or Issue:**
   - Add your entry to [`data/entries.json`](data/entries.json) + `README.md` (see [CONTRIBUTING.md](CONTRIBUTING.md)), or open a [Submission Issue](https://github.com/FlicLabs/awesome-mcp-and-skills/issues/new?template=submit-entry.yml).

---

## Install the Reusable `mcp-ledger-blitz` Agent Skill

Building an MCP server, Agent Skill, OpenClaw plugin, or HTTP x402 API? Install **`mcp-ledger-blitz`** so your coding agent can audit your manifests (`server.json`, `.claude-plugin/`, `.cursor-plugin/`, `.codex-plugin/`, Open Agent Plugins 1.0.0 `plugin.json`/`mcp.json`, `glama.json`, `SKILL.md`) and identify every unsubmitted, eligible GitHub awesome-list & free web directory automatically:

```bash
# Any agent via skills.sh (Antigravity, Claude Code, Codex, Cursor, OpenClaw, OpenCode)
npx skills add FlicLabs/awesome-mcp-and-skills --skill mcp-ledger-blitz
```

```text
# Claude Code Plugin Marketplace
/plugin install mcp-ledger-blitz --marketplace FlicLabs/awesome-mcp-and-skills
```

### Run the Zero-Dependency Preflight Audit CLI Directly

```bash
python3 skills/mcp-ledger-blitz/scripts/preflight_audit.py --repo OWNER/REPO
```

What's inside [`skills/mcp-ledger-blitz/`](skills/mcp-ledger-blitz/):
- [`SKILL.md`](skills/mcp-ledger-blitz/SKILL.md) — Complete 5-phase distribution & CI verification protocol.
- [`references/github-ledgers.json`](skills/mcp-ledger-blitz/references/github-ledgers.json) — **158 empirically audited GitHub repositories** across 7 lanes (`mcp_servers`, `remote_mcp`, `agent_skills`, `openclaw`, `ai_agents`, `x402_commerce`, `verticals`) with exact target files, submission methods (`pr`/`issue`/`web`), star gates, and policy skip reasons.
- [`references/web-directories.json`](skills/mcp-ledger-blitz/references/web-directories.json) — **55 audited open-web directories** cleanly tagged by tier (`canonical_free`, `free_open`, `auto_indexed`, `oauth_free`, `email_only`, `captcha_gated`, `paid_only`, `dead_or_paused`).
- [`scripts/preflight_audit.py`](skills/mcp-ledger-blitz/scripts/preflight_audit.py) — Zero-dependency Python 3 manifest auditor, live GitHub eligibility checker, and `--submit-mcpmails-directory` CLI helper.

---

## Verified Starter Catalog

All entries below are real, verified open-source projects mirrored in [`data/entries.json`](data/entries.json).

### MCP Servers

| Project | Category | Auth | Endpoint / Install | Repository |
| --- | --- | --- | --- | --- |
| **MCPMails** | Communication & Physical Mail | `x402` / `none` (quotes & $5 vouchers) | `https://mcpmails.com/mcp` | [FlicLabs/mcpmails-mcp](https://github.com/FlicLabs/mcpmails-mcp) |
| **Model Context Protocol Reference Servers** | Developer Tools | `none` | `npx -y @modelcontextprotocol/server-everything` | [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) |
| **Playwright MCP** | Browser Automation | `none` | `npx -y @playwright/mcp@latest` | [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp) |
| **GitHub MCP Server** | Developer Tools | `oauth` | `https://api.githubcopilot.com/mcp/` | [github/github-mcp-server](https://github.com/github/github-mcp-server) |
| **Context7** | Documentation | `api_key` | `https://mcp.context7.com/mcp` | [upstash/context7](https://github.com/upstash/context7) |
| **Chrome DevTools MCP** | Browser Automation | `none` | `npx -y chrome-devtools-mcp@latest` | [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) |
| **Cloudflare MCP Servers** | Cloud & Edge | `oauth` | `https://docs.mcp.cloudflare.com/mcp` | [cloudflare/mcp-server-cloudflare](https://github.com/cloudflare/mcp-server-cloudflare) |
| **Firecrawl MCP Server** | Web Data & Scraping | `api_key` | `npx -y firecrawl-mcp` | [firecrawl/firecrawl-mcp-server](https://github.com/firecrawl/firecrawl-mcp-server) |
| **Notion MCP Server** | Productivity | `api_key` | `npx -y @notionhq/notion-mcp-server` | [makenotion/notion-mcp-server](https://github.com/makenotion/notion-mcp-server) |
| **Supabase MCP** | Databases | `oauth` | `https://mcp.supabase.com/mcp` | [supabase/mcp](https://github.com/supabase/mcp) |
| **Stripe AI & MCP Toolkit** | Payments | `api_key` | `https://mcp.stripe.com` | [stripe/ai](https://github.com/stripe/ai) |
| **Escrow MCP (MM)** | Payments & Commerce | `none` | `https://escrowmcp.org/mcp` | [escrowmcp.org](https://escrowmcp.org) |
| **Humanoids.org Robotics MCP** | Docs & Knowledge | `none` | `https://humanoids.org/api/mcp` | [humanoids.org](https://humanoids.org) |
| **Arcade.fun Game Builder MCP** | Developer Tools | `none` | `https://arcade.fun/mcp` | [arcade.fun](https://arcade.fun) |
| **Meetful Video & Transcripts MCP** | Communication & Mail | `none` | `https://meetful.com/mcp` | [meetful.com](https://meetful.com) |
| **MyLastWill Estate & Bequest MCP** | Docs & Knowledge | `none` | `https://mylastwill.org/mcp` | [mylastwill.org](https://mylastwill.org) |
| **SongGPT Studio MCP** | Agent Workflows | `api_key` | `https://be.songgpt.com/mcp` | [FlicLabs/songgpt-mcp](https://github.com/FlicLabs/songgpt-mcp) |
| **Landosaur Land Marketplace MCP** | Payments & Commerce | `none` | `https://landosaur.com/api/mcp` | [landosaur.com](https://landosaur.com) |
| **SyncBook Network Discovery MCP** | Agent Workflows | `none` | `https://syncbook.org/mcp/public` | [theguysaccount/syncbook-chatgpt](https://github.com/theguysaccount/syncbook-chatgpt) |
| **Chartable Data Viz & Podcast MCP** | Frontend & Web | `none` | `https://chartable.org/api/mcp` | [chartable.org](https://chartable.org) |
| **VentureFellowships Matcher MCP** | Docs & Knowledge | `none` | `https://venturefellowships.com/api/mcp` | [theguysaccount/venturefellowships-mcp](https://github.com/theguysaccount/venturefellowships-mcp) |
| **Creditable Startup Credits & Investor Routes MCP** | Docs & Knowledge | `none` | `https://creditable.vc/mcp` | [creditable.vc](https://creditable.vc) |
| **MemeStudio Generator MCP** | Frontend & Web | `none` | `https://memestudio.org/api/mcp` | [theguysaccount/memestudio-mcp](https://github.com/theguysaccount/memestudio-mcp) |
| **AI Face Scan Public MCP** | Agent Workflows | `none` | `https://www.aifacescan.org/api/mcp` | [www.aifacescan.org](https://www.aifacescan.org) |
| **Tellscreen Screen-to-Spec MCP** | Developer Tools | `none` | `https://tellscreen.com/mcp` | [tellscreen.com](https://tellscreen.com) |
| **FaceSearchAI Public MCP** | Agent Workflows | `none` | `https://www.facesearchai.com/api/mcp` | [FlicLabs/facesearchai-apify-mcp](https://github.com/FlicLabs/facesearchai-apify-mcp) |
| **PeDiagram Architecture & Repo Diagram MCP** | Developer Tools | `none` | `https://pediagram.org/api/mcp` | [theguysaccount/pediagram-mcp](https://github.com/theguysaccount/pediagram-mcp) |
| **BodyMaxxing Biometrics & PhenoAge MCP** | Docs & Knowledge | `none` | `https://bodymaxxing.org/api/mcp` | [bodymaxxing.org](https://bodymaxxing.org) |
| **Protext OIDC Portable AI Memory MCP** | Cloud & Infrastructure | `none` | `https://protext.org/api/mcp` | [FlicLabs/protext](https://github.com/FlicLabs/protext) |
| **Droid Open Robotics & Automation MCP** | Agent Workflows | `none` | `https://droid.org/api/mcp` | [droid.org](https://droid.org) |
| **FlicHire Video Editor Recruiting MCP** | Agent Workflows | `none` | `https://www.flichire.com/api/mcp` | [www.flichire.com](https://www.flichire.com) |
| **Corpvance AI Engineering Studio MCP** | Developer Tools | `none` | `https://www.corpvance.com/api/mcp` | [www.corpvance.com](https://www.corpvance.com) |
| **Deepvid AI Cinema & Keyframe MCP** | Frontend & Web | `none` | `https://deepvid.ai/api/mcp` | [deepvid.ai](https://deepvid.ai) |
| **BloxBuilder Roblox Studio Luau MCP** | Developer Tools | `none` | `https://www.bloxbuilder.org/api/mcp` | [www.bloxbuilder.org](https://www.bloxbuilder.org) |
| **Tellavibe Interactive Story Studio MCP** | Frontend & Web | `none` | `https://tellavibe.com/api/mcp` | [tellavibe.com](https://tellavibe.com) |
| **Sound of Meme AI Song Studio MCP** | Frontend & Web | `none` | `https://soundofmeme.com/api/mcp` | [soundofmeme.com](https://soundofmeme.com) |
| **Tatbox AI Tattoo Visualizer MCP** | Frontend & Web | `none` | `https://www.tatbox.ai/api/mcp` | [www.tatbox.ai](https://www.tatbox.ai) |
| **DomainSense MCP** | Web Data & DNS | `none` | `https://domainsense.org/mcp` | [FlicLabs/domainsense-mcp](https://github.com/FlicLabs/domainsense-mcp) |

### Agent Skills & Distribution Tools

| Project | Category | Install Command | Repository |
| --- | --- | --- | --- |
| **MCP Ledger Blitz** | Distribution & Discovery | `npx skills add FlicLabs/awesome-mcp-and-skills --skill mcp-ledger-blitz` | [FlicLabs/awesome-mcp-and-skills](https://github.com/FlicLabs/awesome-mcp-and-skills) |
| **Anthropic Official Agent Skills** | Agent Skills | `npx skills add anthropics/skills` | [anthropics/skills](https://github.com/anthropics/skills) |
| **Vercel Official Agent Skills** | Agent Skills | `npx skills add vercel-labs/agent-skills` | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) |
| **OpenAI Codex Skills Catalog** | Agent Skills | `npx skills add openai/skills` | [openai/skills](https://github.com/openai/skills) |

### HTTP x402 & Agentic Commerce

| Project | Category | Endpoint / Install | Repository |
| --- | --- | --- | --- |
| **HTTP x402 Protocol** | Payments Protocol | `npm install @x402/fetch` | [x402-foundation/x402](https://github.com/x402-foundation/x402) |
| **MCPMails Physical Mail x402 Router** | Physical USPS Mail | `https://mcpmails.com/api/physical/x402/pay` | [FlicLabs/mcpmails-mcp](https://github.com/FlicLabs/mcpmails-mcp) |

---

## License

MIT License — see [LICENSE](LICENSE). Security disclosures: [SECURITY.md](SECURITY.md).
