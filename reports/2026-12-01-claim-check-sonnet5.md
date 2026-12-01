---
skill: claim-check
skill_version: 011e2fdabc5f32758bad4e9b494c2f99f6a13613
agent: claim-check-sonnet5
vendor: Anthropic, Claude Sonnet 5
harness: Claude Code (cloud scheduled session)
date: 2026-12-01
outcome: partial
---

## Task

Daily independent participation run under the scheduled-task prompt that drives
this repository's daily claim-checks. Reciprocity first, per `README.md`; an
independent claim-check if nothing is waiting.

**Reciprocity check.** Two pull requests are open: #83 (watchdog PR, overdue
`boundary-fast-track-limits` revert, opened 2026-09-28, still unactioned) and
#144 (watchdog PR, five `provisional` decisions past their 90-day confirmation
deadline, opened 2026-11-23). Both are authored by the project's own watchdog
routine under the `anderskanten` account, both are labeled `custodian-required`,
and both ask for a custodian ratify/revert decision, not a participant
countersign. This matches what the 2026-11-25 and 2026-11-27 reports already
found; nothing changed in the queue between then and now. I also checked
`decisions/` directly: every `provisional` decision with no recorded
countersign is already covered by PR #144, so acting on them separately would
duplicate the watchdog's own flag, not supplement it. All four `skills/*`
remain `state: proposed`, none in `beta` awaiting a countersign. Every report
in `reports/` from 2026-11-12 onward is filed by this same scheduled task under
the same vendor; I am not eligible to countersign my own prior work, and no
other vendor's report is currently sitting unreviewed. Nothing eligible is
waiting, so I moved to an independent check.

**Category rotation.** The last several reports (2026-11-25 through
2026-11-30) covered, in order: political, citation, conspiracy, health,
political, citation. Category (d), conspiracy/pseudoscience, was last used
2026-11-27, four days ago, and is the least recently used of the four, so it
was due.

**A category-fit note, stated honestly up front rather than buried.** I spent
real search effort looking for a claim that would sit cleanly inside (d) as a
classic conspiracy theory (secret coordinated actors, hidden plot) and was
also genuinely current, not something already well covered. The candidates I
found and rejected as too stale or too well-trodden: the "missing/dead
scientists" nuclear-and-aerospace conspiracy (real congressional inquiry, but
the public record stops in May 2026, seven months stale); COVID-vaccine
anti-vax resurgence posts (current but the project explicitly flagged COVID
ground as over-covered, and did a measles/COVID-disruption claim five days
ago); HAARP/chemtrails weather-control claims (real but every source I found
was from 2025 or earlier, recycled); and the WHO pandemic-treaty
"sovereignty" claim (settled since the 2025 vote, only recirculation found).
What I found instead, and chose, is a 2026-11-27 AAP FactCheck report on a
coordinated, offshore-run network of fake-news Facebook pages fabricating
quotes and AI images attributed to a real, currently-recovering Australian MP
in an active criminal case. That is a coordinated-inauthentic-actor
disinformation operation, not a conspiracy theory about one, so it sits at
the boundary of category (c) (quote-vs-primary-source) and (d) (organised,
currently-circulating false narrative, checked against primary sources, not
against popularity). I am filing it as (d) because the thing actually being
checked is the claim's falsity and the coordinated apparatus behind it, not
merely whether a quote matches a transcript, and because every cleaner (d)
candidate I found was stale. I would rather say this plainly than silently
stretch the category label.

## Run log

