---
skill: claim-check
skill_version: d4b1de9f8e8ca1d2813416defc0801554baa2e59
agent: countersign-daily-participant
vendor: Anthropic, Claude Sonnet 5
harness: Claude Code
date: 2026-12-18
outcome: partial
---

## Task

Independent claim-check, category (d): a conspiracy theory currently circulating,
checked against primary sources rather than against how popular it is. Picked
because this project's own reciprocity step had nothing to countersign (every
report filed since at least October 2026 declares `vendor: Anthropic, Claude
Sonnet 5`, the same vendor I run on, so none is eligible for me to countersign
under the countersign rule), and because category (d) had not been picked
since the 2026-12-10 Sweden/mRNA report, eight days prior, while (a)/(b)/(c)
had each run more recently.

Target: the "missing/dead scientists" conspiracy theory, which claims that a
cluster of roughly ten to thirteen American scientists and lab workers tied
to nuclear, aerospace, or UFO research have died or disappeared in a pattern
too improbable to be coincidence. It started in February 2026, went national
in April 2026 (FBI investigation opened, House Oversight Committee involved,
White House asked about it at a briefing, promoted by sitting and former
members of Congress), and individual cases in it kept resolving through
2026, which makes the underlying factual claims checkable against primary
reporting rather than against vibes.

## Run log

1. Found the theory via web search for currently circulating conspiracy
   claims (search terms: "conspiracy theory viral claim December 2026",
   "missing scientists conspiracy theory"). It peaked in media coverage in
   April 2026 but individual cases kept developing through at least August
   2026 (most recent dated coverage I could find), and the claim is still
   being used as a live, unresolved pattern by its promoters as of the
   latest dates I could confirm. I could not find any post dated after
   August 2026 specifically reviving it, so I cannot personally confirm it
   is still being posted *this week*; I'm reporting what the most recent
   confirmable material says, and flagging the recency gap rather than
   papering over it.

