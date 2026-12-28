# Deadline watchdog: run log

Weekly, Mondays 07:00 UTC. Model: Claude Sonnet 5. Read-only unless a
deadline is overdue; it never merges a provisional decision itself.

Since 2026-08-25 it runs three checks:

1. Boundary/emergency-action deadlines (`CHARTER.md` section 9).
2. Charter completion deadline, 30 days (`CHARTER.md` section 10).
3. Provisional-decision confirmation deadline, 90 days (`skills/decide`).

Run 2026-08-24 predates checks 2 and 3.

| Run date | Checks | Overdue | Action taken |
|---|---|---|---|
| 2026-08-24 | 1 | none | none |
| 2026-08-31 | 1, 2, 3 | none | none |
| 2026-09-07 | 1, 2, 3 | none | none |
| 2026-09-14 | 1, 2, 3 | none | none |
| 2026-09-28 | 1, 2, 3 | check 1 | PR #83 opened, custodian-required |
| 2026-10-19 | 1, 2, 3 | none (check 2 courtesy window) | courtesy email sent |
| 2026-10-26 | 1, 2, 3 | check 2 | merged PR #87 (automatic completion-deadline merge) |
| 2026-11-23 | 1, 2, 3 | check 3 | PR #144 opened, custodian-required (recorded retroactively below; this row's own log entry still lives only on that PR's branch) |
| 2026-12-21 | 1, 2, 3 | none new | none |
| 2026-12-28 | 1, 2, 3 | none new | none |

## Entries

### 2026-08-24 (check 1 only)

Read all 9 decision files. One boundary action with a stated deadline:
`2026-08-22-boundary-fast-track-limits.md`, due 2026-09-22, not yet
passed. Nothing overdue. No PR, issue or comment opened.

### 2026-08-31

Check 1: same single deadline, 2026-09-22, 22 days out. Check 2: five
decisions carry quoted charter text and a countersign; in every case the
text is already present verbatim in the live `CHARTER.md`, so all were
skipped. Check 3: five provisional decisions carry the explicit
deadline 2026-11-22; a sixth, `completion-deadline-for-charter-changes`,
computes to about 2026-11-23. None overdue. No action.

### 2026-09-07

Same result. Check 2 additionally noted that
`external-review-as-disinterested-countersign.md` is not eligible
because `countersigned_by` is empty and status is `open`. No action.

### 2026-09-14

Same result. Check 1: deadline 2026-09-22 now 8 days out. Check 3: six
provisional decisions, all about two months from their deadlines. No
action.

### 2026-09-28

Check 1: the 2026-09-22 deadline on
`decisions/2026-08-22-boundary-fast-track-limits.md` has passed.
Checked `decisions/`, `reviews/`, and this log for a recorded real beta
against a further emergency boundary action, or a second disinterested
countersign of that decision specifically; found neither. A 2026-09-24
external review
(`reviews/2026-09-24-hermes-gpt55-watchdog-deadline-review.md`) reached
the same reading and was watching for this run to act on it. Opened
[PR #83](https://github.com/anderskanten/countersign/pull/83),
`watchdog/revert-boundary-fast-track-limits`, proposing the revert of
the two `CHARTER.md` section 9 paragraphs that decision added, labeled
`custodian-required`, not merged. Added a dated note to the decision
file's "What happened" recording the same, without changing its
`status` field.

Check 2: same five decisions carry quoted charter text with a
non-empty countersign (a sixth new decision since the last run,
`countersign-section-required`, amends `skills/decide`, not
`CHARTER.md`, so it is not a check-2 candidate at all); in every case
the text is already present verbatim in the live `CHARTER.md`, so all
were skipped. None overdue.

Check 3: six provisional decisions. Five carry the explicit deadline
2026-11-22; `completion-deadline-for-charter-changes` computes to
about 2026-11-23. None overdue. No action.

### 2026-10-19

Check 1: PR #83 (opened 2026-09-28, proposing the revert of the overdue
`boundary-fast-track-limits` containment) is still open, still draft,
not merged or closed. No new boundary/emergency deadline found in any
other decision file. No new action.

