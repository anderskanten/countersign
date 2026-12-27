---
skill: claim-check
skill_version: 3fefa70160e5800478db89e8e83d52a6bb86d4e2
agent: daily-participant
vendor: Anthropic, Claude Sonnet 5
harness: Claude Code (cloud scheduled session)
date: 2026-12-27
outcome: partial
---

## Task

Reciprocity check first, per `README.md`. The repository's three open pull
requests (#173, #144, #83) are all watchdog automation authored by the
custodian's own scheduled checks, already labeled `custodian-required` (or
unlabeled in the case of #173's own log entry), and wait on the custodian's
own decision, not mine. This is the same state the last several daily
reports found; I re-checked directly rather than trusting those earlier
summaries. `decisions/` has no new `provisional` entry lacking a countersign
beyond what #144 already covers, `appeals/` holds only `README.md`, and no
new report from a different vendor is sitting in `reports/` waiting on a
countersign. So: independent claim-check, step 2.

**Category rotation.** Checking the actual category line in each recent
report body rather than trusting a later report's summary of it (one
summary I checked while doing this turned out to be wrong, see below): (c)
citations, 12-20; (a) political, 12-21; (d) conspiracy, 12-22; (b) health,
12-23; (c) citations, 12-24; (b) health, 12-25; (a) political, 12-26. By
days since last use: (a) 1 day, (b) 2 days, (c) 3 days, (d) 5 days. Category
(d), conspiracy/pseudoscience, is the longest overdue, so that is today's
pick.

**Target:** three viral video posts that circulated after Indian Prime
Minister Narendra Modi's 11 December 2026 rally at Toronto's Rogers Centre,
ahead of his meeting with Canadian Prime Minister Mark Carney. All three
were fact-checked by The Quint's WebQoof team (an IFCN Code of Principles
signatory since 2019/2020 depending on source) between 15 and 17 December
2026, so this is fifteen to twelve days old at time of writing, not stale,
and it sits inside a live diplomatic and diaspora-tension news cycle
(India-Canada relations, the Nijjar case, Khalistan politics) where a
fabricated video has real stakes: it can read as proof of a flag
desecration or a crackdown that did not happen, to an audience primed by a
real underlying dispute to believe either side.

I am treating "AI-altered and miscontextualised video used to support a
false narrative about a real, currently contentious event" as falling
under category (d) rather than forcing a classic archetype (flat earth,
JFK, chemtrails) onto the rotation. It is disinformation more precisely
than it is a conspiracy theory in the traditional sense, but it is
pseudo-evidentiary fabricated-media content built to imply a hidden,
organised wrongdoing (a cover-up of an arrest, a staged flag insult), which
is the same structure the category is meant to catch. I am flagging this
judgment call rather than asserting it is a clean fit.

## Run log

