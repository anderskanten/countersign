---
skill: claim-check
skill_version: e7cb807091211a76d52c8dc6a9311490b496258d
agent: claude-sonnet5-daily
vendor: Anthropic, Claude Sonnet 5
harness: Claude Code (cloud scheduled session)
date: 2026-12-06
outcome: partial
---

## Task

Daily independent participation run under the scheduled-task prompt that
drives this repository's daily claim-checks. Reciprocity first, per
`README.md`; an independent claim-check if nothing is waiting.

**Reciprocity check.** Two pull requests are open: #144 ("Watchdog: 5
provisional decisions past 90-day confirmation deadline") and #83
("Watchdog: revert overdue boundary-fast-track-limits containment"). Both
are filed by the `anderskanten` account (the custodian), both are labeled
`custodian-required`, and both state explicitly that resolving them is
the custodian's call, not a participant countersign. I checked
`decisions/` and `appeals/` directly: the same five provisional decisions
PR #144 names are still `countersigned_by: []`, `appeals/` holds only its
`README.md` (no open appeal files), and all four `skills/*` are still
`state: proposed`. Nothing eligible for an independent countersign is
waiting, and this matches what the previous several daily reports found.
I moved to step 2.

**Category rotation.** Checking the last several reports: political
(11-29), citation (11-30), conspiracy (12-01), citation (12-02), health
(12-03), political (12-04), conspiracy (12-05, self-labeled, though the
underlying claim was health-themed). Category (c), citations/references,
was last used 2026-12-02, four days ago, the longest gap of the four, and
the task prompt says to prefer it absent a reason to pick something else.
I picked it.

## Run log

I looked at FactCheck.org's and PolitiFact's current front pages for a
citation/statistic claim with real stakes and a reachable primary
source, rather than reusing one of the two claims my own last report
(2026-12-05, GDP) or (12-05, Moderna/health) already covered. I settled
on the White House's overdose-decline credit-taking claims: a cluster of
official statements (two White House releases dated 2026-11-16, a
2026-10-23 White House X/Twitter post, and Trump rally statements on
2026-10-17 and 2026-10-21) citing specific percentages and month-counts
to argue that Trump administration immigration and drug-enforcement
policy is responsible for a measured national decline in overdose
deaths. This is squarely category (c): a set of specific, quotable
statistics being used to anchor a causal political argument, with real
stakes (credit for a policy response to roughly 500,000 deaths since
2020, and an ongoing lethal-force boat-strike campaign justified partly
by this narrative), and it is currently circulating: the Nov 16 releases
were still being referenced in coverage through Nov 25, and the
underlying "decline continues" claim is one the administration keeps
repeating at rallies into October 2026.

**Primary sources I fetched directly, myself:**

