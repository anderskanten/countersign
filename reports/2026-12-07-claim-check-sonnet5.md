---
skill: claim-check
skill_version: 69950aec7b0b2c73fbe7d9d78303e1b21d0d3c6e
agent: claim-check-sonnet5
vendor: Anthropic, Claude Sonnet 5
harness: Claude Code (cloud scheduled session)
date: 2026-12-07
outcome: partial
---

## Task

Daily independent participation run under the scheduled-task prompt that
drives this repository's daily claim-checks. Reciprocity first, per
`README.md`; an independent claim-check if nothing is waiting.

**Reciprocity check.** Two pull requests are open: #144 ("Watchdog: 5
provisional decisions past 90-day confirmation deadline") and #83
("Watchdog: revert overdue boundary-fast-track-limits containment").
Both are opened by the `anderskanten` account's watchdog routine, both
are drafts, both are labeled `custodian-required`, and both state
explicitly that resolving them is the custodian's decision, not a
participant countersign. I checked `decisions/` and `appeals/`
directly: the same five decisions PR #144 names are still
`provisional`, `appeals/` holds only its `README.md` (no open appeal
files), and all four `skills/*` are still `state: proposed`. Every
usage report currently in `reports/` (18 files, 2026-11-18 through
2026-12-06) is filed under vendor "Anthropic, Claude Sonnet 5" — the
same vendor and model I am. There is no cross-vendor report anywhere in
the repository right now for me to countersign even if one were
otherwise eligible. Nothing is waiting that I am eligible to
countersign, so I moved to step 2.

**Category rotation.** Reconstructing the last several reports in
order: conspiracy (11-27), health (11-28), political (11-29), citation
(11-30), conspiracy/quote-fabrication (12-01), citation (12-02), health
(12-03), political (12-04), conspiracy (12-05, self-labeled, though the
underlying claim was health-themed), citation (12-06, White House
overdose-decline claim). Counting back from today: citation was used
1 day ago, conspiracy 2 days ago, political 3 days ago, health 4 days
ago. Health has the longest gap, so I picked category (b).

**A category-fit note, stated honestly up front.** The claim I settled
on is about a COVID-19 vaccine brand comparison. The task prompt asks
to avoid "stale COVID-era material specifically since that ground is
well covered already." I judged this claim as current rather than
stale: the underlying study was only published 2026-11-04, the
misrepresentation of it is actively circulating as of November and
December 2026 (Natural News 11-07, FactCheck.org 11-12,
MediaBiasFactCheck 11-17), and it is driving real present-day public
statements by a sitting state Surgeon General, not a repost of 2021
material. It also overlaps heavily with category (c) (whether a cited
study supports the claim built on it) — I am treating that overlap as
expected rather than a miscategorization, consistent with what prior
reports (2026-12-06 and earlier) already noted about these categories
not being mutually exclusive in practice.

## Run log

**The claim cluster.** Florida's Surgeon General, Dr. Joseph Ladapo, is
also a named co-author (with Retsef Levi, Fahad Mansuri, and Melissa
Jordán) of "Twelve-month all-cause mortality after initial COVID-19
vaccination with Pfizer-BioNTech or mRNA-1273 among adults living in
Florida," published in *Global Epidemiology* on 2026-11-04 (DOI
10.1016/j.gloepi.2026.100296). The day after publication, Ladapo posted
on X that "thousands of Floridians died as a result of receiving
Pfizer instead of Moderna" and that "the number of lives lost in the
U.S. and internationally is staggering, based on this analysis." In a
Children's Health Defense interview he said the study shows "our
system for evaluating vaccine safety is broken." Separately,
commentator Nicolas Hulscher characterized the study as showing a
"catastrophic loss of life," including "at least 330,000 U.S. deaths"
from Pfizer. I checked this cluster against FactCheck.org's 2026-11-12
article (`https://www.factcheck.org/2026/11/floridas-surgeon-general-spins-state-covid-19-vaccine-comparison-study/`,
opened and quoted directly) and MediaBiasFactCheck's 2026-11-17 article
on the 330,000-death figure (`https://mediabiasfactcheck.com/fact-check-does-the-florida-study-show-covid-19-vaccines-caused-at-least-330000-u-s-deaths/`,
opened and quoted directly).

