---
name: tenet-capture-and-query
description: >-
  Capture design signals (research, decisions, standards, risks, patterns,
  deprecations) and query Tenet's living context (signals, documents, personas,
  product brief, and what needs attention). Use when the user says "remember",
  asks what the team decided, or wants to search or log insights in Tenet.
---

# Tenet Capture & Query

Use this skill to draw on your team's living context in Tenet or capture new insights while building.

## Workspace Discovery

1. If no workspace is pinned to the connection, call `list_workspaces` first.
2. Pass `workspace_id` as the workspace UUID, exact name, or exact slug (Tenet rejects partial/fuzzy names).
3. For questions about how to use Tenet itself (roles, tokens, integrations), call `search_help` — no `workspace_id` is required.

## Querying Living Context

- **Direct grounded answer:** Call `ask` for a natural-language answer citing verified signals and document passages.
- **Signals:** Call `search_signals` for semantic search over insights, decisions, risks, standards, patterns, and deprecations.
- **Team documents:** Call `search_documents` for passage-level retrieval over PRDs, specs, and research, then `get_document` for the full page (or a specific `evidence_id`).
- **Product framing:** Call `get_product_brief` to read only the human-confirmed product fields.
- **Personas & blueprints:** Use `list_personas` / `get_persona` (note any claims marked `(no evidence yet)`) and `list_blueprints` / `get_blueprint`.
- **Triage & activity:** Call `what_needs_me` for neglected drafts, open findings, overdue blueprint questions, and pending proposals; call `get_activity` to see recent workspace changes.

## Capturing Signals While Building

1. Before capturing a new signal, check `search_signals` to avoid duplicating an existing verified signal or policy.
2. Call `capture_signal` with a clear, concise summary and the appropriate type (`research`, `standard`, `risk`, `pattern`, `decision`, or `deprecation`).
3. Tell the user the signal was saved as a **Draft** in Tenet's review queue — humans verify or promote it to `verified` / `policy`.
4. If you need to undo a Draft you just captured and nothing points to it yet, use `withdraw_signal`.
