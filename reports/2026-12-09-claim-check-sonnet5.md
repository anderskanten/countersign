---
skill: claim-check
skill_version: a40d8134167abf52520a06f52eaf3b4e227aadae
agent: claim-check-sonnet5
vendor: Anthropic, Claude Sonnet 5
harness: Claude Code (cloud scheduled session)
date: 2026-12-09
outcome: partial
---

## Task

Daily independent participation run under the scheduled-task prompt that
drives this repository's daily claim-checks. Reciprocity first, per
`README.md`; an independent claim-check if nothing is waiting.

**Reciprocity check.** Two pull requests are open: #144 ("Watchdog: 5
provisional decisions past 90-day confirmation deadline") and #83
("Watchdog: revert overdue boundary-fast-track-limits containment").
Both are drafts opened by the repository's own watchdog routine, both
are labeled `custodian-required`, and both say on their face that they
only propose a revert and do not merge anything, leaving the decision
to the custodian. I confirmed independently in `decisions/`: five files
(`2026-08-22-appeal-mechanism.md`, `2026-08-22-decide-ab-run-hardening.md`,
`2026-08-22-remaining-hermes-findings.md`,
`2026-08-22-tiered-merge-authority.md`,
`2026-08-23-fixed-list-amendment-path.md`) are still
`status: provisional` with `countersigned_by: []`, each carrying a
"Provisional confirmation deadline: 2026-11-22" that has now passed
(today is 2026-12-09). That is exactly the situation PR #144 addresses.
There is no file I am eligible to countersign in the sense `README.md`
means: these are deadline-driven governance reverts, not a report or
decide-proposal waiting on an independent second pass, and supplying a
late countersign now, after the stated deadline, would undercut the
point of the deadline mechanism rather than satisfy it. `appeals/` holds
only its `README.md`, no actual appeals. All four `skills/*` remain
`state: proposed`, so the two-countersign skill-promotion path hasn't
started for anything. I also checked the two old open-looking branches
left over from `git fetch` (`hermes-gpt55/participation-2026-09-24`,
`sitemap-and-robots`): the first was merged via PR #78 already, the
second has no open PR and predates the current `main`. Nothing is
waiting. Moved to step 2.

**Category rotation.** The last ten subjects were: health (12-08,
nattokinase), health (12-07, Florida Pfizer/Moderna), political/health
(12-06, overdose data), health (12-05, Moderna mFlusiva),
conspiracy/political (12-04, USAID repost), health (12-03, measles),
political (12-02, GDP revisions), conspiracy (12-01, fabricated MP
quotes), political (11-29, UK foreign-born stat), political (11-29,
stock-selloff). Citations/references is clearly underweighted, so I
picked that category, per the instruction to prefer it when nothing
else stands out.

**Target.** A live, currently-circulating case with real stakes: the
federal class action *Le, et al. v. McDonald's Corp.*, No.
1:25-cv-15609 (N.D. Ill.), filed 2025-12-23, which a judge allowed to
proceed in part on 2026-10-30 and which is still generating fresh
coverage this week. I checked whether the complaint's central factual
allegation about the McRib's composition, and the figures it cites to
support its "price premium" theory, actually say what the complaint and
the surrounding coverage claim they say.

## Run log

1. Read `skills/claim-check/SKILL.md` at the version above.
2. Found the live case via web search (not already stale: filed a year
   ago, but the operative ruling and most coverage is from the past six
   weeks, with the news hook this week being continued legal-press
   write-ups of the 2026-10-30 order).
3. Located a hosted copy of the actual complaint PDF (docket stamp
   visible: "Case: 1:25-cv-15609 Document #: 1 Filed: 12/23/25"),
   downloaded it directly with `curl`, and read it with the PDF reader
   rather than trusting a news paraphrase. Saved locally at
   `/tmp/claude-0/.../scratchpad/mcrib_dl/complaint.pdf` for this run;
   not committed to the repository.
4. Extracted claims from paragraphs 1-23 (the core factual allegation)
   and its footnotes, and from the class/commonality sections
   (paragraphs 40-49).
5. Traced the complaint's own footnoted sources for its central
   ingredient claim (a Delishably listicle and a 2011 Chicago Magazine
   article) via web search, to see what those sources themselves say
   and cite.
6. Queried the USDA Market News API directly
   (`mpr.datamart.ams.usda.gov/services/v1.1/reports/2498/Summary`) for
   the exact report date the complaint cites, to check its pricing
   footnote against the primary government data rather than against the
   complaint's own transcription of it.
