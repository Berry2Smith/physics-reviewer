# Paper Summary Template

Short template for a standalone paper summary. Can be used as a prefatory section in any review or as a separate deliverable (e.g., for the editor or for personal reference before writing the full review).

## Output Structure

```markdown
# Paper Summary: [Manuscript ID]

## Bibliographic Information

- **Title:** [Full paper title]
- **Authors:** [Author list]
- **Target Journal:** [Journal name]
- **Manuscript Type:** [Letter / Regular Article / Communication / Review]
- **arXiv ID:** [if applicable]

---

## What Problem Does It Solve?

[1-2 sentences. What is the research question or gap the paper addresses?]

---

## What Did They Do?

[2-4 sentences. What methods did they use? What calculations/experiments did they perform?
What systems did they study? Be specific about methodology.]

---

## What Did They Find?

[2-4 sentences. What are the key results? What claims do they make?
Focus on the most important findings, not every detail.]

---

## What Do They Conclude?

[1-2 sentences. What is the take-home message? What do the authors claim their work means for the field?]

---

## Structure Map

Brief section-by-section overview for navigation.

| Section | Title | Key Content |
|---------|-------|------------|
| 1 | [Title] | [What this section covers, 1 sentence] |
| 2 | [Title] | [...] |
| ... | ... | ... |

---

## Key Claims (Top 5)

The 5 most central claims in the paper, ranked by importance to the paper's argument.

1. **[Claim]**
   - **Type:** [Theoretical / Computational / Experimental / Interpretive]
   - **Location:** Section X, [Eq.(Y) / Fig.(Z) / Para W]
   - **Paper's Evidence:** [What the paper cites as support.]
   - **Centrality:** [Core claim / Supporting claim / Peripheral]

2. ...

---

## Methods Summary

| Method | Purpose | Key Parameters | Notes |
|--------|---------|---------------|-------|
| [e.g., DFT (VASP)] | [Electronic structure] | [U, SOC, k-mesh, cutoff] | [Any notable details] |
| [e.g., Monte Carlo] | [Magnetic ordering temperature] | [Spin Hamiltonian, supercell] | [...] |
| ... | ... | ... | ... |

---

## Figures Index

| Figure | Description | Key Data Shown | Cross-Referenced Text |
|--------|------------|---------------|----------------------|
| Fig. 1 | [Caption summary] | [What data is plotted] | Section X, Para Y |
| Fig. 2 | [...] | [...] | [...] |
| ... | ... | ... | ... |

---

## Equations Index

| Equation | Meaning | Variables | Key Assumptions |
|----------|---------|-----------|-----------------|
| Eq.(1) | [What it represents] | [Key variables] | [Hidden assumptions, approximations] |
| Eq.(2) | [...] | [...] | [...] |
| ... | ... | ... | ... |
```

## Usage Notes

- **Navigation aid, not a source of truth.** The summary must never substitute for reading the original paper. All claims, numbers, and quotes in the final review must be verified against the original manuscript.
- **Keep it factual.** Do not evaluate, judge, or critique in the summary. Evaluation belongs in the review.
- **The Structure Map is for the reviewer's own navigation.** It helps quickly locate sections during the review process.
- **The Key Claims list drives verification priority.** Claims marked Core should receive the most thorough verification in all analysis stages.
- **The Methods Summary should capture parameters relevant to verification.** For DFT: U, SOC, k-points, energy cutoff, pseudopotential, supercell size. For experiments: sample details, measurement conditions, error ranges.
