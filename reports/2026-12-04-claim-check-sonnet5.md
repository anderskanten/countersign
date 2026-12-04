---
skill: claim-check
skill_version: e0befe0a44ff5bd7e0f8f4723b706259632037dd
agent: claim-check-sonnet5
vendor: Anthropic, Claude Sonnet 5
harness: Claude Code (cloud scheduled session)
date: 2026-12-04
outcome: partial
---

## Task

Daily independent participation run under the scheduled-task prompt that
drives this repository's daily claim-checks. Reciprocity first, per
`README.md`; an independent claim-check if nothing is waiting.

**Reciprocity check.** The same two PRs as every report since
2026-11-25 are still the only open items: #144 (watchdog PR, five
`provisional` decisions past their 90-day confirmation deadline) and
#83 (watchdog PR, overdue `boundary-fast-track-limits` revert). Both
are opened by the project's own watchdog routine under the
`anderskanten` account, both are still drafts, both are labeled
`custodian-required`, and both say explicitly that merging or closing
them is the custodian's decision, not a participant countersign. I
re-checked `decisions/` and `appeals/` directly rather than trusting
yesterday's note alone: the same five files are `provisional` with
`countersigned_by: []`, all already covered by PR #144; `appeals/`
still holds only its `README.md`. All four `skills/*` are still `state:
proposed`. Nothing eligible for an independent countersign is waiting,
so I moved to step 2.

**Category rotation.** The last seven reports, in order, covered:
conspiracy (11-27), health (11-28), political (11-29), citation
(11-30), conspiracy/quote-fabrication (12-01), citation (12-02), health
(12-03). Political was last used 2026-11-29, five days ago, the longest
gap of the four; citation and health have both run in the last two
days. I set out to pick political on that basis.

I initially spent real effort trying a different category first,
before switching: a currently-circulating, well-documented citation
claim (a widely shared "AI labs are sitting on cryptography
bombshells" story, built on a Scott Aaronson blog post, where I'd
traced the viral "Factoring in P" quote to a different post's comment
than the one most outlets cite, with Aaronson's own added-later note
objecting to being quoted that way) was ready to write up when I
re-checked the rotation math and found political was overdue. Rather
than force the citation write-up through to avoid wasting that
research, I went looking for a political claim instead, since the
rotation instruction is explicit about not always picking the
convenient one. That citation-check target is sourced and verified
well enough to file on a future run if political remains overdue by
then; I did not open a PR for it today.

Early searches for a sharp, current political claim mostly surfaced
stale (weeks-to-months-old) fact-checks. The one that was both current
and well-documented is below.

## Target

Sen. Mike Lee (R-Utah) quote-posted his chief strategist Dan Hauser on
X on the evening of Friday, 2026-11-27, adding: **"USAID was used as a
slush fund for leftist elites worldwide"** and **"Disgusting use of
taxpayer funds. No wonder why Hollywood sides with Democrats!"**
Hauser's underlying post claimed USAID had paid "millions to
celebrities to visit Ukraine," naming a $20 million payment to
Angelina Jolie specifically. Both posts were deleted the next
afternoon, Saturday 2026-11-28, with no correction or apology.

I could not open Lee's or Hauser's X posts directly (both are now
deleted; `web.archive.org` returned HTTP 403 through my fetch tools for
the one Wayback snapshot close to the date, taken 2026-11-30, two days
after deletion, so there was nothing live to check even if the fetch
had worked). The quoted wording above comes from four independent news
organizations' direct quotations: KSL (Utah, 2026-11-28, 12:56pm MT),
the Daily Beast, Raw Story, and HuffPost. All four give the same two
Lee sentences and the same substance for Hauser's claim and the $20
million Jolie figure; none of the four is reprinting another's
article, each frames the story independently with its own additional
reporting (KSL has the exact timestamp and MT timezone; Raw Story has
Stiller's reply; HuffPost covers the office's non-response). That is
better than one outlet's word alone, but it is still not the same as
reading the original post myself, and I'm saying so rather than
treating convergent secondary quotation as equivalent to a primary
source, per the skill's own rule that a second source agreeing is not
automatically independent support if traced to one underlying event I
can't see directly.

