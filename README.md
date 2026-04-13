# econ-writing

A Claude Code skill that enforces top-journal writing style for economics academic prose.

## What it does

This skill guides economics writing toward the stylistic norms of AER, QJE, Econometrica, and peer journals. It governs **prose style only** -- word choice, sentence structure, tone, paragraph rhythm, and composition -- not research design, content, or methodology.

Rules are organized into four categories:

- **Word choice** -- eliminates thesaurus syndrome, throat-clearing, self-praising adjectives, padding verbs, and ambiguous terms
- **Sentence structure** -- enforces active voice and first person, limits hedging, breaks noun phrase pileups, varies sentence rhythm and contrast constructions
- **Paragraph and composition** -- requires BLUF paragraph structure, prevents fractal summaries and mirror conclusions, demands thematic literature reviews
- **Tone and register** -- calibrates confidence, prevents stakes inflation, eliminates pedagogical condescension, preserves citations exactly

## How it was built

Distilled from writing guides (Shapiro, Cochrane, Nikolov et al.) and exemplary top-journal papers (Akerlof, Coase, Card & Krueger et al.). Every rule is backed by both an authoritative recommendation and observable practice in published prose.

## Installation

Copy the `econ-writing/` folder to your Claude Code skills directory:

```bash
# User-level (available in all projects)
cp -r econ-writing ~/.claude/skills/

# Project-level (available in current repo only)
cp -r econ-writing .claude/skills/
```

## Usage

The skill has four modes, triggered automatically by how you phrase your request:

### Mode 1: Generate new text

Ask Claude to write a section from scratch. All rules apply proactively.

```
Write an introduction for my paper on the effect of minimum wage on employment
Draft a results section: main finding is X, heterogeneity by Y, robust to Z
```

### Mode 2: Revise AI-generated text

Provide AI-generated text and indicate it needs revision. Plain-words rules apply fully -- no AI vocabulary is preserved.

```
Revise this AI-generated abstract: [paste text]
Fix the AI writing patterns in this paragraph: [paste text]
```

### Mode 3: Polish human-written text

Provide your own writing for style improvement. The skill preserves your domain-specific technical terms while fixing structural and tonal issues.

```
Improve the prose in my results section: [paste text]
Polish this introduction I wrote: [paste text]
```

### Mode 4: Style audit

Ask for a review without rewriting. The skill lists each issue with the problematic phrase, the rule it violates, and a suggestion.

```
Check this abstract for AI writing patterns: [paste text]
Review the style of my introduction: [paste text]
```

### Best practices

- **Work section by section**, not on the entire paper at once. Priority: abstract > introduction > conclusion > results > data/method.
- **One revision pass is enough.** A second pass tends to over-polish and introduce new issues.
- **Verify citations after revision.** Count them before and after; confirm each still supports its original claim.

## Example output

![demo](examples/demo-screenshot.png)

Left: AI-generated economics prose. Right: revised by the skill. Each change is annotated with the rule that triggered it. Open `examples/demo.html` in a browser for the full interactive version.

## File structure

```
econ-writing/
├── SKILL.md                 # Core principles + 16-item quick-reference checklist
├── references/
│   ├── word-choice.md       # Vocabulary, hedging, filler, jargon
│   ├── sentence-structure.md # Syntax, voice, tense, rhythm, citations
│   ├── paragraph-composition.md # Paragraphs, lit reviews, intros, conclusions
│   └── tone-register.md     # Confidence, self-praise, stakes, register
├── examples/
│   └── comparison.html      # Side-by-side before/after demo
└── README.md
```

The skill uses Claude Code's progressive disclosure: `SKILL.md` loads when triggered; reference files load on demand.

## Limitations

- **Style only.** Does not check citations, econometric validity, or substantive content.
- **English only.** Calibrated for English-language economics writing.
- **Empirical/applied micro bias.** Source papers skew toward applied microeconomics. Theoretical, macro, or finance papers may follow somewhat different conventions.

## License

MIT
