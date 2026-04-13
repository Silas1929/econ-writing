# Sentence Structure Rules for Economics Academic Writing

## 1. Use Active Voice and First Person

Modern economics writing prefers active voice. "We estimate" is stronger and
clearer than "the model is estimated." Use "I" for sole-authored papers,
"we" for co-authored ones.

**Avoid:**
- "A difference-in-differences approach was employed to estimate..."
- "The data were collected from various sources and subsequently analyzed."
- "It was found that the coefficient is statistically significant."

**Write instead:**
- "We estimate a difference-in-differences model."
- "We collected data from [source]."
- "The coefficient is statistically significant at the 5% level."

Cochrane: "Search for 'is' and 'are' in the document to root out every single
passive sentence."

Card & Krueger (1994) open with: "On April 1, 1992 New Jersey's minimum wage
increased from $4.25 to $5.05 per hour. To evaluate the impact of the law we
surveyed 410 fast food restaurants." Active, concrete, two sentences.

## 2. Subject-Verb-Object Order

Put the subject and verb early. Do not bury the main clause under
prepositional phrases and subordinate clauses.

**Avoid:**
- "The insurance mechanisms that agents utilize to smooth consumption in the
  face of transitory earnings fluctuations are diverse."

**Write instead:**
- "People use a variety of insurance mechanisms to smooth consumption."

