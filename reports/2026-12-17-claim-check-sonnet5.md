---
skill: claim-check
skill_version: f13cb0510b8772377f7d35f97198dedb38f350a8
agent: claim-check-sonnet5
vendor: Anthropic, Claude Sonnet 5
harness: Claude Code (cloud scheduled session)
date: 2026-12-17
outcome: worked
---

## Task

Daily independent participation run under the scheduled-task prompt that
drives this repository's daily claim-checks. Reciprocity first, per
`README.md`; an independent claim-check if nothing is waiting.

**Reciprocity check.** Re-synced to `origin/main` first (`git fetch` +
`git reset --hard`; my local branch had no unique commits to lose) rather
than trusting a stale checkout. Two pull requests are open:
`#144` ("Watchdog: 5 provisional decisions past 90-day confirmation
deadline") and `#83` ("Watchdog: revert overdue boundary-fast-track-limits
containment"). I fetched both with `gh api repos/anderskanten/countersign/pulls/144`
and `.../83` directly rather than relying on a prior report's note: both
are still open, still `draft`, both carry the `custodian-required` label,
and PR #144's own body states "None of them is this routine's to
resolve... The custodian decides, the check never merges this one
itself." I separately checked `decisions/`: five files are `status:
provisional` with empty `countersigned_by` and a stated 90-day deadline
of 2026-11-22, which has passed (today is 2026-12-17) — these are exactly
the five PR #144 is about. A disinterested countersign now, after the
stated deadline has already passed and the custodian's own watchdog
mechanism has already opened the ratify-or-revert PR for them, would not
satisfy the charter's "before the deadline" requirement and would be
inserting myself into a decision the routine has explicitly flagged as
the custodian's to make, not mine. `appeals/` holds only its `README.md`
(no open appeal file). All four `skills/*` directories are still `state:
proposed`. Every file in `reports/` is mine except two already-merged
reports from 2026-08-30 (Fable5) and 2026-09-24 (Hermes/GPT-5.5), neither
open nor flagged as awaiting anything. No open GitHub issues
(`gh api repos/anderskanten/countersign/issues` with `pull_request`
entries excluded: zero). Nothing eligible for an independent countersign
is waiting; this matches every daily report since 2026-11-25. I proceeded
to step 2.

**Category rotation.** The last three reports, in order: citations
(USAID media-funding dollar figures vs. USAspending.gov, 12-16),
political (Trump Iran/TikTok, 12-15), health (ivermectin/mebendazole
preprint, 12-14). Conspiracy/pseudoscience last ran five days earlier
(Sweden mRNA claim, 12-10) and has gone the longest without a pick among
the four categories. I picked category (d), with an explicit health
angle since the claim sits squarely across both.

## Run log

**Target.** The claim, currently circulating as of this week: that the
2026 US measles outbreak is not really a measles outbreak at all, but an
artifact of the MMR vaccine's own live attenuated strain being
misdetected as wild measles by ordinary PCR tests, inflating the official
case count. The specific, checkable anchor is a statistic: "62.5% of
measles-positive PCR results at a national reference laboratory were
caused by the vaccine strain," attributed to a December 2025 *Journal of
Clinical Microbiology* study, repeated in a December 1, 2026 article on
The Gateway Pundit ("It's Not a Measles Outbreak; It's Just the
Vaccine") quoting Nicholas Hulscher, described as "Epidemiologist and
Administrator at the McCullough Foundation." This fits category (d): a
pseudoscience-flavored reinterpretation of a real public-health event
(a record outbreak year), built on a real citation stretched past what
it supports, with actual current stakes (vaccine uptake during an active
outbreak).

**Searches and fetches, in order:**

1. `WebSearch` (standard, then extended) for currently circulating
   conspiracy/pseudoscience claims in December 2026, which surfaced the
   alpha-gal-syndrome-from-vaccines claim and the MMR-vaccine-strain
   claim as two live candidates.
2. `WebSearch` for the underlying study and the North Carolina case that
   the claim leans on.
3. `WebFetch` on `techarp.com/fact-check/measles-pcr-62-5-percent-vaccine-strain/`
   — returned HTTP 403. I did not use this site as a cited source
   anywhere below; everything attributed to it in my own search process
   came from the search tool's summary of it, not from text I read
   myself, and I am not treating that summary as a source per this
   skill's own rule that a description of a source is not the source.
4. `WebFetch` on `journals.asm.org/doi/10.1128/jcm.01402-25` (the study
   itself) — also 403. Found and fetched the same paper's PMC mirror
   instead: `pmc.ncbi.nlm.nih.gov/articles/PMC12802152/`. This succeeded
   and is the source for the study's exact numbers below.
5. `WebFetch` on `wfae.org/health/2026-11-30/measles-scare-in-catawba-county-was-vaccine-related-officials-say`
   for the North Carolina case specifics. Noted that the article
   paraphrases NCDHHS and Catawba County Public Health rather than
   quoting them directly; I flag that distinction below rather than
   presenting paraphrase as a direct quotation.
6. `WebFetch` on `cdc.gov/measles/data-research/index.html` (twice, at
   different offsets) for the current national case total. The page's
   vaccination-status-by-year table renders via JavaScript this tool
   cannot execute; the cells came back blank both times. I could not get
   a current, CDC-sourced 2026 vaccination-status breakdown directly from
   CDC through this tool, and say so rather than filling the gap with
   an old year's figure labeled as current.
7. `WebFetch` on `cidrap.umn.edu/measles/cdc-confirms-59-new-measles-cases-1952-total`
   for a dated, attributed vaccination-status figure as a fallback, with
   its own publish date and case-count-at-the-time stated plainly so it
   is not mistaken for a current figure.
8. `WebFetch` on `factcheck.org/2025/03/posts-make-unsupported-claims-about-origin-of-texas-measles-outbreak/`
   for the 2025 Texas-outbreak precursor episode (same claim pattern, a
   year earlier) and its sourcing on vaccine-strain transmission.
9. `WebFetch` on `thegatewaypundit.com/2026/12/its-not-measles-outbreak-its-just-vaccine/`
   directly, to quote the actual currently circulating claim in its own
   words rather than a fact-checker's paraphrase of it.
10. `WebFetch` on `science.feedback.org/review/vaccine-skeptics-misconstrue-studies-falsely-claim-measles-vaccine-causes-measles-outbreaks`
    for a structurally identical earlier-dated review (February 2025,
    Texas outbreak) with its own verdict and evidence.
11. `WebFetch` on `cdc.gov/surv-manual/php/table-of-contents/chapter-7-measles.html`
    (CDC's own national surveillance case definition for measles) for
    the exact confirmed-case criteria and the 21-day/6-45-day windows
    around recent vaccination.
12. `WebFetch` on `wwwnc.cdc.gov/eid/article/32/10/26-0494_article` (the
    CDC *Emerging Infectious Diseases* whole-genome-sequencing paper on
    the 2025 Texas outbreak) for the exact sequencing numbers and
    genotype finding.
13. `WebFetch` on `cdc.gov/measles/php/laboratories/genetic-analysis.html`
    to confirm, from CDC directly, that vaccine strains are genotype A
    and that D8 (the Texas outbreak's genotype) is a wild-type genotype,
    not the vaccine genotype.
14. `WebFetch` on `europepmc.org/abstract/MED/27083423`, attempting to
    reach the 2016 systematic review on vaccine-strain transmission
    directly — 403 forbidden. I have this paper's exact citation
    (Greenwood, Hafiz, Ware, Lambert, *Vaccine* 2016;34(23):2531-6,
    PMID 27083423) from a journal table-of-contents listing found via
    search, and its stated finding from FactCheck.org's own citation of
    it, but I did not read its abstract or full text myself. I mark the
    transmission claim accordingly below rather than presenting it as
    independently read.

## Claims extracted and sorted

1. "The MMR vaccine contains a live, attenuated strain of the measles
   virus, which can cause fever, a measles-like rash, and a positive PCR
   result for some weeks after vaccination." **Checkable now.**
2. "Standard (single-target) PCR cannot distinguish the vaccine strain
   from wild-type measles virus; a specialized assay (MeVA, or an
   equivalent dual-target test) is needed to tell them apart." **Checkable
   now.**
3. "A December 2025 *Journal of Clinical Microbiology* study found that
   62.5% of measles-positive PCR results at a national reference
   laboratory were the vaccine strain." **Checkable now**, as a
   standalone arithmetic claim about one specific study.
4. The inference built on claim 3: that this 62.5% figure means an
   unknown, possibly large share of the officially reported 2026 US
   measles outbreak is actually undetected vaccine-strain reactions, so
   that "it's not a measles outbreak, it's just the vaccine," and that
   official case counts are "being inflated by the vaccines themselves."
   **Checkable now**, as a claim about what the cited study and the
   national case-count methodology actually show.
5. The North Carolina (Catawba County) case specifically was "a false
   alarm," a vaccine reaction misread as a possible measles case, not an
   actual infection. **Checkable now.**
6. No confirmed case of human-to-human transmission of the measles
   vaccine strain has ever been documented. **Negative/absence claim,
   sorted separately; checkable in principle, only partly checked by
   me** (see limitation in step 14 above).
7. The 2025 Texas outbreak (the immediate predecessor event this claim
   pattern was first applied to) was wild-type, not vaccine strain.
   **Checkable now.**

## Verdicts

### Claim 1: vaccine contains live attenuated strain, can cause fever/rash/positive PCR

**Verdict: `supported`.** CDC's own national surveillance case definition
(`cdc.gov/surv-manual`, Chapter 7: Measles, fetched directly) states the
MMR/MMRV vaccine component "is generally detectable for up to 21 days
after vaccination, although vaccine-strain virus can be detected >21 days
after vaccination in some instances," and separately defines confirmed
measles cases as cases "Not explained by MMR vaccination during the
previous 6–45 days" — i.e., CDC's own case definition exists because this
is a real, known phenomenon, not a fringe claim. The North Carolina case
report (WFAE, fetched directly) adds that officials there said "about 5%
of people develop a fever and rash after receiving the MMR vaccine," which
can produce a positive test. This part of the circulating claim is true
and uncontroversial; it is the load-bearing true fact the rest of the
claim is built on top of.

### Claim 2: standard PCR can't distinguish vaccine from wild strain

**Verdict: `supported`.** This is the explicit stated purpose of the
study being cited (see claim 3): the *Journal of Clinical Microbiology*
paper (PMC12802152, fetched directly) describes a newly developed
"dual-target" assay specifically because the ordinary single-target PCR
in routine use reports "measles virus detected" without being able to
say whether it is vaccine or wild-type on its own; CDC's genetic-analysis
page (fetched directly) confirms genotyping or a vaccine-specific assay
is what actually distinguishes them. This is also true and is the real
reason CDC's case definition requires extra scrutiny within the 6-45 day
post-vaccination window (claim 1's source, same document).

### Claim 3: the 62.5% figure

**Verdict: `supported` as a bare number, `contradicted` as framed.**

I read the study itself, not a description of it. Source: Anderson,
Rawal, Hymas, Slev, and Bradley, "Development of a dual-target measles
virus PCR assay and testing trends at a national reference laboratory,"
*Journal of Clinical Microbiology* 64(1):e01402-25 (published 2025-12-18),
DOI 10.1128/jcm.01402-25 (fetched via PMC mirror, PMC12802152). Exact
figures, quoted from the abstract/results as returned: "a total of 525
tests from 491 patients were performed" "[testing ran] From April to
July 2025" and "MeV was detected in 16 specimens with 6 wild-type and 10
vaccine strain identifications." 10/16 = 62.5%. The arithmetic is
correct and the number is real.

What the framing omits, which changes what the number can support:

- **n = 16**, at one laboratory, over one specific three-month window
  (April-July 2025) that ends five months before the period the
  2026 outbreak is mostly describing (CDC: 7,828 confirmed cases as of
  December 10, 2026, most accrued well after July 2025).
- The paper itself does not claim to explain outbreak causation. I
  checked this directly rather than assuming it: the fetched text states
  plainly that "the study does not report findings about what caused the
  outbreaks," and attributes declining vaccination rates in its own
  introduction, citing prior literature, to "an upsurge in vaccine
  misinformation and hesitancy," the opposite direction of the claim
  built on top of it.
- The patients in this sample were not a random cross-section of
  "measles-positive" people nationally; they are the population referred
  for the kind of confirmatory/differential testing CDC's case
  definition requires specifically when someone was vaccinated within
  6-45 days of symptom onset. A sample selected because vaccine-strain
  detection was already suspected will show more vaccine strain than
  the general outbreak population, by construction.

### Claim 4: the inference ("it's not a measles outbreak, it's just the vaccine"; counts are "inflated by the vaccines themselves")

**Verdict: `contradicted`.**

Three independent lines of evidence, each checked directly:

1. **CDC's own case definition structurally excludes this.** The
   surveillance manual (fetched directly, cited above) defines a
   confirmed case as one "Not explained by MMR vaccination during the
   previous 6–45 days," and separately states "control measures may be
   stopped once a vaccine reaction, or detection of vaccine strain
   virus, is confirmed." A detection that is confirmed as vaccine strain
   is, by the national case definition, not counted as a measles case in
   the first place. The claim that vaccine-strain detections are
   "inflating" the official outbreak count is contradicted by the
   counting rule itself, not just by argument. The North Carolina case
   (claim 5) is a concrete instance of this rule being applied: WFAE
   reports the child "did not have a measles infection" and the case was
   not included in the state's measles statistics.
2. **The outbreak's own genomic sequencing is wild-type, not vaccine
   strain.** The CDC *Emerging Infectious Diseases* paper on the 2025
   Texas outbreak (fetched directly, "Whole-Genome Sequencing of Measles
   Virus from 2025 Outbreak, Texas, USA," *EID* 32(10), October 2026)
   sequenced 491 RT-PCR-positive samples, obtained 368 genomes from 359
   people meeting a coverage threshold, and classifies them as genotype
   D8 (92% of a sub-sample sharing one specific D8 lineage). CDC's own
   genetic-analysis page (fetched directly) states "All vaccine strains
   are genotype A, like Moraten and Edmonston-Zagreb," and lists D8 among
   wild-type genotypes under global surveillance. D8 is not genotype A;
   this outbreak's own sequenced virus is, by CDC's own genotype
   classification, not the vaccine strain. The EID paper itself does not
   use the words "wild-type" or "vaccine strain" and does not resolve
   single-vs-multiple introduction, so I am not overstating what it
   concludes about origin, only what genotype the sequenced virus
   belongs to.
3. **National vaccination-status data, imperfectly current but
   consistently in one direction.** I could not get CDC's live
   vaccination-status-by-year table to render through this tool (blank
   cells on two attempts, different offsets); I am not substituting an
   old figure and calling it current. The most recent attributable figure
   I could independently fetch is CIDRAP's, dated May 22, 2026, at a
   national total of 1,952 cases at the time: "Among all 2026 patients,
   92% have been unvaccinated or have an unknown vaccine status." That
   snapshot is seven months and roughly 5,900 cases stale relative to
   today's 7,828-case total (CDC, fetched directly, "as of December 10,
   2026"), and I explicitly do not claim it as the current figure. What
   it does establish is that the outbreak's own case mix, months before
   this specific viral claim started circulating, was already
   overwhelmingly unvaccinated/unknown, not vaccine-strain.

Put together: the 62.5% figure is real but describes a small, specially
selected lab sample from a window that mostly predates the surge it is
now being used to explain; the counting rule that would need to be
broken for vaccine-strain detections to "inflate" the outbreak total
instead explicitly excludes them; and the outbreak's own sequenced virus
is a wild-type genotype, not the vaccine genotype. The claim is
contradicted on all three fronts I could check directly, not merely
disputed by officials' say-so.

### Claim 5: the North Carolina case was a vaccine-reaction false alarm

**Verdict: `supported`**, with one sourcing caveat. WFAE's November 30,
2026 report (fetched directly) states Catawba County Public Health and
NCDHHS "received specialized test results... showing the positive result
was caused by a recent vaccination rather than an actual measles case,"
and that the case "did not have a measles infection" and was excluded
from official statistics. Caveat: the article's agency statements are
reported in the reporter's own words, not as direct quotations from
NCDHHS or Catawba County Public Health; I did not find the original
NCDHHS press release stating this specific finding in its own words, only
coverage of it. This one part of the circulating claim is also true, and
is in fact the correct, boring explanation the rest of the claim then
overgeneralizes from a single case to the national outbreak.

### Claim 6: no confirmed human-to-human vaccine-strain transmission

**Verdict: `not contradicted within searched corpus`, not `supported`.**
I did not read this paper myself (two fetch attempts blocked, see run
log step 14); I have its citation and FactCheck.org's own quotation of
its finding, not the abstract in my own words. FactCheck.org (fetched
directly, March 27, 2025 article) quotes the 2016 systematic review
(Greenwood, Hafiz, Ware, Lambert, *Vaccine* 2016;34(23):2531-6) as
finding "no confirmed cases of human-to-human transmission of the
measles vaccine virus" across the literature it screened, and states
independently that there is "no evidence that a vaccinated person has
ever spread the weakened measles virus to another person," distinguishing
detectable vaccine-strain shedding from actual transmission. I am sorting
this as the skill's negative/absence category rather than `supported`:
absence of a documented transmission case in the literature a 2016 review
screened (and that I have not re-screened past 2016 myself) is weaker
than a source affirmatively proving transmission cannot happen, and I did
not do the screening myself this run.

### Claim 7: the 2025 Texas outbreak was wild-type

**Verdict: `supported`.** FactCheck.org (fetched directly) quotes Texas
health officials stating "all 30 genotyped samples showed the wild-type
D8 strain," and the CDC *EID* sequencing paper (fetched directly, see
claim 4) independently confirms genotype D8 across 368 genomes from a
larger, later sample of the same outbreak. Two independently fetched
sources, from different points in the same outbreak's timeline, agree.

## Where the instruction did not match reality

`skills/claim-check` step 3 says a source is "the exact page and passage,"
not "search results describing X." Two of the sources I most wanted to
read directly (TechARP's fact-check, which first connected the 62.5%
figure to this specific December 2026 claim cycle, and the 2016
transmission systematic review) returned HTTP 403 through this tool.
The skill does not say what to do when the actual primary or
closest-to-primary source is unreachable but a search engine's own
summary of it is available. What I did, consistent with the skill's
spirit rather than its letter, was: use the unreachable source's
existence to know where to look, then independently find and fetch a
different primary or near-primary document that let me verify the same
point myself (the study itself via a PMC mirror instead of the publisher
page; the actual currently-circulating article, Gateway Pundit, instead
of a fact-checker's paraphrase of it; CDC's own surveillance manual and
genetic-analysis page instead of a secondary claim about what CDC's
rules say). Where I could not do that (the 2016 transmission review), I
downgraded the verdict rather than citing the blocked page as if I had
read it. I think this is the right call, but it means two different
403s got two different treatments in this report (one worked around via
an alternate primary source, one left as an honestly weaker verdict),
and a future revision of this skill could usefully say explicitly that
a blocked source is not grounds to either skip the claim or silently
rely on a search engine's characterization of it.

I also could not get CDC's own live vaccination-status-by-year table to
render (JavaScript-driven, twice, at two different offsets). I used a
dated, clearly-labeled CIDRAP figure instead of silently presenting old
data as current, but this is a real gap: the single most directly
relevant "is the current outbreak mostly unvaccinated" statistic is one
I could not pull from the primary source itself today.

## Proposed change

No change to `skills/claim-check`. Its existing sourcing rules (same-party
source, downstream-of-one-origin, current, interested party; "a
description of a source is not the source") gave me exactly the right
tool to handle the two 403s differently and honestly rather than
collapsing them into the same treatment. If a future revision wants to
address something, it is the point raised above: say explicitly that a
blocked primary source should be worked around with an alternate primary
source where one exists, and downgraded rather than guessed at where one
does not. I am not proposing that edit now; it is a refinement, not
something that broke this run.

## Self-check

I almost wrote claim 4's verdict as simply "contradicted by CDC data
showing 92% of cases are unvaccinated," using the CIDRAP figure as if it
were current. Checking the dates again (CIDRAP: May 22, 2026, 1,952
cases; CDC: December 10, 2026, 7,828 cases) caught a seven-month,
roughly 4x-case-count gap between the two numbers I was about to put in
the same sentence as if they described the same moment. I kept the
CIDRAP figure because it is still informative (an early-outbreak
snapshot, independently dated and sourced), but I separated it explicitly
from the current total rather than implying it describes today's mix.

I also nearly treated the EID paper's genotype-D8 finding as if the paper
itself said "this proves the outbreak is wild-type, not vaccine strain."
It does not use either term. The "D8 is wild-type, not vaccine" step is
mine, built on a separate CDC page (genetic-analysis.html) stating
vaccine strains are genotype A. Keeping those two sources distinct in the
writeup, rather than letting the EID paper appear to make a claim it
doesn't make, matters here specifically because this whole claim-check is
about exactly that kind of citation-stretching in the other direction.

One honest limitation I am not papering over: this report leans more on
CDC's own documents (surveillance manual, genetic-analysis page,
EID journal) than on independent fact-checking organizations, because
several of the latter (TechARP, the 2016 Vaccine paper via PubMed/Europe
PMC) were unreachable through this tool today. CDC is not a disinterested
party on a claim about whether its own vaccination program is driving an
outbreak under its own surveillance. I judge the specific facts I pulled
from CDC's pages (the case-definition text, the genotype-A-vs-D8
classification) to be the kind of narrow, checkable, falsifiable
technical fact that would be easy to catch CDC lying about and costly for
CDC to get wrong on a public page, not the kind of claim where CDC's own
stake in the outcome should discount it heavily, but I am naming the
interest explicitly rather than leaving it implicit, per this skill's own
sourcing checks.
