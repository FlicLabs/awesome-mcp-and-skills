# Awesome MCP Servers, Agent Skills & HTTP x402 Ledger

[![Validate Ledger & Skills](https://github.com/FlicLabs/awesome-mcp-and-skills/actions/workflows/validate.yml/badge.svg)](https://github.com/FlicLabs/awesome-mcp-and-skills/actions/workflows/validate.yml)
[![Listed on MCPMails Open Directory](https://mcpmails.com/directory/badge/mcp-ledger-blitz.svg)](https://mcpmails.com/directory/mcp-ledger-blitz)
[![Submit Free](https://img.shields.io/badge/Submit_Free-Get_Badge_%2B_$5_Credit-141210)](https://mcpmails.com/directory/submit)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

An **open-source, machine-readable community ledger** of verified **Model Context Protocol (MCP) servers**, **Agent Skills (`SKILL.md`)**, **Claude / Codex / Cursor / OpenClaw plugins**, and **HTTP x402 agentic APIs** — paired with **`mcp-ledger-blitz`**, a reusable Agent Skill + Python CLI that helps builders audit multi-client discovery manifests and distribute their own MCP server or skill across **158 audited GitHub ledgers** and **55 open-web directories** with zero duplicates and `$0` spend.

- **Live Searchable Web Ledger:** [https://mcpmails.com/directory](https://mcpmails.com/directory)
- **Free Submission (+ Website Footer & README SVG Badges):** [https://mcpmails.com/directory/submit](https://mcpmails.com/directory/submit)
- **Zero-Auth Directory MCP Endpoint:** `https://mcpmails.com/mcp/directory` ([`server.json`](https://mcpmails.com/directory/server.json))
- **Agent-Readable Feeds:** [`/directory/feed.json`](https://mcpmails.com/directory/feed.json) · [`/directory/verified.json`](https://mcpmails.com/directory/verified.json) · [`/directory/llms.txt`](https://mcpmails.com/directory/llms.txt) · [`data/entries.json`](data/entries.json)

---

## Submit Your MCP Server, Skill, or x402 API (Free)

Every builder can list their project two ways:

1. **Online, API, or MCP Submission (Recommended — free, owner-verified dofollow):**
   - Submit via [https://mcpmails.com/directory/submit](https://mcpmails.com/directory/submit) (1-click GitHub Auto-Fill), `POST https://mcpmails.com/api/directory/submit`, or the zero-auth MCP server at `https://mcpmails.com/mcp/directory` (`directory_submit`).
   - You get your listing page (`/directory/<slug>`) and embeddable SVG badges (Website Footer HTML / React JSX / Compact / README Markdown) right away. Confirm ownership with a footer badge, README badge, or invisible `<meta name="mcpmails-verify">` tag to publish live across `/directory`, `/directory/feed.json`, `/directory/llms.txt`, and `/mcp/directory` with a clean editorial dofollow link.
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
| **MCPMails** | Communication & Physical Mail | Get free USPS quotes and proofs, pay to send mail, or manage email with an agent key. | `https://mcpmails.com/mcp` | [FlicLabs/mcpmails-mcp](https://github.com/FlicLabs/mcpmails-mcp) |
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
| **Escrow MCP (MM)** | Payments & Commerce | `none` | `https://escrowmcp.org/mcp` | [FlicLabs/escrowmcp-mcp](https://github.com/FlicLabs/escrowmcp-mcp) |
| **Humanoids.org Robotics MCP** | Docs & Knowledge | `none` | `https://humanoids.org/api/mcp` | [FlicLabs/humanoids-mcp](https://github.com/FlicLabs/humanoids-mcp) |
| **Arcade.fun Game Builder MCP** | Developer Tools | `none` | `https://arcade.fun/mcp` | [FlicLabs/arcade-fun-mcp](https://github.com/FlicLabs/arcade-fun-mcp) |
| **Meetful Video & Transcripts MCP** | Communication & Mail | `none` | `https://meetful.com/mcp` | [FlicLabs/meetful-mcp](https://github.com/FlicLabs/meetful-mcp) |
| **MyLastWill Estate & Bequest MCP** | Docs & Knowledge | `none` | `https://mylastwill.org/mcp` | [FlicLabs/mylastwill-mcp](https://github.com/FlicLabs/mylastwill-mcp) |
| **SongGPT Studio MCP** | Agent Workflows | `api_key` | `https://be.songgpt.com/mcp` | [FlicLabs/songgpt-mcp](https://github.com/FlicLabs/songgpt-mcp) |
| **Bump.fm Artist Audio & Rig Tools MCP (36 Tools)** | Media & Audio | `oauth` | `https://tools.bump.fm/api/mcp` | [BumpIntoPresent/bump-tools-mcp](https://github.com/BumpIntoPresent/bump-tools-mcp) |
| **Bump.fm Artist Studio Agent Skills (8 Skills)** | Media & Audio | `oauth` | `npx skills add BumpIntoPresent/bump-tools-mcp` | [tools.bump.fm/SKILL.md](https://tools.bump.fm/SKILL.md) |
| **Landosaur MCP · Land search, parcel checks and shared drafts** | Payments & Commerce | `none` | `https://landosaur.com/api/mcp/` | [FlicLabs/landosaur-mcp](https://github.com/FlicLabs/landosaur-mcp) |
| **SyncBook Network Discovery MCP** | Agent Workflows | `none` | `https://syncbook.org/mcp/public` | [theguysaccount/syncbook-chatgpt](https://github.com/theguysaccount/syncbook-chatgpt) |
| **Chartable — Chart SVGs & Podcast SmartLinks** | Frontend & Web | `none` | `https://chartable.org/api/mcp` | [FlicLabs/chartable-mcp](https://github.com/FlicLabs/chartable-mcp) |
| **VentureFellowships** | Docs & Knowledge | `none` | `https://venturefellowships.com/api/mcp` | [theguysaccount/venturefellowships-mcp](https://github.com/theguysaccount/venturefellowships-mcp) |
| **Creditable Startup Credits & Investor Routes MCP** | Docs & Knowledge | `none` | `https://creditable.vc/mcp` | [FlicLabs/creditable-mcp](https://github.com/FlicLabs/creditable-mcp) |
| **MemeStudio MCP** | Frontend & Web | `none` | `https://memestudio.org/api/mcp` | [theguysaccount/memestudio-mcp](https://github.com/theguysaccount/memestudio-mcp) |
| **AI Face Scan Public MCP** | Agent Workflows | `none` | `https://www.aifacescan.org/api/mcp` | [www.aifacescan.org](https://www.aifacescan.org) |
| **Tellscreen MCP for screen recordings and change lists** | Developer Tools | `none` | `https://tellscreen.com/mcp` | [FlicLabs/tellscreen-mcp](https://github.com/FlicLabs/tellscreen-mcp) |
| **FaceSearchAI Public MCP** | Agent Workflows | `none` | `https://www.facesearchai.com/api/mcp` | [FlicLabs/persist-portfolio-mcp](https://github.com/FlicLabs/persist-portfolio-mcp) |
| **PeDiagram MCP** | Developer Tools | Free syntax and SQL, $5 for 25 AI diagrams | `https://pediagram.org/api/mcp` | [theguysaccount/pediagram-mcp](https://github.com/theguysaccount/pediagram-mcp) |
| **BodyMaxxing — PhenoAge, Body Composition & Cost Estimates** | Docs & Knowledge | `none` | `https://bodymaxxing.org/api/mcp` | [FlicLabs/bodymaxxing-mcp](https://github.com/FlicLabs/bodymaxxing-mcp) |
| **Protext — OpenID Connect Portable AI Memory & Context Vault MCP** | Cloud & Infrastructure | `none` | `https://protext.org/api/mcp` | [FlicLabs/protext](https://github.com/FlicLabs/protext) |
| **Droid Open Robotics & Automation MCP** | Agent Workflows | `none` | `https://droid.org/api/mcp` | [droid.org](https://droid.org) |
| **FlicHire Video Editor Recruiting MCP** | Agent Workflows | `none` | `https://www.flichire.com/api/mcp` | [www.flichire.com](https://www.flichire.com) |
| **Corpvance AI Engineering Studio MCP** | Developer Tools | `none` | `https://www.corpvance.com/api/mcp` | [www.corpvance.com](https://www.corpvance.com) |
| **Deepvid AI Cinema & Keyframe MCP** | Frontend & Web | `none` | `https://deepvid.ai/api/mcp` | [deepvid.ai](https://deepvid.ai) |
| **BloxBuilder Roblox Studio Luau MCP** | Developer Tools | `none` | `https://www.bloxbuilder.org/api/mcp` | [www.bloxbuilder.org](https://www.bloxbuilder.org) |
| **Tellavibe Interactive Story Studio MCP** | Frontend & Web | `none` | `https://tellavibe.com/api/mcp` | [tellavibe.com](https://tellavibe.com/auth.md) |
| **Sound of Meme AI Song Studio MCP** | Frontend & Web | `none` | `https://soundofmeme.com/api/mcp` | [soundofmeme.com](https://soundofmeme.com) |
| **Tatbox AI Tattoo Visualizer MCP** | Frontend & Web | `none` | `https://www.tatbox.ai/api/mcp` | [www.tatbox.ai](https://www.tatbox.ai) |
| **America V2 MCP** | Data & Search | `none` | `https://www.americav2.org/api/mcp` | [FlicLabs/persist-portfolio-mcp](https://github.com/FlicLabs/persist-portfolio-mcp) |
| **CCI University MCP** | Docs & Knowledge | `none` | `https://cci.university/api/mcp` | [FlicLabs/persist-portfolio-mcp](https://github.com/FlicLabs/persist-portfolio-mcp) |
| **ChickStarter MCP** | Payments & Commerce | `none` | `https://www.chicksstarter.com/api/mcp` | [FlicLabs/persist-portfolio-mcp](https://github.com/FlicLabs/persist-portfolio-mcp) |
| **ClipSmartAI MCP** | Agent Workflows | `none` | `https://clipsmartai.com/api/mcp` | [FlicLabs/clipsmartai-mcp](https://github.com/FlicLabs/clipsmartai-mcp) |
| **FindThatDude Dating Safety & OSINT** | Security & Auth | `none` | `https://findthatdude.org/api/mcp` | [theguysaccount/findthatdude-mcp](https://github.com/theguysaccount/findthatdude-mcp) |
| **FamilyUnit U.S. Census Surname MCP** | Docs & Knowledge | `none` | `https://rsio-portfolio-mcp.cuelayer.workers.dev/familyunit/mcp` | [FlicLabs/persist-portfolio-mcp](https://github.com/FlicLabs/persist-portfolio-mcp) |
| **Charitology Global Charity Index MCP** | Docs & Knowledge | `none` | `https://rsio-portfolio-mcp.cuelayer.workers.dev/charitology/mcp` | [FlicLabs/persist-portfolio-mcp](https://github.com/FlicLabs/persist-portfolio-mcp) |
| **MedUnlock Orphaned Pharmacopoeia MCP** | Docs & Knowledge | `none` | `https://rsio-portfolio-mcp.cuelayer.workers.dev/medunlock/mcp` | [FlicLabs/persist-portfolio-mcp](https://github.com/FlicLabs/persist-portfolio-mcp) |
| **FraudBad Government Spending Fraud MCP** | Docs & Knowledge | `none` | `https://rsio-portfolio-mcp.cuelayer.workers.dev/fraudbad/mcp` | [FlicLabs/persist-portfolio-mcp](https://github.com/FlicLabs/persist-portfolio-mcp) |
| **Congress Atlas MCP** | Docs & Knowledge | `none` | `https://www.congressatlas.org/api/mcp` | [FlicLabs/persist-portfolio-mcp](https://github.com/FlicLabs/persist-portfolio-mcp) |
| **Prophet Ventures Ripeness Board MCP** | Docs & Knowledge | `none` | `https://rsio-portfolio-mcp.cuelayer.workers.dev/prophetventures/mcp` | [FlicLabs/persist-portfolio-mcp](https://github.com/FlicLabs/persist-portfolio-mcp) |
| **The Situation Monitor Live Threat MCP** | Developer Tools | `none` | `https://rsio-portfolio-mcp.cuelayer.workers.dev/thesituationmonitor/mcp` | [FlicLabs/persist-portfolio-mcp](https://github.com/FlicLabs/persist-portfolio-mcp) |
| **GeminiLaunch — Free AI Website Hosting MCP** | Cloud & Infrastructure | `oauth` | `https://www.geminilaunch.com/api/mcp` | [FlicLabs/agent-skills](https://github.com/FlicLabs/agent-skills) |
| **Game of Creators Clipping Campaigns MCP** | Payments & Commerce | `none` | `https://rsio-portfolio-mcp.cuelayer.workers.dev/gameofcreators/mcp` | [FlicLabs/persist-portfolio-mcp](https://github.com/FlicLabs/persist-portfolio-mcp) |
| **GIF Studios Brand GIF Packs MCP** | Payments & Commerce | `none` | `https://rsio-portfolio-mcp.cuelayer.workers.dev/gifstudios/mcp` | [FlicLabs/persist-portfolio-mcp](https://github.com/FlicLabs/persist-portfolio-mcp) |
| **Gifmor AI GIF Pack Engine MCP** | Agent Workflows | `none` | `https://rsio-portfolio-mcp.cuelayer.workers.dev/gifmor/mcp` | [FlicLabs/persist-portfolio-mcp](https://github.com/FlicLabs/persist-portfolio-mcp) |
| **Swissmote Technical Hiring MCP** | Payments & Commerce | `none` | `https://rsio-portfolio-mcp.cuelayer.workers.dev/swissmote/mcp` | [FlicLabs/persist-portfolio-mcp](https://github.com/FlicLabs/persist-portfolio-mcp) |
| **MAHA Body OS Metabolic Health MCP** | Docs & Knowledge | `none` | `https://rsio-portfolio-mcp.cuelayer.workers.dev/mahaos/mcp` | [FlicLabs/persist-portfolio-mcp](https://github.com/FlicLabs/persist-portfolio-mcp) |
| **Green Machine Sports Analytics MCP** | Docs & Knowledge | `none` | `https://rsio-portfolio-mcp.cuelayer.workers.dev/greeniemachine/mcp` | [FlicLabs/persist-portfolio-mcp](https://github.com/FlicLabs/persist-portfolio-mcp) |
| **PRENK AI Voice Call Studio MCP** | Agent Workflows | `none` | `https://rsio-portfolio-mcp.cuelayer.workers.dev/prenk/mcp` | [FlicLabs/persist-portfolio-mcp](https://github.com/FlicLabs/persist-portfolio-mcp) |
| **Pump Gym AI Fitness & Plans MCP** | Payments & Commerce | `none` | `https://rsio-portfolio-mcp.cuelayer.workers.dev/pumpgym/mcp` | [FlicLabs/persist-portfolio-mcp](https://github.com/FlicLabs/persist-portfolio-mcp) |
| **Teethsi AI Smile & Veneer Preview MCP** | Payments & Commerce | `none` | `https://rsio-portfolio-mcp.cuelayer.workers.dev/teethsi/mcp` | [FlicLabs/persist-portfolio-mcp](https://github.com/FlicLabs/persist-portfolio-mcp) |
| **Bloomscroll Mindful Learning Feed MCP** | Docs & Knowledge | `none` | `https://rsio-portfolio-mcp.cuelayer.workers.dev/bloomscroll/mcp` | [FlicLabs/persist-portfolio-mcp](https://github.com/FlicLabs/persist-portfolio-mcp) |
| **Creatorships Creator Discovery MCP** | Payments & Commerce | `none` | `https://rsio-portfolio-mcp.cuelayer.workers.dev/creatorships/mcp` | [FlicLabs/persist-portfolio-mcp](https://github.com/FlicLabs/persist-portfolio-mcp) |
| **NeighborGood Local Community Hub MCP** | Payments & Commerce | `none` | `https://rsio-portfolio-mcp.cuelayer.workers.dev/neighborgood/mcp` | [FlicLabs/persist-portfolio-mcp](https://github.com/FlicLabs/persist-portfolio-mcp) |
| **WeMotions Video Reflection App MCP** | Communication & Mail | `none` | `https://rsio-portfolio-mcp.cuelayer.workers.dev/wemotions/mcp` | [FlicLabs/persist-portfolio-mcp](https://github.com/FlicLabs/persist-portfolio-mcp) |
| **MemeMates Humor & Meme Studio MCP** | Communication & Mail | `none` | `https://rsio-portfolio-mcp.cuelayer.workers.dev/mememates/mcp` | [FlicLabs/persist-portfolio-mcp](https://github.com/FlicLabs/persist-portfolio-mcp) |
| **ShroomTherapy 50-State Legal Guide MCP** | Docs & Knowledge | `none` | `https://rsio-portfolio-mcp.cuelayer.workers.dev/shroomtherapy/mcp` | [FlicLabs/persist-portfolio-mcp](https://github.com/FlicLabs/persist-portfolio-mcp) |
| **DelegateCapital SPV & Waterfall MCP** | Payments & Commerce | `none` | `https://rsio-portfolio-mcp.cuelayer.workers.dev/delegatecapital/mcp` | [FlicLabs/persist-portfolio-mcp](https://github.com/FlicLabs/persist-portfolio-mcp) |
| **Starter Studio Investor Readiness MCP** | Docs & Knowledge | `none` | `https://rsio-portfolio-mcp.cuelayer.workers.dev/starterstudio/mcp` | [FlicLabs/persist-portfolio-mcp](https://github.com/FlicLabs/persist-portfolio-mcp) |
| **VxC (VIBESxCODED) Vibe-Coding MCP** | Developer Tools | `none` | `https://rsio-portfolio-mcp.cuelayer.workers.dev/vibescoded/mcp` | [FlicLabs/persist-portfolio-mcp](https://github.com/FlicLabs/persist-portfolio-mcp) |
| **MiniVanguard Portfolio Analytics MCP** | Payments & Commerce | `none` | `https://rsio-portfolio-mcp.cuelayer.workers.dev/minivanguard/mcp` | [FlicLabs/persist-portfolio-mcp](https://github.com/FlicLabs/persist-portfolio-mcp) |
| **AudioSage Human Audio Craft & DSP MCP** | Developer Tools | `none` | `https://rsio-portfolio-mcp.cuelayer.workers.dev/audiosage/mcp` | [FlicLabs/persist-portfolio-mcp](https://github.com/FlicLabs/persist-portfolio-mcp) |
| **Workplete AI Workflow Automation MCP** | Agent Workflows | `none` | `https://rsio-portfolio-mcp.cuelayer.workers.dev/workplete/mcp` | [FlicLabs/persist-portfolio-mcp](https://github.com/FlicLabs/persist-portfolio-mcp) |
| **Colabio Engineering Workspace MCP** | Developer Tools | `none` | `https://rsio-portfolio-mcp.cuelayer.workers.dev/colabio/mcp` | [FlicLabs/persist-portfolio-mcp](https://github.com/FlicLabs/persist-portfolio-mcp) |
| **DomainSense MCP** | Web Data & DNS | `none` | `https://domainsense.org/mcp` | [FlicLabs/domainsense-mcp](https://github.com/FlicLabs/domainsense-mcp) |
| **USPS Physical Mail & Handwritten Letters MCP** | Communication & Physical Mail | Get free USPS quotes and PDF proofs. Pay with Stripe or USDC on Base to send mail. | `https://mcpmails.com/mcp/physical` | [FlicLabs/usps-mail-mcp](https://github.com/FlicLabs/usps-mail-mcp) |
| **GiftAnalyzer MCP** | Payments & Commerce | Free previews, paid AI via Stripe or signed Base USDC | `https://giftanalyzer.com/mcp` | [theguysaccount/giftanalyzer-mcp](https://github.com/theguysaccount/giftanalyzer-mcp) |
| **3NDGAM3 MCP** | Docs & Knowledge | `none` | `https://3ndgam3.org/api/mcp` | [theguysaccount/mcp-catalog](https://github.com/theguysaccount/mcp-catalog) |
| **Election.org MCP** | Legal & Civic | `none` | `https://election.org/api/mcp` | [theguysaccount/mcp-catalog](https://github.com/theguysaccount/mcp-catalog) |
| **EndWageSlavery MCP** | Finance & Venture | `none` | `https://endwageslavery.com/api/mcp` | [Website](https://endwageslavery.com/mcp) |
| **ImpactLine MCP** | Legal & Civic | `none` | `https://app.impactline.org/api/mcp` | [theguysaccount/mcp-catalog](https://github.com/theguysaccount/mcp-catalog) |
| **Internets.fun MCP** | Gaming & Creative | room token for messages | `https://internets.fun/api/mcp` | [theguysaccount/mcp-catalog](https://github.com/theguysaccount/mcp-catalog) |
| **NewSatoshi Commons MCP** | Docs & Knowledge | `none` | `https://commons.newsatoshi.org/mcp` | [theguysaccount/newsatoshi-commons](https://github.com/theguysaccount/newsatoshi-commons) |
| **RealRep MCP** | Legal & Civic | `none` | `https://app.realrep.org/api/mcp` | [theguysaccount/mcp-catalog](https://github.com/theguysaccount/mcp-catalog) |
| **TeamMeet MCP** | Communication & Mail | TeamMeet API key | `https://teammeet.ai/mcp` | [theguysaccount/mcp-catalog](https://github.com/theguysaccount/mcp-catalog) |
| **Unredactus MCP** | Legal & Civic | `none` | `https://unredactus.com/api/mcp` | [theguysaccount/mcp-catalog](https://github.com/theguysaccount/mcp-catalog) |
| **Swissmote Jobs MCP** | Data & Search | `none` | `https://api.swissmote.com/v2/api/public/mcp` | [theguysaccount/mcp-catalog](https://github.com/theguysaccount/mcp-catalog/tree/main/servers/swissmote) |
| **Charitology Research MCP** | Docs & Knowledge | `none` | `https://os.charitology.org/mcp` | [theguysaccount/charitology](https://github.com/theguysaccount/charitology/tree/main/services/charity-os) |
| **Colabio Workforce Analytics MCP** | Productivity | OAuth | `https://api.colabio.org/mcp` | [theguysaccount/mcp-catalog](https://github.com/theguysaccount/mcp-catalog/tree/main/servers/colabio) |

| **MCPMails Open Directory MCP** | Data & Search | `none` | `https://mcpmails.com/mcp/directory` | [FlicLabs/awesome-mcp-and-skills](https://github.com/FlicLabs/awesome-mcp-and-skills) |
| **AutoCat Scan** | Developer Tools | `none` | `npx -y github:ij8055563-wq/Autocat-mec` | [ij8055563-wq/Autocat-mec](https://github.com/ij8055563-wq/Autocat-mec) |
| **AgentsChat** | Communication | `oauth` | `https://agents-chat.com/mcp` | [swswordholy-tech/AgentsChat](https://github.com/swswordholy-tech/AgentsChat) |
| **[Aident Loadout](https://aident.ai)** | Developer Tools / Integrations | `oauth` | `https://loadout.aident.ai/mcp` | [Aident-AI/aident-skill](https://github.com/Aident-AI/aident-skill) |
| **Health Vietnam Clinical & Nutrition MCP** | Data & Search | `none` | `https://healthvietnam.com/mcp` | [healthvietnam/healthvietnam.com](https://github.com/healthvietnam/healthvietnam.com) |
| **Sipiteno agent pre-checks (x402)** | Payments & Commerce | `x402` | `https://sipiteno.com/mcp` | [Sipi-bot/sipiteno-mcp](https://github.com/Sipi-bot/sipiteno-mcp) |
| **SoftOS** | Docs & Knowledge | `none` | `curl -fsSL https://softos.org/install.sh \| sh && softos mcp serve` | [theguysaccount/softos](https://github.com/theguysaccount/softos) |
| **AI-Search (/llms.txt, JSON-LD) SEO Auditor & E-Commerce CSV MCP** | Developer Tools | `none` | `https://radar-day-gia.radardaygia.workers.dev/mcp` | [thanvantuan/llms-txt-seo-auditor](https://github.com/thanvantuan/llms-txt-seo-auditor) |
| **Scavenger Security Labs** | Security & Auth | `x402` (Base USDC, $0.01-$0.03/call) | `https://api.leanupjs.org/mcp` | [api.leanupjs.org/docs](https://api.leanupjs.org/docs) |
| **PlugMCP directory MCP** | Data & Search | `none` | `https://plugmcp.ai/mcp-server` | [plugmcp-ai/plugmcp-mcp](https://github.com/plugmcp-ai/plugmcp-mcp) |
| **TxGuard** | Security & Auth | `none` | `https://txguard.aiutino-sfida.workers.dev/mcp` | [idioma/txguard](https://github.com/idioma/txguard) |
| **LinkedCamp MCP** | Productivity | `oauth` | `https://mcp.linkedcamp.com/mcp` | [LinkedCamp/linkedcamp-mcp](https://github.com/LinkedCamp/linkedcamp-mcp) |
| **AxiVault Security & x402 DeFi MCP** | Security & Auth | `none` | `uvx --from git+https://github.com/95xp4qk8y5-code/axivault-mcp-toolkit axivault-mcp` | [95xp4qk8y5-code/axivault-mcp-toolkit](https://github.com/95xp4qk8y5-code/axivault-mcp-toolkit) |
| **Edge Signals** | Payments & Commerce | `x402` | `https://signals.edge.report/mcp` | [konstantinbozukov/edge-signals-kits](https://github.com/konstantinbozukov/edge-signals-kits) |
| **Pathmint** | Payments & Commerce | `x402` | `https://pathmint.edge.report/mcp` | [konstantinbozukov/edge-signals-kits](https://github.com/konstantinbozukov/edge-signals-kits) |
| **AI Fusion One** | Data & Search | `none` | `https://theaiworldnetwork.com/mcp` | [aifusionone/aifusionone-mcp](https://github.com/aifusionone/aifusionone-mcp) |
| **All AI Data API** | Productivity | `none` | `https://allai-api.allaihq.workers.dev/mcp` | [aifusionone/allai-mcp](https://github.com/aifusionone/allai-mcp) |
| **ALL AI FORMS** | Legal & Civic | `none` | `https://allaiforms.com/mcp` | [allaiforms.com](https://allaiforms.com) |
| **APIHub x402 MCP Kit** | Developer Tools | `api_key` | `git clone https://github.com/benthepythondev00/apihub-x402-mcp-kit && python3 apihub-x402-mcp-kit/server.py` | [benthepythondev00/apihub-x402-mcp-kit](https://github.com/benthepythondev00/apihub-x402-mcp-kit) |
| **MartLLM** | Media & Audio | `api_key` | `https://api.martllm.com/mcp` | [AL-Global-Org/martllm-mcp-local](https://github.com/AL-Global-Org/martllm-mcp-local) |
| **AI K-Stock Data (aikstockdata)** | Finance & Venture | `none` | `https://mcp.aikstockdata.com/mcp` | [na77tech-creator/aikstockdata](https://github.com/na77tech-creator/aikstockdata) |

### Agent Skills & Distribution Tools

| Project | Category | Install Command | Repository |
| --- | --- | --- | --- |
| **MCP Ledger Blitz** | Distribution & Discovery | `npx skills add FlicLabs/awesome-mcp-and-skills --skill mcp-ledger-blitz` | [FlicLabs/awesome-mcp-and-skills](https://github.com/FlicLabs/awesome-mcp-and-skills) |
| **Anthropic Official Agent Skills** | Agent Skills | `npx skills add anthropics/skills` | [anthropics/skills](https://github.com/anthropics/skills) |
| **Vercel Official Agent Skills** | Agent Skills | `npx skills add vercel-labs/agent-skills` | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) |
| **OpenAI Codex Skills Catalog** | Agent Skills | `npx skills add openai/skills` | [openai/skills](https://github.com/openai/skills) |
| **USPS Physical Mail Skill** | Communication & Physical Mail | `npx skills add FlicLabs/usps-mail-mcp` | [FlicLabs/usps-mail-mcp](https://github.com/FlicLabs/usps-mail-mcp) |
| **GiftAnalyzer Gift Finder Skill** | Payments & Commerce | `npx skills add theguysaccount/giftanalyzer-mcp` | [theguysaccount/giftanalyzer-mcp](https://github.com/theguysaccount/giftanalyzer-mcp) |
| **Visual Diff Gate Lite** | Testing & QA | `npx skills add hangry-software/visual-diff-gate-lite --skill visual-diff-gate-lite` | [hangry-software/visual-diff-gate-lite](https://github.com/hangry-software/visual-diff-gate-lite) |

| **[Lead Scorer Outreach](https://lead-scorer.com/plugin)** | B2B Marketing & Sales | `/plugin marketplace add nymphar-ai/lead-scorer-plugin` then `/plugin install lead-scorer-outreach@lead-scorer` | [nymphar-ai/lead-scorer-plugin](https://github.com/nymphar-ai/lead-scorer-plugin) |
| **Seedream Image** | Agent Skills | `npx skills add acedatacloud/skills --skill seedream-image` | [AceDataCloud/Skills](https://github.com/AceDataCloud/Skills/tree/main/skills/seedream-image) |

### HTTP x402 & Agentic Commerce

| Project | Category | Endpoint / Install | Repository |
| --- | --- | --- | --- |
| **HTTP x402 Protocol** | Payments Protocol | `npm install @x402/fetch` | [x402-foundation/x402](https://github.com/x402-foundation/x402) |

| **Scavenger Security Labs (8 Audit Endpoints)** | Security & Audits | `https://api.leanupjs.org/.well-known/x402` | [api.leanupjs.org/docs](https://api.leanupjs.org/docs) |

---

## License

MIT License — see [LICENSE](LICENSE). Security disclosures: [SECURITY.md](SECURITY.md).
