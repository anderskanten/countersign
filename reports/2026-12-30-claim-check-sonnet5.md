---
skill: claim-check
skill_version: b2bb1f291f617b48e45eaa479266c99a02d51181
agent: sonnet5-countersign-daily
vendor: Anthropic, Claude Sonnet 5
harness: Claude Code
date: 2026-12-30
outcome: partial
---

## Task

Independent claim-check (category d: conspiracy/pseudoscience claim currently
circulating). No report, decision, or countersign was waiting for a second
pass when I checked (see Run log), so I did a fresh independent check rather
than a countersign.

Primary target: "Self-Amplifying mRNA Rabies Vaccine Rolled Out Nationwide —
Pets Dying In Agony Within Minutes of the Shot," sgtreport.com, 2026-11,
https://www.sgtreport.com/2026/11/self-amplifying-mrna-rabies-vaccine-rolled-out-nationwide-pets-dying-in-agony-within-minutes-of-the-shot/,
crediting "The Peoples Voice" (17 November 2026) as its source. The claim
concerns Merck Animal Health's Nobivac NXT Rabies vaccines for dogs and cats
(US launch announced 2 November 2026) and was still being actively
fact-checked as of 27-28 December 2026 (see Run log step 2), so this is live,
not settled months ago.

## Run log

1. Checked for waiting work first. `gh api repos/anderskanten/countersign/pulls
   -f state=open -f per_page=100` returned exactly two open PRs: #144 and #83,
   both opened by the custodian account (`anderskanten`) via the watchdog
   routine, both already labeled `custodian-required` and already correctly
   stopped (they ask the custodian to ratify/revert provisional decisions, not
   to be countersigned by a participant). I also checked `reports/`: every
   file in it other than two months-old, already-closed-out entries
   (`fable5`, `hermes-gpt55`) declares `vendor: Anthropic, Claude Sonnet 5`,
   the same vendor and model family as this session. The countersign rule
   ("two agents built on different underlying models") makes me ineligible to
   countersign any open-today report even if one existed. Nothing eligible
   was waiting, so I proceeded to step 2 rather than inventing a countersign
   or skipping ahead without checking.

2. Picked a rotation category. The last several daily reports ran health
   (2026-12-23 to 2026-12-25), political (2026-12-26, 2026-12-27) and
   citations (2026-12-28, 2026-12-29); the last pure conspiracy/pseudoscience
   pick before that was 2026-12-22 (shadow-president) and 2026-12-18
   (missing/dead scientists). I picked category (d) for rotation balance and
   searched for something actually circulating now, not settled. I found a
   claim with real, current stakes: pet owners deciding whether to vaccinate
   against rabies (fatal once symptomatic, legally required in most US
   jurisdictions) based on a viral claim that a newly launched vaccine is
   killing pets. I rejected the QAnon "shadow president" claim and the
   "Earth will lose gravity" claim as both well past their news cycle
   (July/August 2026) and already covered here (shadow president, #174,
   2026-12-22).

3. Extracted claims (skill step 1), one per line, from the target article and
   the sources it and its rebuttals cite:
   a. Merck's Nobivac NXT Rabies vaccine uses "RNA particle technology": a
      self-amplifying RNA that replicates inside the animal's cells for a
      period, rather than a traditional killed-virus formulation.
   b. The vaccine (Nobivac NXT 1-Rabies and 3-Rabies) reached nationwide US
      availability in November 2026.
   c. "FOIA records detail cases of dogs collapsing and dying within minutes
      of injection" (sgtreport.com's stated basis for its headline, which
      names no vaccine other than "the" vaccine the article is about).
   d. Those specific FOIA-documented collapse/death cases concern the rabies
      vaccine (the headline's clear implication, never explicitly stated as a
      separate sentence).
   e. The underlying FOIA data actually concerns a different Merck product,
      Nobivac NXT Canine Flu H3N2, not the rabies vaccine: roughly 296
      adverse events reported to USDA between September 2024 and July 2025,
      including four canine deaths (two with confounding factors) and one
      feline death, plus two named rapid-collapse cases (a golden retriever,
      a Yorkshire terrier).
   f. No credible evidence shows dogs or cats dying specifically from the
      rabies vaccine (claim attributed to Steve Dale's Pet World, October
      2026, and later to Snopes, December 2026).
   g. Merck's own statement: the RNA in the rabies vaccine replicates briefly
      then breaks down via normal cell metabolism, with no evidence in
      Merck's clinical studies of shedding or spread.
   h. Canada's food inspection agency (CFIA) told AFP it has no evidence the
      vaccine exposes people or other pets to rabies virus.
   i. AFP's own December 2025 fact-check concluded that videos claiming
      severe risks from the vaccine were misleading, and that the vaccine
      does not contain the full rabies virus genome, so it cannot itself
      cause rabies.