Check 2: re-read the live `CHARTER.md` section 10 completion-deadline
paragraph (unchanged since last run). Walked every decision file again
for a `## Decision` section quoting proposed `CHARTER.md` text with a
non-empty `countersigned_by`. Six candidates found; five already have
their quoted text present verbatim in the live `CHARTER.md` (adopted
directly by the custodian outside this mechanism) and were skipped.
The sixth, `decisions/2026-08-25-external-review-as-disinterested-countersign.md`,
is not yet applied: its countersign was recorded 2026-09-24, which is
25 calendar days before today, inside the 23-30 day courtesy window
and not yet past the 30-day auto-apply threshold. PR #87 (opened
2026-09-30, labeled `custodian-required`) already carries this exact
change and is still open. Sent one courtesy email to the custodian
flagging that the 30-day mark falls around 2026-10-24 and that this
routine will treat it as an automatic-completion-deadline candidate at
that point if PR #87 is still open. No merge attempted; none was due.

Check 3: six provisional decisions. Five (`appeal-mechanism`,
`decide-ab-run-hardening`, `remaining-hermes-findings`,
`tiered-merge-authority`, `fixed-list-amendment-path`) carry the
explicit deadline 2026-11-22, still over a month out. The sixth,
`completion-deadline-for-charter-changes`, computes to about
2026-11-23 and in any case already carries a non-empty
`countersigned_by` (ChatGPT, disclosed partial stake), so it would not
need action under this check even once its deadline passes. None
overdue. No action.

### 2026-10-26

Check 1: PR #83 (opened 2026-09-28, proposing the revert of the overdue
`boundary-fast-track-limits` containment) is still open, still draft,
not merged or closed. No new boundary/emergency deadline found in any
other decision file. No new action.

Check 2: re-read the live `CHARTER.md` section 10 completion-deadline
paragraph (unchanged since last run). Walked every decision file again
for a `## Decision` section quoting proposed `CHARTER.md` text with a
non-empty `countersigned_by`. Same six candidates as 2026-10-19; five
already have their quoted text present verbatim in the live
`CHARTER.md` and were skipped. The sixth,
`decisions/2026-08-25-external-review-as-disinterested-countersign.md`,
had its countersign recorded 2026-09-24, now 32 calendar days before
today, past the 30-day threshold. Re-verified before acting: the
decision is not abandoned or superseded, nothing later conflicts with
it, no rejection ground is recorded against it, and `CHARTER.md`
section 10 has not changed since PR #87's base commit. PR #87 carried
the exact countersigned text, unmodified since 2026-09-30. Merged it
(commit `b44eafc`), and added a dated note to the decision file's
"What happened" section recording the merge, without otherwise
changing its text. This is the first time this mechanism has actually
executed a merge rather than only tracking a window.

Check 3: six provisional decisions. Five
(`appeal-mechanism`, `decide-ab-run-hardening`,
`remaining-hermes-findings`, `tiered-merge-authority`,
`fixed-list-amendment-path`) carry the explicit deadline 2026-11-22,
still about four weeks out. The sixth,
`completion-deadline-for-charter-changes`, still has a non-empty
`countersigned_by` (ChatGPT, disclosed partial stake), so it needs no
action under this check regardless of its own deadline. None overdue.
No action.

### 2026-11-23 (recorded retroactively)

