# First Review Template

Template for the output of the 13-stage first review pipeline. Used for new manuscripts in the first round of review.

## Output Structure

```markdown
# Referee Report for [Manuscript ID]

**Recommendation:** [Accept / Minor Revision / Major Revision / Reject]

---

## Summary

[2-3 sentences summarizing what the paper does, its main methods, and its key findings.
Do not evaluate here — describe objectively.]

---

## Overall Assessment

[One to two paragraphs evaluating the paper holistically against the target journal's standards.
Reference specific rubric scores. Structure the assessment around these dimensions:

- **Novelty and Originality** — Score: X/5. [Brief justification with rubric level reference.]
- **Scientific Correctness** — Score: X/5. [Brief justification.]
- **Significance and Impact** — Score: X/5. [Brief justification.]
- **Methodology** — Score: X/5. [Brief justification.]
- **Presentation and Clarity** — Score: X/5. [Brief justification.]
- **Reproducibility** — Score: X/5. [Brief justification.]

Conclude with a one-sentence synthesis of whether the paper meets the journal's bar.]

---

## Detailed Comments

### [Category: e.g., Novelty and Originality]

**Comment 1.1**
- **Observation:** [What the paper claims — specific statement, result, or interpretation.]
- **Evidence:** [Specific quote from paper (page, paragraph), figure number, equation number, or reproduced calculation result. Must cite exact location.]
- **Analysis:** [Why this is problematic. What standard it fails. Reference to which analysis stage identified this issue.]
- **Impact:** [How this affects the paper's conclusions, significance, or publishability.]
- **Suggestion:** [Concrete, actionable recommendation for what the authors should do to address this.]

**Comment 1.2**
- **Observation:** [...]
- **Evidence:** [...]
- **Analysis:** [...]
- **Impact:** [...]
- **Suggestion:** [...]

### [Category: e.g., Scientific Correctness]

**Comment 2.1**
- **Observation:** [...]
- **Evidence:** [...]
- **Analysis:** [...]
- **Impact:** [...]
- **Suggestion:** [...]

[Repeat for each comment in each category.]

### [Category: e.g., Completeness and Methodology]

[Same structure.]

### [Category: e.g., Presentation and Clarity]

[Same structure — typically includes proofreading findings from Stage 3 and figure issues from Stage 12.]

### [Category: e.g., Literature Context]

[Same structure — typically includes findings from Stage 9.]

---

## Summary of Required Changes

### Critical (must be addressed for publication)
1. **[Issue label]** — [One-line description with paper location reference.]

### Major (should be addressed)
1. **[Issue label]** — [One-line description with paper location reference.]

### Minor (suggested improvements)
1. **[Issue label]** — [One-line description with paper location reference.]

---

## Recommendation Justification

[Explicit justification for the recommendation decision. Must reference:

1. **Rubric scores** — How the scores across all dimensions support this recommendation.
2. **Journal standards** — How the paper does or does not meet the specific thresholds of the target journal (cite the journal profile from `knowledge/journals/`).
3. **Severity of issues** — Why the identified issues collectively warrant this recommendation rather than a different one.
4. **Revisability** — For Major Revision: what specific changes would make this publishable. For Reject: whether the issues are fundamental (cannot be fixed by revision) or the bar is simply not met.
5. **Decision rule applied** — e.g., "Any Correctness score below 3 triggers Major Revision or Reject." Cite the specific rule from rubrics or journal profile.]

---

## Evidence Traceability Index

[Optional but recommended: a table mapping each Critical and Major comment to its evidence sources.]

| Comment | Paper Location | Analysis Stage | Evidence Type | Evidence Reference |
|---------|---------------|----------------|---------------|-------------------|
| 1.1 | Page X, Para Y | Stage 9: Literature | Quoted text | Ref [N] demonstrates... |
| 2.1 | Eq.(Z) | Stage 4: Formula | Recalculated | SymPy output in 04_formula_reproduction.md |
| ... | ... | ... | ... | ... |
```

## Evidence Chain Requirement

Every comment classified as **Critical** or **Major** in the final review MUST satisfy all three traceability requirements:

1. **Paper location trace** — The comment must cite the exact location in the manuscript: page number, paragraph, equation number, figure number, or section. Vague references ("the paper claims...") are not acceptable.

2. **Analysis stage trace** — The comment must identify which analysis stage (1-13) discovered the issue. Example: "Identified in Stage 4: Formula Verification" or "Detected during Stage 7: Logic Verification."

3. **Original evidence** — The comment must include the actual evidence that supports the finding. This can be:
   - A direct quote from the paper (with location)
   - Output from a verification tool (SymPy derivation, numerical recalculation)
   - A specific literature reference and what it shows
   - A figure excerpt or data point with explanation

**Without all three, a critical/major comment is not admissible in the final review.**

## Comment Organization Rules

- **Group comments by category, not by pipeline stage.** Categories should make sense to authors: Novelty, Correctness, Methodology, Presentation, Literature Context.
- **Within each category, order by severity:** Critical issues first, then Major, then Minor.
- **Number comments as `CategoryNumber.CommentNumber`** (e.g., Comment 2.3 = third comment in second category).
- **Category labels are flexible** — choose categories that fit the paper. Common categories: Novelty and Originality, Scientific Correctness, Completeness and Methodology, Presentation and Clarity, Literature Context, Reproducibility.

## Tone Guidelines

- **Professional and constructive.** The goal is to improve the paper, not to attack the authors.
- **Evidence-based, never personal.** Every criticism must be about the work, supported by evidence.
- **Specific over general.** "The derivation in Eq.(5) contains an algebraic error at step 3" is acceptable. "The mathematics is questionable" is not.
- **Actionable suggestions.** Every comment should tell the authors what to do. "Fix this" is not actionable. "Re-derive Eq.(5) starting from Eq.(3), checking the substitution from Eq.(4) — the factor of 2 appears to be missing" is actionable.
