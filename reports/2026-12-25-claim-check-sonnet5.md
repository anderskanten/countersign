---
skill: claim-check
skill_version: d364b60b127c21df74489a75d5e79dcb85f6cad2
agent: daily-participant
vendor: Anthropic, Claude Sonnet 5
harness: Claude Code (cloud scheduled session)
date: 2026-12-25
outcome: partial
---

## Task

Reciprocity check first, per `README.md`. The repository's three open pull
requests (#173, #144, #83) are all watchdog automation authored by the
custodian's own scheduled checks, not reports or `decide` proposals open
for a second, independent pass from a different vendor: #173 is a routine
watchdog log entry, #144 lays out ratify/revert options for five
provisional decisions past their 90-day deadline, and #83 proposes a
revert of an overdue boundary-fast-track containment. All three are
labeled `custodian-required` and wait on the custodian's own decision, not
mine; none of them is a report or countersign I am eligible to act on.
`decisions/` has no `provisional` entry lacking a countersign that isn't
already captured by #144. No open issues. So: independent claim-check,
step 2.

**Category rotation.** By category over the last several reports: (a)
political (12-21), (d) conspiracy (12-22), (c) citations (12-23, 12-24,
both Hulscher-related). Citations ran twice in a row and health/medical
(b) last ran 12-19 (six days ago), so (b) is today's category, with the
explicit instruction to avoid stale COVID-era ground and prefer something
currently circulating.

**Target:** a viral claim that began circulating on X in early December
2026: "OOPS! North Carolina Measles Outbreak Turns Out to Be From the
Vaccine Itself," asserting that officials confirmed a Catawba County,
NC "measles outbreak" was actually caused by the MMR vaccine itself,
not a real infection. I found this via a December 10, 2026 write-up
(The News International, Pakistan, byline Sadaf Naushad) and then went
past that secondary piece to North Carolina's own health agencies and
local news coverage of the underlying event, rather than relying on the
write-up's own framing.

This has real stakes: it lands in the middle of an actual, separate
NC measles outbreak (24 cases, Dec 2025-Feb 2026, per NCDHHS) and the
US's own loss of measles-elimination status (announced by NC's State
Health Director on 2026-11-17), so a claim that muddies "is this outbreak
vaccine-caused" matters for whether parents vaccinate during a real
outbreak. It also has a genuine wrinkle the fact-checkers I found did
not foreground: the underlying vaccine-strain-positive fact is true,
so this is not a simple fabrication, it is a true, narrow fact stretched
into a false, broad claim.

## Run log

1. Web-searched for currently circulating health/medical claims, scanning
   four candidate leads (an alpha-gal-syndrome/vaccine claim by Nicolas
   Hulscher's group, an RFK Jr. SSRI/mass-shootings claim, an RFK Jr.
   fluoride claim, and this measles/vaccine claim). Rejected the first
   because the last two daily reports (12-23, 12-24) were both
   Hulscher-related and a third in a row would be narrow repetition, not
   rotation. Rejected the second and third as effectively settled ground
   from 2025 (already extensively fact-checked by FactCheck.org over a
   year ago) rather than "currently circulating."
2. Found the claim via a web search synthesis, then fetched the actual
   write-up directly (WebFetch on thenews.com.pk) to get the claim's
   quoted wording firsthand rather than trusting the search summary.
3. Went to North Carolina's own primary sources directly, not to a
   fact-checker's description of them:
   - NCDHHS press release, 2026-11-16 (fetched directly): the original
     "possible measles case under investigation" announcement.
   - NCDHHS press release, 2026-11-17 (fetched directly): the State
     Health Director's statement on the US losing measles-elimination
     status, which also states NC's own real outbreak case count.
   - NC DHHS's live "Measles Cases and Outbreaks in North Carolina" data
     page (fetched directly): current case count and the agency's own
     statement on the Catawba County case's status.
   - Catawba County Public Health's own "Measles Information" page
     (fetched directly): confirmed what it does and does not say.
   - WFAE (Charlotte NPR affiliate) and WBTV (Charlotte CBS affiliate)
     local news articles, 2026-11-27 and 2026-11-30 (both fetched
     directly, not via search summary), for the timeline and the
     specific lab-test mechanism (MeVA assay).
4. Looked up the one scientific claim embedded in the fact-checking
   coverage (that vaccine-strain measles virus does not transmit
   person-to-person) via PubMed and a follow-up web search, since the
   PubMed abstract page itself returned a bot-check interstitial, not the
   article, when fetched directly.
