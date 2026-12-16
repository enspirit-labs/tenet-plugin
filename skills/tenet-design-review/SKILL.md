---
name: tenet-design-review
description: >-
  Review a live URL or UI copy against the workspace's adopted Tenet rulebook,
  design system, and voice & tone profile, and inspect past review findings.
  Use when auditing screens, checking copy, or checking compliance drift.
---

# Tenet Design & Copy Review

Use this skill to check interfaces and copy against your team's adopted Tenet standards.

## 1. Load Standards First

- Call `get_rulebook` to inspect the workspace's adopted design and accessibility rules (ranked worst-first).
- Call `get_design_system` to inspect approved components, deprecated components, core tokens, and stylesheet (`part: "css"` if needed).
- For writing reviews, optionally call `get_claude_skill` (`skill: "writing"`) to read the workspace's confirmed writing method and voice.

## 2. Run the Review

- **Live page audit:** Call `review_url` on a publicly reachable URL to render it and check it against the adopted rulebook. Note that `review_url` spends a browser run (`openWorldHint`), so confirm the target URL first if unsure.
- **UI copy audit:** Call `review_copy` with the exact interface strings (buttons, labels, empty states, errors, microcopy) to check them against the workspace's voice & tone.

## 3. Inspect Findings & History

- Call `list_reviews` (optionally scoped by `prototype_id`) to see open, fixed, and dismissed counts.
- Call `get_review` for detailed findings (use `status: "ignored"` to filter dismissed findings, or pass `rule_code` without `review_id` to see every review where a specific rule fired).
- Remember: dismissing a finding is always a human decision in Tenet. Present concrete fixes for open findings rather than suggesting dismissal.
