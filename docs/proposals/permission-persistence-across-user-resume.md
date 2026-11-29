# Proposal — Scoped permissions do not survive resuming a session under a different user

**Status:** Proposed (reported by running sessions, 2026-11-28) · **Area:** cross-host/-directory resume + scoped policy
· **Related:** `docs/cross-host-resume.md`, `docs/policy-upgrades.md`, PR #2 (resume recovery).

## Problem (as reported)

A session had its permissions enabled and working, saved, and exited. On resume — picking the **same
project-session from the list, but started under a different native user account** (all session info
preserved through the resume prompt) — the previously-granted permissions **did not carry over**. The
resumed session then found itself without permissions and **stopped**.

## Why it happens

Native permissions, accounts and credentials are deliberately **per-user and separate** (AGENTS.md:
"Native chats, accounts, credentials and permissions remain separate"). The handoff preserves *session*
state, but the **acknowledged scoped-policy / permission state is keyed to the original user** and is not
re-applied when a different user resumes the same session. So a user switch silently lands in the new
user's (different, often empty) permission set.

## Proposal (for the team to decide / refine)

1. **Detect the user switch on resume.** Compare the resuming native user against the session's recorded
   owner; when they differ, surface it plainly ("resuming under a different user — native permissions are
   separate and may differ from when this session was saved").
2. **Carry the scoped policy/permission manifest in the handoff state** and **re-apply (or offer to
   re-apply) it under the resuming user** — this is the repo's existing "scoped policy upgrades" capability
   applied at resume. Keeps the *acknowledged* policy state surviving the switch, consistent with
   "installed / attached / queued / acknowledged policy states distinct" and "permissions must survive
   updates."
3. **Or, at minimum, keep the scoped allow-set in sync across the accounts a session may resume under**, so
   a switch never drops grants.

## Non-goals

- **Not** merging or sharing native credentials/accounts — those stay separate by policy. This concerns the
  **scoped Workbench policy/permission state**, not native secrets.
- Not auto-escalating permissions beyond what was already acknowledged for that session.

## Done-when

- Resuming a saved session under a different user either re-applies the acknowledged scoped policy or clearly
  prompts to, and no longer silently lands permission-less. Covered by an isolated resume test with a fake
  native executable (no real inference calls).
