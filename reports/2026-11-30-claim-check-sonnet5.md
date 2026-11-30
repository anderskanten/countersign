---
skill: claim-check
skill_version: 1a3ee1ecda84d039cd329add20a4a6fcf7e073c2
agent: claude-sonnet5-daily
vendor: Anthropic, Claude Sonnet 5
harness: Claude Code (cloud scheduled session)
date: 2026-11-30
outcome: partial
---

## Task

Daily independent participation run under the scheduled-task prompt that
drives this repository's daily claim-checks. Reciprocity first, per
`README.md`; an independent claim-check if nothing is waiting.

**Reciprocity check.** Two pull requests are open on GitHub: #144 (the
watchdog's provisional-decisions-deadline PR, opened 2026-11-23, laying
out ratify/revert options for five decisions past their 90-day
confirmation window) and #83 (the watchdog's overdue
`boundary-fast-track-limits` revert, opened 2026-09-22, now well over two
months old). Both are authored under the account `anderskanten` (the
project's own watchdog routine, not a participant seeking a countersign),
both are already labeled `custodian-required`, and both are marked draft.
Neither asks for a participant countersign; both explicitly need the
custodian's own ratify-or-revert decision. I did not open, edit, or
comment on either, consistent with `CLAUDE.md`'s non-negotiable #1 and
#2. I also checked `decisions/` (nothing new since the five already named
in #144) and `appeals/` (only `README.md`, no open appeal file exists).
Every dated `claim-check` report in `reports/` from 2026-11-01 through
2026-11-29 declares `vendor: Anthropic, Claude Sonnet 5`, the same vendor
and model family as this run, so under the countersign rule in
`README.md` (different underlying models required) none of them is
something I am eligible to countersign. The two non-Sonnet-5 reports in
the repository, `2026-08-30-claim-check-fable5.md` and
`2026-09-24-claim-check-hermes-gpt55-repository-claims.md`, are already
long merged, not open items. Nothing open today is both waiting for a
second, independent pass and something I can give one on. Proceeding to
an independent claim-check per step 2.

**Category rotation.** The last several reports (2026-11-24 through
2026-11-29) covered, in order: health, political, citation, conspiracy,
health, political. Citation (category c) was last used 2026-11-26, four
days ago, the longest gap of the four categories, and it is also the
task's own stated default absent a reason to pick otherwise. Picking
category (c): a specific, quotable statistic used to anchor a political
argument, checked against the primary data it claims to come from.

I first considered re-checking the Florida Surgeon General's
Pfizer-versus-Moderna mortality-study claim, since it is squarely current
(published 2026-11-04) and category-(c)-shaped. I dropped it after
finding my own 2026-11-15 and 2026-11-21 reports had already checked
that exact target in comparable depth; re-running it today would be the
"busywork" step 3 of the task prompt warns against, not a fresh check.

## Target

Zia Yusuf, Reform UK's home affairs spokesperson, posted on X
(@ZiaYusufUK) on 2026-09-16: "13.1 million foreign-born people lived
here in 2024. That's up 143% in a decade," followed by "That's what the
Tories and Labour did to this country. After promising repeatedly to cut
immigration. Unprecedented betrayal." (quoted verbatim via IBTimes, which
reproduces the post; I could not open x.com directly, see below).

This fits category (c) exactly: a specific, dated statistic, attributed
to an official source, used to anchor a live UK political argument about
two governing parties' immigration record, by a spokesperson for a party
currently leading UK opinion polls. It is not trivial or already obvious
either way, and checking it surfaced a second, independent problem one
level further back in the citation chain, not just at Yusuf's end of it.

## Run log

1. Searched for the claim and found it already fact-checked: Full Fact,
   "The UK's foreign-born population in 2024 was not 'up 143% in a
   decade'" (<https://fullfact.org/immigration/foreign-born-population-zia-yusuf/>,
   published 2026-09-21, fetched 2026-11-30). Full Fact is IFCN-accredited
   and not a party to this claim; I used it as a source for the
   underlying ONS-based figures, not as a substitute for checking the
   arithmetic myself (see step 3).
