---
name: econ-writing
description: This skill should be used when the user asks to write, draft, edit, revise, polish, or review economics academic prose -- including paper introductions, abstracts, results sections, literature reviews, conclusions, or any section of an economics research paper. Also use when the user asks to "write like an economist", "fix my academic writing", "improve my paper's prose", "check this for AI writing patterns", "review the style of my paper", or wants feedback on writing style for an economics manuscript. Covers four modes -- generating new text, revising AI-generated text, polishing human-written text, and reviewing/auditing style without rewriting. Do NOT use for non-academic writing or for disciplines other than economics.
---

# Economics Academic Writing Style Guide

Style rules distilled from five authoritative writing guides (Shapiro, Cochrane,
Nikolov, Head, Bellemare) and cross-validated against nine exemplary papers
(Akerlof 1970, Coase 1960, Krugman 1991, Card & Krueger 1994, Acemoglu et al.
2001, Goldin 2006, Angrist & Pischke 2010, Chetty et al. 2014, Autor 2019).

This skill governs prose style only -- word choice, sentence structure, tone,
paragraph rhythm, and composition. It does not govern research design, content,
or methodology.

## Core Principles

1. **State, don't persuade.** Write as if explaining to an intelligent reader who
   is unconvinced. Let evidence and logic do the work; never use adjectives to
   sell your results. (Shapiro: "Don't try to convince the robot you are right.
   Just state your assumptions, methods, and findings.")

2. **Plain over ornate.** Use the simplest word that is precise. "Use" not
   "utilize." "Show" not "elucidate." If a simpler word exists and carries the
   same meaning, choose it. When revising human-written text, preserve the
   author's technical terms (e.g., "diffuse uncertainty" in its precise sense);
   when generating or revising AI text, apply this rule fully. (Cochrane: "'Use'
   not 'utilize.' 'Several' not 'diverse.'")

3. **Claim only what you deliver.** The introduction is a contract. Every promise
   must be fulfilled in the body. If your identification is weak, do not write as
   if you have proven causation. (Shapiro: "The reader agrees to be excited about
   your paper, provided the paper delivers what the introduction promises.")

4. **Punchline first.** Research papers are not mystery novels. Lead with findings
   in the introduction. Organize sections so the main result comes early, not
   after pages of setup. (Cochrane: "Put the punchline right up front.")

5. **One idea per paragraph, one job per sentence.** Each paragraph opens with its
   conclusion (BLUF), then supports it. Each sentence advances the argument by
   exactly one step. (Nikolov: "Stick to one idea per paragraph. Stick literally
   to one idea per paragraph.")

6. **Write for a peer, not a student.** Your audience is PhD economists who are
   not specialists in your subfield. Do not explain standard concepts (what GDP
   measures, what a regression does). Do not condescend. (Bellemare: "Do not
   make the mistake of confusing lack of intelligibility with intellectual
   rigor.")

7. **Respect the reader's time.** Cut every word, sentence, or paragraph that can
   be removed without losing meaning. Cut *decorative redundancy* (a phrase that
   restates what the sentence already said), not *substantive content* (a phrase
   that adds new information, even if the information seems small). If in doubt,
   keep it. (Cochrane: "Can I make the same point in less space?")

8. **Never move, drop, or alter citations.** When revising, every `\cite{}`,
   `\citet{}`, and `\citep{}` must remain attached to its original claim. A
   citation shifted to a different sentence changes the attribution of an idea --
   a more serious error than any style problem.

For detailed rules with examples, read the reference files below as needed:

- `references/word-choice.md` -- Vocabulary, hedging, filler, jargon
- `references/sentence-structure.md` -- Syntax, voice, tense, rhythm
- `references/paragraph-composition.md` -- Paragraphs, sections, literature
  reviews, introductions, conclusions
- `references/tone-register.md` -- Confidence calibration, self-praise,
  stakes inflation, pedagogical voice

## Quick-Reference: Most Common AI Violations

These are the patterns most likely to appear in AI-generated economics prose.
Check every draft against this list.

1. **Throat-clearing openers.** "It is important to note that," "It is worth
   noting," "Interestingly," "Notably." Delete them. State the point directly.
2. **Self-praising adjectives.** "Novel contribution," "comprehensive analysis,"
   "robust framework." If the work merits adjectives, reviewers will supply them.
3. **Thesaurus syndrome.** "Utilize," "elucidate," "facilitate," "leverage,"
   "endeavor," "ascertain." Replace with plain equivalents.
4. **Padding verbs.** "Sheds light on," "underscores," "highlights,"
   "illuminates." Replace with precise verbs: "estimates," "documents," "shows."
5. **Passive voice default.** "The model was estimated" instead of "We estimate
   the model." Use active voice and first person.
6. **Over-hedging cascades.** "May potentially suggest that it is possible..."
   One hedge per claim. State the finding, then state the caveat separately.
7. **"While" pivot repetition.** Every other sentence opening with "While X, Y."
   Vary contrast constructions.
8. **Phone-book literature reviews.** "A (2015) found X. B (2017) found Y. C
   (2019) found Z." Synthesize thematically; tell a story about what we know and
   don't know.
9. **Stakes inflation.** "Crucial for the future of economic policymaking
   worldwide." Keep claims proportional to evidence.
10. **Mirror conclusion.** The conclusion restates the introduction verbatim.
    The conclusion should add value -- implications, limitations, extensions that
    only make sense after the reader has seen the results.
11. **Fractal summaries.** Previewing what you will say, saying it, then
    summarizing what you said -- at every level. One roadmap paragraph in the
    introduction is enough.
12. **Signposted endings.** "In conclusion," "To summarize," "In sum." Just
    write the conclusion.
13. **Sentence-opening repetition.** "We find... We show... We document... We
    estimate..." -- AI repeats the same sentence opening across adjacent
    sentences. Vary the subject and structure. This rule triggers only when 3+
    consecutive sentences share the same opening; a single "We" at the start of
    a paragraph is standard and should not be avoided.
14. **Monotone rhythm.** Consecutive sentences of similar length produce a
    mechanical cadence. Mix short (5-12 words), medium (13-22), and long
    (23-35). Follow a long analytical sentence with a short declarative one.
15. **Em-dash overuse.** AI uses em dashes for parenthetical asides: "The
    effect -- driven primarily by low-income households -- is robust to..."
    Top-journal prose uses commas, parentheses, or footnotes. More than one
    em-dash pair per paragraph is conspicuous.
16. **Trailing -ing labels.** A participial phrase tacked onto the end of a
    sentence to inject shallow significance: "...contributing to the growing
    body of evidence on X," "...highlighting the need for further
    investigation." If the sentence already made the point, the -ing phrase
    adds nothing. Delete it.

## How to Apply This Skill

This skill operates in four modes. Determine which mode applies from the user's
request, then follow the corresponding workflow.

### Mode 1: Generate New Text

The user asks to write or draft a section from scratch (e.g., "Write an
introduction for my paper about X"). Apply all rules proactively while writing.
Use first person ("We study"), active voice, plain words, and BLUF paragraph
structure from the start.

### Mode 2: Revise AI-Generated Text

The user provides text and indicates it is AI-generated, or asks to "fix AI
writing" / "remove AI patterns." Apply all rules fully -- Principle #2 (plain
over ornate) applies without exception because there is no human author's
vocabulary to preserve. One revision pass is sufficient; do not over-polish.

### Mode 3: Polish Human-Written Text

The user provides their own writing and asks to improve prose style. Apply all
rules except: preserve the author's domain-specific technical terms even if a
plainer synonym exists (Principle #2 exception). Fix structural and tonal
issues; do not flatten the author's voice.

### Mode 4: Style Review (Audit)

The user asks to "check", "review", or "audit" the writing style without
rewriting. Do not produce a revised version. Instead, list each issue found
with:
- The problematic phrase (quoted)
- Which rule it violates (by number)
- A brief suggestion for how to fix it

### General Guidelines (all modes)

- Work section by section, not on the entire paper at once.
- Check every sentence against the Quick-Reference list above.
- For detailed guidance on a specific category, consult the relevant reference
  file.
- Any single pattern used once is fine. The problem is accumulation -- when
  multiple AI tells cluster in one paragraph.
