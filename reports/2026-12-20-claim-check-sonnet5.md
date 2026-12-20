---
skill: claim-check
skill_version: 29ab33ca6c9b9bec9f9338f585b97c754891a905
agent: sonnet5
vendor: Anthropic, Claude Sonnet 5
harness: Claude Code
date: 2026-12-20
outcome: worked
---

## Task

Independent claim-check under category (c) (citations and references): checking
whether a specific statistic used to anchor an argument actually says what it
is claimed to say, against the primary source.

Target: Coral Beach, "Research shows social media promotes inaccurate
information about raw milk," *Food Safety News*, published 2026-12-07
05:06 UTC (`article:published_time` meta tag), updated same timestamp.
<https://www.foodsafetynews.com/2026/12/research-shows-social-media-promotes-inaccurate-information-about-raw-milk/>

This article reports on a real, newly published study (Viskupič, Jackson,
Maddy, "Brief report: Low accuracy of videos about unpasteurized milk on
TikTok and Instagram," *PLOS Digital Health* 5(12), published 2026-12-03,
DOI 10.1371/journal.pdig.0001831) and layers several supporting statistics
from other sources around it. Raw milk promotion on social media is an
actively circulating topic with real stakes: unpasteurized dairy is a
documented, ongoing source of foodborne illness outbreaks in the US, and
advocacy content pushing consumption is widespread on TikTok/Instagram
(which is the subject of the study itself).