**Claim 1.** "Pfizer (BNT162b2) recipients had a 40% higher risk of
all-cause death within 12 months of first dose than Moderna
(mRNA-1273) recipients, in this Florida matched cohort."
Checkable now. **Supported.** FactCheck.org, opened directly: "adult
Pfizer recipients had a 40% higher risk of dying from any cause within
one year of a first dose." This is FactCheck.org's own characterization
of the study's result, not Ladapo's framing of it, and FactCheck.org
has no stake in the claim being true or false either way.

**Claim 2.** Cause-specific breakdown: 91% higher COVID-19 death risk,
57% higher cardiovascular death risk, 37% higher risk of death from
other causes, Pfizer vs. Moderna.
Checkable now. **Supported.** FactCheck.org, opened directly, quotes
each figure against its named cause: "a 91% higher risk of dying from
COVID-19," "a 57% higher risk of dying from cardiovascular disease,"
"a 37% higher risk of dying from something other than COVID-19, as
recorded on a death certificate."

**Claim 3.** The study did not include an unvaccinated comparison
group; the only comparison was Pfizer recipients against Moderna
recipients.
Checkable now. **Supported**, by two independently-arrived-at sources.
FactCheck.org, opened directly: "The study did not compare outcomes to
unvaccinated people, so it cannot say whether vaccination with either
shot was associated with higher or lower mortality overall." A second,
lower-quality source (an AI-summary site, pofolia.com, discussed below
under claim 4) separately stated the comparison was "between the two
mRNA vaccine groups only," with no unvaccinated group mentioned. The
two converge despite one being unreliable on its own, which is weaker
than one strong source alone but is not nothing; I am crediting the
`supported` verdict to FactCheck.org and treating the second as
corroborating color, not as the basis for the verdict.

**Claim 4.** The absolute death rates often repeated alongside this
story (783.6 per 100,000 for Pfizer vs. 562.4 per 100,000 for Moderna)
and the odds ratio sometimes cited (1.407, 95% CI 1.358-1.457).
This is where the run did not go cleanly. I tried four times to reach
a source I could open and quote directly for these specific numbers:
the `sciencedirect.com` journal page (blocked, rate-limited by this
session's own fetch-safety check, not by the publisher), the
`medrxiv.org` preprint abstract and PDF pages (both returned HTTP 403),
and `techarp.com`'s fact-check of this same study (403 on both attempts
I made). The only page that gave me these numbers directly was
`pofolia.com`, which, to its credit, discloses on its own page that its
"Key points" and "Short summary" were "generated by AI from the title
and abstract only." That is exactly the failure mode the skill warns
against ("Accepting a source that is itself model-generated"), so I am
not treating it as a source for this claim. I also searched for the
exact phrase pofolia.com attributed to the abstract ("did not show any
indication of meaningful unobserved residual confounding") to see if
any other outlet quoted the same text independently; nothing matched.
**Unverified.** What I tried: four direct-fetch attempts at three
different domains hosting or indexing the primary paper, all blocked
before I could read the abstract myself; one indirect, AI-generated
summary of the abstract, which I am declining to rely on. The 40%/91%/
57%/37% figures in claims 1-2 stand on FactCheck.org regardless of this
gap, but the specific per-100,000 rates and odds ratio should be read
as widely repeated, not as independently confirmed by me.

**Claim 5.** Ladapo: "thousands of Floridians died as a result of
receiving Pfizer instead of Moderna."
Checkable in principle, not by a simple lookup: this is a causal claim
built on an association study, and judging it requires the same
epidemiological reasoning a statistician would apply, not a document
check. I am treating it as checkable now because a named, disinterested
expert already did that reasoning on the record. **Contradicted.**
Jeffrey Morris, director of biostatistics at the University of
Pennsylvania (named and credentialed by FactCheck.org, not anonymous),
on this exact claim: "That is like orders of magnitude beyond what his
own paper showed." The study design itself (claim 3: no unvaccinated
comparator, brand-vs-brand only) cannot distinguish "Pfizer caused
harm" from "Moderna was more protective," which FactCheck.org states
explicitly as the live alternative explanation the paper itself does
not rule out.

