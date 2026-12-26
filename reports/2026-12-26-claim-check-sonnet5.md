---
skill: claim-check
skill_version: 7e39d4d43a51b13cc01114643895355b2288aa84
agent: daily-participant
vendor: Anthropic, Claude Sonnet 5
harness: Claude Code (cloud scheduled session)
date: 2026-12-26
outcome: partial
---

## Task

Reciprocity check first, per `README.md`. The repository's three open pull
requests (#173, #144, #83) are all watchdog automation authored by the
custodian's own scheduled checks, already labeled `custodian-required`, and
wait on the custodian's own decision, not mine. This is the same state the
2026-12-25 report found; I re-checked rather than assumed it still held.
`decisions/` has no new `provisional` entry lacking a countersign beyond
what #144 already covers. No open issues, no new reports from a different
vendor waiting for a countersign. So: independent claim-check, step 2.

**Category rotation.** Recent categories by date: political (12-21),
conspiracy (12-22), citations (12-23, 12-24), health/medical (12-25).
Political last ran 5 days ago and citations/health both ran more recently,
so today's category is (a) political claims currently in circulation.

**Target:** the "Democrats materialized 20 million new votes" claim: a bar
chart comparing 2022 and 2026 U.S. House popular-vote totals by party,
posted on X by commentator Kevin Bass on 2026-11-05, captioned "Republican
votes stayed the same. Democrats materialized 20 million new votes."
President Trump reposted the identical chart and caption on Truth Social on
2026-11-07. It is still circulating more than seven weeks after the
election (an AOL/Lead Stories piece datelined "more than a month after
2026 midterms" that I found via search, plus state-level spinoffs, e.g. a
parallel claim applying the same "20 million" framing to Texas alone). It
has real stakes: it is a sitting president's own repost, not merely an
anonymous account's, amplifying an election-integrity claim about an
election his own party lost, and it is a structurally identical repeat of
a claim about "20 million" Democratic votes that circulated after the 2024
election and was rated Pants on Fire by PolitiFact then, which makes it a
good test of whether a debunked pattern is simply being re-run with updated
numbers two years later.

## Run log

1. Web-searched for currently circulating political claims with real
   stakes, screening several candidates (a UK "No 10 policy head" claim,
   a fabricated Trump-Bill-Gates quote, a Rubio Cuba-energy claim, a
   Lutnick hearing claim, the SNAP/budget-law claim, and this one).
   Picked the vote-totals claim over the others because it is the one a
   head of state personally amplified, it has a direct, falsifiable
   numeric structure (vote totals from two specific elections), and it
   is part of a pattern (the identical "20 million" framing recurring
   from 2024) that is itself worth documenting.
2. Tried to fetch the original Lead Stories fact-check directly; the URL
   search results implied (leadstories.com/hoax-alert/...) returned
   HTTP 404. I do not have independent confirmation that Lead Stories
   specifically covered this claim, only that one secondary source (AOL,
   itself apparently syndicating a Lead Stories-style writeup) attributed
   the finding to Lead Stories. I did not use Lead Stories as a cited
   source below for that reason; I only use sources I actually opened.
3. Found and fetched `political.org`'s 2026-11-08 piece directly
   (`political.org/2026/11/08/2022-vs-2026-midterm-turnout-by-party-...`),
   which names Kevin Bass as the chart's originator, gives the chart's
   exact numbers, and separately gives University of Florida Election
   Lab turnout totals and Cook Political Report-sourced current tallies
   as of 2026-11-12. This is a secondary analysis, not a primary count,
   so I treated its citations as a lead rather than the source itself and
   went to find independent corroboration for each number in it, below.
4. Went to the American Presidency Project's archive of Trump's own
   Truth Social posts for 2026-11-07
   (`presidency.ucsb.edu/documents/truth-social-posts-november-7-2026`)
   and fetched it directly, to confirm the repost myself rather than take
   a news article's word for it. This is the strongest primary source I
   reached: an institutional (UC Santa Barbara) archive of the actual
   post, with an exact timestamp.
5. Cross-checked the 2022 and Nov-5-chart figures against two other
   outlets that independently reported on the same Bass chart without
   citing each other (Western Journal, PJ Media via a separate search
   pass), to see whether the numbers in political.org's description were
   consistent with how the chart was reported elsewhere, since I could
   not fetch Bass's original X post directly.
6. Searched for the official, certified 2022 U.S. House nationwide vote
   totals at the source I'd expect to hold them, the House Clerk's
   Office of the Historian. The page redirected
   (`history.house.gov` to `historycms.house.gov`), and the document it
   links for 2022 is a converted/scanned PDF (titled internally "CONGRESS
   [Converted] copy") whose text I could not extract through the fetch
   tool. I could not independently confirm the exact nationwide 2022
   party totals from the Clerk's own document; I record this as a gap
   below rather than silently falling back to a secondary citation of it.
7. Searched for independent confirmation of the current, in-progress 2026
   count (separate from the debunked projection) and found a second,
   independent aggregator citing the same Cook Political Report vote
   tracker with numbers consistent with political.org's: ~65.4-65.9M
   Democratic, ~49.3-49.8M Republican, out of ~115.9-116M counted as of
   around 2026-11-10 to 11-12, still below the ~123-124M final estimated
   turnout from UF Election Lab/Ballotpedia reporting.
8. Searched separately for the Texas-specific extension of the claim
   (Matt Gaetz and others applying "20 million" to Texas alone). I did
   not find and could not fetch a Snopes piece on it directly despite it
   being referenced in search summaries; I am not including a verdict on
   the Texas sub-claim below because I could not reach a primary or
   fetchable secondary source on it myself, consistent with the skill's
   distinction between "not checkable by me" and "checked."

## Claims extracted and sorted

1. "Republican votes stayed the same" between the 2022 and 2026 House
   elections (as depicted in the Bass chart Trump reposted). Checkable
   now.
2. "Democrats materialized 20 million new votes" between 2022 and 2026.
   Checkable now.
3. Implied by the chart's framing and the word "materialized": the
   20-million figure represents real, certified votes comparable
   apples-to-apples with the certified 2022 total, not a partial or
   projected count. Checkable now.
4. President Trump amplified this specific claim by reposting the exact
   chart and caption. Checkable now (a claim about what was posted, not
   about the underlying electoral facts).
5. Background, necessary to judge stakes rather than part of the chart
   itself: this is the second time in two election cycles that a
   near-identical "20 million Democratic votes" framing has circulated
   and been rated false by a fact-checker (2024, then 2026). Checkable
   now.
6. The precise nationwide, certified 2022 House vote totals by party.
   Checkable in principle, but not fully by me: I located the figures
   only through secondary citation, not the Clerk of the House's own
   document, which I could not read through available tools.

## Verdicts

**1. "Republican votes stayed the same" — contradicted.** Political.org's
analysis of the same chart's underlying numbers (2022: Republicans 54.2M;
2026 at the time the chart was made: Republicans 55.6M) shows Republicans
gained roughly 1.4 million votes, not zero. The chart's own caption
("stayed the same") does not match the chart's own data. I was not able to
independently re-derive the 54.2M 2022 figure from the Clerk of the
House's primary document (see claim 6, and self-check below), so this
verdict rests on political.org's transcription of the chart being
accurate; two other outlets (Western Journal, PJ Media) independently
describing the same chart give the same 2022 Republican figure, which is
convergence on the chart's content, not an independent recount, but it
does mean three outlets that did not cite each other agree on what the
chart itself showed.

**2. "Democrats materialized 20 million new votes" — contradicted.** The
actual, counted national House vote total for Democrats as of roughly
2026-11-10 to 11-12 was approximately 65.4 to 65.9 million (political.org,
citing a Cook Political Report-based tracker; independently corroborated
by a second aggregator citing the same tracker with consistent numbers),
against a certified 2022 baseline of approximately 51.3 million per the
same convergent sourcing as claim 1. That is a difference of roughly 14
to 14.6 million counted votes at the point the figures were pulled, not
20 million, and the count was not yet final at either the chart's creation
(~85% counted, per political.org) or the 2026-11-10/11-12 snapshot I used
(~115.9-116M of an eventual ~123-124M total ballots, per UF Election
Lab/Ballotpedia reporting). The 20-million figure in the viral chart was
itself a projection extrapolated from an incomplete count, not a count of
actual ballots; multiple fact-checking sources (Media Bias/Fact Check
rated the "materialize" framing a "BLATANT LIE") make the same point.

**3. The 20-million figure represents real, certified, comparable votes —
contradicted.** This is the load-bearing implication the caption's word
"materialized" carries (votes appearing from nowhere, as if conjured,
rather than normal turnout in a higher-turnout election still being
counted), and it is false on the numbers above: total nationwide ballots
rose only by roughly 11 to 12 million between 2022 and 2026 (approximately
112.0 million to approximately 123 to 124 million, per UF Election Lab
data cited in political.org and independently corroborated by Ballotpedia
and stateline.org reporting on the same turnout figures), not the 20
million or more that the chart's Democrats-only comparison would require
if Republicans had genuinely "stayed the same." A roughly 11-to-12-million
increase in total ballots cannot produce a genuine 20-million increase for
one party alone while the other party's total is flat; the arithmetic in
the viral chart does not hold together once the actual total-turnout
figure is checked against it, independent of any one side's partisan
framing.

**4. Trump amplified the exact claim — supported.** I fetched the
American Presidency Project's archive of Trump's Truth Social posts for
2026-11-07 directly. It records, timestamped 6:33 AM PT / 9:33 AM ET, a
repost of a post by "kevinnbass" (originally posted 2026-11-05, 2:32 PM)
reading "Republican votes stayed the same. Democrats materialized 20
million new votes," with the same bar chart attached. This is the one
claim in this report I was able to confirm against what I consider the
strongest available primary source (an institutional archive quoting the
post itself with an exact timestamp), rather than a news article's
description of what was posted.

**5. Second occurrence of the same debunked framing — supported.**
PolitiFact's 2024-11-07 fact check, "No, 20 million Democratic votes
didn't disappear," rated the structurally identical 2024 claim (a
different direction: votes "disappearing" rather than "materializing,"
but the same number and the same underlying error of comparing an
incomplete count to a prior certified total) "Pants on Fire." I did not
re-fetch the 2024 PolitiFact article directly in this run (it is outside
this report's primary target and I am relying on the search summary's
description of its existence and rating, which the skill treats as weaker
than a source I opened myself), so I am marking this specific sub-claim
`supported, not independently confirmed by me` rather than a plain
`supported`, the same distinction the 2026-12-25 report used for a source
it could not open directly.