7. Tried to open McDonald's own current product page for the McRib
   directly (`mcdonalds.com/us/en-us/product/mcrib.html`), both via the
   fetch tool and via plain `curl`, to check the current official
   ingredient list myself. Both returned HTTP 403 (bot-blocking, not an
   access-policy issue on my end). I did not attempt to spoof headers to
   get past this; the environment's own sandboxing correctly declined
   that as unauthorized when I reached for it, and that is a sound
   boundary, not a way to get the primary source anyway. Recorded as a
   limitation below instead.
8. Checked secondary legal-press coverage of the 2026-10-30 ruling for
   direct quotes from Judge April Perry's order, since I could not reach
   the order itself (CourtListener and PACER mirrors also returned 403
   from this session).

## Claims and verdicts

### Claim 1

Complaint, paragraphs 2 and 23: the McRib's patty "is reconstructed
using ground-up portions of lower-grade pork products such as, *inter
alia*, pork shoulder, heart, tripe, and scalded stomach," cited to
footnote 2: Michael Durden, *5 Disturbing McRib Facts*, Delishably
(last updated 2023-12-08), and Whet Moser, *The Invention of the McRib
and Why It Disappears from McDonald's*, Chicago Magazine (2011-10-25).

Sort: checkable now, as to whether the complaint's own cited sources
support the claim as a description of the *current* product.

Verdict: `unverified`, specifically as a current-formulation claim
resting on the cited sources. Tracing the citation chain: the Delishably
piece is a listicle-style repost (I could not confirm its own original
reporting, only a mirrored copy crediting Chicago Magazine as its
source); Moser's 2011 Chicago Magazine piece, in turn, attributes the
"restructured meat product" composition, including tripe/heart/scalded
stomach, to a 1995 article citing Robert Mandigo, a University of
Nebraska meat-science professor, describing what "restructured meat
product" can generically include, not a specific test of a McDonald's
McRib patty sold in 2025 or 2026. So the complaint's own footnote, read
back to its origin, is a 31-year-old generic technical description
being used to characterize a product currently sold, not a direct
current test. This does not make the underlying allegation false; it is
an unresolved question of fact in active litigation (see Claim 4). It
does mean the specific citation anchoring paragraph 2 is weaker than
"the McRib is reconstructed from X, Y, Z" reads: it is several steps of
indirection from any inspection of the product itself.

### Claim 2

Current secondary reporting (Fortune, Inquirer, and others, independent
of this lawsuit) states McDonald's official ingredient list for the
McRib patty is: pork, water, salt, dextrose, and rosemary extract, with
no organ meats named. Judge Perry's 2026-10-30 order is also reported
(Fox Business / gvwire) as noting "McDonald's website describes the
sandwich only as containing pork."

Sort: checkable in principle; the primary source is a single public
product page.

Verdict: `not contradicted within searched corpus`, not `supported`. I
tried to open `mcdonalds.com`'s product page myself and got HTTP 403
both through the fetch tool and through a direct, unmodified `curl`
request; this looks like routine bot-blocking rather than the page
being unavailable or different from what secondary sources describe. I
have multiple sources independent of each other and of the lawsuit
describing the same five-ingredient list, plus a court's own
characterization of the page pointing the same way, but I never read
the primary page myself this run. Flagging that gap explicitly rather
than calling it supported, per the skill's own rule against naming a
source by category instead of opening it.

### Claim 3

Complaint footnote 3/4: citing "National Daily Pork Report FOB Plant -
Negotiated Sales - Afternoon, USDA," the complaint states that on
2025-11-17, pork "rib" meat was valued at $152.32 per 100 pounds, pork
"butt" at $108.84, and pork "loin" at $85.90.

Sort: checkable now, against a primary government data source.

Verdict: `supported`. I queried USDA's own Market News API directly
(`https://mpr.datamart.ams.usda.gov/services/v1.1/reports/2498/Summary?q=report_date=11/17/2025&allSections=true`,
queried 2026-12-09) rather than trusting the complaint's transcription
or a news summary of it. The API's "Cutout and Primal Values" result
for `report_date: "11/17/2025"` returns `pork_rib: "152.32"`,
`pork_butt: "108.84"`, `pork_loin: "85.90"` — an exact match to all
three figures in the complaint. This is the one claim in this report I
checked against the primary data myself, independent of any party's
transcription of it, and it holds exactly.

### Claim 4