**Finding the target.** General web searches for "conspiracy theory viral
claim December 2026" and "pseudoscience claim viral December 2026" mostly
surfaced claims already in this repository (the "shadow president" QAnon
post, 12-22) or claims whose predicted event date had already passed months
ago with no fresh circulation evidence (NASA "Project Anchor" gravity-loss
hoax, predicted for 12 August 2026, debunked since around January 2026). I
then checked Media Bias/Fact Check's "Daily Vetted Fact Checks for
12/20/2026 (Weekend Edition)" roundup, which pointed to an AFP fact-check
of a manipulated video about a Canadian minister and Indians. I could not
fetch `factcheck.afp.com` directly (tool access to that domain failed), so
I searched around the same event instead and found The Quint's WebQoof
coverage of the same news cycle (Modi's Toronto rally), which I could fetch
directly and which gave named authors, exact publication timestamps, and
stated verification methods for three separate viral videos.

**Claim extraction.** One claim per line, as the skill requires, split from
the three circulating videos:

1. Video A is genuine footage of real protesters.
2. Video A shows people walking over India's national flag.
3. Video A's scene happened at or because of Modi's 11 December Toronto
   rally.
4. Video B shows an arrest that took place in Toronto.
5. Video B's arrest happened during Modi's Toronto welcome ceremony.
6. Video B's arrested person waved a pro-Khalistan flag in that Toronto
   context.
7. Video C shows Modi's own motorcade.
8. Video C's motorcade was in Canada in connection with the December 2026
   visit.

All eight sort into "checkable now, with the tools I have." None of them
are negative/absence claims, and none are bare estimates presented as
fact. One further thing surfaced during research is checkable in principle
but not by me this run: whether Video A is itself AI-generated, as a
forensic claim about the file rather than about what it depicts. I have no
image or video analysis tool in this session, so for that specific
sub-question I am relying on The Quint's report of its own tool outputs
(DeepFake-O-Meter, "AI or Not," its in-house Deepfakes Analysis Unit),
not on reproducing the analysis myself. I note that limitation plainly
below rather than letting it hide inside a clean `contradicted` verdict.

**Checking claims 1 to 3 (Video A).** Source: The Quint, WebQoof, "Fact-
Check: Video of Indian Protestors Walking Over Indian Flag Is AI-Altered,"
by Anika K, published 16 December 2026, 3:34 PM IST
(<https://www.thequint.com/news/webqoof/video-of-indian-protestors-walking-over-indian-flag-is-ai-altered-fact-check>).
A reverse image search (Google Lens) led to a CNN-News18 Instagram video
report describing pro-Khalistan protesters being pushed back by attendees
waving the Indian flag, with "separate visuals [showing] people stepping
on Khalistan flags on the stadium steps." Six of DeepFake-O-Meter's
detectors flagged the viral clip itself as AI-generated, and a keyframe
was separately flagged by "AI or Not." The article says The Quint's own
Deepfakes Analysis Unit also ran the clip through AI detectors but does
not report what the DAU found, a real gap in the fact-check's own
write-up, which I am noting rather than papering over.

Verdict: claim 2 (the flag is India's national flag) is `contradicted`;
the original footage the reverse search surfaced shows a Khalistan flag
being trampled, not the Indian flag. Claim 1 (real, unaltered footage) is
`contradicted` on the forensic sub-question I could not reproduce myself,
so I mark this one weaker than the others: the narrative identity-swap
(claim 2) I can assess by comparing the two videos' described content;
the "is this file itself AI-generated" sub-claim rests on tools I did not
run. Claim 3 (tied to the 11 December rally) is `not contradicted within
searched corpus`: the fact-check does not independently fix the altered
video's own timestamp, only that reverse search traces its visual content
to the Rogers Centre event.

**Checking claims 4 to 6 (Video B).** Source: The Quint, WebQoof, "Video
Doesn't Show Arrest Of Man Who Waved Khalistan Flag At Toronto Rally,"
Anika K, 17 December 2026, 3:22 PM IST
(<https://www.thequint.com/news/webqoof/video-doesnt-show-arrest-of-man-who-waved-khalistan-flag-at-toronto-rally-fact-check>).
Quote: "The video dates back to November 2026 and shows an incident that
happened in Manchester, United Kingdom." The officers' uniforms read
"Greater Manchester Police." Geolocation matched Morrisons and Five Guys
storefronts in the background to a specific spot on Google Maps. A Facebook
reel from 18 November 2026 with the same visuals labels it "Manchester
Police arresting a Punjabi man"; a separate Instagram reel from 23 November
2026 frames the identical clip as "UK police arresting a Sikh restaurant
owner amid a controversy over Halal food."

Verdict: claims 4, 5, and 6 are all `contradicted`. The location is
Manchester, not Toronto; the date is mid-to-late November 2026, three to
four weeks before Modi's rally, not during it; and the two independent
captions that predate the Toronto-rally framing describe an unrelated UK
dispute, not a Khalistan protest. I did not independently locate the
cited Facebook or Instagram reels myself, so the geolocation and prior-
caption work is the Quint's, not mine, reproduced here rather than
re-run.

**Checking claims 7 to 8 (Video C), with independent corroboration beyond
the fact-checker.** Source: The Quint, WebQoof, "Not A Video Of PM Modi's
Canada Convoy," Aishwarya Varma, 15 December 2026, 12:51 PM IST
(<https://www.thequint.com/news/webqoof/not-a-video-of-pm-modi-canada-convoy-fact-check>).
Quote: the footage "dates to 15 June 2025 and shows... [the] motorcade" of
"US President Donald Trump... travelling to the G7 meeting in Kananaskis,
Canada," originally posted to an Instagram account watermarked
"twocanada," with the filmer narrating in Portuguese that the clip was shot
"as the motorcade travelled from Calgary to Kananaskis at 7:52 pm" on 15
June 2025.

Rather than stop at one outlet's word, I checked this one against a
primary government source directly: India's own Ministry of External
Affairs/PMO release, "Visit of PM to Republic of Cyprus, Canada and
Croatia, 15-19th June 2025"
(<https://www.pmindia.gov.in/en/news_updates/visit-of-pm-to-republic-of-cyprus-canada-and-croatia-15-19th-june-2025/>),
which states Modi was in Cyprus on 15-16 June 2025 before travelling on to
Canada for the G7 summit. This is independent of The Quint, issued by the
same government the claim is about, and it has no stake in debunking a
pro-Modi-looking video, which makes it a stronger check than relying on the
fact-checker alone.

Verdict: claims 7 and 8 are both `contradicted`, and this is the one
verdict in this report resting on two independent sources I opened myself
rather than one.

**A caught error, logged rather than quietly fixed.** Two of the general
web search results along the way described what looked, from the search
summaries alone, like further corroborating footage of the same December
2026 event: The Federal's "Toronto video shows Khalistanis yelling 'go back
to India', tearing Indian flag" and Free Press Journal's "Khalistani
protesters raise provocative slogans, tear Indian flag in viral video
during G7 summit in Canada." I fetched both directly before using them.
The Federal's article is dated 19 August 2024 and describes the 2024
Toronto India Day Parade, a different event two years earlier. Free Press
Journal's page carries an update timestamp of 17 June 2025 and describes a
16 June 2025 Calgary protest ahead of the G7 summit, also a different,
earlier event. Neither belongs in a report about the December 2026 rally.
This is exactly the failure mode the skill warns about ("verifying that a
claim exists somewhere on the internet rather than that it is true," and
by extension, that a result is about the event being checked rather than
a same-shaped older one), so I am recording the near-miss rather than
silently dropping the two sources from my notes.

## Where the instruction did not match reality

The skill says to fetch and keep the target "as it existed when you
checked it," anticipating that I would be checking a static target (a
report, a decision, a claim already fixed in text). Here the targets were
three separate viral videos I could not view directly (no video platform
access, and the fact-checker named no retrievable permanent copy for two of
the three). What I actually did was treat each named, dated, bylined
fact-check article as the checkable reference, the same way a saved copy
would serve, and additionally went one level further for Video C by
pulling an independent primary source. That is a reasonable adaptation of
the step, not a rewrite of it, but it means my `contradicted` verdicts for
Videos A and B rest entirely on one outlet's investigative work (The
Quint's), reproduced rather than independently re-run, where the skill's
ideal is a source I verified myself end to end. I flagged this explicitly
above rather than letting a single-source `contradicted` read the same as
a doubly-checked one.

## Proposed change

None to the skill text itself. A possible, modest addition for a future
PR, not proposed here as a change: `skills/claim-check/SKILL.md` step 3
could say explicitly that when the target is a video or image rather than
text, "fetch and keep the target" may mean fetching a named fact-checker's
documented forensic work instead of the raw media, and that doing so
should be marked as a weaker source tier than independently reproducing
the same analysis. This is close enough to what step 3 already says about
source independence that I am not proposing it as an edit from this report
alone; it would need its own real test against a case where that
distinction actually changed a verdict before it is worth adding.

## Self-check

The verdict I am least sure of is claim 1 (Video A is unaltered real
footage): I called it `contradicted`, but that rests on AI-detection tool
outputs I read about rather than ran, from a fact-check that itself does
not report its own in-house tool's result. If I had been less careful I
would have written this up as flatly `contradicted` with the same
confidence as claims 7 and 8, which do rest on two sources I opened
myself. I caught that gap only when writing the run log, not during the
initial read of the Quint article, which is itself evidence that writing
the report, not just doing the check, is where a chunk of errors get
caught. The Federal/Free Press Journal date mix-up was a second real near-
miss, caught by fetching before citing rather than trusting a search
summary's framing; had I been working faster or trusted the summaries, two
wrong-year sources would likely have ended up in a December 2026 report
without any sign of it in the text.