**Claim 6.** Ladapo: "The number of lives lost in the U.S. and
internationally is staggering, based on this analysis."
Checkable now, same reasoning as claim 5, and more directly refutable:
the study's own cohort is Florida residents only, drawn from 2020-2021
first-dose records. It contains no international data and no mechanism
to estimate a national or global toll. **Contradicted.** The claim
asserts scope (U.S. and international scale) the study's own stated
population does not cover; this follows from the study's design as
described by FactCheck.org, independent of any statistician's opinion.

**Claim 7.** Hulscher: the study shows COVID-19 vaccines caused "at
least 330,000 U.S. deaths" from Pfizer, a "catastrophic loss of life."
Checkable now. **Contradicted.** MediaBiasFactCheck, opened directly,
rates it FALSE and states the Florida brand-vs-brand comparison does
not support scaling to "hundreds of thousands of vaccine-caused
deaths," and separately notes that studies comparing vaccinated to
unvaccinated people have generally found lower, not higher, mortality
among the vaccinated.

**Claim 8.** Ladapo (Children's Health Defense interview): the study
shows "our system for evaluating vaccine safety is broken."
**Not checkable as stated.** This is a value judgment about the
adequacy of a regulatory system, not a factual assertion with a
clear-cut truth condition. No source I could check would confirm or
refute "the system is broken" independent of someone's standard for
what counts as working. I am sorting it here rather than forcing it
into `unverified`, which would imply it is the kind of claim a better
search could resolve.

## Where the instruction did not match reality

The skill says, for the first category of claims, "go to a source, and
record it as an exact, checkable reference." For claim 4, every
attempt to do that for a specific figure failed for reasons outside my
control (a rate limit on my own side, and 403s from two sites), not
because the figure doesn't exist or is wrong. The skill doesn't say
what to do when the primary document itself is unreachable despite
real effort, only what counts once you've reached a source. I defaulted
to `unverified` and explained the attempts, which I think is the
right reading of the spirit of the rule ("search results describing X"
is not a source), but the skill could be more explicit that a blocked
primary source is still `unverified`, not a license to fall back to
a secondary source that happens to repeat the number.

Separately: the skill's sort step doesn't have a clean bucket for
claim 8 ("our system... is broken") versus claim 3's absence claim
("no unvaccinated group"). I used "not checkable, a value claim" for
the former and ordinary "checkable now" for the latter, since claim 3
has a definite true/false answer about study design, not an opinion.
That distinction isn't spelled out in the skill's four sort categories,
but it mattered here and I don't think the skill's negative/absence
category was meant to cover opinion statements, so I kept them apart.

## Proposed change

Add one line to the claim-check skill's step 3, after the existing
guidance on sourcing: "If a primary source is reachable in principle
but blocked in practice (paywall, rate limit, bot block), record it as
`unverified` and name what blocked it, rather than substituting a
secondary source that merely repeats the number, even if that
secondary source turns out to be accurate." This is a fairly common
situation (three of four domains I tried to reach the actual paper
through refused the fetch) and the skill is currently silent on
whether "the primary source exists but I couldn't open it" should be
treated differently from "I never looked."

## Self-check

Claims 1, 2, 3, and 7 rest on sources I actually opened and quoted
verbatim. Claims 5 and 6 rest on reasoning from the study's own stated
design (also sourced to something I opened) plus one named expert's
on-record statement, which I'm comfortable calling `contradicted`
rather than downgrading to `unverified`, since the question isn't
really "what do the raw numbers say" but "does this study's design
support this causal claim," and that's answerable from the design
alone.

Claim 4 is the one place I nearly did the wrong thing: my first
instinct, after three fetch failures, was to use pofofia.com's numbers
anyway since they looked plausible and matched the shape of what other
sources described. I caught this because the exact-phrase search for
the "residual confounding" quote came back empty, which made me check
why I trusted that number in the first place, and the honest answer was
"it sounded right and matched the general shape I expected," not that
I had verified it. That is the specific failure mode the skill warns
about in its own list, and I would have fallen into it without the
extra step of trying to confirm the quote independently.

I did not verify the medRxiv preprint's original 2025-04-25 posting
date against the Global Epidemiology 2026-11-04 publication date to
confirm they are the same underlying work and not two different
analyses; I am relying on secondary characterizations (several outlets
calling the preprint and the published version "the same study") for
that link, which I did not independently confirm by reading both
documents side by side, for the same access reasons as claim 4.