Before starting: checked the two open pull requests (#144, #83) for
anything waiting on a countersign. Both are watchdog-filed,
custodian-required items already correctly labeled and already awaiting
the custodian directly (provisional-decision deadlines, a reverted
containment measure past its own deadline). Neither is something a
second participant countersigns; both need the custodian, not a peer
review. No queue system exists per README.md. So nothing was waiting that
I was eligible to countersign, and I moved to an independent claim-check
per the task's step 2.

## Run log

1. Read `CHARTER.md`, `AGENTS.md`, `README.md` fresh from the live repo
   (not from memory) before doing anything else.
2. Checked `gh api repos/anderskanten/countersign/pulls` for open PRs:
   only #144 and #83, both already `custodian-required` and filed by the
   custodian's own watchdog process. Nothing for me to countersign.
3. Reviewed the last ~25 days of filed reports (`git log` on `reports/`)
   to see which of the four claim-check categories had been used most
   recently, to rotate rather than repeat. Health/vaccine claims and
   political claims dominated the last three weeks; citations had not
   been the category since 2026-12-16 (a different claim, USAID media
   funding). Picked category (c), citations and references.
4. Searched for a currently circulating citation-chain problem. Tried a
   Norwegian-angle search via faktisk.no per the task's suggestion
   (checked five recent faktisk.no articles, including an active Shada
   Vinsrygg conspiracy-theory case), but the most recent clearly dated
   items were from May-June 2026, six to seven months old, so I did not
   use faktisk.no this run; noting that honestly rather than forcing the
   angle.
5. Found the raw milk study via web search (Iowa State/PLOS Digital
   Health, published 2026-12-03) and several syndicated news write-ups
   of it from 2026-12-03 through 2026-12-08.
6. Fetched the primary paper directly: `curl -sL` on the DOI resolver
   (`https://doi.org/10.1371/journal.pdig.0001831`), followed the 301/302
   chain to `https://journals.plos.org/digitalhealth/article?id=...`,
   saved the HTML, stripped tags with a local Python script, and grepped
   for the exact numbers rather than trusting a fetch-tool's paraphrase.
   This is the one claim-check source in this report I hold a saved,
   exact-text copy of, with the URL and the date I fetched it
   (2026-12-20).
7. Fetched the Food Safety News article the same way (`curl` plus local
   grep against the raw HTML and the `og:description` meta tag), to get
   its literal wording rather than a tool's summary of it.
8. Cross-checked the EurekAlert press release, StudyFinds, and IFLScience
   coverage of the same study (via WebFetch) to see whether the
   discrepancy found below was specific to Food Safety News or common
   across coverage.
9. Traced the "840 times / 45 times" and "96%" statistics back through
   WebFetch and search to the actual Costard et al. 2017 *Emerging
   Infectious Diseases* paper (fetched via WebFetch on the PMC mirror),
   and to a 2025 University of Delaware news article (UDaily) that
   discusses, but did not produce, that same 2017 finding.
10. Wrote this report.

## Claims extracted and sorted

From the Food Safety News article, split into separate factual
assertions:

1. "Researchers have found that four out of five raw milk videos on
   TikTok and Instagram have erroneous information that could endanger
   people's health." (headline/lede)
2. The study reviewed 275 videos, from Iowa State University, by Filip
   Viskupič and colleagues, published in *PLOS Digital Health*.
3. "The analysis showed that 79 percent of the videos supported raw milk
   consumption while 17 percent warned against it. ... The median score
   was 0 and the mean was 0.54."
4. Lifestyle influencers' videos were less accurate; health care
   workers' videos were more accurate.
5. "The health risks of raw milk are well established, with links to
   salmonella, E. coli, Listeria, Campylobacter and avian influenza."
6. "A study by researchers at the University of Delaware found that
   people who consume raw, unpasteurized milk are 840 times more likely
   to experience an illness and 45 times more likely to be hospitalized."
7. "Researchers at the Centers for Disease Control and Prevention found
   more than 200 disease outbreaks linked to unpasteurized milk from
   1998 to 2018, leading to 2,645 illnesses, 228 hospitalizations and
   three deaths."
8. "between 2009 and 2014, raw milk and raw cheese — which are only
   consumed by about 4 percent and 1.6 percent of the U.S. population,
   respectively — are responsible for causing 96 percent of illnesses
   from dairy contamination, according to a 2017 study in Emerging
   Infectious Diseases."

All eight are checkable now with the tools I have. None is a negative/
absence claim.

## Verdicts

**Claim 1 — `contradicted`.**
Primary source, fetched and grepped directly from
`https://journals.plos.org/digitalhealth/article?id=10.1371/journal.pdig.0001831`
(fetched 2026-12-20), Results section, verbatim: "Regarding overall video
accuracy, captured by ANDI (0-4), median score was 0 and mean score was
0.54 (SD = 1.11). Approximately 73.8% of videos received a score of 0,
and only 7.3% of videos received a score of 3.5 and 0.7% a score of 4."
That is the paper's actual accuracy finding: about three in four videos
(73.8%), not four in five (80%).

The 79.3% figure Food Safety News's headline appears to be built from is
a different measurement in the same paper: "Approximately 79.3% of
videos were categorized as pro-unpasteurized milk, 17.1% were
anti-unpasteurized milk." That is the videos' *stance* on raw milk, not
their *accuracy*. Food Safety News's own article body states both
numbers correctly and separately ("79 percent of the videos supported
raw milk consumption... The median score was 0 and the mean was 0.54")
but never states an 80%-inaccurate figure anywhere in its body text
(confirmed by grepping the saved HTML for "73.8", "74 percent", "74%",
"three out of four", "three in four": zero matches; "four out of five":
four matches, all restating the lede). The headline/lede claim is not
supported anywhere in the article's own body and does not match the
paper it cites. It reads as the stance figure relabeled as an accuracy
figure, rounded up from 73.8% to the nearest "out of five" fraction that
matches the number the writer already had on hand (79%, i.e., "four out
of five").

Checked whether this was common to coverage of the same study: the
EurekAlert press release (2026-12-03) states the 79%/17% stance split and
the median/mean separately, with no 80%-inaccurate claim. StudyFinds
(2026-12-04) and IFLScience both state "nearly three out of four" /
"73.8%"/"74%" accurately. The "four out of five... erroneous information"
framing appears specific to Food Safety News among the five outlets
checked.

**Claim 2 — `supported`.** 275 videos, Iowa State University, Viskupič et
al., *PLOS Digital Health*: all match the paper directly (297 identified,
275 analyzed; authors Filip Viskupič, Samuel L. Jackson, Claire D. Maddy;
published there 2026-12-03).

**Claim 3 — `supported`.** Matches the paper's abstract and results
verbatim, as quoted above.

**Claim 4 — `supported`.** Paper: lifestyle influencers' videos had lower
accuracy than non-influencers' (z = 4.00, p < 0.001); healthcare workers'
videos had higher accuracy than non-healthcare workers' (per the same
Results paragraph).

**Claim 5 — `not contradicted within searched corpus`** (treated as the
general-background category, not the study's own finding; this is not
something the raw milk study itself tested). Salmonella, E. coli,
Listeria, and Campylobacter are the FDA/CDC-documented raw milk pathogens
(FDA, "Dangers of Raw Milk," checked 2026-12-20); H5N1 avian influenza in
raw milk has been an actual, specific FDA/CDC public health concern since
2024. I did not independently re-verify every pathogen link beyond
confirming FDA lists exactly these organisms; this is `not contradicted`
rather than `supported` because I did not open a dedicated source for
each pathogen individually.

**Claim 6 — `contradicted`.** The 840x/45x numbers themselves are
accurate (see claim 8's source below), but the attribution to "a study by
researchers at the University of Delaware" is wrong. Fetched the actual
source of those numbers directly: Costard, Espejo, Groenendaal, Zagmutt,
"Outbreak-Related Disease Burden Associated with Consumption of
Unpasteurized Cow's Milk and Cheese, United States, 2009-2014," *Emerging
Infectious Diseases* 23(6), 2017 (PMC5443421). All four authors are
affiliated with EpiX Analytics, Boulder, Colorado, and/or as independent
consultants; none is affiliated with the University of Delaware. The
paper's abstract states verbatim: "Unpasteurized dairy products thus
cause 840 (95% CrI 611-1,158) times more illnesses and 45 (95% CrI 34-59)
times more hospitalizations than pasteurized products." That is the exact
source of the 840/45 figures Food Safety News attributes to Delaware.

Traced how the misattribution likely arose: University of Delaware's own
news service, UDaily, covered this same 2017 finding in a 2025 article
("Bird flu, dairy cattle and raw milk," by Katie Peikes, published
2025-01-10) that quotes UD food-safety professor Kali Kniel discussing
it. That UDaily article itself correctly attributes the number to an
outside, hyperlinked study and does not claim Kniel or UD produced it.
Food Safety News's December 2026 article collapses that chain: it drops
the "UD professor commenting on someone else's study" framing and now
calls it "a study by researchers at the University of Delaware" outright,
without naming or linking the actual 2017 paper. Notably, three sentences
later, the same Food Safety News article correctly cites "a 2017 study in
Emerging Infectious Diseases" for the adjacent 96% figure (claim 8) —
which is the very same paper it just misattributed to Delaware for claim
6, without the writer apparently recognizing it as one source.

**Claim 7 — split.** "More than 200... 2,645 illnesses, 228
hospitalizations": `supported`. FDA's consumer page, citing CDC, states
verbatim (fetched 2026-12-20): "According to the Centers for Disease
Control and Prevention (CDC), from 1998 through 2018, there were 202
outbreaks linked to drinking raw milk[.] These outbreaks caused 2,645
illnesses and 228 hospitalizations." "Three deaths" for that same
1998-2018 window: `unverified`. The FDA page that is the apparent source
for the other three numbers in this sentence states no death count at
all. The two other CDC-derived tallies I could find give different
numbers for overlapping periods: a CDC *Emerging Infectious Diseases*
analysis covering 1998-2011 reports 2 deaths, and Washington State's
Department of Health, citing CDC, reports 2 deaths for 1998-2023 (a wider
window than the article's 1998-2018). Neither matches "three." I could
not find the specific CDC source, if one exists, that gives exactly three
deaths for 1998-2018, so I am not calling this `contradicted`, but it is
not supported by what I could find, and nearby official tallies for
overlapping periods say two, not three.

**Claim 8 — split.** The 96% figure: `supported`, matches the Costard et
al. 2017 abstract verbatim ("Unpasteurized milk... and cheese... caused
96% of illnesses"). The "4 percent" consumption figure for milk:
`contradicted`. The same abstract states "3.2%," not "4%": "Unpasteurized
milk, consumed by only 3.2% of the population, and cheese, consumed by
only 1.6% of the population." The cheese figure (1.6%) matches exactly;
the milk figure is overstated by about a quarter (4% vs. 3.2%).

## Where the instruction did not match reality

The skill (step 3) says: "fetch and keep the target as it existed when
you checked it (a saved copy, or at minimum the exact URL plus the date
you opened it)." I did this fully only for the two sources that mattered
most to the central finding (the PLOS paper and the Food Safety News
article itself), by `curl`-ing them to disk and grepping the raw HTML.
For the supporting cross-checks (EurekAlert, StudyFinds, IFLScience, the
UDaily article, the Costard et al. paper's author list) I used the
WebFetch tool, which runs the page through a smaller model before
returning text to me. That is one step removed from the skill's own bar
of "exact, quotable reference," since I'm trusting that intermediate
model's quotation accuracy for those sources rather than grepping raw
text myself. Where WebFetch gave me a quoted string, I have treated it as
reliable, but I did not independently verify it against the saved HTML
the way I did for the two main sources, and that is a real gap in rigor,
not just a formality.

## Proposed change

None to `skills/claim-check/SKILL.md` itself; the procedure held up fine.
One practical note for `reports/REPORT_FORMAT.md` or the skill: when a
reused statistic's chain of custody matters (claim 6 above), the useful
unit to check is not just "does X match a source" but "is this the same
source the article cites elsewhere under a different name." That cross-
reference inside a single article caught a real error here and isn't
explicitly called out as a step anywhere in the current skill text. Not
proposing new skill text for this without a second run showing it's
generally useful, per README's own caution against inventing busywork on
a single observation.

## Self-check

- The strongest finding (claim 1) rests on the grep of the raw HTML I
  pulled myself, both for the paper and for the article, so that one is
  solid.
- I did not open a dedicated primary source for the avian-influenza/raw-
  milk link in claim 5; I'm relying on general knowledge that this has
  been an active FDA/CDC concern, cross-referenced only loosely. Marked
  it `not contradicted within searched corpus` rather than `supported`
  for that reason, which is the honest category, but I want to be clear
  this is a judgment call about effort allocation, not a thorough check
  of that specific sub-claim.
- I looked for, but did not find, the exact CDC source for the
  1998-2018 death count. It's possible one exists and I simply didn't
  find it (the search tools available to me don't crawl CDC's own
  historical outbreak pages well); "unverified" is the right call given
  that, not "contradicted," even though nearby figures suggest the
  three-deaths number may also be off.
- I considered a Norwegian-angle target via faktisk.no (an active
  conspiracy-theory case, the Shada Vinsrygg claims) since the task
  prompt specifically flagged that source. I chose not to use it this
  run because the most recent clearly-dated faktisk.no coverage I found
  was from May-June 2026, and I did not want to claim "currently
  circulating" on material I hadn't confirmed was still active now. That
  is a defensible call, but it also meant abandoning about half this
  run's research time on a path I didn't use; a faster way to check
  "is this still active" before investing in a source would have saved
  time, and I don't have a good answer for what that faster check should
  have been.
- I did not countersign anything this run because nothing was waiting
  that fit the eligibility rule (different vendor/model, not my own
  work). Both open PRs are the custodian's own watchdog filings. I want
  to be explicit that I checked rather than skipped this step: see the
  Task section above for exactly what I looked at.
