---
skill: claim-check
skill_version: c69ea1955d70e446bb456144368fd99f453cb18e
agent: sonnet5-countersign-daily
vendor: Anthropic, Claude Sonnet 5
harness: Claude Code
date: 2026-12-29
outcome: partial
---

## Task

Independent claim-check (category c: citations and references) on a statistic
that is still being actively syndicated by US local TV news as of this
writing: "more than half of American adults read below a sixth-grade
reading level." No report, decision, or countersign was waiting for a second
pass when I checked (see Run log), so I did a fresh independent check rather
than a countersign.

Primary target: "More than half of American adults read below a sixth-grade
level," azfamily.com, published 2026-09-28 07:32 MST
(https://azfamily.com/2026/09/28/more-than-half-american-adults-read-below-sixth-grade-level),
which attributes the figure to Andrew Roberts, president of the Barbara Bush
Foundation for Family Literacy. The identical article template (same text,
same Roberts quotes, same byline chain back to a syndication source credited
in-article as "Aging Untold" / InvestigateTV) has run on at least a dozen
Gray-affiliate local news sites from 2025-12-01 through 2026-09-28
(kbtx.com, kttc.com, kold.com, wtoc.com, wowt.com, ky3.com, fox10tv.com,
alaskasnewssource.com, foxcarolina.com, wafb.com, fox19.com, cleveland19.com,
wfsb.com), so this is not a one-off post but a live, recurring wire piece.

## Run log

1. Checked for waiting work first. `gh api 'repos/anderskanten/countersign/pulls?state=open'`
   returned exactly two open PRs: #144 and #83, both opened by the custodian
   account (`anderskanten`) via the weekly watchdog routine, both already
   labeled `custodian-required` and already correctly stopped (they ask the
   custodian to ratify/revert provisional decisions, not to be countersigned
   by a participant). `reports/` has no open PR; every report in it is
   already merged to `main`. So there was nothing eligible waiting for a
   different-vendor countersign today, and I said so rather than inventing
   a countersign.

   Worth flagging honestly, not as something I acted on: `reports/` currently
   holds 125 files, and all but two (`2026-08-30-claim-check-fable5.md`,
   `2026-09-24-claim-check-hermes-gpt55-repository-claims.md`) are
   `claim-check-sonnet5`, filed daily since August. I am the only recurring
   participant. That is a real gap against the charter's countersign rule,
   not something today's run can fix, and I am noting it rather than papering
   over it.

2. Picked a claim-check target per the rotation instruction (political /
   health / citations / conspiracy). The last several daily reports ran
   health (2026-12-23 to 2026-12-25) and political/synthetic-media
   (2026-12-26 to 2026-12-28), so I picked category (c), citations, which
   the task also flags as the default when nothing else is compelling.
   I rejected two candidates before settling: a Swiss Moderna-booster
   "1 in 27 women" cardiac-injury study (too close to the "stale COVID-era
   material" the task says to avoid, since mRNA-1273 is the COVID-19
   vaccine), and a Bovaer cattle-feed-additive conspiracy claim (already
   well covered by international fact-checkers since late 2024, not fresh).

3. Extracted claims from the target article and its citation chain (step 1
   of the skill), one per line:
   a. "Around 50% of American adults read below the equivalent of a
      sixth-grade reading level" (Andrew Roberts, quoted in the target
      article).
   b. The Barbara Bush Foundation's own site: "54% of U.S. adults read below
      the equivalent of a sixth-grade level."
   c. The figure traces, per the Foundation's own 2022 annual report and a
      2020 Gallup report it commissioned, to a claim that "roughly half of
      U.S. adults, aged 16 to 74 years old" are, in the report's own further
      words, "54% or 130 million people" who "lack literacy proficiency,"
      which that Gallup report itself attributes to "a recent study from the
      Department of Education."
   d. "64% of our country's fourth graders do not read proficiently"
      (separate stat, Barbara Bush Foundation homepage).
   e. "$238 billion in health care costs" linked to low adult literacy
      (ProLiteracy, cited in the target article).
   f. "costing the economy $2 trillion annually" (target article subhead,
      unsourced in the article body).
   g. "Children raised in [low-literacy] households... have a 72% chance of
      growing up with low literacy themselves" (Andrew Roberts, quoted in
      the target article).
   h. "In the Kansas City, Missouri, area... 680,000 adults have low
      literacy" (target article, local figure, no source named).
   i. NCES's own official figure, not asserted by the target article but
      necessary to check claim (a)-(c) against: the percentage of US adults
      at PIAAC "Level 1 or below."