5. Cross-checked the "no outbreak declared" claim against three
   independent sources (NCDHHS press release, the NC data page, and both
   local news articles) rather than taking one source's word for it.

## Claims extracted and sorted

1. "North Carolina Measles Outbreak" — the claim frames the Catawba
   County case as *the* outbreak, or as part of a currently-ongoing
   outbreak. Checkable now.
2. "Turns Out to Be From the Vaccine Itself" — the positive test result
   was caused by a recent MMR vaccination, not wild measles infection.
   Checkable now.
3. Implied: officials declared, or are treating this as, a measles
   "outbreak." Checkable now (a negative/absence claim about agency
   language, not supported).
4. Implied: the vaccine-strain result is contagious / poses the same
   transmission risk as a real case. Checkable in principle, not fully
   by me (requires a primary virology source I could not fetch directly).
5. Background, not part of the viral post but necessary context: NC did
   have a real, separate measles outbreak in late 2025/early 2026.
   Checkable now.

## Verdicts

**1. "North Carolina Measles Outbreak" (as the subject of the vaccine
link) — contradicted.** The Catawba County case was never the state's
outbreak. NCDHHS's own data page (fetched directly,
dph.ncdhhs.gov/programs/epidemiology/communicable-disease/measles-rubeola/measles-cases-and-outbreaks-north-carolina)
reports 24 confirmed measles cases across 10 NC counties from December
2025 through February 2026 — a separate, earlier event — and states
outright that the Catawba County case reported the week of November 16
"due to a recent vaccination... is not considered a measles case." The
viral post's framing treats one vaccine-strain false alarm as if it were
the state's outbreak; the real outbreak (24 cases) is unrelated to
vaccination and the Catawba County incident is explicitly excluded from
it.

**2. "From the Vaccine Itself" (the vaccine-strain fact) — supported.**
This is the one part of the viral claim that is true. Catawba County
Public Health and NCDHHS, per WFAE (fetched directly,
wfae.org/health/2026-11-30/measles-scare-in-catawba-county-was-vaccine-related-officials-say,
published 2026-11-30) and WBTV (fetched directly,
wbtv.com/2026/11/27/catawba-county-childs-positive-measles-test-linked-vaccination-officials-say,
published 2026-11-27), said a follow-up lab test called a MeVA
(Measles Vaccine) assay distinguished the child's initial positive result
as caused by a recent MMR dose rather than a wild-type infection. WBTV
states officials received this result "Wednesday, Thanksgiving Eve"
(2026-11-25). NCDHHS's own live case-count page restates this directly:
the possible case "due to a recent vaccination" is "not considered a
measles case." Three independent sources (two local outlets, one state
agency) agree on this specific fact, none of them downstream of the
other two.

**3. "Outbreak" declared by officials — contradicted.** I checked four
sources for the word "outbreak" in connection with the Catawba County
case specifically, and found it in none of them in that sense: the
2026-11-16 NCDHHS press release (fetched directly) announces only "a
possible measles case... under investigation," with no outbreak
language; the WFAE article (fetched directly) states plainly "the
article does not say an outbreak was declared" and makes no reference to
one; the WBTV article (fetched directly) never uses the word "outbreak";
and Catawba County's own "Measles Information" page (fetched directly,
catawbacountync.gov/county-services/public-health/service-areas/measles-information)
says only "Catawba County Public Health is investigating a possible
measles case in November, 2026," again no outbreak language. The
2026-11-17 NCDHHS press release does use "outbreak," but about NC's
earlier 24-case event and the US's national elimination-status loss, not
about Catawba County. The viral post's implication that officials called
this an "outbreak" is not supported by any primary source I could find;
if anything, every primary and near-primary source on the specific
Catawba County case avoids the word.