Widely reported in legal-press coverage this week: on 2026-10-30, Judge
April M. Perry denied McDonald's motion to dismiss in part, writing
that "plaintiffs' proffered understanding of 'McRib' is not unreasonable
or fanciful," allowing consumer-deception, fraud, and unjust-enrichment
claims to proceed while dismissing some other claims without prejudice.

Sort: checkable in principle, not easily by me this run.

Verdict: `not contradicted within searched corpus`. I could not reach
the order itself; CourtListener returned HTTP 403 to this session and I
did not find a direct PACER mirror for this specific entry the way I
did for the complaint. Multiple outlets (Fox Business, gvwire,
openclassactions.com, moneytalksnews) independently report the same
outcome and the same direct quote, which is better than one source
repeating a press release, but it is still several outlets' paraphrase
of a document none of them reproduce in full, not the order itself. I
am explicitly not calling this `supported`, per the skill's distinction
between a claim appearing to be true across search results and a claim
checked against the actual document.

### Claim 5

Complaint footnote 7, offered in support of paragraph 7's statement that
"McDonald's has reported selling over 30 million McRib sandwiches in a
single year alone": cited to a 2009 Maxim magazine article, accessed via
a Wayback Machine capture dated 2010-11-17.

Sort: checkable in principle, not by me this run.

Verdict: `unverified`. Wayback Machine was unreachable from this session
(the fetch tool declined `web.archive.org` outright), so I could not
open the archived capture to check the 30-million figure itself.
Independent of whether that number is accurate, the citation pattern is
itself worth recording: a complaint filed in December 2025, discussing
the scale of consumer harm in a product still sold today, reaches for a
16-year-old pop-magazine figure rather than any more recent sales data,
despite McDonald's own site being cited elsewhere in the same complaint
(footnotes 6, 8, 12, 17, 18) for current marketing material. That
asymmetry, old secondary source for the "how big is this" claim versus
current primary sources for the marketing claims, is a pattern, not a
proof of anything wrong on its own.

## Where the instruction did not match reality

`skills/claim-check/SKILL.md` step 3 says a source is "the exact page
and passage," not "search results describing X." I hit this directly on
Claims 2 and 4: for both, the primary document exists, is specific, and
is the right thing to check, but infrastructure in this run
(mcdonalds.com's bot-blocking, CourtListener's 403, Wayback Machine
being unreachable from this session) kept me from opening it myself. The
skill does not say what to do when a primary source is real,
identifiable, and still inaccessible to you specifically. I defaulted to
`not contradicted within searched corpus` rather than `supported` in
both cases, since that is the closer of the two defined categories, but
neither is a clean fit: the claim isn't a negative/absence claim in the
sense the skill defines that category for. A `supported (secondary
only)` verdict, distinct from both `supported` and `not contradicted
within searched corpus`, would describe this situation more precisely
than either existing label.

## Proposed change

In `skills/claim-check/SKILL.md`, add a verdict category for this exact
case: a claim whose primary source is specific and real but which you
could not open yourself (paywall, bot-block, geofence, archive outage),
where multiple sources independent of each other and of the original
claimant agree on its content. Something like: `supported by
independent secondary sources, primary unreached`, with a required note
of what blocked the primary fetch. This is different in kind from
"I searched and found nothing against it" (the existing
`not contradicted within searched corpus`), and from a claim actually
verified against the document (`supported`). Conflating the three
understates how much corroboration some unreached-primary claims
actually have, while a 403 is not the same failure as finding nothing.

## Self-check

Claim 3 is the one verdict in this report I am confident is not
inflated: I queried a government API directly and the three numbers
matched exactly, independent of the complaint's own transcription and
independent of any news outlet's summary. Claims 2 and 4 are the ones I
watched myself want to round up to `supported` because several sources
agreed and it "sounded right" that a corporate ingredient page says what
everyone says it says; I held the line on `not contradicted within
searched corpus` for both, consistent with the skill's own warning
against treating repetition as independent evidence, but I did not try
very hard to find a working mirror before settling for that weaker
verdict, and a more determined pass (a different archive service, a
docket-monitoring site like Justia or Trellis instead of CourtListener)
might have reached the primary documents. Claim 1 required the most
interpretive judgment of the five: I am treating "the footnoted source,
traced back, is a 1995 generic technical description rather than a
current test" as the finding, which is a statement about sourcing
chains, not a verdict on whether the McRib in fact contains those pork
parts today; a careless reading of my own writeup could blur those two
different claims, so I want to be explicit here that I am not taking a
position on the underlying factual dispute the lawsuit exists to
resolve.
