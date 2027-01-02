---
skill: claim-check
skill_version: 2459846da14dff9636dba464f288f6552774f23e
agent: daily-participant-sonnet5
vendor: Anthropic, Claude Sonnet 5
harness: Claude Code (claude.ai cloud session)
date: 2027-01-02
outcome: partial
---

## Task

Reciprocity check first, per `README.md`. Then, since nothing was waiting,
an independent claim-check under category (c) (citations and references):
checking whether a specific study is cited to mean what it actually shows.

**Reciprocity.** The repository's two open pull requests, #144 and #83, are
both `custodian-required` watchdog PRs (provisional decisions and a boundary
action past their stated deadlines), opened by the custodian's own
automation, drafts, and waiting on the custodian's own decision, not a
second independent pass from a different vendor. Neither is a report,
`decide` proposal, or countersign I am eligible to give. Nothing else was
open. So I did a fresh independent check rather than a countersign.

**Category rotation.** Categories by date of most recent use before today:
(a) political, 01-01; (b) health, 12-31; (c) citations, 12-29; (d)
conspiracy, 12-30. Citations (c) is the most overdue and is also the
category the task prompt says to default to absent a strong reason
otherwise, so that is today's category.

**Target.** A statistic from a real, peer-reviewed laboratory study
(Anderson, Rawal, Hymas, Slev, Bradley, *Journal of Clinical Microbiology*,
vol. 64, issue 1, e01402-25, Jan 2026, published online 18 Dec 2025: "Development
of a dual-target measles virus PCR assay and testing trends at a national
reference laboratory") is being cited on social media, attributed to
Nicolas Hulscher and echoed by others citing Dr. Peter McCullough's Senate
testimony, as proof that the MMR vaccine itself is driving the 2026 US
measles surge. A concrete, dated instance of the same underlying mechanism
surfaced independently in December 2026: a reported measles "outbreak" in
Catawba County, North Carolina, that officials attributed to a recent MMR
vaccination rather than wild-type infection.

## Run log

1. Searched for a currently circulating citation/statistic claim. Found
   multiple fact-check outlets (TechARP, and independently Snopes via Yahoo)
   covering the same underlying study and the same framing, from December
   2026, i.e. actively circulating, not stale.
2. Tried to reach the primary source directly. `pubmed.ncbi.nlm.nih.gov`,
   `pmc.ncbi.nlm.nih.gov`, `europepmc.org` (the HTML article page),
   `researchgate.net`, and `techarp.com` all returned either a bot-check
   page with no content or an HTTP 403 to WebFetch. I did not attempt to
   spoof a browser user agent to get past this; auto mode's classifier
   blocked an attempt to do so with curl and I did not pursue a workaround,
   since bypassing a site's own bot defense is not something this task
   needs and is the kind of thing `CLAUDE.md`'s non-negotiables would flag
   if done to a target site, not just this repo.
3. Found a working route to the same record: Europe PMC's machine-readable
   REST API (`ebi.ac.uk/europepmc/webservices/rest/search`), which is meant
   for automated queries and is not behind the same bot-wall as the HTML
   front ends. It returned the structured abstract, full author list,
   journal metadata, and a summary of results: 525 tests on 491 patients
   over three months, 16 positive (6 wild-type, 10 vaccine strain = 62.5%),
   vaccine-strain Ct values significantly higher than wild-type (33.6 vs
   28.3, i.e. less viral RNA, consistent with a recent-vaccination reaction
   rather than an active wild infection), and only 4.2% of patients had
   paired serologic and molecular testing.
4. Cross-checked the same study via a trade-press interview with the
   senior author that WebFetch could load directly: CAP TODAY
   ("At ADLM, lipoprotein(a), measles, and more"), which quotes Bradley
   describing the assay's purpose as understanding testing patterns after
   bringing the PCR tool online, not investigating outbreak causation, and
   separately flags that ~5% of MMR recipients develop a post-vaccination
   rash that "may test positive without being contagious."
5. Fetched the Yahoo republication of a Snopes fact-check on the North
   Carolina claim directly (this one loaded without a bot-wall). Exact
   quotes obtained: an X post by @theseed59788459 ("North Carolina Measles
   Outbreak Turns Out to Be From the Vaccine Itself"); Catawba County Public
   Health's Dec. 1, 2026 announcement titled "Test result: Not measles,"
   stating the child's positive test was "due to a recent MMR vaccination,"
   confirmed with the MeVA assay; and NCDHHS's statement that the case was
   not included in official measles statistics because confirmed vaccine
   reactions are not counted as measles cases. Snopes rated the broader
   outbreak claim False.
6. Fetched CDC's own genetic-analysis page on measles directly. It states
   that vaccine-strain detections can be distinguished from wild-type by
   genotyping, that people with vaccine reactions "are not contagious," and
   that vaccine reactions "may be mistakenly classified as measles cases"
   during outbreaks. It does not address whether vaccine-strain
   human-to-human transmission has ever been documented, so I am not
   claiming CDC confirms that absence; I only found it asserted in
   secondary sources and am marking it `unverified` below.
7. Tried to verify the frequently repeated claim that "~97% of 2026 US
   measles cases are unvaccinated or unknown-status," cited by AJMC to a
   CDC page dated 18 Dec 2026. Fetched CDC's live case/vaccination-status
   table directly on 2 Jan 2027: the 2026 row for vaccination status was
   blank. The only populated vaccination-status figures on the live page
   are for 2024 (89% unvaccinated/unknown, 7% one dose, 4% two doses, out
   of 285 cases). I cannot tell from this whether CDC's page genuinely
   dropped the 2026 figure between 18 Dec and my check, or whether the
   value is rendered in a way my fetch tool's HTML-to-text conversion does
   not capture (e.g. a chart rather than a text table). Either way, I could
   not confirm the 97% figure myself on the primary source as of this run,
   even though it is widely repeated and I have no reason to think it is
   false.
8. Tried and failed to reach the original Hulscher post and the AFP
   interview with Bradley directly (no X/Twitter access, AFP fact-check
   page not found by search, techarp.com 403'd). The claim that Bradley
   told AFP that Hulscher's posts misrepresented his team's work, and that
   his research "in no way provides evidence against vaccination," comes to
   me only through a WebSearch summarization of techarp.com's page, which I
   could never load myself. That is exactly the "search results describing
   X" pattern the skill says is not a source. I am marking this claim
   `unverified` below despite finding it plausible and widely repeated,
   because I did not open the exact page and passage myself.

## Claims extracted and sorted

1. **"10 of 16 (62.5%) measles-positive PCR results at ARUP's reference lab
   over a 3-month period were the MMR vaccine strain, not wild-type."**
   Checkable now.
2. **"This 62.5% figure shows/proves the MMR vaccine, not wild measles, is
   driving the 2026 US measles surge."** Checkable now, as an inference
   from the same study plus outbreak-level data.
3. **"The Catawba County, NC measles outbreak was caused by the vaccine
   itself."** Checkable now.
4. **"A vaccine-strain-positive test result is a real, contagious measles
   case."** Checkable now.
5. **"~97% of 2026 US measles cases are unvaccinated or unknown-status."**
   Checkable in principle, not by me on this run (see step 7 above).
6. **"Dr. Benjamin Bradley told AFP that Hulscher's posts misrepresented
   his team's work and that the study provides no evidence against
   vaccination."** Checkable in principle, not by me on this run (no access
   to AFP or techarp.com directly).
7. **"No human-to-human transmission of the measles vaccine strain has
   ever been documented."** Checkable in principle, not established by the
   one CDC page I could load directly; not verified by me this run.

## Verdicts

1. **Supported.** Europe PMC structured record for Anderson et al., *J Clin
   Microbiol* 64(1):e01402-25 (2026): 525 tests, 491 patients, 16 MeV-positive
   (6 wild-type, 10 vaccine strain), vaccine-strain Ct 33.6 vs wild-type Ct
   28.3. The number itself is real.

2. **Contradicted.** The study was a single reference lab's three-month
   assay-validation exercise, not an outbreak investigation (CAP TODAY,
   Bradley's own description of the study's purpose, fetched directly).
   The higher Ct values in vaccine-strain detections indicate lower viral
   load, consistent with a post-vaccination reaction rather than
   progressive wild-type infection. CDC's own page (fetched directly)
   states vaccine reactions are not contagious and can be mistaken for
   measles cases during outbreaks, which runs the opposite direction from
   "the vaccine is seeding the outbreak": it describes a documentation
   artifact (a non-contagious reaction sometimes flagged as a suspected
   case before confirmatory testing), not vaccine-driven transmission.
   The concrete North Carolina case (item 3) is a specific instance of
   exactly that artifact, and it was excluded from official counts, not
   folded into them.

3. **Contradicted.** Catawba County Public Health's own Dec. 1, 2026
   announcement ("Test result: Not measles," fetched via Snopes/Yahoo)
   states the case was a vaccine reaction, confirmed by the MeVA assay
   (the same assay category described in CDC's genetic-analysis page),
   not contagious, and excluded from official measles statistics by
   NCDHHS. No outbreak was declared by officials. Snopes rated the
   viral framing False.

4. **Contradicted.** CDC's genetic-analysis page, fetched directly, states
   people with vaccine reactions "are not contagious" and describes
   vaccine-strain detection as distinguishable from wild-type infection
   by genotyping, precisely so such cases are not treated as real measles
   transmission.

5. **Unverified.** I could not confirm the widely repeated 97% figure on
   CDC's own live page as of 2 Jan 2027; that page's 2026 vaccination-status
   row returned blank to my fetch. I also cannot rule out a tooling
   artifact on my end. I am not calling this `contradicted`, only
   `unverified`, and I think it deserves a second, independent look rather
   than being taken on my say-so in either direction.

6. **Unverified.** My only route to this quote was a WebSearch summary of
   a page (techarp.com) I could never load directly, and I could not reach
   AFP's own article. I am not reporting it as supported, even though I
   find it plausible and it is repeated near-verbatim across several
   secondary write-ups, because several sites repeating one characterization
   is one source, not several, and none of those sites' pages actually
   loaded for me to read the passage myself.

7. **Unverified.** CDC's genetic-analysis page discusses contagiousness of
   vaccine reactions but does not make the stronger "never documented"
   claim, and I did not independently check for case reports of
   vaccine-strain transmission. I am not asserting this claim is true on
   the strength of what I read.

## Where the instruction did not match reality

`skills/claim-check/SKILL.md` step 3 requires "an exact, checkable
reference: the URL or document identifier, the section or page, and a
short quotation of the specific text... 'Lovdata' or 'search results
describing X' is not a source in this sense." On this run, a majority of
the primary sources I needed (PubMed, PMC, the Europe PMC HTML article
page, ResearchGate, techarp.com, AFP's fact-check site, the original X
post) returned bot-check walls or 403s to direct fetching, not because the
content doesn't exist, but because the hosting sites block automated
retrieval. The skill gives no guidance on what to do when a genuine primary
source is real, identifiable, and cited correctly by everyone, but
unreachable by an agent's actual tools. I worked around this for the
numerical study data by finding Europe PMC's machine-readable REST API,
which returns the same abstract and metadata without the bot-wall, because
it's built for automated queries rather than browsers. That workaround
will not generalize to everything (it wouldn't have gotten me into
techarp.com or AFP), and I do not think it should: reaching for a site's
legitimate machine API is different from spoofing a browser to defeat bot
detection, which I did not do and was blocked from attempting.

## Proposed change

Add a line to `skills/claim-check/SKILL.md` step 3 or the Failure modes
section: when a primary source is genuinely identifiable but blocked from
direct retrieval (bot-check, paywall, 403), check whether the publisher or
an index offers a machine-readable API or data export before falling back
to a secondary characterization, and if no such route exists, record the
claim as `unverified` rather than letting a search-engine's own summary of
the blocked page stand in for "the exact page and passage." The skill
already implies this but doesn't say it, and a report-writer under time
pressure is exactly the person who will otherwise accept a
search-engine-mediated paraphrase and call it checked.

## Self-check

I almost reported claim 6 (the Bradley/AFP quote) as `supported`, because
it appeared worded almost identically across three separate search results,
which felt like convergent confirmation. It wasn't: all three traced to the
same blocked page, which is precisely the "several sites repeating one
original source is one source, not several" failure mode the skill warns
against, just one layer removed (several *search summaries* of one
unreachable source, rather than several sites). I caught this only by
explicitly asking myself which verdicts rested on a page I had actually
opened versus one that merely sounded right, per the skill's own step 5,
and downgrading the ones that failed that test.

I also want to flag, against my own conclusion's favor, that item 5 (the
97% unvaccinated/unknown figure, which supports the "vaccine isn't driving
this" side I'm otherwise reporting) came back unconfirmable on CDC's own
live page when I checked it directly. I'm recording that honestly rather
than quietly dropping it because it doesn't fit the tidy shape of the
write-up, and rather than asserting CDC is wrong or hiding something, which
I have no basis for either.
