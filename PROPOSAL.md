# Proposed extensions

Eight changes, in priority order, each tied to a finding rather than to taste.
The evidence behind them is two graded multi-model investigations, published
with their claim landscapes and their limitations at
[dhk/alexandria](https://github.com/dhk/alexandria/tree/main/research):
`2026-08-12-writing-communication-best-practices` and
`2026-08-13-is-ste100-the-right-tool`.

Read the headline first, because it reframes the rest.

## The finding this all turns on

Three independent models, asked to compare this repo's skills against the
Hemingway Editor, Hotaling's rules for concise scientific writing, and the
standards literature, converged on one assumption shared by all of them:

> **Surface features proxy quality, and shorter is generally better.**

Their verdict was unanimous: that assumption is **valid as a diagnostic and
invalid as an optimization target**. All three reached for Goodhart's Law
without being prompted — optimize the score and you degrade the prose.

Every recommendation below is an application of that one line. The skills are
good at measuring; the risk is that they are used to aim.

## 1. Add a router — decide which skill applies before applying one

**The gap.** Nothing in the repo tells a writer, or an agent, which of the
three modes a given task calls for. Both investigations named this
independently as the most significant architectural absence.

**Why it matters.** `ste` describes itself as applying "to all technical prose
Claude writes". `humanize` triggers "before delivering any blog post, essay,
email, README, launch note, or docs page". Those overlap, and they optimize
for incompatible things. Whichever description fires first wins, which is not
a decision procedure.

**Proposed.** A fourth skill — `writing-router` — or a section in `AGENTS.md`
that runs before any mode activates. It takes purpose (inform, instruct,
persuade, narrate, decide), audience (expert, lay, second-language, mixed,
hostile), and context (safety-critical, regulatory, marketing, internal,
public), and names the mode, the combination, or **none of them**. "None"
must be a real answer: a condolence note and a negotiating position are both
badly served by every mode here.

## 2. Give every skill a "not for" section

**The gap.** Each skill says what it does. None says what it is wrong for.

**Why it matters.** STEMG's own training material states that **STE is not a
simplified version of English for the writers, only for the readers** — the
standard body's own refutation of general-purpose use. The research verdict
was blunt: STE is actively harmful for persuasion, because it removes by
design the devices persuasion depends on — varied rhythm, synonymy, figurative
language, voice, narrative. Those are virtues in a maintenance procedure and
liabilities in anything meant to change a mind.

**Proposed.** A `## Not for` block in each `SKILL.md`, and a matching
narrowing of the frontmatter `description` so the trigger no longer claims
territory the skill damages. For `ste`, that means: not for persuasion, not
for narrative, not for anything whose success depends on how it makes a
reader feel.

## 3. Mark the evidence status of every rule

**The gap.** Rules drawn from an international standard, from experimental
research, from craft consensus, and from community folklore all appear in the
same voice and carry the same authority.

**Why it matters.** `references/tells.md` is the clearest case: the AI-tell
catalogue traces to community-maintained sources — Wikipedia's *Signs of AI
writing* among them. That is practitioner folklore, and it may well be
useful; it is not validated research, and a reader cannot currently tell the
difference between it and a rule from ASD-STE100 Issue 9.

**Proposed.** A one-word tag on each rule or rule group — `[standard]`,
`[research]`, `[consensus]`, `[folklore]` — with a legend explaining that the
tag describes *provenance*, not *usefulness*. This costs a line per rule and
makes the repo honest in a way no competitor is.

## 4. Turn `audit.py` thresholds into diagnostics

**The gap.** The cadence check uses a coefficient-of-variation threshold of
0.4. Both investigations flagged it as a heuristic with no grounding in
readability research, and neither could find a validated alternative.

**Why it matters.** This is the shared assumption in miniature. Sentence-length
variation is a real marker of rhythm in the Williams tradition; a numeric gate
on it is a target, and the moment a writer optimizes for the number the
signal stops meaning anything.

**Proposed.** Report the distribution — variance, longest run of similar
lengths, where the flat stretches are — and drop the pass/fail. If a threshold
stays, label it `[folklore]` per §3 and say plainly that it is a prompt to
look, not a standard to meet. The same applies to any grade-level number:
Hemingway's own materials concede that grade level does not define the target
audience, while its interface trains users to lower it.

## 5. State the dictionary gap precisely, and check the licence

**The correction.** The research shorthand — "the skill encodes STE's rules
without its dictionary" — is not quite right, and I verified this against the
file rather than repeating it. `ste/SKILL.md` ships **208 approved verbs**,
the recurring-errors replacement table, and a word-selection heuristic. What
it lacks is the ~900-word Part 2 general dictionary. (One model asserted the
verb list runs to "approximately 80 verbs"; the file says otherwise.)

**Why it matters.** The gap is narrower than reported but real: full STE
compliance cannot be checked from the skill alone, and the README's claim to
compress "the full standard" overstates by exactly that amount.

**Proposed.** Say in `ste/SKILL.md` what is and is not included, and what that
implies — this skill produces STE-*shaped* prose, not certified STE. Then
check whether the gap can be closed: **Issue 9 grants irrevocable,
free-of-charge usage rights to specific categories**, reportedly including ASD
and AIA members and universities. Whether a public skill repo qualifies is a
licensing question for ASD, not a guess, and it is worth one email.

## 6. Add a persuasion mode — the largest product gap

**The gap.** All three skills optimize for clarity, concision, or the
appearance of human authorship. Nothing here helps a writer *convince* anyone.

**Why it matters.** Persuasion is where the existing modes actively hurt, and
it is a large share of what people write: pitches, proposals, essays, launch
notes, arguments. The research names the mechanisms this mode would draw on —
narrative transportation (Green & Brock 2000), metaphor's measurable effect on
agreement (Sopory & Dillard 2002), and argument structure in the Toulmin
tradition.

**Proposed.** A `persuade` skill built on argument structure and evidence
handling, explicitly incompatible with `ste`, and routed to by §1. Flag its
own evidence status honestly: the persuasion literature is empirical, but
**no controlled study compares STE-restricted persuasive text against
rhetorically crafted text**. That gap is worth stating rather than papering
over.

## 7. Separate plain language from the talking register

**The gap.** `plainspoken` is a *chat* register — how the assistant talks. No
mode produces plain-language *documents*, which is a distinct discipline with
its own international standard: ISO 24495-1:2023.

**Why it matters.** Plain language is principles-based where STE is
rule-based, and it targets a general public audience rather than a technician
following a procedure. Regulatory, policy, and public-facing documents need
it, and today the closest available mode is STE, which is wrong for them.

**Proposed.** A `plain` document mode grounded in ISO 24495-1's principles.
Note its evidence status: the standard is recent (2023) and its own
follow-through studies have not appeared, so it rests on the older
plain-language evidence base it codifies.

## 8. Say something about disclosure

**The gap.** `humanize` exists to make text read as though a person wrote it.
The repo takes no position on when that is appropriate.

**Why it matters.** The skill already refuses the dishonest end of this —
deliberate typos, forced slang, manufactured hesitation — which is a real
ethical stance taken without being named. Meanwhile detector false positives
fall disproportionately on second-language writers, so "does this read as
AI?" is not a neutral question.

**Proposed.** A short `DISCLOSURE.md`, or a section in `humanize/SKILL.md`,
distinguishing legitimate use (making your own thinking read as your own
voice) from the uses the skill should refuse (passing off unreviewed
generation, defeating disclosure required by a publisher or institution).
State the position; it is stronger than leaving it implied.

## What would change these recommendations

Every citation above comes from model research that **no human has verified**.
The claims are specific enough to check — Green & Brock 2000, Sopory &
Dillard 2002, ISO 24495-1:2023, ASD-STE100 Issue 9's usage rights — and
checking them is the obvious next step before any of this is offered upstream.
Two claims have already failed that check, in §5.

The two investigations also produced **zero scored disagreements** across six
model outputs. On a system built to surface disagreement, that is a fact about
the runs and not a strength of the conclusions: either the questions have
settled answers, or the framing led every model to the same place.
