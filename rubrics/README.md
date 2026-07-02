# Scoring Rubrics

This directory contains the structured scoring rubrics used by the Scientific Reviewer
Agent to evaluate papers consistently and transparently.

## How to Use

**In Stage 13 (Risk Analysis & Generate Review):**

1. Load all six rubrics from this directory.
2. Read the relevant analysis documents (Stages 3-12 output) that provide the evidence
   base for each rubric dimension.
3. Assign a score of 1-5 for each dimension, following the level definitions in the
   corresponding rubric file.
4. Justify each score by citing specific evidence from analysis stages. Every score
   must link to at least one concrete finding (e.g., "Stage 4 found Eq.(7) has a
   dimensional inconsistency — Correctness drops to 3").
5. Apply journal-specific thresholds (see table below). A score at or above the
   journal threshold means the paper meets that journal's bar on that dimension.
6. Record the score, threshold, pass/fail, and justification in the Rubric Scores
   table of the final review report.

**Scoring principle:** A score is a judgment about the paper's current state,
not about whether it can be fixed. If a paper has a fixable major error, it gets
a low correctness score now — the fact that it could be fixed is reflected in the
recommendation (Major Revision vs. Reject), not in the score.

## Rubric Index

| Dimension | File | What It Evaluates |
|-----------|------|-------------------|
| **Novelty** | [novelty.md](novelty.md) | Is the contribution new and non-obvious? Has this been reported before? |
| **Correctness** | [correctness.md](correctness.md) | Are the claims, derivations, data, and logic correct? |
| **Significance** | [significance.md](significance.md) | Does the finding advance the field? How broad is the impact? |
| **Methodology** | [methodology.md](methodology.md) | Are the methods appropriate, properly applied, and converged? |
| **Presentation** | [presentation.md](presentation.md) | Is the paper well-written, clearly organized, and properly formatted? |
| **Reproducibility** | [reproducibility.md](reproducibility.md) | Can the results be reproduced from the information provided? |

## Journal Thresholds

Minimum scores required by journal tier. Loaded from `knowledge/journals/` during
reviews; this table provides the canonical reference.

| Journal | Novelty Min | Correctness Min | Notes |
|---------|------------|-----------------|-------|
| Nature / Science | 5 | 4 | Paradigm-shifting only; fundamental correctness required even for exploratory work |
| PRL / PRX | 4 | 4 | Significant advance with broad appeal; minimum correctness bar same as top journals |
| PRB | 3 | 4 | Must significantly advance physics — "mere correctness is not sufficient" |
| APL | 3 | 3 | Applied relevance can compensate for moderate novelty |
| Adv. Mater. | 4 | 3 | Performance claim must be competitive; mechanism understanding required |

**Rejection triggers by journal** (from individual journal profiles in `knowledge/journals/`):

- **Nature / Science:** Incremental work, narrow interest, insufficient advance, any score below threshold.
- **PRL / PRX:** Marginal extension, repetition without new insight, not accessible to broad audience, any score below threshold.
- **PRB:** "Mere correctness is not sufficient" — paper must significantly advance physics understanding. No credit for "correct but uninteresting."
- **APL:** Method not sufficiently validated, impact too narrow for applied physics community. Correct but poorly validated work fails.
- **Adv. Mater.:** Performance not competitive with state-of-art, mechanism not understood. A good measurement without mechanistic insight fails.

## Score Reference

All rubrics use this 1-5 scale:

| Score | Label | Meaning |
|-------|-------|---------|
| 5 | Outstanding | Meets or exceeds the highest standards; no significant issues |
| 4 | Strong | Minor issues only; core claims and methods are solid |
| 3 | Adequate | One or more non-trivial issues; still publishable with revisions |
| 2 | Weak | Multiple significant issues; below most journal standards |
| 1 | Unacceptable | Fundamental problems; not publishable in any reputable journal |

## Evidence Requirement

Every rubric score must be supported by specific evidence from the analysis stages.
A score without evidence is inadmissible. The justification must follow this pattern:

```
Dimension: Novelty
Score: 3
Justification: The central claim of a new coupling mechanism (C-01) is partially
precedented. Stage 9 found that Ref.[15] (Chen et al., 2023) demonstrated the same
mechanism in a related system, though the present paper extends it to a new material
class. This is a non-trivial extension — Novelty = 3 (Meaningful Contribution).
Meets threshold? Yes (PRB requires 3).
Evidence sources: Stage 9 (I-17, I-18), analysis/09_literature_comparison.md
```

## Maintenance

- When a new journal is added to `knowledge/journals/`, update the threshold table
  in this README.
- When a rubric is revised, ensure the skill files in `skills/` remain consistent
  with the new level definitions.
- Rubrics should be independent of journal profiles and reviewer profiles —
  they define absolute quality standards, not journal-relative ones.
