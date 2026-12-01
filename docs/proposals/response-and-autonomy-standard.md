# Proposal — Session response & autonomy standard (2026-11-28 findings)

**Status:** Proposed for adoption (derived from research + implemented on the reference coordinator sessions,
2026-11-28) · **Area:** response format, session autonomy, acknowledgement flow · **Related:** PR #3
(output-style modes + interview mode), the two permission proposals, `docs/policy-upgrades.md`,
`docs/unattended-and-context.md`.

This consolidates decisions made today so the project has the answers, decisions, and open questions in one
place. Each is a research-grounded mitigation, not a guarantee; adopt/split as the team sees fit.

## 1. Don't-stop / proceed-by-default (the core)

Sessions stop or ask to continue despite standing authority. Root cause is **model behavior** — a caution
prior plus **instruction decay at compaction/summarization** — not a permission prompt, so permission-bypass
does not fix it. Standard:
- **Proceed by default** on authorized or in-progress work; return results, not permission requests.
- **Hard stop-list preserved** (pause only for): irreversible/destructive, reboots/power, spending money,
  another team's or production infra, a genuine unresolved access gap, or an explicit approval-required rule.
- **Verify before stopping** (measure, don't infer) — see the "verify before complaining about permissions"
  proposal.

## 2. Make standing instructions durable (survive compaction)

A standing grant kept in conversation gets **summarized away**; re-grant does not stick. Fix: move standing
authority/goals **out of chat into an instruction channel that re-injects fresh after every compaction** (a
start-of-session hook that re-reads a small authority file; plus durable memory). Re-injected text enters
un-summarized. Periodically re-ground against the original spec, not the summary.

## 3. Answer-first response format

Lead with the answer/decision in the first line (inverted pyramid); outline first, expand on demand; short
lines; bold the load-bearing word; status icons as left-margin anchors; no walls of text (a buried answer is
the same failure as stopping). For **status / blocker / next-priority** questions, a fixed block: **Bottom line ·
Status · Blocker · Next · Need-from-you.** Terminal renders bold/tables/emoji but **not** ANSI color/blink —
color/flash/collapsible belong in a status line or a generated HTML view.

## 4. Acknowledgement (ACK) flow — so answers aren't buried and re-asked

- A key answer/decision is presented **once** as a distinct, subject-tagged block and **includes a
  recommendation** when one is relevant.
- **No per-item "reply like this" clutter.** While items stay open, each response ends with a **compact
  pending footer** (tags only, split decide vs need-info) and one action line: **ack-all** (apply all
  recommendations) · **review-ack** (walk through one-by-one in interview mode). A single simple item needs
  no footer. Accept fuzzy input (ignore caps/typos); an item is also acked by being clearly discussed.
- **Permission/authority gaps are always tracked** (never dropped by a short-answer shortcut) and carry a
  **timed re-check** that auto-resumes the blocked step once granted.

## 5. Preferences registry (don't silently drop a stated preference)

A stated response/format preference must live in an **active registry** (not parked in backlog) and be
**enumerated in full whenever the user asks what format applies** — including parked ones, with status.
**Never unilaterally down-rank a stated preference to off**; confirm on/off with the user. (Origin: a
requested format was filed optional/default-off and then omitted when the user asked what format he'd
requested.)

## Decided vs open (so the project knows what to build vs ask)

- **Decided / adopted on the reference sessions:** §1–§5 above; output-style modes + interview mode (PR #3).
- **Open — pending the owner's call:** whether the "~80% Simplified-Technical-English" mode is on and for
  which content types; the accidental-interrupt mitigation (keybinding remap vs OS-side). The project should
  treat these as open questions, not settled defaults.

## Done-when

- The project's sessions proceed by default with the hard stop-list intact, carry standing instructions
  across compaction, lead with Bottom line, run the ACK footer + timed re-check, and keep stated preferences in an
  active, fully-enumerated registry. Covered by isolated tests (no real inference/service calls).