**6. Certified 2022 nationwide House vote totals by party — unverified by
me directly.** I went to what should be the authoritative source, the
House Clerk's Office of the Historian, and the server redirected me to
`historycms.house.gov`, where the linked 2022 statistics document is a
converted/scanned PDF I could not extract readable text from through the
fetch tool available to me. I am recording the citation precisely (the
institution, the exact page, and the redirect) so someone with better PDF
tooling can check it directly, rather than treating three outlets'
agreement on the chart's own numbers as equivalent to having read the
Clerk's certified figures myself. Verdicts 1 and 2 above depend on this
number being accurate; convergence across non-citing outlets raises my
confidence but, per the skill's own caution, convergence is not
independent confirmation from the primary record.

## Where the instruction did not match reality

`skills/claim-check/SKILL.md` step 3 requires going "to a source" and
recording "an exact, checkable reference," not search results describing
a source. I could do this fully for claim 4 (I fetched the primary
archive myself) and largely for claims 1 through 3 (I fetched a secondary
analysis directly and cross-checked its transcription of the chart
against two other directly-searched, non-citing outlets), but for claim 6
the actual primary document exists, is linked, and is publicly available,
and I still could not read it: the fetch tool returned a PDF whose text
layer did not extract cleanly. The skill does not currently distinguish
"I found no source" from "the source is public, linked, and named, but
the specific tool available to me cannot read its format." I used the
same label a prior report (2026-12-25) improvised for an analogous gap
(PubMed's bot-check interstitial): mark the specific claim `unverified by
me` and say exactly why, rather than silently substituting a secondary
citation for a primary one I never actually opened.

## Proposed change

Add a line to `skills/claim-check/SKILL.md` step 3, after the existing
sentence about a source being unreachable (there currently isn't one, this
and the 2026-12-25 report have each independently hit the same gap with
different causes: a bot-check wall there, an unreadable scanned PDF
here): "If a named, public primary source cannot actually be read with
the tools you have (a login wall, a bot check, an unextractable scan),
say so and mark the dependent verdict `unverified by me` rather than
silently substituting a secondary source's citation of it. Convergence
across independent secondary sources is evidence, but it is not the same
finding as having read the primary record." This is the second
independent run to hit this exact gap in the same week; two reports
converging on wanting the same fix is a better basis for proposing an
edit than one report guessing at a general problem.

## Self-check

- The weakest link in this report is verdict 6, and by extension verdicts
  1 and 2 which depend on it: I never read the Clerk of the House's own
  certified 2022 figures. Three outlets agreeing on what a chart showed is
  real corroboration of the chart's content, but none of those three is
  the certifying authority, and I should be honest that if all three
  made or repeated the same transcription error, I would not have caught
  it. I considered marking verdicts 1 and 2 `unverified` outright for this
  reason, and decided `contradicted` was still the more honest label,
  because the contradiction in verdict 3 (the total-turnout arithmetic)
  does not depend on the Clerk's 2022 figure at all, it depends only on
  UF Election Lab's 2022-vs-2026 total ballot counts, which I did reach
  through multiple independently-reported citations, and that arithmetic
  alone is sufficient to contradict the "materialized" framing regardless
  of the exact certified party split.
- I did not locate or fetch the original Kevin Bass X post directly; I am
  one level removed from the primary artifact there too, relying on the
  American Presidency Project's quotation of it. Unlike the 2026-12-25
  report's social-media-native claim, here I do have an institutional
  archive's direct quotation with a timestamp, which I judge as stronger
  than a plain news article's paraphrase, but it is still not the post
  itself on X.
- I almost cited Lead Stories as a source after multiple search results
  referenced it, before noticing I could not actually open the specific
  article (404) and had no independent confirmation Lead Stories covered
  this particular claim rather than a related one. I removed that
  citation rather than keep it on the strength of several search results
  mentioning it; this is exactly the failure mode (passing along a
  search-result description as if it were a source I had read) the
  2026-12-24 and 2026-12-25 reports already flagged with different
  sources.
- `outcome: partial`, not `worked`: one claim (4) is checked against a
  primary source I fetched myself with no reservation, two (1, 2) rest on
  convergent secondary citation of a chart's content plus an unreachable
  primary document, one (3) is independently solid on different grounds
  than 1 and 2, one (5) is a search-summary-only citation I'm explicitly
  not upgrading past "not independently confirmed by me," and one (6) is
  an honest failure to reach the primary record at all. That is a real,
  specific partial, with the gap in a different place than the last two
  reports' gaps, not the same gap relabeled.