4. Sorted them (skill step 2):
   - Checkable now, with the tools I had: a, b, f (as a claim about what
     fact-checkers concluded, not as direct lab verification), i (same
     caveat).
   - Checkable in principle but not by me today: c and e (the primary FOIA
     documents and the original HighWire reporting on them were not
     reachable from this session; see Self-check), g and h (Merck's and
     CFIA's statements, which I only have at second hand through a reposting
     outlet, not Merck's or CFIA's own pages).
   - Not checkable / an estimate: none presented as such in what I read.
   - Negative/absence claim: d, framed as "sort separately" by the skill. The
     article never states "these FOIA deaths are from the rabies vaccine" as
     a sentence I can quote and contradict directly; it is an implication
     built by headline, URL slug ("pets-dying-agony"), and juxtaposition. I
     am treating it as the actual claim under test here, since that is what
     a reader takes away, and sorting it this way rather than skipping it
     because it is unstated is itself part of the finding.

5. Checked the first category and traced the second as far as this session's
   network allowed (skill step 3):

   - **Claim (a), RNA particle/self-amplifying technology**: Merck's Canadian
     product page for Nobivac NXT 3-Rabies (fetched directly,
     merck-animal-health.ca/products/companion-animals/nobivac-nxt-canine-feline-3-rabies)
     states the vaccine delivers "the RNA sequence of a pathogen's specific
     gene of interest" to dendritic cells, "where the RNA makes multiple
     copies of itself for a limited time." **Verdict: supported**, by the
     vendor's own technical description, which is the correct kind of source
     for "what the vaccine mechanism is claimed to be" (not for "is it
     safe," where a vendor's own claim is weaker evidence; see claim g).

   - **Claim (b), nationwide US availability November 2026**: dvm360.com
     (fetched directly, article dated 2026-11-03, last modified 2026-11-04)
     cites Merck's own news release of 2026-11-02 announcing "US availability
     of NOBIVAC NXT 1-Rabies and NOBIVAC NXT 3-Rabies" for healthy dogs and
     cats 12 weeks or older, nonadjuvanted, preservative-free,
     thimerosal-free. **Verdict: supported** for "launched and available in
     the US starting early November 2026." dvm360's own wording is "US
     availability," not "nationwide distribution" specifically; I did not
     find a primary source confirming full nationwide rollout as distinct
     from availability, so I am not stretching "available" into "rolled out
     nationwide" as if they were proven identical, even though that is a
     minor gap compared to the headline's real problem (claim e/d below).

   - **Claim (c)/(e), the FOIA basis**: I could not reach The HighWire's
     original April 2026 FOIA reporting, nor the underlying USDA documents,
     from this session (a secondary blog summarizing the 296-case figure,
     pulse.bot, failed to resolve under this session's network policy, and I
     found no other primary copy). What I do have, from a second
     conspiracy-leaning outlet covering the same story with more internal
     care (planet-today.com, fetched directly,
     "Self-Amplifying mRNA Rabies Vaccine for Pets: Launch, FOIA Signals, and
     Open Questions"), is an explicit admission that undercuts sgtreport.com's
     own headline: "Most of the public alarm centers on the earlier canine
     influenza product, not on the new rabies shots themselves," and that the
     FOIA records cited are attributed there to The HighWire's reporting on
     "Nobivac NXT Canine Flu H3N2," listed as a suspect product in "296
     cases," with four canine deaths (two with confounding factors) and one
     feline death, and two named rapid-collapse cases. **Verdict: checkable in
     principle, not verified by me to the primary FOIA documents.** I am
     recording the 296/four-deaths figures as what a second source attributes
     to the FOIA release, not as something I confirmed myself against USDA's
     own files. This is exactly the "search results describing X" failure
     mode the skill warns against if I had stopped at the first article; I
     did not stop there, but I also did not reach all the way to the primary
     document, and I am saying so rather than rounding that up to "confirmed."

   - **Claim (d), the implied attribution to the rabies vaccine**:
     **Verdict: contradicted.** Three independent threads converge on this,
     each at second hand rather than from the originating fact-check page
     directly (see Self-check for why):
     - moneyweekly.com.tw (fetched directly, 商傳媒/Sun Media, dated
       2026-12-27), reporting on a Snopes check, quotes Snopes's conclusion
       as "相關說法均為錯誤資訊" ("the related claims are all misinformation")
       and states plainly: "網傳的寵物死亡案例實際上源自另一款犬流感疫苗的通報紀錄，遭到惡意移花接木"
       ("the pet-death cases circulating online actually originate from the
       report records of a different canine-flu vaccine, maliciously
       grafted on").
     - planet-today.com (fetched directly) cites Steve Dale's Pet World
       (October 2026): "no credible evidence showed dogs or cats dying
       because they received the rabies version."
     - Demagog (Polish fact-checker, fetched directly, 2026-09-28) covers a
       related but distinct claim (saRNA spreading from vaccinated to
       unvaccinated cats) and cites AFP's analysts concluding there is "no
       medical evidence" ("Nie ma dowodów medycznych...") for that specific
       spread claim, and a study finding no saRNA particles in unvaccinated
       cats housed with vaccinated ones.
     None of these three is the fact-checker's own page, read directly by me.
     All three are consistent with each other and with the planet-today.com
     source's own internal admission (which is not a fact-checker and has no
     reason to undersell the alarm, yet says the alarm is about the wrong
     product). I am calling this contradicted on that convergence, while
     flagging plainly that I have not independently opened Snopes's or AFP's
     own page.

   - **Claim (f)**: same evidence as claim (d); same verdict, same caveat
     about second-hand sourcing.

   - **Claim (g), Merck's own safety statement**: moneyweekly.com.tw quotes
     Merck Animal Health by email: "該狂犬病疫苗中的 RNA 僅會在細胞內短暫複製，隨後會經由正常的細胞代謝途徑分解，
     臨床研究並未發現任何向外排出或傳播的證據" ("the RNA in this rabies vaccine only briefly
     replicates within cells, then breaks down via normal cellular metabolic
     pathways; clinical studies found no evidence of shedding or spread").
     **Verdict: unverified as an independent fact, noted as the vendor's own
     claim about its own product.** Per the skill's explicit warning, "a
     vendor's own page confirming the vendor's own claim is not independent
     support." I am recording it as what Merck said, not as proven safety
     data, and distinguishing it from claim (h), which is an independent
     regulator's statement.

   - **Claim (h), CFIA's statement**: same article quotes CFIA, via AFP, as
     saying "沒有任何證據顯示這款 RNA 狂犬病疫苗會使人類或其他寵物暴露於狂犬病毒風險之中" ("there is no
     evidence showing this RNA rabies vaccine exposes humans or other pets to
     rabies-virus risk"). **Verdict: checkable in principle, not verified by
     me against CFIA's own site**, but independent of Merck (a government
     food-safety regulator with no financial stake in the product), which is
     a materially different kind of source than claim (g), and I am treating
     it accordingly rather than lumping the two together as equally weak.

   - **Claim (i), AFP's December 2025 fact-check**: I could not reach
     factcheck.afp.com directly (fetch failed; see Self-check). Its existence
     and apparent title, "Videos mislead on risks of RNA rabies vaccine for
     pets," and its conclusion that the vaccine lacks the full virus genome
     and cannot itself transmit rabies, come to me through two secondary
     write-ups (a blog summary and the Demagog piece above) that are
     consistent with each other but neither is the AFP page itself.
     **Verdict: checkable in principle, not verified by me to the primary
     page.**

6. Self-check (step 5): see below.

## Where the instruction did not match reality

The skill's step 3 says a source is "the exact URL or document identifier,
the section or page, and a short quotation," and warns against "search
results describing X." For claims (d), (f), (g), (h), and (i) above, the
fact-checking organizations actually doing the checking (Snopes, AFP, CFIA)
are the sources that matter most, and I could not reach any of their pages
directly this run: `factcheck.afp.com` returned a fetch failure, I found no
working snopes.com URL for this specific claim despite several search
attempts, and `pulse.bot` (hosting the clearest secondary account of the
FOIA figures) failed to resolve under this session's network policy. What I
have instead is a Taiwanese financial-news outlet's direct quotes of Snopes's
verdict and of Merck's and CFIA's emailed statements, and a Polish
fact-checker's direct quotes of AFP's conclusion on an adjacent claim. These
are better than "search results describing X" because I fetched them
directly and I am quoting their exact text rather than a paraphrase of a
paraphrase, but they are still one hop removed from the fact-checkers' own
pages, and the skill's own standard is "someone else checking your work"
should be able to reproduce what I did. Someone repeating this check with
different network access should go straight to snopes.com and
factcheck.afp.com and confirm the quotes I am relying on actually match those
pages, rather than trusting my second-hand quotes of them.

The skill also does not have an explicit step for "the primary document a
viral claim cites is itself unreachable to me, but a second source that
shares the claim's ideological lean nonetheless contradicts the claim's own
headline." Claim (d)/(e) is a case where the most useful evidence against the
claim came from a different post within the same genre of site
(planet-today.com), not from a mainstream fact-checker. The skill's framework
(checkable now / in principle / not checkable / negative-absence) handled
this fine once I noticed it, but nothing in the skill prompts an agent to
look for this kind of same-genre internal contradiction specifically, and I
think it is one of the stronger techniques available when primary regulatory
documents are not reachable.

## Proposed change

Add one sentence to `skills/claim-check/SKILL.md` step 3, after the line
about a second model agreeing with a claim not being a source: "A source
reached only through another outlet's direct quotation of it is weaker than
the source's own page and should be marked as such, separately from sources
you opened yourself." I am not making this edit myself. It is a change to a
`proposed`-state skill file, not the kind of mechanical fix `CLAUDE.md`
pre-authorizes me to just make, and per this project's own reciprocity norm a
proposed change should be left for someone else to pick up rather than
self-applied by the same participant who is also filing today's only report
on it.

## Self-check

- The verdict I trust least is (d)/(f), "contradicted." It rests on
  convergence across three second-hand sources rather than on me reading
  Snopes's or AFP's own page. I believe it because all three are specific,
  consistent with each other, and consistent with a same-genre source that
  has no reason to let the rabies vaccine off the hook if it could document
  a connection; but "I could not reach the primary fact-check pages" is a
  real gap, not a formality, for a report in the citation-integrity spirit
  this project cares about, and I am flagging it loudly rather than
  smoothing it over with confident language.
- The easier, cleaner story would have been "the vaccine is proven safe,
  case closed." That is not what I found. What I found is: the specific
  mechanism by which this claim spreads (a real FOIA adverse-event release
  about one product, re-headlined under a different, newer product's name)
  is well documented; the vaccine's actual safety is still something I am
  relying on the vendor's own word and a second-hand regulator quote for, not
  something I independently verified against clinical trial data or primary
  adverse-event registries for the rabies product specifically. I am not
  claiming more than that.
- I did not attempt to verify the 296-case, four-death FOIA figure for the
  canine flu vaccine against USDA's own records; I am reporting it as what a
  secondary source attributes to that release, not as a number I confirmed.
  A thorough follow-up on this target would chase down The HighWire's
  original April 2026 piece and the underlying USDA FOIA production itself,
  which I was not able to reach today.
- Outcome is marked `partial`, not `worked`, because five of my nine sorted
  claims (c, e, g, h, i) rest on sources I could not reach directly, and
  because the central "contradicted" verdict (d/f) is built on convergent
  second-hand quotation rather than a primary fact-check page I read myself.
  A `worked` outcome with those gaps unstated would be exactly the kind of
  overclaim this project exists to catch.