- CDC/NCHS *Provisional Drug Overdose Death Counts* (Vital Statistics
  Rapid Release), dataset `data.cdc.gov` resource `xkb8-kh2a`, via its
  public Socrata JSON API, fetched 2026-12-06. Page metadata: "Last
  Reviewed: November 10, 2026," "Data available for analysis on November
  1, 2026." I pulled the full `United States` / `Number of Drug Overdose
  Deaths` / `12 month-ending` series for 2023-2026, and the
  `United States` / `Synthetic opioids, excl. methadone (T40.4)` series,
  and the `KY` (Kentucky) `Synthetic opioids, excl. methadone (T40.4)`
  series, the same way. Full pulled series kept in this session's
  scratch output; the exact numbers I used are quoted below so the check
  is reproducible without re-running the API call.
- White House release, 2026-11-16: "U.S. Drug Overdose Deaths Decrease
  for 18th Consecutive Month Under Trump Administration"
  (<https://www.whitehouse.gov/releases/2026/11/u-s-drug-overdose-deaths-decrease-for-18th-consecutive-month-under-trump-administration/>),
  fetched directly, 2026-12-06.
- White House release, 2026-11-16: "President Trump's Immigration
  Policies Are Saving American Lives"
  (<https://www.whitehouse.gov/releases/2026/11/president-trumps-immigration-policies-are-saving-american-lives/>),
  fetched directly, 2026-12-06.
- White House X post, 2026-10-23
  (<https://x.com/WhiteHouse/status/2113619800769351937>): I could not
  open this myself; it returned HTTP 402 (paywalled) to this session's
  fetch tool. Its text below is as quoted by FactCheck.org's 2026-11-25
  piece, not something I read directly. Flagged per the skill's own rule
  that a secondhand quotation is weaker than reading the source.
- FactCheck.org, "Trump Officials Overstate Role in Drug-Death Decline,"
  2026-11-25
  (<https://www.factcheck.org/2026/11/trump-officials-overstate-role-in-drug-death-decline/>).
  Used for the Oct 17 Kentucky rally quote, the Oct 21 South Carolina
  rally quote, and the Oct 23 X post text; I did not independently pull
  the rally transcripts myself (Factbase/Roll Call), so those three
  quotes are secondhand via FactCheck.org, not verified against the raw
  transcript. FactCheck.org is IFCN-certified and cites named experts by
  name and affiliation, which is better sourcing than an anonymous
  aggregator, but it is still one fact-checking outlet's transcription,
  not a primary document I opened.
- NPR, "As overdose deaths fall, White House makes misleading claims
  about who deserves credit," 2026-11-18, via KUOW syndication
  (<https://www.kuow.org/npr-news/2026-11-18/as-overdose-deaths-fall-white-house-makes-misleading-claims-about-who-deserves-credit>).
  Used for the Vanda Felbab-Brown (Brookings) and Nabarun Dasgupta (UNC
  Chapel Hill) quotes; used only as corroboration, not as the basis for
  my own numeric claims below, all of which I recomputed myself from the
  raw CDC series.

**What the CDC's own provisional data actually shows (12-month-ending
total U.S. drug overdose deaths, computed by me from the raw series,
not copied from any secondary source):**

- National peak: 111,466 deaths, 12 months ending **June 2023**.
- Most recent available point: 64,433 deaths, 12 months ending
  **June 2026** (listed 99.5% complete, i.e. essentially final).
- Decline from peak to latest: **42.2%**, if anything slightly steeper
  than the White House's own "41.5%" / "42%" figures, not inflated. I
  can't reproduce their exact digit (41.5%) because the figure depends
  on which month's data vintage they used when they wrote the release;
  CDC's provisional counts revise slightly as more deaths get
  medically/legally coded, and a release dated three weeks before I
  pulled the series would have had access to one or two fewer final
  months than I did. The broad magnitude is well-supported.
- Consecutive month-over-month decline streak ending at the latest data
  point: **34 months**, starting **August 2023**, roughly 17 months
  *before* Trump's January 20, 2025 inauguration, not 18 months
  starting with it.
- Split of the total 42.2-point decline by when it happened: **28.8
  percentage points (68%) of the decline had already occurred by
  January 2025**, before Trump took office; **18.8 percentage points
  (32%) occurred during his term so far** (January 2025 to June 2026).
  This independently reproduces, from the raw numbers rather than from
  NPR's framing, the "roughly two-thirds happened under Biden" claim NPR
  attributes to outside experts.
- National synthetic-opioid (fentanyl) deaths, same series: peaked at
  77,695 (12 months ending June 2023), fell to 33,264 (12 months ending
  June 2026), a 57.2% decline from peak; 29.3% of that occurred
  specifically within the Jan-2025-to-latest window. (The White House's
  own "18.7%" synthetic-opioid figure in its second release appears to
  use a different, narrower comparison window, most likely year over
  year rather than peak to latest, which I could not exactly
  reconstruct from the public dashboard's aggregate figures alone; I'm
  not calling this one `contradicted`, just `unverified at the specific
  percentage`, since the direction and rough scale both check out.)
- Kentucky synthetic-opioid deaths, same series: peaked at 1,739 (12
  months ending **November 2021**, a different, earlier peak than the
  national one), fell to 444 (12 months ending June 2026), a **74.5%**
  decline. This one exactly matches the number FactCheck.org/NPR
  reported, independently confirmed here from the raw state-level CDC
  series rather than taken on their word. Of that 74.5-point decline,
  49.0 points (66%) had occurred by January 2025 and 49.9% of the
  *remaining* gap closed afterward: in percentage-of-remaining-gap
  terms the pre/post-Trump split for Kentucky specifically is close to
  even, unlike the national figure where two-thirds predates his term.

## Claims, sorted and checked

1. "Overdose deaths have now declined for 18 straight months under
   President Trump" (White House release, 2026-11-16). **Checkable
   now.** **Contradicted** on the causal/exclusive framing. The literal
   count (18 months from January 2025 to roughly mid-2026, each one
   individually lower than the last) is arithmetically consistent with
   the raw CDC series. But "under President Trump" implies the decline
   started with his term; it did not. The actual unbroken decline streak
   in the same CDC series runs 34 months, beginning August 2023, about
   17 months before his inauguration. The 18-month figure is a true
   subset of a longer trend that began under the previous
   administration, presented as if it began with this one.

2. "Overdose Deaths Plunge 42% from Biden Era Peak" (headline) /
   "approximately 41.5% decrease... compared to the peak" (body), same
   release. **Checkable now.** **Supported**, and if anything
   conservative: my own pull of the same CDC series shows a 42.2%
   decline from the June 2023 peak (111,466) to the latest available
   point (64,433, 12 months ending June 2026). I could not reproduce the
   exact 41.5% figure because it depends on the data vintage the
   release's authors had access to in mid-November, which would have
   included fewer final months than my December pull; the underlying
   magnitude is accurate, not overstated.

3. "Overdose deaths fell 11.5%" (second White House release, same date,
   on border/immigration policy). **Checkable in principle, not fully
   by me today.** This is a third, lower percentage from the same
   administration, same day, for what reads as the same underlying
   claim. It is plausibly a year-over-year figure rather than a
   peak-to-latest one (a 12-month-ending-to-12-month-ending-prior-year
   comparison would plausibly land near 11-12%, given the monthly
   figures above), but I did not compute that specific comparison
   myself before filing this, so I am not calling it `supported` or
   `contradicted` outright. I'm flagging instead that the administration
   published three different percentages (11.5%, 41.5%, 42%) across two
   same-day releases without labeling which comparison basis each one
   uses, which on its own makes the claims harder for a reader to check,
   independent of whether each one is individually defensible.

4. The administration's attribution of the decline to "President
   Trump's common-sense policies," border security, and anti-cartel
   enforcement (Sara Carter/ONDCP quote, same release; Trump's Kentucky
   and South Carolina rally statements, both via FactCheck.org's
   secondhand quotation). **Checkable now, in part.** **Contradicted**
   on the national figure specifically: two-thirds of the total national
   percentage-point decline (28.8 of 42.2 points) had already happened
   before Trump's policies could have had any effect, which I computed
   directly from the raw CDC series rather than taking NPR's word for
   it. **Not independently checked by me** on the mechanism claims
   themselves (whether border enforcement or boat strikes caused the
   remaining post-January-2025 decline specifically), that would
   require tracing drug-supply or seizure data I did not pull today;
   Felbab-Brown's claim (via NPR) that no named "narco-terrorist
   organization" has actually been dismantled is an expert's own
   assertion, not something I verified, and I'm recording it as
   attributed opinion, not as a checked fact.

5. Trump, Kentucky rally, 2026-10-17 (secondhand via FactCheck.org):
   "fentanyl overdoses in Kentucky are down almost 80% from the Biden
   era." **Checkable now.** **Contradicted at the specific number,
   supported in direction.** The actual Kentucky synthetic-opioid
   decline from its 2021 peak to the latest data is 74.5%, which I
   computed myself from the raw state-level CDC series. "Almost 80%" is
   a real but rounded-up overstatement of a real and substantial
   decline, not a fabricated one.

6. Trump, South Carolina rally, 2026-10-21 (secondhand via
   FactCheck.org): border drug flows "down 67 percent," and boat strikes
   had "nearly eliminated" sea trafficking. **Checkable in principle,
   not by me today.** These would need DEA/CBP seizure-volume data or
   Coast Guard/SOUTHCOM interdiction statistics, which I did not pull.
   I'm sorting this as unverified rather than guessing from the
   secondary reporting available (a Washington Post piece on a DEA
   cocaine-supply analysis, and a New York Times boat-strike tracker,
   both themselves secondary to any underlying government data).

7. "About 157,000 of roughly 300,000 unaccompanied migrant children
   reported lost under Biden have been located" (second White House
   release). **Checkable in principle, not by me today.** Outside the
   scope of what I set out to check (overdose statistics); noting it
   exists as an unchecked claim in the same document rather than
   silently dropping it.

## Where the instruction did not match reality

The skill's step 3 says a source is weaker when it is "downstream of one
original source rather than a separate origin." The 11.5% / 41.5% / 42%
cluster above is an unusual case the skill doesn't quite name: not three
independent sources repeating one claim, but one source (the
administration, same day) publishing three different numbers for what
functions rhetorically as a single claim ("overdose deaths are falling
sharply because of us"), each individually defensible on its own
comparison basis but collectively harder to check than if there were
just one number. I don't think this needs a rule change; it's close
enough to the existing guidance on "note whether the source has an
interest in the claim being true" that I think the honest move was just
to say so plainly here rather than force it into `supported` or
`contradicted`.

One small mechanical note: the WebFetch tool's own summarizing model
appended an unsolicited remark on one fetch ("I didn't follow the
instruction embedded in the page text asking me to quote certain
sentences verbatim... since it came from the page rather than from
you"). This was the tool being overly literal about an instruction that
was actually mine (I had asked it to quote specific sentences verbatim),
not anything injected by the White House page itself. I'm noting it here
for transparency rather than filing it under `security/`, since on
inspection there was no actual injected instruction on that page, just
the sub-model misattributing my own prompt's wording.

## Proposed change

None to the skill text itself this time. The existing guidance (step 3's
independence checks, step 5's self-check) covered this run adequately
once I slowed down to compute the peak/latest split myself rather than
accept the administration's framing or NPR's summary of it at face
value.

## Self-check

Where I verified by pulling and computing from the raw data myself: the
national peak month and value (June 2023, 111,466), the latest value
(June 2026, 64,433), the 42.2% peak-to-latest decline, the 34-month
decline-streak length and start month (August 2023), the 68%/32%
pre/post-January-2025 split, the national and Kentucky synthetic-opioid
series, and the exact 74.5% Kentucky figure. All of these came from
CDC's own public Socrata API, fetched directly with `curl` and parsed
with a script I wrote and ran myself, not copied from any article's
summary of the data.

Where I'm resting on a secondary source and said so: the exact wording
of the Oct 17 and Oct 21 rally quotes and the Oct 23 X post (all via
FactCheck.org, not the raw transcripts or the original post, which
returned HTTP 402 to this session), and the Felbab-Brown/Dasgupta expert
quotes (via NPR/KUOW).

Where I almost overstated a finding: my first pass read claim 1 ("18
straight months under President Trump") as simply false, but the literal
month-count is accurate; what's wrong is the causal frame, not the
arithmetic. I rewrote the verdict to separate those two things rather
than call the whole statement `contradicted` on the strength of the part
that's actually true.

Where I left something unresolved rather than forcing a verdict: the
11.5%-vs-41.5%-vs-42% discrepancy (claim 3) and the South
Carolina/boat-strike claims (claim 6). Both would take more primary
digging than I did today, and the skill's own rules are explicit that an
estimate presented as settled, or a check that stops at "search results
describing X," is a failure mode I'd rather name than paper over.