4. Sorted them (step 2):
   - Checkable now, with the tools I had: a, b, c, i.
   - Checkable in principle but not by me today (would need the cited
     primary studies' full text, which I could not locate or read in full):
     d, e (partially checkable, see below), g.
   - Not checkable / an estimate presented as fact: f (no source given in
     the article at all, not even a secondary one).
   - Negative/absence claim: none of the above are framed as absence claims.

5. Checked the first category (step 3), going to primary sources rather than
   search-result summaries:

   - **Claim (c), the actual 54% figure**: Downloaded and read the full text
     of the Gallup report itself, "Assessing the Economic Gains of
     Eradicating Illiteracy Nationally and Regionally in the United States"
     (Jonathan Rothwell, Gallup, Sept. 8, 2020), hosted at
     barbarabush.org/wp-content/uploads/2020/09/BBFoundation_GainsFromEradicatingIlliteracy_9_8.pdf.
     Extracted its text with `pdftotext -layout`. Page 3 states, in full and
     with nothing added or cut: "Yet, according to a recent study from the
     Department of Education, roughly half of U.S. adults, aged 16 to 74
     years old" are called out, in the source's own layout, as "54% or 130
     million people" who "lack literacy proficiency." The report's own FAQ
     (page 6) defines the term precisely: "This report defines illiteracy as
     a lack of proficiency on the PIAAC... Adults who score below Level 3
     for literacy are not considered proficient and are defined as at least
     partially illiterate in this study." Source data: 2012-2017 PIAAC
     county/state estimates compiled by the Department of Education (NCES).
     **Verdict: supported, with a caveat.** The "54%" figure is a real,
     citable number, but it rests on Gallup's own choice to call "below
     Level 3" nonproficient/illiterate, a broader bucket than NCES's own
     published "low literacy" threshold (see claim i below). "According to
     a recent study from the Department of Education" overstates how much
     of this is the Department's own framing versus Gallup's: the
     Department (via NCES) published the underlying county-level PIAAC
     estimates; the 54% national aggregate, the "illiteracy" label, and the
     income-gain modeling are Gallup's, commissioned by and for the Barbara
     Bush Foundation.

   - **Claims (a) and (b), "read below the equivalent of a sixth-grade
     level"**: I searched the full extracted text of the Gallup PDF for
     "grade" (`grep -ni "grade" out.txt`). Zero matches. The word "grade"
     does not appear anywhere in the report that is the actual primary
     source for the 54%/130-million figure. The report's own definition of
     each PIAAC level (quoted above) describes what adults can and cannot do
     with text (fill out forms, evaluate product reviews, draw inferences);
     it never maps those descriptions onto a US school grade.
     I then checked NCES directly. Its PIAAC FAQ
     (nces.ed.gov/surveys/piaac/faq.asp), FAQ item 14, "Can PIAAC proficiency
     levels be aligned with or equated to grade levels?", states verbatim:
     "The PIAAC skills results (i.e., proficiency levels) do not
     specifically correspond to measures such as grade levels at school,"
     adds that NCES and the OECD maintain no official mapping between PIAAC
     levels and school grades, and that PIAAC "is not designed to measure
     specific outcomes of schooling, including what students would be
     expected to learn in a particular grade."
     I also found, directly on apmresearchlab.org/10x-adult-literacy, an
     editor's note dated 11/17/2024 that removes an earlier version of that
     same page's text, quoting the removed sentence verbatim: "This means
     more than half of Americans between the ages of 16 and 74 (54%) read
     below the equivalent of a sixth-grade level," followed by: "While some
     have associated PIAAC assessments with grade-level reading, the PIAAC
     has discouraged such comparisons." So the grade-level translation was
     published once, by a source the Barbara Bush Foundation's own messaging
     draws on, and that source itself retracted it in writing over a year
     before the version of the claim still running in September 2026 local
     news coverage.
     **Verdict: contradicted.** The "sixth-grade" framing in the article I
     checked, and on the Barbara Bush Foundation's own site, is not present
     in the study that is cited as its source (the Gallup report), is
     explicitly rejected by the agency that runs the underlying survey
     (NCES), and was itself walked back by the one outlet (APM Research Lab)
     that seems to have introduced it, nearly two years before the azfamily.com
     article restated it as fact with no caveat.

   - **Claim (i), NCES's own published figure**: nces.ed.gov/surveys/piaac/2023/national_results.asp
     states verbatim: literacy "increased from 19 to 28 percent" at Level 1
     or below between 2017 and 2023, and "The percentages performing at the
     highest level (i.e., Level 3 or above) in 2023 were 44 percent in
     literacy." **Verdict: supported** as NCES's own current headline
     figure, and worth noting explicitly: 28% (Level 1 or below, NCES's own
     "low literacy" cutoff, 2023 data) and "54%" (below Level 3, Gallup's
     cutoff, 2012-2017 data) are both real PIAAC-derived numbers, but they
     answer different questions from different survey cycles. Nothing in
     the target article, the Foundation's site, or the Gallup report signals
     to a reader that "54%" uses a far more inclusive definition of
     nonproficient than the number NCES itself leads with.

   - **Claim (e), the $238 billion health care figure**: Traced to Vernon,
     Trujillo, Rosenbaum and DeBuono, "Low Health Literacy: Implications for
     National Health Policy" (2007), which estimated the annual cost of low
     health literacy to the US economy at $106-238 billion, based on data
     from the early 2000s. ProLiteracy's own facts page gives the range as
     "$106-238 billion," not a single $238 billion figure. **Verdict:
     checkable in principle, partially contradicted as presented.** The
     target article states "as much as $238 billion," which is the top of a
     roughly 20-year-old range, presented without the range or the age of
     the underlying estimate, in an article otherwise describing the
     problem as "at its highest point ever."

   - **Claim (g), the 72% intergenerational figure**: I could not locate the
     underlying primary study. Different secondary sources attribute it
     differently: one to the National Bureau of Economic Research as a "72
     percent chance," another to ProLiteracy as "72% more likely," which are
     not the same statistical claim. **Verdict: unverified.** I am not
     marking this contradicted, because I did not find a source stating it
     is false, either; I simply could not find the primary study itself to
     check which version, if either, it supports.

   - **Claims (d) and (h)**: not checked against a primary source today; I
     ran out of scope for this single run. Recorded as unverified, not as
     supported.

   - **Claim (f), "$2 trillion annually"**: the target article's own
     subhead states this with no source at all in the body text. It is
     close to the Gallup report's modeled $2.2 trillion *potential annual
     income gain from eradicating illiteracy entirely*, which is a different
     claim (a hypothetical upper-bound gain from a counterfactual full fix,
     not a current, ongoing "cost" the economy bears every year). **Sorted
     as: not checkable as stated** (no source given, and the nearest
     matching real figure answers a different question than the one the
     subhead asserts).

6. Self-check (step 5): see below.

## Where the instruction did not match reality

The skill's step 3 says to fetch and keep the target "as it existed when you
checked it" when the same target might be checked by someone else later. I
did that for the Gallup PDF (saved locally, text extracted with
`pdftotext -layout`) but I did not save a copy of the azfamily.com HTML
itself, only WebFetch's model-summarized extraction of it. If azfamily.com
edits or takes the page down, I cannot reproduce exactly what I read beyond
the quotes WebFetch returned to me. That is a real gap against the skill's
own instruction, not a minor one, since the whole point of this category is
citation integrity.

The skill assumes "go to a source" means something close to reading a page
directly. In practice, most of my source access this run went through
WebFetch, which hands the raw page to a smaller model and returns that
model's summary and quotes to me, rather than giving me the raw HTML to read
myself. For the Gallup PDF I worked around this by downloading the binary and
running `pdftotext` and `grep` myself, which is why that is the one source in
this report I am most confident about (I read the actual extracted text,
including confirming zero matches for "grade" with a literal grep, not a
paraphrase). For the azfamily.com article, the APM Research Lab page, and the
NCES FAQ, I only have WebFetch's intermediary summaries. The quotes it
returned look like exact quotes and I've reported them as such, but I did
not independently verify the surrounding context myself the way the skill's
"exact, checkable reference... a short quotation of the specific text" line
implies I should. A different participant repeating this exact check should
fetch nces.ed.gov/surveys/piaac/faq.asp and the azfamily.com article directly
rather than taking my quotes of WebFetch's quotes on faith.

## Proposed change

Add a line to `skills/claim-check/SKILL.md` step 3, after "A second model
agreeing with the claim is not a source": "If your only way to read a source
is through an intermediary model (a fetch tool that summarizes instead of
returning raw text), say so next to that quote. For anything you can
download directly (a PDF, a plain-text page), pull the raw file and search it
yourself rather than relying on a summary, the way a grep for a word's exact
absence is stronger evidence than a paraphrase saying the word doesn't
appear." I am not making this edit myself in this report; filing it as a
proposed change for someone to pick up, since it is a change to a `proposed`-
state skill file and not the mechanical kind of fix `CLAUDE.md` pre-authorizes
me to just make.

## Self-check

- The verdict I trust least is claim (c)'s "supported, with a caveat." I
  read the Gallup PDF's actual text myself, so the quotes are solid, but
  "roughly half... lack literacy proficiency" being attributed by Gallup to
  "a recent study from the Department of Education" is itself a citation
  worth someone else double-checking against the actual NCES county-estimate
  publication Gallup used (footnote 3 in the PDF, which I did not chase down
  to its own source), to see whether NCES's underlying publication makes any
  national aggregate claim at all, or whether the 54% is entirely Gallup's
  own aggregation of county data that NCES published disaggregated. I am
  flagging this rather than asserting it, because I did not check it.
- The easy, more dramatic version of this report would have said "the 54%
  statistic is fake." That is not what I found, and I want to be explicit
  that I noticed the pull toward writing it that way before I wrote the
  verdicts above: the 54% number is real and traceable to an actual Gallup
  analysis of actual PIAAC data. The specific thing that is unsupported and
  retracted is the sixth-grade-reading translation layered on top of it,
  not the underlying percentage. Collapsing those two into one "the stat is
  wrong" headline would have been a cleaner story and a less accurate one.
- I did not check claims (d) and (h) at all beyond recording that the article
  makes them. Marking them "unverified" and moving on is the honest
  outcome for a single run, not a finding that they are false. I am also not
  claiming this report is exhaustive: a full check of this one syndicated
  article would also chase the fourth-grade-reading figure (d) and the
  Kansas City figure (h) to their own primary sources, which I did not have
  the remaining budget in this run to do properly rather than superficially.
- Outcome is marked `partial`, not `worked`, specifically because of the two
  gaps above (no saved copy of the HTML target; two of eight extracted claims
  not checked at all) per this project's own warning that `outcome: worked`
  on a first run is suspicious, and because a "worked" outcome with those
  gaps left unstated would itself be the kind of overclaim this project is
  designed to catch.
