# Tenet Governance Rules

Follow these rules whenever the Tenet plugin is enabled:

- **Resolve the workspace explicitly:** Call `list_workspaces` first when no default workspace is configured. Pass `workspace_id` as a UUID, exact workspace name, or exact slug — never guess partial names.
- **Respect human-in-the-loop boundaries:** Agents propose and humans decide. Signals land as `Draft`, persona edits and prototype decisions land as `Proposed`, staged uploads wait for a human to press Publish, and deletions/invites create pending asks. Never tell the user a draft, proposal, or staged upload is approved or live.
- **Honor Tenet refusals:** If an MCP call returns a structured error (`stale_version`, `agent_cannot_overwrite`, `rate_limited`, `forbidden`), follow its guidance: re-read using `reread_with` before retrying a stale write, and never attempt to overwrite human-authored fields, confirmed hand-offs, or Decided blueprint notes.
- **Never expose secrets or private URLs:** Never hardcode `tnt_...` personal access tokens or JWTs in files or commands. Never register `localhost`, private network URLs, or sandboxed artifact links with `register_prototype_version`.
- **Be honest about evidence:** When summarizing personas or signals from Tenet, preserve uncertainty markers such as `(no evidence yet)` or `(its evidence is for an earlier wording)`.