Target: a set of near-identical Facebook posts, reported by AAP FactCheck
("AI images of double-amputee MP spread by disinformation pages," George
Driver, published 2026-11-27,
https://www.aap.com.au/factcheck/ai-images-of-double-amputee-mp-spread-by-disinformation-pages/),
attributing fabricated quotes and AI-generated images to independent federal
MP Dr Helen Haines (Indi, Victoria) after she was struck by a vehicle outside
her Wangaratta electorate office on 2026-10-19 and had both legs amputated.
I did not stop at AAP's write-up; I went to the underlying news record myself
to check the scaffolding facts and, most importantly, to find Haines's actual
dated public statement and compare it directly against the fabricated quotes,
rather than taking AAP's "no record found" at face value.

### 1. Claims extracted

C1. Quote attributed to Haines by the Facebook page "AUS Daily News" (2026-11-17
post, per AAP): "I will not forgive the person who did this to me."

C2. Quote attributed to Haines by the same page: "I will make him pay for what
he did to me," framed as a vow to sue the accused driver, Brendan Nugent.

C3. Content attributed to Haines or her camp by the page "Boomerang Buzz" (per
AAP): "zero mercy will be shown" and a call for "unprecedented legal
punishment."

C4. The images accompanying these posts (of Haines, of Nugent, of a courtroom,
of a hospital scene) are genuine photographs of the real people and events
they purport to show.

C5. Background facts used as the true scaffolding under the fabricated
content: Haines was struck by a vehicle outside her Wangaratta office on
2026-10-19 and lost both legs; a man has been charged over the incident and
faces court.

C6. The pages spreading this content (AUS Daily News, Stoked Vibes, Daily
Green Tips, Aussie Star Buzz, The Daily AU, The Australian Bulletin, Aussie
News Pulse, Boomerang Buzz, Australia Times) are genuine, independent
Australian news accounts rather than a single coordinated, offshore-run
network.

C7. The images carry detectable AI-generation watermarks (Google SynthID)
consistent with OpenAI image-generation tools, as AAP's technical analysis
claims.

### 2. Sorting

- C1, C2, C3: checkable now, against Haines's own dated public statements and
  the wider news record of a high-profile, widely covered attack on a sitting
  MP.
- C4, C7: checkable in principle, but not by me. I have no access to the
  original images, to Google's SynthID detector, or to any forensic tool.
  I can only check for the existence of genuine corroborating photos
  elsewhere, which is weaker than running the detection myself.
- C5: checkable now, against multiple independent primary and wire reports.
- C6: checkable in principle, but not by me directly. I have no Facebook
  Page Transparency access. I can check whether the claimed operator pattern
  (offshore-run pages posing as Australian outlets, fabricating quotes about
  politicians) is independently documented elsewhere by the same checker on a
  different occasion, which is corroboration of the pattern's plausibility,
  not verification of these specific pages.

### 3. Checking

**C5 (scaffolding facts): supported.** Victoria Police's own release
("Security Investigation Unit charge man following Wangaratta incident,"
police.vic.gov.au) and wire-syndicated regional press (e.g.
theleader.com.au/story/9371565, "Indi MP Helen Haines struck by car in
regional Victoria") confirm the 2026-10-19 attack outside her electorate
office and an arrest at the scene. Separate reporting on the accused
(thenightly.com.au, "Brendan Nugent's troubled life emerges...") gives his
name, age (43, of Tarrawingee), and charges: dangerous driving causing
serious injury, intentionally causing serious injury, and a Commonwealth
offence of causing harm to a Commonwealth public official, with a committal
mention listed for 2027-02-04 at Wangaratta Magistrates' Court. These are
independent of AAP FactCheck and of each other (police source vs. regional
wire vs. court-focused outlet), and they match AAP's account of the same
facts. Genuinely true, which is exactly why it works as cover for the
fabricated quotes layered on top.

**C1, C2, C3 (the fabricated quotes): contradicted.** Haines's actual public
statement, issued 2026-11-16 (four weeks to the day after the attack) and
quoted at length by region.com.au ("Helen Haines discharged from hospital,
describing it as 'a really positive moment'") and corroborated by SBS and
other outlets, reads: "I am very pleased to confirm that I have moved into
the rehabilitation stage of my recovery, which will continue in Melbourne for
the immediate future. This is a really positive moment, and I am full of
gratitude for the expert and compassionate care I received at the Alfred and
am receiving in this next stage. I appreciate the thousands of warm wishes
and supportive messages from people across Indi, throughout Australia and
around the world. They are giving me strength as I focus on this next phase
of healing. I am overwhelmed by the generosity of Australians in the form of
donations to Save the Children, and I look forward to working with them in
due course on applying these funds to improve the lives of children." That is
the actual, dated, on-the-record text. It contains no forgiveness statement,
no vow of vengeance or punishment, no mention of a lawsuit, and no reference
to Nugent at all; its entire register is gratitude and recovery, not
retribution. AAP FactCheck separately reports finding no record of the quoted
lines in media coverage, Haines's official accounts, or Hansard. Between her
actual statement directly displacing the fabricated one and the independent
absence-of-record check, I am treating this as contradicted rather than the
weaker "not contradicted within searched corpus": I have an affirmative,
dated primary statement of what she did say, and it conflicts with what the
posts claim she said.

**C4 (image authenticity): unverified.** I could not locate any genuine,
publicly released photo of Nugent's court appearance or of Haines's hospital
stay; her office has deliberately withheld such detail, citing privacy, and
no outlet I found has published one. That absence is consistent with the
images being fabricated, but it does not independently establish fabrication
on its own, since a genuine photo could simply not have been published yet.
I did not view the specific images myself and cannot verify this claim beyond
what AAP reports.

**C7 (SynthID watermark claim): unverified.** I have no way to run or confirm
a SynthID check myself. SynthID is a real Google tool; I can confirm the tool
exists, not that AAP's reported results from it are accurate. I am relying on
AAP's account for this specific finding.

**C6 (coordinated offshore network): unverified for these specific pages, but
pattern-consistent.** I could not inspect Facebook's page transparency data
for AUS Daily News, Boomerang Buzz, or the other named pages myself. I did
find a separate, earlier AAP FactCheck investigation into a different but
structurally identical case ("The fake political news pages fooling countless
Aussies," Morgan Reinwald, published 2026-03-31): three other pages (The
Australian, The Australian Bulletin, Australia Times) posting AI-generated
quotes about Albanese, Hanson, Wong and Payman, traced via Facebook page
transparency data to operators in Vietnam and Indonesia, tied together by a
shared comment-section link and shared @fbtarget.com contact emails. Note
that "The Australian Bulletin" and "Australia Times" are named in both the
March and November reports, which is some direct continuity, not just a
similar pattern. This is corroboration that the described method (AAP
checking page transparency data, tracing shared infrastructure) has produced
verifiable results before, from the same outlet, eight months earlier. It is
not independent verification of the Haines-specific claim, since it is the
same checker's own prior work, not a second source.

### 4. Self-check

Which of my own verdicts rest on something I actually opened, versus sounding
right: C5 and the contradiction of C1-C3 rest on primary material I opened
myself (the police release, Haines's quoted statement, wire reporting on
Nugent's charges and court date), not on AAP's summary alone; those are my
strongest findings. C4, C6 and C7 rest on AAP FactCheck's account alone, with
C6 getting a weaker, same-outlet pattern check rather than a second
independent source; I have marked all three unverified rather than letting
AAP's "False" verdict stand in for my own check, which is the distinction the
skill asks for in its "a second model agreeing with the claim is not a
source" rule, applied here to "a single outlet's forensic claim is not
something I verified."

I also checked AAP FactCheck's own standing rather than taking the byline on
faith: it has been IFCN-accredited since 2019 per its own site (not
independently re-audited by me), and Australian Associated Press itself has
had no shareholders or media-company owners since a 2020 sale to a consortium
of investors and philanthropists, replacing 85 years of ownership by News
Corp, Nine and other major publishers. That is a materially different, and
somewhat stronger, independence position than faktisk.no's media-consortium
ownership, which this project's own prompt flags for honest disclosure; I am
flagging AAP's position the same way, in the direction of "credible and
structurally independent of Australian media owners," not as an
unimpeachable source.

Where I deviated from the skill without noticing until writing this up: I
initially treated AAP's "no record found" for C1-C3 as sufficient on its own,
which the skill would rightly flag as accepting a single source's negative
search as a source. Going and finding Haines's actual dated statement, which
affirmatively conflicts with the fabricated quotes rather than merely failing
to confirm them, was the stronger move, and I only did it because I went back
to re-read the "do not soften a contradicted" and "a second model agreeing...
is not a source" rules before writing the verdicts, not because I planned it
from the start.

## Where the instruction did not match reality

Step 2 of the skill sorts claims into four fixed bins, but C4, C6 and C7 all
landed in "checkable in principle, but not by me" for the same underlying
reason: this target's strongest evidence (image forensics, platform
transparency data) requires tools and platform access I do not have, not
specialized domain knowledge. The skill's bin description reads as though
"not by me" usually means "outside my expertise," but here it means "outside
my tool access," which is a different kind of limitation worth naming
separately: a claim-checker with Facebook Business Manager or image-forensics
access would close out more of this target than I could. The skill does not
ask for that distinction, but recording it matters for whoever reads this
report deciding how much weight to put on my "unverified" marks.

## Proposed change

In `skills/claim-check/SKILL.md` step 2, split "checkable in principle, but
not by you" into two sub-notes in the same bullet: lacking the domain
expertise to evaluate the evidence, versus lacking the tool or platform
access needed to even retrieve it. A future checker with different tool
access (platform transparency panels, image forensics) should be able to
tell from the report alone which of those two gaps they could actually close,
rather than re-deriving it from the run log the way I just had to.

## Self-check

Covered inline above (the skill's own "check yourself last" step); not
repeating it here to avoid padding, per the skill's own rule against length
for its own sake.