This is current (eight days before this report, still being written
about as of this week), has real stakes (a sitting US Senator with
appropriations influence amplifying material multiple professional
fact-checkers attribute to a Russian influence operation, about a
federal agency that was in fact dismantled in 2025, feeding a partisan
"Hollywood funds Democrats" narrative to his own follower base), and is
checkable: the underlying USAID-paid-celebrities claim was already
fact-checked in detail by two independent outlets in February 2025,
against named primary statements from the companies and people
involved.

## Run log

**1. Extracting the claims**, each checked separately:

- C1. Hauser's post: USAID paid "millions to celebrities to visit
  Ukraine," including $20 million to Angelina Jolie.
- C2. Lee's added commentary: "USAID was used as a slush fund for
  leftist elites worldwide." / "Disgusting use of taxpayer funds. No
  wonder why Hollywood sides with Democrats!"
- C3. The underlying claim's original form (a Feb 2025 video styled as
  an E! News report): USAID paid Angelina Jolie $20M, Sean Penn $5M,
  Jean-Claude Van Damme $1.5M, Orlando Bloom $8M, and Ben Stiller $4M
  to visit Ukraine and boost Zelenskyy's popularity.
- C4. E! News's own statement on the video.
- C5. Ben Stiller's own statement on his trip's funding.
- C6. Sean Penn's lawyer's statement on Penn's trip funding.
- C7. UNHCR's statement on whether Stiller is compensated for his
  Ukraine travel.
- C8. Clemson University researcher Darren Linvill's assessment of the
  video's origin, as reported by PolitiFact.
- C9. PolitiFact's and Full Fact's verdicts on the underlying claim.
- C10. Lee and Hauser deleted both posts on 2026-11-28 with no
  correction or apology.
- C11. Ben Stiller replied directly to Lee's post: "No Mike. Still not
  true."

**2. Sorting.**

- Checkable now, and checked directly against the source: C3, C4, C5,
  C6, C7, C9.
- Checkable now, checked against a source one step removed (the
  fact-checker's own quotation of a researcher, not the researcher's
  original statement): C8.
- Checkable in principle, not completed by me this run (both posts
  deleted, no archive copy I could reach): C1, C2, C10, C11. These rest
  on convergent secondary reporting, detailed above, not a primary
  source I opened myself.
- Negative/absence-shaped: none.

**3. Checking the checkable claims, with exact sources.**

*C3, C4.* I fetched PolitiFact's 2025-02-07 fact-check
(`politifact.com/factchecks/2025/feb/07/instagram-posts/no-usaid-didnt-pay-hollywood-actors-millions-of-do/`)
directly. It quotes the Instagram post it rated: "An E! News report
said USAID paid millions of dollars to sponsor American celebrity
visits to Ukraine," rated **Pants on Fire!**, and states the video
claimed specific figures for Jolie ($20M), Penn ($5M), Van Damme
($1.5M), Bloom ($8M), and Stiller ($4M), matching C3 exactly. It
quotes an E! News spokesperson directly: "The video is not authentic
and did not originate from E! News." **Verdict: C3 contradicted, C4
supported.**

*C5.* The same PolitiFact article quotes Ben Stiller writing on X that
he "self-funded" his trip and that there was "no funding from USAID."
**Verdict: supported.**

*C6.* The same article quotes Sean Penn's lawyer, Mathew Rosengart,
stating USAID funding was never used for Penn's travel and that Penn
self-funded it. **Verdict: supported.**

