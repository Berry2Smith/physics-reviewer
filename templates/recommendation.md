# Recommendation Template

Structured template for the recommendation section of a review. This can be embedded at the end of any review report or used as a standalone justification document. It forces explicit cross-referencing with rubric scores, journal standards, and decision rules.

## Output Structure

```markdown
# Recommendation for [Manuscript ID]

**Recommendation:** [Accept / Minor Revision / Major Revision / Reject]
**Target Journal:** [Journal name]
**Review Round:** [1 / 2 / 3 / ...]

---

## Rubric Score Summary

| Dimension | Score (1-5) | Level | Journal Threshold | Meets Threshold? |
|-----------|------------|-------|-------------------|-----------------|
| **Novelty and Originality** | [X] | [Level label] | [Journal minimum] | Yes / No |
| **Scientific Correctness** | [X] | [Level label] | [Journal minimum] | Yes / No |
| **Significance and Impact** | [X] | [Level label] | [Journal minimum] | Yes / No |
| **Methodology** | [X] | [Level label] | [Journal minimum] | Yes / No |
| **Presentation and Clarity** | [X] | [Level label] | [Journal minimum] | Yes / No |
| **Reproducibility** | [X] | [Level label] | [Journal minimum] | Yes / No |

**Score notes:** [Explain any scores that need additional context — e.g., "Correctness 2 because the derivation in Eq.(5) contains a sign error that propagates to the main result."]

---

## Journal Standards Alignment

[How the paper aligns with the target journal's specific acceptance criteria.
Reference the journal profile from `knowledge/journals/[journal].md`.
For each criterion the journal requires, state whether the paper meets it and why.]

| Journal Criterion | Paper Assessment | Evidence |
|------------------|-----------------|----------|
| [Criterion from journal profile] | [Meets / Partially Meets / Does Not Meet] | [Brief evidence from the paper or review findings] |
| [...] | [...] | [...] |

---

## Issue Severity Summary

| Severity | Count | Examples |
|----------|-------|----------|
| **Critical** | [N] | [Brief label for top 1-2] |
| **Major** | [N] | [Brief label for top 1-2] |
| **Minor** | [N] | [Brief label for top 1-2] |

---

## Decision Justification

### Why This Recommendation?

[Explicit justification for why this particular recommendation. Must answer:

1. **What rubric dimensions drove the decision?** — Which scores are above/below threshold, and why those dimensions matter most for this paper.
2. **What issues were decisive?** — Which specific findings (with comment references) most influenced the recommendation.
3. **What would change the decision?** — For Major Revision: what specific changes would make this Acceptable? For Reject: could any revision fix the fundamental problems? For Accept: is there any remaining concern?

Use this structure for the justification:]

**Primary Driver:** [The single most important factor — usually the lowest rubric score or the most severe issue.]
**Supporting Factors:** [2-3 additional factors that reinforce the primary driver.]
**Countervailing Factors:** [Any strengths or mitigating factors that argue for a different recommendation — and why they were overridden.]
**Final Decision Rule:** [Cite the specific decision rule applied, e.g., "Any rubric dimension below the journal threshold triggers Major Revision." "Correctness score below 3 is a mandatory reject trigger for all journals." "PRL's 'marginal extension' rejection trigger applies because..."]

### Revisability Assessment

[Only for Major Revision recommendations. For Accept: state "N/A (recommended for acceptance)." For Reject: state whether the issues are fundamental (unfixable) or the bar is simply not met (one could imagine a substantially different version being publishable).]

**Is this fixable?** [Yes, through revision / Partially / No, fundamental issues]
**What must change:** [Concrete list of what would need to be different for a higher recommendation.]
**Estimated revision scope:** [Minor (weeks) / Moderate (months) / Major (new work required) / Impossible.]

---

## Recommendation Statement

[Final polished recommendation statement in the reviewer's voice.
This can be used verbatim in the review report.
Should be 2-4 sentences, professional in tone, and directly state the recommendation with key justification.]

---

## Appendix: Decision Rule Reference

[Reference the decision rules that were applied. These come from:
- `rubrics/*.md` (scoring thresholds per journal)
- `knowledge/journals/[journal].md` (journal-specific rejection triggers)
- `CLAUDE.md` (global review principles)

Example decision rules:
- "Novelty < journal threshold → Reject for journals requiring paradigm-shifting work (Nature/Science)."
- "Correctness < 3 → Mandatory Reject or Major Revision for all journals."
- "PRL rejection trigger: 'Marginal extension of previous work' applies when prior work demonstrates the same core result."
- "PRB rejection trigger: 'Mere correctness is not sufficient' applies when the paper is correct but does not advance physics."]
```

## Interaction with Journal Templates

When a journal-specific template exists (e.g., `journal/prl.md`), the recommendation must:
1. **Use the journal's own rating scale** instead of or in addition to the rubric scores. For PRL, that means reporting the 1-5 PRL scale.
2. **Address journal-specific mandatory statements.** For PRL: explicit justification for why the paper belongs in PRL and broad appeal assessment. For PRX: long-term impact assessment.
3. **Apply journal-specific rejection triggers** as decision rules. The PRL "marginal extension" trigger is different from the PRB "mere correctness" trigger.

## Evidence Chain Requirement

The recommendation itself may be a judgment, but it must be traceable:
- **To rubric scores** — Which are traceable to analysis documents.
- **To specific findings** — Each critical/major issue that influenced the recommendation must be traceable to its comment in the review (which in turn traces to analysis stage and paper location).
- **To journal standards** — Which criterion from the journal profile was the basis for each assessment.