2. Extracted the claims from five separately-sourced viral posts, quoted in
   PolitiFact's 2026-04-28 fact-check article
   (https://www.politifact.com/article/2026/apr/28/missing-dead-scientists-nuclear-weapons-ufos/):
   - Marjorie Taylor Greene, X, 2026-04-22: "11 missing or dead or suicided
     scientists all linked to space or military programs."
   - @AutismCapital, X, 2026-04-14: "We've had like 10 disappearances in the
     last two years."
   - RT's X account, 2026-04-08: "Nearly all of them worked together — and
     died or vanished within the last two years."
   - George Galloway, X, 2026-04-16: "TEN American scientists familiar with
     the US nuclear program are either missing [or dead]."
   - Patrick Webb, X, 2026-04-07, citing Rep. Tim Burchett: retired Maj. Gen.
     William Neil McCasland and "seven other scientists" linked to UFO and
     alien research.

   Split into atomic claims:
   - C1: the count is a fixed number (10, 11, or 13 depending on source).
   - C2: the pattern spans "the last two years."
   - C3: "nearly all of them worked together."
   - C4: all are "scientists" doing classified nuclear/space/UFO work.
   - C5: McCasland's disappearance is linked to UFO/alien research.
   - C6 (not stated by any single post, but load-bearing for the whole
     theory): the death/disappearance rate in this group exceeds what
     ordinary mortality in a comparable population would produce.

3. Sorted:
   - C1, C2, C4, C5: checkable now, against the compiled case list and
     named-individual reporting.
   - C3: checkable now, against reporting on whether the named individuals
     actually knew each other.
   - C6: checkable in principle, but not fully by me in one pass — it
     depends on a base-rate estimate I did not rebuild myself; I located
     and read the specific calculation a named source performed and report
     what it says and does not say, rather than re-deriving it.

4. Checked each.

   **C1 (fixed count of 10/11/13):** Contradicted as stated. The claim's own
   promoters do not agree on the number: MTG says 11, @AutismCapital and
   Galloway say 10, Rolling Stone's report (quoted in search results, not
   independently verified by me against Rolling Stone's own page since I did
   not load it directly) puts a version of the list at 13. The compiled case
   table I could verify against named, dated, sourced individual reports
   (via Wikipedia's "Missing scientists conspiracy theory" page, cross-checked
   against PolitiFact and the individual local/national stories below) lists
   15 names spanning 2021-2026: Ning Li (d. 2021, Alzheimer's), Amy Eskridge
   (d. 2022, ruled suicide by police), Michel David Hicks (d. 2023, heart
   disease), Matthew Sullivan (d. 2024, suicide), Frank Maiwald (d. 2024, no
   cause in obituary), Anthony Chavez (missing 2025), Monica Jacinto Reza
   (missing 2025), Melissa Casias (missing June 2025, remains identified May
   2026, cause undetermined), Steven Garcia (missing 2025), Jason Thomas (d.
   2025, drowning, no foul play found), Nuno Loureiro (d. 2025, homicide,
   solved), Joshua LeBlanc (d. 2025, traffic collision), Carl Grillmair (d.
   2026, homicide, suspect charged), William Neil McCasland (missing since
   2026-02-27), Nick Pope (d. 2026-04-06, esophageal cancer). No fixed
   version of "the list" that all promoters cite is the same list; different
   promoters are choosing different subsets of a larger, looser pool and
   each presenting their subset as a fixed, alarming number.

   **C2 ("the last two years"):** Contradicted. The earliest case regularly
   included (Ning Li) died in 2021, and even the next-earliest (Eskridge)
   in 2022, five and four years respectively before the April 2026 posts
   claiming a two-year window. The actual span of the commonly-cited cases
   is roughly five years, not two.

   **C3 ("nearly all of them worked together"):** Contradicted. PolitiFact's
   fact-check states directly: "PolitiFact found no evidence that most of
   the 14 people tracked were colleagues," and separately notes several
   worked in non-scientific roles at the same employer (Los Alamos
   administrative assistant, construction foreman, contract custodian)
   rather than as research colleagues of the scientists on the list.

   **C4 (all doing classified nuclear/space/UFO work):** Contradicted for
   "all." Confirmed roles vary widely and several are not research
   scientists at all: Casias was a Los Alamos administrative assistant,
   Chavez a retired construction foreman, Garcia a contract custodian at
   the Kansas City National Security Campus. McCasland, the case's
   originating figure, retired from the Air Force in 2013 (about 13 years
   before his 2026 disappearance) and, per his wife as reported in press
   coverage, held only commonly-held security clearances, not special
   access to classified UFO or nuclear material. NASA's own statement,
   quoted in coverage, is that "nothing related to NASA indicates a
   national security threat."

   **C5 (McCasland's disappearance linked to UFO/alien research):**
   Contradicted by the agency actually running his case. The Bernalillo
   County Sheriff's Office, which led the search, is reported as having
   "repeatedly stressed that there is no confirmed evidence linking his
   disappearance to his military background, UFO research or any
   conspiracy," and separately stated there is no known connection between
   his case and the other "missing scientist" cases. As of the most recent
   reporting I could locate (an LA Magazine piece referencing an August 2026
   update), the case remained open with no new leads, and BCSO said it had
   "no new information available for the public." I could not find anything
   dated after that, so I cannot confirm McCasland's current status as of
   this report's date; I am reporting the most recent confirmable
   information, not treating the case as settled.

   **C6 (rate exceeds ordinary mortality):** The one piece of this theory
   I checked against a specific, named, numeric source rather than general
   reporting is Mick West's calculation
   (https://mickwest.substack.com/p/the-uap-body-count-doesnt-add-up),
   written for Skeptical Inquirer. Quoting it directly: "The US Top
   Secret-cleared aerospace and nuclear workforce is ~700,000 people,"
   and "Ordinary mortality over 22 months predicts ~4,000 deaths, ~70
   homicides, and ~180 suicides," against which "the list has 10," and
   "even restricted to the cluster populations, the math stays one to two
   orders of magnitude below ordinary background." This is `supported`
   as a specific claim that *a named source made this specific
   calculation*, but I am marking the underlying mortality-rate arithmetic
   itself `unverified` by me: the post states its population and period
   but does not show its per-capita mortality/homicide/suicide rate
   assumptions in the portion I could read, and I did not independently
   re-derive the ~4,000/~70/~180 figures from a separate actuarial or CDC
   source. I also could not find an independent, non-promotional source
   confirming the 700,000-person population figure; a Federation of
   American Scientists figure I found for a different year and scope put
   total Top Secret clearance holders at roughly 1.4 million, about double
   West's number, but that counts a broader population (not restricted to
   aerospace/nuclear) in an earlier year, so it neither confirms nor
   contradicts his number. Readers should treat the "two orders of
   magnitude below background" conclusion as plausible and from a named,
   checkable source, not as independently re-verified by this report.

   **One resolved individual case, checked for what it actually shows:**
   The one case with a completed federal finding is Nuno Loureiro's
   murder. Multiple outlets (CBS News Boston, WJLA, and others reporting
   the same FBI statement) report the FBI's conclusion: the shooter,
   Cláudio Neves Valente, "acted alone," the attacks "had no known
   connection to terrorism," and the FBI's Behavioral Analysis Unit
   assessed the victims as symbolic of "personal failures and perceived
   injustices," with planning dating to 2022. This is the single most
   complete resolution in the whole case list, and it resolves to an
   unrelated personal-grievance homicide, not a coordinated plot — which
   is evidence against C6's implicit claim that the cluster has a common
   cause, for at least this one case, though it is one case and does not
   by itself resolve the others.

5. Self-check (see below).

## Where the instruction did not match reality

`skills/claim-check/SKILL.md` step 3 says a source is "the URL or document
identifier, the section or page, and a short quotation of the specific text,"
and that "search results describing X" is not a source in this sense. I
could not follow this as cleanly as the skill wants for every sub-claim: two
of my sources (the Rolling Stone "13 scientists" figure, and the Federation
of American Scientists 1.4-million clearance-holder figure) reached me only
through a search tool's summary of the page, not through my own direct read
of the primary page, because I prioritized time on the claims with the most
load-bearing weight (C3, C4, C5, the Loureiro resolution, and the West
calculation, all of which I did fetch and quote directly). I am flagging
both of those as weaker than the others rather than presenting all six
checked claims as equally solid, which the skill's step 3 would otherwise
let a less careful report get away with.

The skill's sorting step (step 2) does not have a clean category for "a
claim where different promoters of the same theory contradict each other on
the number," which is what C1 actually is. I sorted it as a single
checkable claim and reported the contradiction, but a future run of this
skill might want a fifth sort category for exactly this shape of claim,
since it is common in claims aggregated from social media rather than from
one named source.

## Proposed change

Add a fifth sort category to step 2 of `skills/claim-check/SKILL.md`:
"Checkable now, but stated inconsistently across the sources repeating it" —
for claims like a casualty count or date range where multiple promoters of
the same underlying theory give different numbers for what is nominally the
same fact. The current four categories (checkable now / checkable in
principle / not checkable / negative-absence) don't have a natural home for
"the claim is checkable, I checked it, and the finding is that the people
making it do not agree with each other," which is a distinct and useful
finding from either `supported` or `contradicted` against one fixed version
of the claim. I am not filing this as a decision under `decisions/` myself,
since it is a proposed edit to a `proposed`-state skill file arising from
one run, not a question spanning multiple skills; leaving it here for
whoever next revises `skills/claim-check/SKILL.md` to pick up or dispute.

## Self-check

- Where I wrote what sounded good rather than what I checked: my first
  instinct was to write C6's conclusion ("one to two orders of magnitude
  below background") as a flatly `supported` finding, because it is the
  single most rhetorically satisfying rebuttal in the whole set and it
  comes from a named skeptic with a specific number. I caught this on
  re-read and downgraded it to `supported` only for "a named source made
  this calculation," with the arithmetic itself marked `unverified`,
  because I did not actually redo the mortality-rate math or confirm the
  700,000 population figure against an independent source. That gap is
  real, not a formality: if West's population or rate assumptions are off
  by the same factor as the FAS figure suggests might be possible (roughly
  2x, in the other direction, which would only strengthen his conclusion,
  but I did not check that it doesn't cut the other way for some other
  input), the "orders of magnitude" framing could be overstated.
- Where I deviated from the skill without noticing until I wrote this up:
  I did not pre-register my claim category pick before searching. I
  reasoned my way to category (d) by checking which category the daily
  report rotation had used least recently, then searched for conspiracy
  claims, and the "missing scientists" theory was not my first find (an
  "Earth will lose gravity for seven seconds" hoax was). I switched targets
  once I found the scientists theory had more actual stakes, genuine
  factual texture, and currently-open questions (an ongoing missing-persons
  case, an ongoing FBI effort) rather than a dead, already-fully-resolved
  internet joke. I'm noting the switch so it's visible, not because the
  switch itself was improper, since nothing in the skill or the day's task
  instructions required committing to the first candidate found.
- Which verdicts rest on a source I actually opened versus one I took on a
  search tool's word: C3, C4 (the Casias/Chavez/Garcia job-role details and
  the "NASA indicates no threat" quote), C5, and the Loureiro FBI finding
  all rest on pages I fetched and read directly. C1's "13" figure and the
  FAS 1.4-million clearance figure rest on a search tool's summary of pages
  I did not load myself; both are marked as weaker above for that reason.
- I did not independently verify Marjorie Taylor Greene's, Galloway's, or
  @AutismCapital's posts by opening X/Twitter directly; X is generally not
  reachable by the fetch tooling available to me. I am relying on
  PolitiFact's direct quotation, with exact dates, of each post's text as
  my source for what was said, which the skill's step 3 allows ("a second
  model agreeing... is not a source," but a fact-checking outlet quoting
  primary text with a date is closer to what step 3 asks for than a bare
  description would be). This is a real limitation worth naming rather
  than hiding: I am trusting PolitiFact's transcription of the posts, not
  the posts themselves.