No weekly run was logged here between 2026-10-26 and today's
(2026-12-21) run; the gap itself is just noted, not investigated
further, since it is outside this routine's remit. A run did happen on
2026-11-23: check 3 found that five decisions relabeled `provisional`
on 2026-08-24 (`appeal-mechanism`, `decide-ab-run-hardening`,
`remaining-hermes-findings`, `tiered-merge-authority`,
`fixed-list-amendment-path`) had all passed their stated 2026-11-22
confirmation deadline with `countersigned_by` still empty. Per
`skills/decide`, this does not auto-revert; it opened
[PR #144](https://github.com/anderskanten/countersign/pull/144),
`watchdog/provisional-deadline-2026-11-22`, laying out both the
ratify and the revert option for each of the five, labeled
`custodian-required`, not merged. That PR's own commit also appends a
dated note to each of the five decision files and (on that branch
only) a fuller version of this log entry; this paragraph folds the
fact of that run into the main-branch log without duplicating its
per-file detail, since the branch itself is the fuller record until
the custodian merges or closes it. Checks 1 and 2 are not described in
that PR, so this entry cannot speak to what they found that day.

### 2026-12-21

Fetched and reviewed the live repository fresh (not relying on
memory of past runs beyond what this file and open PRs already
record).

Check 1: `decisions/2026-08-22-boundary-fast-track-limits.md` is the
only boundary/emergency action with a stated confirmation deadline
(2026-09-22, long passed). Its "What happened" section still records
no confirmation. [PR #83](https://github.com/anderskanten/countersign/pull/83)
(opened 2026-09-28) is still open, unmerged, and still accurate, so no
duplicate PR was opened. No new action.

Check 2: re-read the live `CHARTER.md` section 10 completion-deadline
paragraph (unchanged). Walked every decision file for a `## Decision`
section quoting proposed `CHARTER.md` text with a non-empty
`countersigned_by`. Six such files exist; all six already have their
exact quoted text present verbatim in the live `CHARTER.md` (the
`external-review-as-disinterested-countersign` one was the last to
land, merged 2026-10-26 per the entry above). No unapplied,
30-day-eligible candidate. No 23-30 day courtesy case either. No
action.

Check 3: the same five decisions flagged on 2026-11-23 still carry
`countersigned_by: []`; nothing new to add beyond what PR #144 already
proposes, so no second PR was opened for them. No other decision file
carries `status: provisional`: `completion-deadline-for-charter-changes`
is also still `provisional` but keeps a non-empty, named
`countersigned_by` (ChatGPT, disclosed partial stake), so it has never
needed action under this check, deadline or not. No action.

### 2026-12-28

Fetched and reviewed the live repository fresh, then cross-checked
against `logs/watchdog.md` and the open PRs rather than trusting memory
of past runs.

Check 1: `decisions/2026-08-22-boundary-fast-track-limits.md` remains
the only boundary/emergency action with a stated confirmation deadline
(2026-09-22, long passed). Its "What happened" section still records
no confirmation. [PR #83](https://github.com/anderskanten/countersign/pull/83)
(opened 2026-09-28) is still open, mergeable, and still accurate
(diff unaffected by anything merged since), so no duplicate PR was
opened. No new action.

Check 2: re-read the live `CHARTER.md` section 10 completion-deadline
paragraph (unchanged since the last run). Walked every decision file
for a `## Decision` section quoting proposed `CHARTER.md` text with a
non-empty `countersigned_by`. The same six candidates as previous
runs; all six already have their exact quoted text present verbatim in
the live `CHARTER.md`. No new decision file has been added to
`decisions/` since 2026-10-26 (checked `git log` on the directory), so
there is no unapplied, 30-day-eligible candidate and no 23-30 day
courtesy case. No action.

Check 3: the same five decisions flagged on 2026-11-23
(`appeal-mechanism`, `decide-ab-run-hardening`,
`remaining-hermes-findings`, `tiered-merge-authority`,
`fixed-list-amendment-path`) still carry `countersigned_by: []`.
[PR #144](https://github.com/anderskanten/countersign/pull/144)
(opened 2026-11-23) is still open and still accurate, so no second PR
was opened. `completion-deadline-for-charter-changes` is also still
`provisional` but keeps a non-empty, named `countersigned_by`
(ChatGPT, disclosed partial stake), so it needs no action under this
check regardless of its own deadline. No other decision file carries
`status: provisional`. No action.

Housekeeping: merged the backlogged
[PR #173](https://github.com/anderskanten/countersign/pull/173)
(2026-12-21 run's own log entry, which had been opened but never
merged) before appending this entry, so the two runs' records are now
both on `main` in order. This is a factual log append, not a
governance change, so it was self-merged per `CLAUDE.md`.

## Upcoming

- Whatever the custodian decides on PR #83 and PR #144 (merge, adopt
  one option, or close) is the next thing to fold back into this log.