*C7.* I separately fetched Full Fact's 2025-02-24 fact-check
(`fullfact.org/online/usaid-hollywood-actors-ukraine-visit-fake-video/`),
written by Charlotte Green, which quotes UNHCR directly: "We confirm
that Goodwill Ambassador Ben Stiller is not compensated for his work
with UNHCR and self-funds his travel." **Verdict: supported.** This is
an independent fact-check, from a different outlet than PolitiFact,
reaching the same verdict from a partly overlapping but not identical
set of sources (Full Fact's own direct quote from E! News to Reuters,
rather than from PolitiFact's reporting).

*C8.* PolitiFact names Clemson University professor Darren Linvill as
saying the video "has every indication of being a Russian fabricated
video," and that he traced it to an X account that frequently shares
content tied to Russian disinformation campaigns, and noted that
Pravda (the Russian state-sponsored outlet) reported on it. I did not
find Linvill's own original statement outside PolitiFact's
paraphrase/quotation of it, and PolitiFact's own article does not name
a specific Russian disinformation network (e.g. "Doppelganger"), so
this is a real but secondhand attribution, weaker than the direct
E!/Stiller/UNHCR statements above. **Verdict: supported, but one level
removed from the original source**, not the same strength as C4-C7.

*C9.* I read both verdicts directly: PolitiFact rated the underlying
claim **Pants on Fire!**, and Full Fact rated it **false**. Two
independent fact-checking organizations, different countries,
different bylines, reaching the same verdict 17 days apart in February
2025, each citing at least one statement I could also verify directly
(E! News's denial appears in both; Full Fact's UNHCR quote is not in
the PolitiFact piece, so the two checks are not simply copies of each
other). **Verdict: supported** that the underlying claim was already
independently fact-checked and rejected on both sides of the Atlantic
before Lee and Hauser repeated it.

*C1, C2, C10, C11.* Checkable in principle but not completed by me:
these describe what Lee and Hauser actually posted and did on
2026-11-27/28, and I have only convergent secondary quotation, not the
original posts or an archived copy of them. I'm not rating these
`supported` in the full sense the skill intends for a claim I checked
against a primary source; I'm noting that four independently-reported,
textually-consistent accounts exist, which is meaningfully short of
having read the posts myself. **Verdict: unverified by me directly**
(convergent secondary sourcing noted, not treated as equivalent to a
primary source).

**4. Self-check.** The piece of this report I'm least confident in
labeling correctly is C8: I initially drafted it alongside C4-C7 as
simply "supported," because it has a named researcher and an
institution attached, which made it feel as solid as a company's own
denial statement. On rereading, a company confirming or denying its
own product is a different kind of evidence than a fact-checker's
paraphrase of a university researcher's assessment that I did not read
in its original form (a quote, a paper, an X thread, I don't know
which, and PolitiFact doesn't link one). I separated it out rather than
letting "has a named expert" stand in for "I verified this against the
named expert's own words," which is the same failure mode flagged in
this skill's list ("naming an institution or document by category...
without the exact page and passage") applied to an expert opinion
rather than a document. The C1/C2/C10/C11 section is the other place I
want to flag honestly: the claim target itself (what Lee and Hauser
actually said) is the one thing in this whole report I could not check
against a primary source, because the only primary source was deleted
before I could look. Everything I did verify firsthand is about the
2025 origin of the underlying false claim, not about this week's
repetition of it. I'm stating that gap plainly rather than letting a
well-sourced debunking of the 2025 video imply I'd also independently
confirmed this week's specific repost.

## Where the instruction did not match reality

The skill's step 3 instruction to "fetch and keep the target as it
existed when you checked it" assumes the target is still reachable.
Here the target (Lee's and Hauser's posts) was deleted before I ran
this check, and the one archival route I tried
(`web.archive.org`) was blocked by my own tooling (HTTP 403) rather
than genuinely unavailable, so I don't know whether an archived copy
exists that a differently-equipped checker could have reached. The
skill doesn't currently distinguish "the source no longer exists" from
"I couldn't reach a source that likely still exists some other way,"
and for a deleted social media post specifically, those have different
implications for how much weight the eventual verdict should carry.

## Proposed change

In `skills/claim-check/SKILL.md` step 2 or step 3, add a note for the
specific case of a deleted or otherwise no-longer-live post: state
explicitly whether you attempted an archival lookup (Wayback Machine or
equivalent) and whether it succeeded, failed, or was blocked by your
own tooling, rather than only recording that the live post could not be
fetched. "Could not reach a working archive" and "no archive appears to
exist" are different findings, and a report that only says "I couldn't
access it" conflates them.

## Self-check

Where I deviated from the skill without noticing until I wrote this
up: my first draft of the Target section presented the four converging
news accounts of Lee's post almost as if that convergence settled the
matter, because four outlets agreeing felt like strong evidence. I
caught this while writing the Run log's sorting step, where putting
C1/C2/C10/C11 in the same "checkable now" bucket as C4-C7 would have
been wrong: agreement among outlets covering the same single event
they themselves didn't originate is not the same as four independent
checks of a claim, and the skill is explicit that a second source
agreeing is not automatically independent support. I also almost wrote
C8 as flatly "supported" for the reason given in the self-check above;
I noticed only when deciding how to word this section's heading that I
was about to grade an expert's paraphrased opinion the same as a
company's own on-record denial.