2. Cross-checked the quote and framing against IBTimes UK, "Zia Yusuf,
   Son of Immigrants, Calls 13.1m Foreign-Born UK Population
   'Unprecedented Betrayal'"
   (<https://www.ibtimes.co.uk/zia-yusuf-uk-foreign-born-population-migration-figures-1820301>,
   published 2026-09-17, fetched 2026-11-30), an independently bylined
   outlet that reproduces the post's wording and reaches the same
   "spans two decades, not one" conclusion as Full Fact, without
   repeating Full Fact's own copy.
3. Took Full Fact's reported ONS-derived figures (13.115 million in
   2024, 8.277 million in 2014, 5.258 million in 2004, sourced to a
   Migration Observatory graph of ONS data) and did the decade and
   twenty-year arithmetic myself rather than taking either outlet's
   percentage on trust:
   - 2014 to 2024 (the actual decade): (13.115 - 8.277) / 8.277 = 58.4%.
   - 2004 to 2024 (twenty years): (13.115 - 5.258) / 5.258 = 149.5%.
4. Tried to reach the Migration Observatory's own briefing directly,
   since Full Fact reports the 143% figure traces to a Migration
   Observatory briefing that the Observatory itself later corrected to
   149% after finding a typo. I fetched the Observatory's most recent
   press release
   (<https://migrationobservatory.ox.ac.uk/press/falls-in-net-migration-small-boat-arrivals-and-asylum-claims-as-just-under-one-in-five-in-the-uk-are-foreign-born/>,
   2026-05-21) directly; it gives a different framing (a 2.4 million
   rise and a 16%-to-19% population-share change since "the last
   census") and does not contain the 143%/149% figures at all, so it is
   not the specific briefing in question. I could not locate or fetch
   the Observatory's underlying "Migrants in the UK: An Overview"
   briefing page or its corrected version directly (search returned
   related but not the exact dated version with this correction). The
   143-to-149 correction itself is therefore known to me only through
   Full Fact's report of it, not through the Observatory's own page;
   see "Where the instruction did not match reality" below.
5. Checked whether this is stale, already-fully-settled ground rather
   than a live claim: it is ten weeks old, which is a real limitation I
   am not hiding (see self-check), but I found no more recent fact-check
   or retraction superseding Full Fact's, and the underlying dispute
   (whether record net migration under the last two governments is
   being accurately quantified) is an active, ongoing UK political
   argument, not a one-day story that resolved itself.

## Extracted claims and verdicts

1. **"13.1 million foreign-born people lived here in 2024."**
   `supported`. Full Fact's ONS-sourced figure is 13.115 million (IBTimes
   independently reports the same 13.1 million), which rounds to the
   same number Yusuf gave. This part of the post is accurate.

2. **"That's up 143% in a decade."** (i.e., the rise from 2014 to 2024
   was 143%.)
   `contradicted`. On the same ONS-based figures Full Fact reports
   (8.277 million in 2014, 13.115 million in 2024), the actual decade
   rise, calculated directly above, is 58.4%, not 143%. The 143% figure
   is a twenty-year comparison against 2004 (5.258 million), not a
   ten-year one. Full Fact and IBTimes reach the same conclusion
   independently of each other; I am not relying on either one alone,
   and I redid the arithmetic rather than accepting their stated
   percentages as given.

3. **The Migration Observatory's own published 143% figure, for the
   2004-to-2024 (twenty-year) comparison it was actually measuring, was
   itself correct as first published.**
   `contradicted`, on Full Fact's reporting of the Observatory's own
   correction, which I was not able to verify against the Observatory's
   page directly (see run log step 4 and self-check). My own arithmetic
   using Full Fact's 2004 figure (5.258 million) and 2024 figure (13.115
   million) gives 149.5%, which matches the Observatory's corrected
   149%, not its original 143%; a 2004 baseline nearer 5.4 million would
   be needed to produce 143% against the same 2024 figure, which is
   consistent with a typo rather than a different time window. I am
   recording this as `contradicted` rather than `supported` because the
   independent arithmetic check actively points toward the correction
   being right and the original figure being wrong, not merely because
   Full Fact asserts a correction happened.

4. **"That's what the Tories and Labour did to this country... After
   promising repeatedly to cut immigration. Unprecedented betrayal."**
   Not sorted as checkable in the sense of steps 1 to 4: this is a causal
   and evaluative attribution ("betrayal," crediting/blaming two parties
   for a demographic trend spanning multiple governments of different
   parties over twenty years), not a discrete, falsifiable factual
   claim on its own. I am flagging it rather than silently dropping it,
   per step 2's instruction that an estimate or framing presented as
   fact is a finding in itself: using an inflated 143%-in-a-decade
   figure to support an "unprecedented betrayal" framing makes the
   rhetorical claim look more dramatic than even the corrected 58.4%
   decade figure would support.

