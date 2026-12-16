# Tenet Plugin

Official dual-compatible plugin for **Google Antigravity** and **Claude** (Claude Code, Cowork, and claude.ai).

Connect your agent to [Tenet](https://tenet.enspirit.us) — living design context for your team and agents. Capture signals, query research and decisions, review UI and copy against your rulebook, and iterate on prototypes without leaving your workflow.

## What's Included

- **Remote MCP Server** (`https://mcp.tenet.enspirit.us/mcp`)
  - Antigravity: `mcp_config.json` (Streamable HTTP)
  - Claude: `.mcp.json` (HTTP)
  - Authenticates via **OAuth 2.1 + PKCE** (`https://tenet.enspirit.us` as authorization server) — no manual API keys required for supported clients.
- **Skills** (`skills/`)
  - `tenet-capture-and-query` — Capture draft signals, query grounded answers (`ask`), search signals/documents, inspect personas & blueprints, and triage `what_needs_me`.
  - `tenet-prototype-loop` — Pull briefs & rulebooks before building, stage or register prototype versions, record decisions/assumptions/questions, and resolve feedback.
  - `tenet-design-review` — Audit live URLs (`review_url`) and UI copy (`review_copy`) against adopted standards and voice/tone guidelines.
- **Persistent Rules** (`rules/AGENTS.md`) — Enforces Tenet's workspace resolution, human-in-the-loop boundaries, refusal handling, and evidence honesty.
- **Custom Subagent** (`agents/tenet-specialist.md`) — Read-only research & governance specialist.
- **Lifecycle Hooks** (`hooks.json` for Antigravity, `hooks/hooks.json` for Claude).
- **Brand Mark** (`assets/logo.png`) — 512×512 square Tenet mark.

## Authentication

Tenet's MCP server supports **OAuth 2.1 with PKCE (`S256`)** out of the box:

1. Install the plugin and connect to the `tenet` MCP server.
2. Sign in to [tenet.enspirit.us](https://tenet.enspirit.us), tick the workspaces the agent should reach, and click **Allow**.

> **Operator note for Antigravity Marketplace:** Tenet's OAuth server currently allowlists `claude.ai` / `claude.com` `/api/mcp/auth_callback` and loopback redirect URIs. Before submitting to the Antigravity Marketplace, verify whether Antigravity uses a loopback redirect URI or an HTTPS callback URL, and add any required callback URI to `OAUTH_EXTRA_REDIRECT_URIS` in Tenet's server config.

Personal Access Tokens (`tnt_...` from **Account → API tokens**) also remain supported via `Authorization: Bearer <token>`.

## Local Validation

### Antigravity CLI
```bash
agy plugin validate --strict .
agy plugin install .
agy plugin list
```

### Claude CLI
```bash
claude plugin validate .
claude plugin validate .claude-plugin/plugin.json
```

## Publishing Checklist

1. Create a public repo (e.g. `https://github.com/enspirit-labs/tenet-plugin`) and push this directory.
2. **Google Antigravity Marketplace (`antigravity-plugins-partners`):**
   - Run `agy plugin validate --strict .` and confirm zero errors.
   - Confirm OAuth callback compatibility for Antigravity clients.
   - Submit via the partner intake form in the [Antigravity Build Plugins docs](https://antigravity.google/docs/build-plugins).
3. **Claude Plugins Directory:**
   - Connect your GitHub account on `claude.ai` and submit at [claude.ai/directory/manage](https://claude.ai/directory/manage) (listing `https://mcp.tenet.enspirit.us/mcp` as the remote MCP connector).
   - For immediate self-hosted installs before directory approval, users can run:
     ```bash
     /plugin marketplace add enspirit-labs/tenet-plugin
     ```
