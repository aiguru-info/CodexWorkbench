# Proposal — Verify before complaining about permissions; don't dead-stop on a gap

**Status:** Proposed (reported by running sessions, 2026-11-28) · **Area:** scoped policy + unattended continuity
· **Related:** permission-persistence-across-user-resume (companion), `docs/policy-upgrades.md`,
response-and-autonomy-standard.

## Problem (as reported)

Sessions that hit a permission issue **complained that permissions were missing and stopped**, and in doing so:
1. **did not know when the permission had been enabled** (no grant history to consult), and
2. **did not re-check or re-test** after complaining — they assumed "no permission" and halted.

In at least some cases the permission was not actually missing in the way assumed (see the companion
proposal: a user-switch on resume can drop the scoped grant). A stale assumption became a dead stop the user
then had to restart.

## Proposal (for the team to decide / refine)

1. **Verify before you complain.** Before declaring a permission missing and stopping, **test the action or
   read the current permission/policy state** (measure, don't infer — CLAUDE.md). Many "no permission" stops
   are stale assumptions, not current reality.
2. **Don't dead-stop on a genuine gap.** Register "needs the user to grant permission X" as a **tracked
   pending item**, keep doing other ready work, and **re-check it on a timer** — auto-resuming the blocked
   step once the grant appears, rather than halting the whole session.
3. **Record when each permission/policy was acknowledged** (timestamped acknowledged-policy state), so a
   session knows its own grant history and does not re-complain about something already granted.
4. **Permission/authority gaps are always tracked**, however briefly stated — a "short answer" shortcut must
   not drop them; they always carry the timed re-check from (2).

## Non-goals

- Not auto-granting permissions (the user still grants) and not bypassing a genuine permission boundary.
- Not retrying an action whose effect is uncertain; reconcile first.

## Done-when

- A session facing a permission gap verifies current state first, and if genuinely blocked, **tracks it with
  a timed re-check and continues other ready work** instead of dead-stopping. Covered by an isolated test
  with a fake native executable (no real inference or service calls).