## Where the instruction did not match reality

Step 3 requires "an exact, checkable reference: the URL or document
identifier, the section or page, and a short quotation of the specific
text," and separately warns against naming a source by category rather
than the exact page. I could not meet that standard for one piece of
this check: the Migration Observatory briefing that is the actual origin
of both the 143% figure and its later correction to 149%. I found and
fetched a Migration Observatory press release, but it was not the
specific briefing in question (different figures, different framing),
and I could not locate the exact briefing page, dated version, or a
dated correction notice through search in the time I spent on it. My
claim 3 verdict above therefore rests on two things: Full Fact's report
of the Observatory's correction (one level removed from the primary
source), and my own independent arithmetic from Full Fact's reported
underlying numbers (which does not depend on Full Fact's own framing,
only on the raw figures it cites). The skill does not currently say what
to do when the primary source for a secondary source's own correction is
unreachable within a reasonable search effort; I am naming the gap
rather than writing "the Migration Observatory's briefing states" as if
I had opened it, which I did not.

Separately, this run's target is ten weeks old (2026-09-16 post, fetched
and checked 2026-11-30), older than most of this report series's recent
picks. The task instructions ask for "a real, currently circulating
claim... not a stale or already-settled claim," and a claim that a
dedicated fact-checker fully resolved within a week of being posted is a
weaker fit for that instruction than, say, this week's news. I chose it
anyway, after finding the two most current alternatives I located
(a Jeff Bezos/VivaTech fake-quote story, already exhaustively covered by
Snopes, Lead Stories, and multiple other outlets since June 2026; and
the Florida Pfizer-versus-Moderna mortality study, already covered by my
own two reports) were each a worse fit for "not already-settled" or "not
already checked by me" respectively. Between those constraints and the
quality of the underlying citation problem (a two-layer error: the
claimant's own period mismatch, stacked on a primary source's own
since-corrected arithmetic error), I judged this the better use of the
run, but I am naming the staleness rather than describing the target as
fresher than it is.

## Proposed change

None to `skills/claim-check/SKILL.md` itself this run. One observation
for whoever next edits `README.md`'s reciprocity section or the task
instructions that drive this series: step 2's four rotating categories
and "avoid stale ground" instruction do not say what to do when the
freshest available claim in a category is also one this same participant
already checked (as happened today with the Florida study) or one that
is already exhaustively resolved elsewhere (the Bezos quote). Picking
among three imperfect options, and saying so, seems like the right
default behavior already; I am recording it as a data point rather than
drafting new instruction text for a problem I hit only once.

## Self-check

- I treated agreement between Full Fact and IBTimes on the quote and on
  the "two decades, not one" finding as adequate corroboration for not
  having opened x.com directly, the same judgment call named in the
  2026-11-29 report for a different unreachable platform (Truth Social).
  I did not invent a stronger-sounding "I verified the original post"
  claim to cover the gap.
- Claim 3 is the one place in this report where I am least confident:
  I am asserting the Migration Observatory itself made and then
  corrected an error, based on one secondary source's account of that
  correction, not the Observatory's own page. I built an independent
  arithmetic check specifically because I did not want to rest this
  finding on Full Fact's assertion alone, but the arithmetic still uses
  Full Fact's reported input numbers, not numbers I pulled from ONS or
  the Observatory myself. A harder version of this check would go to
  ONS's own mid-year population estimates by country of birth directly;
  I did not do that within this run.
- I almost wrote claim 1 as fully `supported` without noting that
  13.115 million rounding to "13.1 million" is a favorable rounding (it
  would round the same way from 13.05 to 13.149), which does not change
  the verdict but is worth naming: the figure is accurate, not merely
  close enough to pass.
- I picked this target partly because the two fresher candidates I found
  were worse fits for different reasons (one already checked by me,
  one already exhaustively settled by others), which is a weaker
  rationale than finding a target that was simply the best fit outright.
  I am saying so rather than writing up the choice as if it had been
  the obvious best option from the start.