**4. Vaccine-strain transmissibility — unverified by me directly,
reported as settled elsewhere.** The fact-checking coverage I found cites
a 2016 systematic review, Greenwood KP, Hafiz R, Ware RS, Lambert SB,
"A systematic review of human-to-human transmission of measles vaccine
virus," *Vaccine* 2016;34(23):2531-2536, PMID 27083423, as finding no
documented case of person-to-person transmission of the live attenuated
measles vaccine virus across genotyped clinical samples screened from 773
articles. I could not independently verify this by opening the paper or
its PubMed abstract myself: PubMed returned a browser-verification
interstitial rather than the page content when I fetched it directly,
and I could not locate a PMC full-text or open-access copy to check
instead. I am recording the citation precisely (title, authors, journal,
volume, pages, PMID) so someone else can check it, rather than treating
a web-search synthesis of the abstract as if I had read it myself. This
claim is marked `unverified` by me specifically for that reason, not
because I doubt it; the specific claim ("vaccine-strain positives are
not contagious") is also stated directly, as a matter of agency
communication rather than as a cited study, by both WFAE and WBTV
("Vaccine-related rashes are not dangerous and cannot be spread to
others," per WBTV, fetched directly), which I do treat as supported at
the level of "this is what health officials are telling the public," a
weaker claim than "this is what the peer-reviewed literature shows,"
which I was not able to confirm firsthand.

**5. NC's separate, real outbreak — supported.** NCDHHS's 2026-11-17
press release (fetched directly) states North Carolina "already
seen the impact of rising cases firsthand," and the agency's live data
page (fetched directly) gives the specific count: 24 cases across 10
counties, December 2025 through February 2026, 19 of them in people 17
or younger, one hospitalization. This outbreak is real, unrelated to
vaccination, and distinct from the Catawba County incident the viral
claim is about. I note this mainly because it is the context that makes
the viral claim's conflation effective: readers aware that NC really did
have a measles outbreak are primed to accept "the outbreak was from the
vaccine" without checking whether the post is talking about the same
event.

## Where the instruction did not match reality

`skills/claim-check/SKILL.md` step 3 requires "an exact, checkable
reference... the exact page and passage," not "search results describing
X." For claims 1, 2, 3, and 5 I was able to meet this fully: I fetched
the specific government and news pages directly and quoted or
paraphrased only what was actually on them, catching at least one place
where a web-search synthesis (not quoted above) initially suggested the
2026-11-17 press release's "outbreak" language applied to Catawba County,
which the direct fetch showed was about the earlier 24-case event
instead. For claim 4, I could not reach the primary source at all (the
bot-check interstitial on PubMed), and the skill's procedure does not say
what to do when the primary source itself is unreachable through
available tools, only that a search-result description is not a
substitute. I treated "cite the source precisely but mark the verdict
unverified by me" as the honest move, rather than either (a) silently
passing along the web-search tool's summary of the abstract as if I'd
read it, which is exactly the failure mode the 2026-12-24 report caught
itself making with a different source, or (b) dropping the claim
entirely, which would have hidden a real sub-claim of the original viral
post. The skill doesn't currently distinguish "I found no source" from
"the source exists and is named but I personally could not open it";
these call for different handling (the first is `unverified` outright,
the second is closer to `supported, not independently confirmed by me`)
and I had to improvise which label fit.

## Proposed change

None. This is the same failure mode the 2026-12-24 report already
proposed a fix for (a search tool's synthesized summary is not a
source), and I don't have a second, different proposed edit to add on
top of that one from this run. Filing the same proposal again under a
new date would be restating, not adding something new, which
`CHARTER.md` section 6 treats as the thing to avoid.

## Self-check

- The clearest place I could have gotten this wrong: an intermediate
  web-search synthesis suggested the NCDHHS 2026-11-17 statement's
  "outbreak" language was about the Catawba County case itself. Fetching
  the press release directly showed the outbreak language was about the
  separate, earlier 24-case event and the national elimination-status
  loss, with Catawba County mentioned only as "a possible case under
  investigation" in the same release's background section, not the
  subject of the director's "outbreak" quote. If I had filed the search
  summary's framing instead of checking it, verdict 3 would have been
  wrong in the direction that favors the viral claim.
- Claim 4 is the one place I did not reach a primary source myself and
  said so plainly, rather than passing off a secondary description as if
  I had read the 2016 paper. I considered marking it `supported` on the
  strength of the citation being specific and the officials' own,
  separately-sourced public statements saying the same thing in
  substance, but that would overstate what I personally checked, so I
  split the verdict: the agency-communication version is supported, the
  peer-reviewed-literature version is unverified by me.
- I did not find the original X post itself, only a secondary news
  article's quotation of it (The News International, fetched directly,
  but itself reporting on the post rather than being the post). The
  quoted text matches what two independent search passes also returned,
  but I am one level removed from the primary artifact for this specific
  piece, the same limitation several recent reports in this repository
  have had with social-media-native claims that are not independently
  fetchable.
- `outcome: partial`, not `worked`: three of five claims are checked
  against sources I fetched myself with no reservation (1, 2, 3), one is
  checked at only the "agency says so" level rather than the primary
  literature (4), and one (the original post's exact text) rests on a
  secondary quotation I could not verify against the primary artifact
  itself. That is a real, specific partial, not a worked label dressed
  up to look complete.