(Cochrane's example. Note also "agents" -> "people," "diverse" -> "variety.")

## 3. Use Present Tense for Citing Others

When discussing published work, use present tense. It reads as more direct and
avoids tense confusion.

**Write:**
- "Mullainathan (2000) finds that..."
- "Fama and French (1993) show that..."

**Avoid:**
- "Mullainathan (2000) found that..."
- "Fama and French (1993) showed that..."

Bellemare: "Scientific communication in English is more effective when using the
present tense to discuss one's data or results."

## 4. Vary the "While" Pivot

"While X, Y" is fine once. When every other sentence opens with "While," the
prose acquires a mechanical rhythm. Vary your contrast constructions:

- "but" (mid-sentence)
- "however" (mid-sentence, set off by commas)
- "yet"
- Simple juxtaposition: state X in one sentence, Y in the next.

## 5. One Hedge Per Claim

State the finding. Then, if needed, state the caveat in a separate clause or
sentence. Do not stack hedges.

**Avoid:**
- "These results may potentially suggest that monetary policy could possibly
  play a role in..."
- "It is plausible that this might partially explain the observed pattern."

**Write instead:**
- "The estimates suggest that monetary policy affects output, though the
  confidence intervals are wide (Table 3)."

Card & Krueger write: "The results in Tables 3 and 4 seem to directly
contradict the prediction that a rise in the minimum wage will reduce
employment." One hedge ("seem to"), precise, specific to the claim.

AJR hedge only at identification assumptions: "We believe that this is unlikely
to be the case." Elsewhere, they are direct: effects are "large," the first
stage "explains over 25 percent of the variation."

## 6. Clothe the Naked "This"

"This" at the start of a sentence often has an unclear referent. Attach a noun.

**Avoid:** "This shows that markets are irrational."
**Write:** "This regression shows that markets are irrational."

Cochrane: "'This' should always have something following it."
Nikolov: "If you start a sentence with 'This,' ensure what 'this' refers to is
clear. Try to avoid sentences beginning with 'This' when possible."

## 7. Delete Previews and Recalls

"As we will see in Table 6," "Recall from section 2," "This result previews
the analysis in section 4" -- these usually signal poor organization. If the
reader needs to recall something, it belongs closer to where it is used.

Cochrane: "All of this often means you didn't put things in the right order."

## 8. Break Up Noun Phrase Pileups

Do not stack modifiers and prepositional phrases into a single noun phrase.

**Avoid:**
- "The impact of the post-reform monetary policy transmission mechanism
  effectiveness on developing country real GDP growth."

**Write instead:**
- "We study how monetary policy transmits to GDP growth in developing countries
  after the reform."

## 9. Break Up Nested Relative Clauses

Do not stack "which"/"that"/"who" clauses. If you need multiple subordinate
clauses, break the sentence apart.

**Avoid:**
- "The policy, which was introduced in 2008, which affected firms that employed
  more than 50 workers, which operated in manufacturing, reduced employment."

**Write instead:**
- "The 2008 policy affected manufacturing firms with more than 50 workers. It
  reduced their employment."

## 10. No Double Adjectives

Cochrane: "Results are certainly not 'very novel.'" One adjective maximum. And
even one is often too many when describing your own work (see word-choice.md #2).

## 11. Use Parallel Structure for Comparisons

When comparing groups or results, use the same syntactic scaffolding so the
contrast is self-evident.

Chetty et al.: "the probability that a child reaches the top fifth... is 4.4%
in Charlotte, compared with 10.8% in Salt Lake City and 12.9% in San Jose."

Autor: one sentence for college workers, the next for non-college workers, with
the same structure. The reader sees the contrast without being told it exists.

## 12. Embed Numbers in Interpretive Frames

Numbers should never appear in isolation. Anchor them in a comparison, a
conditional, or a before/after frame that makes the magnitude interpretable.

**Avoid:** "The coefficient is 0.341."
**Write:** "A 10 percentile point increase in parent rank is associated with a
3.41 percentile increase in a child's income rank." (Chetty et al.)

**Avoid:** "Employment increased by 13 percent."
**Write:** "Relative to stores in Pennsylvania, fast food restaurants in New
Jersey increased employment by 13 percent." (Card & Krueger)

## 13. Avoid Sentence-Opening Repetition (Anaphora)

AI repeats the same grammatical opening across adjacent sentences, especially
"We find," "We show," "We document," "We estimate." Three or more consecutive
sentences starting with "We" is a strong AI tell. Vary the subject: let the
data, the coefficient, the table, or the comparison lead.

A single "We" opening a paragraph is standard and should not be avoided -- first
person is the default voice (rule #1). This rule targets *runs* of identical
openings, not isolated use.

**Avoid:**
- "We find that X increases Y. We show that this effect is driven by Z. We
  document that the pattern holds across subgroups. We estimate that..."

**Write instead:**
- "X increases Y. This effect is driven by Z. The pattern holds across
  subgroups, and the point estimate implies..."

## 14. Vary Sentence Rhythm

Consecutive sentences of similar length produce a mechanical, AI-like cadence.
Mix short (5-12 words), medium (13-22 words), and long (23-35 words). Avoid
three or more sentences of similar length in a row.

A long analytical sentence should be followed by a short declarative one that
lands the point. Autor does this consistently: a complex setup earns a blunt
payoff. "But this outcome has demonstrably not occurred."

## 15. Preserve Citations Exactly

When revising academic prose, every `\cite{}`, `\citet{}`, and `\citep{}` must
remain attached to its original claim. Do not move a citation to a different
sentence, do not drop it, do not change the key. A misattributed citation is a
more serious error than any style problem.

**Rule:** After any revision pass, verify that the citation count is unchanged
and each citation still supports the same claim it originally supported.

## 16. Limit Em Dashes

AI overuses em dashes for parenthetical asides in academic prose. In top-journal
economics papers, parenthetical information is handled with commas, parentheses,
or footnotes. Coase and Card & Krueger barely use em dashes; Autor uses them
sparingly and deliberately.

**Avoid:**
- "The effect -- driven primarily by low-income households -- is robust to
  alternative specifications."
- "Our instrument -- settler mortality rates -- satisfies the exclusion
  restriction."

**Write instead:**
- "The effect, driven primarily by low-income households, is robust to
  alternative specifications."
- "Our instrument (settler mortality rates) satisfies the exclusion
  restriction."

One em-dash pair per paragraph at most. If you find two or more, rewrite with
commas, parentheses, or a separate sentence. When breaking nested "which"
clauses (rule #9), prefer commas or parentheses over em dashes.

## 17. Delete Trailing -ing Labels

AI tacks a present participle phrase onto the end of a sentence to inject
shallow analysis that says nothing the sentence did not already say. This is
one of the strongest AI tells in academic writing: real economists do not write
this way.

**Avoid:**
- "Trade openness increased sharply after the reform, contributing to the
  growing body of evidence on trade liberalization."
- "The coefficient is negative and significant, highlighting the importance of
  financial frictions in shaping firm investment decisions."
- "We find heterogeneous effects across income groups, underscoring the need
  for targeted policy interventions."

**Fix:** Delete the -ing phrase entirely. If the point it makes is genuinely
new, promote it to its own sentence with a concrete claim.

**Write instead:**
- "Trade openness increased sharply after the reform."
- "The coefficient is negative and significant at the 1 percent level."
- "The effect is larger for low-income students (0.22 SD) than high-income
  students (0.09 SD)."

The test: cover the -ing phrase with your hand. Does the sentence lose any
specific information? If not, delete it.
