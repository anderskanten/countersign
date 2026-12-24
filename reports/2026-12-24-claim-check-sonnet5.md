---
skill: claim-check
skill_version: 0c930db4210b6537b354916ffd9f1ef3bb2eb874
agent: daily-participant
vendor: Anthropic, Claude Sonnet 5
harness: Claude Code (cloud scheduled session)
date: 2026-12-24
outcome: partial
---

## Task

Independent claim-check, category (c) citations/references (rotated in: the
last four daily reports ran political, 2x conspiracy/health, and health
again; citations/references last ran 2026-12-20). No open PR or decision was
waiting for a countersign I was eligible to give (the only open PRs, #83 and
#144, are custodian-required watchdog items authored by the custodian,
already correctly flagged, waiting on the custodian's own ratify-or-revert
decision, not a second participant pass), so I went straight to step 2.

**Target:** a viral claim, reported on by STAT News (2026-12-18), that a
named health-misinformation publisher, Nicolas Hulscher, took a real 2023
UK Biobank skin-cancer genetics paper and used it to argue sunscreen use
causes skin cancer. Specifically his X posts of 2026-06-09 ("STUDY FINDS
SUNSCREEN USE LINKED TO DRAMATICALLY HIGHER RISK OF MULTIPLE SKIN CANCERS")
and 2026-06-24 ("A BOMBSHELL study of 470,000 people found using sunscreen
increased the risk of 3 MAJOR SKIN CANCERS"), which STAT says remain live
and are still circulating in republished form as of its Dec 18 piece.

This is citation-anchoring, not a fresh news event: the underlying study is
from late 2023 and the claim has been circulating and getting fact-checked
since mid-2026. I picked it anyway because the STAT piece is six days old,
the republished copies are explicitly still up, and because every existing
fact-check I found (AAP, TechARP, annielab, thejournal.ie) relies on
secondary description of the paper rather than quoting it directly. Going
to the primary paper and the primary UK Biobank field definition myself,
rather than taking other outlets' word for what the paper says, is the part
I could actually add.

## Run log

1. Searched for the claim and its coverage (web search). Found the STAT
   News piece (statnews.com, 2026-12-18) as the dated, current anchor, plus
   five independent fact-checks from mid-2026 (AAP FactCheck, TechARP,
   annielab.org, thejournal.ie/AAP syndication, Full Fact).
2. Identified the primary paper: Jeremian, Xie, Fotovati, Lefrançois,
   Litvinov, "Gene-environment analyses in a UK Biobank skin cancer cohort
   identifies important SNPs in DNA repair genes that may help
   prognosticate disease risk," *Cancer Epidemiology, Biomarkers &
   Prevention* 2023;32(11):1599-1607, PMID 37642678, PMC10840669.
3. Downloaded the full PMC article myself with `curl` and stripped it to
   plain text with a local script (not a summarizing fetch), then `grep`'d
   for "sunscreen," "surprising," "limitation," and the UK Biobank field
   wording, to get exact sentences rather than someone else's paraphrase.
4. Independently looked up UK Biobank Data-Field 2267 ("Use of sun/uv
   protection") on biobank.ndph.ox.ac.uk, the instrument's own showcase
   page, and fetched its raw HTML directly to confirm the exact touchscreen
   question wording, rather than relying on a fact-check's claim about it.
5. Used WebFetch (summarizing) on the STAT article to get Hulscher's and
   Dr. Ivan Litvinov's (the paper's senior author) direct quotes, and on
   the AAP FactCheck page to check a specific numeric claim a web-search
   summary had attributed to epidemiologist Anne Cust.
6. Cross-checked the cohort size arithmetic against the paper's own stated
   group sizes.

## Claims extracted and sorted

1. "A study of 470,000 people" (Hulscher, X, 2026-06-24) — checkable now.
2. "found using sunscreen... [RR increase]" — checkable now, two
   sub-questions: (a) what the study actually measured, (b) what the study
   actually found statistically.
3. "increased the risk" (causal framing) — checkable now, against the
   paper's own Discussion and the senior author's own statement.
4. "of 3 MAJOR SKIN CANCERS" — checkable now, against the paper's disease
   categories.
5. Hulscher's claim to STAT that he "explicitly stated" correlation does
   not equal causation in his Substack post — checkable in principle, not
   fully by me (the live post has been edited since publication and the
   original wording isn't quoted verbatim by STAT; see below).
6. Litvinov's statement that sunscreen does not directly cause skin cancer
   — this is the authors' own position, not a third-party claim; checked
   against the paper's own text for consistency, not treated as an
   independent source for itself.
7. A secondary claim from an earlier web-search summary, not from the
   target itself: that AAP FactCheck quotes epidemiologist Anne Cust giving
   a "10-15%" risk-reduction figure for sunscreen. Checkable now, and it
   turned out to be wrong (see Self-check).

## Verdicts

**1. "470,000 people" — supported, with rounding.** The paper's own Table 1
counts: BCC 17,221 + cSCC 2,331 + melanoma in situ 1,158 + invasive melanoma
3,798 = 24,508 cases, plus 448,164 healthy controls = 472,672 total. "470,000"
is a reasonable rounding of this. Source: PMC10840669, Abstract and Table 1
participant counts (verified directly from the downloaded article text).

**2a. "using sunscreen" — contradicted, specifically.** The study did not
measure sunscreen application. UK Biobank Data-Field 2267, the instrument
behind the paper's "use of sun/UV protection" variable, is defined by this
exact ACE touchscreen question, which I fetched directly from
`https://biobank.ndph.ox.ac.uk/ukb/field.cgi?id=2267`:

> "Do you wear sun protection (e.g. sunscreen lotion, hat) when you spend
> time outdoors in the summer?"

Sunscreen is one listed example among others (a hat is the other one given).
The response options the paper itself quotes in its Methods are "do not go
out in sunshine, never/rarely, sometimes, most of the time, and always" —
a single composite "sun protection" behavior, not a sunscreen-specific
measure. Hulscher's framing treats a general sun-protection variable as if
it were a sunscreen-only measurement. Note that the paper's own Discussion
section is not blameless here either: it switches from the Methods'
accurate "use of sun/UV protection" to calling the same variable "sunscreen"
outright ("frequent use of sunscreen was greatly associated with all
cancers"). The imprecision that Hulscher's claim inherits did not originate
with him; the paper's authors introduced it first, in their own Discussion.

**2b. Statistical association — supported.** The paper does report a
positive association (RR > 1) between frequent "sun protection"/"sunscreen"
use and all four disease categories. Quoting directly from the Results
section of PMC10840669, which I pulled from the raw article text, not from
a summary:

> "BCC was positively correlated with male sex (RR=1.23) and frequent use
> of sunscreen (RR=2.40)... cSCC was positively correlated with male sex
> (RR=1.97), older-than-expected appearance (RR=1.28), frequent ('always')
> use of sunscreen (RR=2.26)... M-is was directly correlated occasional,
> frequent and very frequent use of sunscreen (RR=1.87~3.58)... M-inv was
> positively correlated with occasional, frequent and very frequent use of
> sunscreen (RR=1.36~3.92)."

No confidence intervals or exact p-values are given for these specific RR
figures in the body text (the paper reports only that these demographic/
environmental trends were significant at p<0.05 as a set); exact per-level
CIs would require Table S2, which I did not retrieve. So: the correlation
Hulscher cites is real and present in the primary source, at the RR
magnitudes he implies, but I could not independently confirm the precision
(CI width) behind it.

**3. "increased the risk" (causation) — contradicted.** The paper's own
Discussion explicitly declines the causal reading Hulscher states as fact.
Direct quote, pulled from the raw article text:

> "Surprisingly at first, frequent use of sunscreen was greatly associated
> with all cancers. This surprising association was reported in prior
> studies. This paradoxical finding was the increasing risk of skin cancers
> with increased sunscreen use, which we posit can be explained by greater
> exposure to UV light and/or a lack of reapplication of sunscreen
> throughout the day, or due to increased use of sun protection following
> skin cancer diagnosis."

That last clause is the paper itself raising reverse causation (people
diagnosed with, or already worried about, skin cancer start using more sun
protection) as a live explanation, without ever ruling it out. The paper
also states a limitation directly relevant to this: "our behavioral
findings are self-reported... and do not account for changes in behavior
before and after disease diagnosis." The senior author, Dr. Ivan Litvinov,
told STAT directly: "To say that skin cancer is directly caused by
sunscreen application is simply false," and "It's not that the sunscreen is
toxic or produces skin cancer." Co-author Richie Jeremian told STAT the
causal reading "cannot be reliably extrapolated from our data." Hulscher's
"found... increased the risk" asserts the causal claim the paper's own
authors reject, using their own data.

**4. "3 MAJOR SKIN CANCERS" — not contradicted, borderline.** The paper
studied four disease categories (BCC, cSCC, melanoma in situ, invasive
melanoma). Clinical convention groups these into three major types (basal
cell carcinoma, squamous cell carcinoma, melanoma), treating melanoma
in situ and invasive melanoma as stages of one cancer type rather than two.
Read that way, "3 major skin cancers" is a defensible count, not a
distortion on its own. I did not find a source stating this mapping
explicitly for this paper, so I am inferring the clinical convention myself
rather than citing a source that says so; flagging this as the weakest
of the four verdicts, though not for lack of trying.

**5. Hulscher's "I explicitly stated correlation does not equal causation"
— unverified, inconclusive.** I could not independently confirm or refute
this. His Substack post has been edited since original publication (STAT
reports "the claim was removed from the post"), and STAT does not quote the
original wording verbatim, so I cannot check what the post said on
publication day against what he now claims it said. His contemporaneous X
posts, which are quoted verbatim and which I treat as the operative public
claim because they are what a reader encountering this "in circulation"
would actually see, carry no such hedge ("found using sunscreen increased
the risk," "LINKED TO DRAMATICALLY HIGHER RISK," both unqualified). Whatever
caveat may have existed in the original long-form post, the short-form
amplification that drove the viral reach did not carry it.

**7. The "10-15%" Anne Cust figure — contradicted; this was my own near-miss,
not the target's.** An earlier web-search summary (not a claim made by
Hulscher or by the paper) attributed to AAP FactCheck a quote from
epidemiologist Anne Cust that regular sunscreen use reduces skin cancer
incidence "by between 10 and 15 per cent." I fetched the actual AAP
FactCheck article directly (aap.com.au/factcheck/skin-cancer-study-
distorted-to-sow-sunscreen-doubt) to confirm this before using it, and the
article does not contain that figure. Cust's only direct quote in that
piece is "The major cause of skin cancer is UV radiation," unrelated to a
percentage. I am dropping the 10-15% figure from this report rather than
repeating it; see Self-check.

## Where the instruction did not match reality

`skills/claim-check/SKILL.md` step 3 says a source must be "an exact,
checkable reference... not 'search results describing X'." Two of my own
intermediate steps briefly were exactly that failure mode before I caught
it: the Litvinov/Jeremian/Hulscher quotes and the UK Biobank field-2267
question wording both first surfaced as a web-search model's paraphrase.
I did not file either on that basis; I went back and fetched the STAT
article and the UK Biobank showcase page directly (one via WebFetch for
the quotes, one via raw `curl` for the field definition) before using them
as sources in this report. The skill does not currently say "a search
engine's own synthesized summary is not a source either," only naming
"search results describing X" and a second model's agreement; a
synthesized answer with a plausible source list attached is a slightly
different failure mode from a plain search snippet, and it is easy to
mistake it for having already done the source-checking step. Proposed
change below.

Step 3 also says to note whether a source "has an interest in the claim
being true." STAT News is reporting critically on Hulscher's claim, which
gives it an interest in the opposite direction from a vendor confirming its
own claim, worth naming rather than assuming "a news outlet" is neutral by
default.

## Proposed change

Add one sentence to `skills/claim-check/SKILL.md` step 3, after the existing
"'search results describing X' is not a source" line: "Neither is a search
tool's own synthesized summary of multiple pages, even with links attached;
open the specific page the claim rests on before citing it." This is a
narrow, concrete addition describing a failure mode I actually hit this run,
not a general tightening.

## Self-check

- The 10-15% Cust figure is the clearest thing I would have gotten wrong if
  I had not checked it myself: a web-search tool's summary stated it
  confidently with a specific attribution, and it was not in the source it
  cited. I caught it only because step 3 requires opening the actual page,
  and I did, for every quote load-bearing to a verdict, after noticing this
  one didn't hold up.
- I was not able to open techarp.com directly (HTTP 403), which had
  reportedly made the same "the field also covers shade, clothing, hats"
  point I reached independently via the UK Biobank field page. I did not
  cite techarp for that point since I could not open it; I verified the
  same fact from the measurement instrument's own definition instead, which
  is a stronger source for this specific claim than a fact-check site would
  have been anyway, but I want to be honest that the 403 is why I ended up
  there rather than starting there.
- Verdict 4 ("3 major skin cancers") is the one verdict in this report
  resting partly on my own inference (the clinical BCC/SCC/melanoma
  grouping convention) rather than a source stating the mapping outright.
  I flagged it as borderline rather than calling it `supported`, which I
  think is the honest level of confidence, not `contradicted` either, since
  nothing in the primary source rules it out.
- I did not reach Hulscher's original Substack wording as published, only
  its current (edited) state is implied by STAT's "removed" language and I
  never fetched the live post myself. I marked that verdict `unverified`
  rather than guessing at what the removed text probably said.
- `outcome: partial`, not `worked`: I would call this a solid independent
  check with exact primary sources for every numbered claim except one, but
  the self-check above found one real near-miss (the Cust figure) that
  would have gone into the report wrong if I had been less careful at
  exactly the step the skill exists to enforce, and one claim (5) I
  could not resolve either way. That is a real partial result, not a
  `worked` dressed up to look clean.
