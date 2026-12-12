# Contributing to Awesome MCP & Agent Skills

Thank you for contributing to the open community ledger! You can list any genuine **MCP server**, **Agent Skill**, **Claude/Codex/Cursor/OpenClaw plugin**, or **HTTP x402 API** in **under 60 seconds** using either of two paths:

---

## Option 1 (Fastest — Instant Live Listing + README SVG Badge): Web / API Submit

Submit online at **[https://mcpmails.com/directory/submit](https://mcpmails.com/directory/submit)** (supports 1-click GitHub Auto-Fill) or via `POST https://mcpmails.com/api/directory/submit`:

- Instant live SEO listing page at `https://mcpmails.com/directory/<slug>`
- Copy-paste embeddable SVG badge at `https://mcpmails.com/directory/badge/<slug>.svg`
- Immediate indexing in machine-readable `https://mcpmails.com/directory/feed.json` and `https://mcpmails.com/directory/llms.txt`
- Optional free **$5 MCPMails physical mail agent credit** sent to your builder email

Or submit from the terminal using the bundled skill CLI:
```bash
python3 skills/mcp-ledger-blitz/scripts/preflight_audit.py \
  --repo OWNER/REPO \
  --submit-mcpmails-directory \
  --email you@yourdomain.com \
  --kind mcp_server \
  --mcp-endpoint https://api.yourdomain.com/mcp
```

---

## Option 2: GitHub Pull Request (Open-Source Ledger Mirror)

1. Fork `FlicLabs/awesome-mcp-and-skills` and create a feature branch (`git checkout -b add-<slug>`).
2. Add your entry to `data/entries.json` matching the exact schema:
   ```json
   {
     "slug": "your-project-slug",
     "name": "Your Project Name",
     "kind": "mcp_server",
     "category": "developer-tools",
     "tagline": "Concise factual one-liner (<= 120 chars)",
     "description": "Clear, factual description of capabilities and transport.",
     "repo_url": "https://github.com/OWNER/REPO",
     "website_url": "https://yourdomain.com",
     "mcp_endpoint": "https://yourdomain.com/mcp",
     "x402_endpoint": null,
     "install_cmd": "claude mcp add --transport http your-slug https://yourdomain.com/mcp",
     "auth_type": "none",
     "license": "MIT",
     "tags": ["mcp", "streamable-http"]
   }
   ```
   - `kind`: one of `mcp_server`, `agent_skill`, `plugin`, `x402_api`
   - `auth_type`: one of `none`, `api_key`, `oauth`, `x402`
   - Every non-null URL must use `https://`
3. Add a matching single row to the appropriate table in `README.md` (alphabetical or cleanly grouped under the matching kind).
4. Run validation locally before opening your PR:
   ```bash
   python3 -m json.tool data/entries.json > /dev/null
   python3 skills/mcp-ledger-blitz/scripts/preflight_audit.py --local-path . --skip-github-check
   ```
5. Open a Pull Request — GitHub Actions CI (`Validate Ledger & Skills`) checks JSON schema, slug uniqueness, and URL formatting automatically.

### Quality Standards
- **Real, working projects only** — live repository, working MCP endpoint, valid `SKILL.md`, or verified HTTP 402 API.
- **No fabricated metrics** — never include fake user counts, fake ratings, or inflated claims.
- **One entry per PR** unless adding a clearly scoped family of skills from the same repository.

Prefer not to fork? Open an entry request using the **[Submit an Entry](https://github.com/FlicLabs/awesome-mcp-and-skills/issues/new?template=submit-entry.yml)** issue form.
