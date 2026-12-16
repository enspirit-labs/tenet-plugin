---
name: tenet-prototype-loop
description: >-
  Run Tenet's end-to-end prototype loop: pull the design brief, rulebook, and
  design system before building, stage or register a prototype version, record
  decisions/assumptions/questions, read feedback and walkthroughs, and close
  resolved items. Use when building or iterating on a prototype with Tenet.
---

# Tenet Prototype Loop

Follow this loop whenever building, updating, or iterating on a prototype backed by Tenet.

## 1. Read Context Before Building

1. Call `start_prototype` (or `design_brief` + `get_rulebook` + `get_design_system` + `list_personas`) to gather decisions, target personas, adopted rules, components, and tokens.
2. If the workspace maintains a prototyping skill, call `get_claude_skill` (`skill: "prototyping"`) to inspect its "How we prototype" conventions.

## 2. Stage or Register the Prototype

Choose the delivery path that matches your environment:

- **Hosted upload with shell access:** Call `get_upload_code(prototype_id)` to get a one-time 30-minute upload code and `curl` command to stage a `.zip` (up to 25 MB) or single `.html` file (up to 5 MB). Tell the user it is **staged** on the prototype page and nothing is live until they press **Publish**.
- **Hosted upload without shell access:** Call `get_upload_link(prototype_id)` and give the user the one-time `{app}/drop/<code>` link.
- **Public URL registration:** Publish to a publicly reachable host (Vercel, Netlify, GitHub Pages, S3) — include `tenet-prototype-widget.js` if possible — and call `register_prototype_version(url, name?, notes?, base_path?)`.
  - Never pass `localhost`, private IPs, or Claude artifact/share links (Tenet refuses them).
  - For a new version, publish to a **new path or filename** (`v2.html`, new folder) — changing query values like `?v=2` does not create a new version.

## 3. Record Notes & Collect Feedback

- Record decisions (`D-n`), assumptions (`A-n`), and open questions (`Q-n`) with `add_prototype_note` (agent decisions land as **Proposed** for an Approver to decide).
- Use `get_prototype_brief` for the consolidated open feedback queue, `list_prototype_feedback` for individual items, and `list_prototype_walkthroughs` / `get_prototype_walkthrough` for synthetic persona walkthroughs.
- Use `capture_prototype_feedback` (with `kind: "observation"` when not requesting a fix) to file agent-authored comments.

## 4. Iterate & Close the Loop

1. Apply fixes from the brief and stage/register the next version.
2. Mark each addressed feedback item with `resolve_prototype_feedback(prototype_id, feedback_id, "fixed", note)`.
3. If you staged an upload by mistake with your own upload code, remove it with `discard_staged_upload`.
