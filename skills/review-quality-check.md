# Review Quality Check Skill

## Trigger

Invoked AFTER a review (first or revision) is generated. Validates the review itself — not the paper.

- User says: "validate this review," "quality check," "audit the review"
- Auto-invoked after Stage 13 (first-review) or R5 (revision-review)

**CRITICAL:** This skill MUST run as a **fresh subagent** — zero context from the review process. See Independence Constraint below.

---

## Independence Constraint

The quality check subagent receives ONLY:
- The review report (`report/review.md` or `report/revision_review.md`)
- The risk analysis (`analysis/13_risk_analysis.md`)
- The claim extraction (`analysis/02_claim_extraction.md`)
- The paper (`manuscript/paper.md`)
- 3 benchmark examples from `examples/`
- `reviewer_memory/profile.md`
- This skill file (evaluation criteria)

**It does NOT receive:** conversation history, intermediate analysis documents, or review generation instructions.

---

## Evaluation Dimensions (7 dimensions, weighted)

### Dimension 1: Evidence Precision (weight 25%)

Does every comment cite specific paper locations with quoted text?

| Checkpoint | Measurement | Scoring |
|-----------|------------|---------|
| Location density | Specific citations (page/paragraph/eq/figure) per comment | ≥1.0 = 1pt, ≥0.5 = 0.5pt, <0.5 = 0pt |
| Quotation presence | Fraction of critical/major comments with direct quotes | ≥80% = 1pt, 50-80% = 0.5pt, <50% = 0pt |
| Literature precision | Fraction of literature refs with DOI/arXiv/journal | ≥80% = 1pt, 50-80% = 0.5pt, <50% = 0pt |
| Location specificity | "Page X, paragraph Y" vs just "Section X" | ≥80% specific = 1pt, 50-80% = 0.5pt |
| Forbidden phrases | Count of vague statements ("seems questionable", "lacks novelty", "not convincing") | 0 = 1pt, 1-2 = 0.5pt, 3+ = 0pt |

**Normalize:** Sum / 5 × 5 = Score (0-5)

---

### Dimension 2: Technical Accuracy (weight 20%)

Is the review's own technical analysis correct?

| Checkpoint | Measurement | Scoring |
|-----------|------------|---------|
| Numerical cross-check | Are numerical claims in the review verified against the paper? | ≥80% verified = 1pt, 50-80% = 0.5pt |
| Evidence traceability | Can each critical/major comment be traced: paper location → evidence? | ≥90% traceable = 1pt, 70-90% = 0.5pt, <70% = 0pt |
| Symmetry/terminology check | Does review catch terminology errors? If paper has an error and review missed it = 0pt | Caught = 1pt, Paper correct = 1pt, Missed = 0pt |
| Internal consistency check | Does review cross-check text vs figures / main text vs SI? | Present = 1pt, Absent = 0pt |
| Formula coverage | Fraction of numbered equations referenced or discussed | ≥80% = 1pt, 50-80% = 0.5pt |

**Normalize:** Sum / 5 × 5 = Score (0-5)

---

### Dimension 3: Constructive Value (weight 20%)

Does the review tell the authors what to DO, not just what is wrong?

| Checkpoint | Measurement | Scoring |
|-----------|------------|---------|
| Suggestion ratio | Fraction of comments with specific actionable suggestions | ≥80% = 1pt, 50-80% = 0.5pt, <50% = 0pt |
| Suggestion specificity | "Re-derive Eq.(5)" vs "Fix this" | ≥80% concrete = 1pt, 50-80% = 0.5pt |
| Prioritization | Does review distinguish "must fix" vs "should fix" vs "optional"? | Explicit = 1pt, Severity-only = 0.5pt, None = 0pt |
| Actionability | Would an author know exactly what to do for each critical/major comment? | All = 1pt, Most = 0.5pt, Few = 0pt |
| No destructive-only comments | Comments criticizing without any constructive element | 0 = 1pt, 1 = 0.5pt, 2+ = 0pt |

**Normalize:** Sum / 5 × 5 = Score (0-5)

---

### Dimension 4: Conceptual Rigor (weight 10%)

Does the review engage with concepts and assumptions at a deep level?

| Checkpoint | Measurement | Scoring |
|-----------|------------|---------|
| Definition challenges | Count of definition-level critiques | ≥2 = 1pt, 1 = 0.5pt, 0 = 0pt |
| Hidden assumption detection | Does review identify unstated assumptions? | Yes = 1pt, Mentions = 0.5pt, No = 0pt |
| Logical chain analysis | Does review trace at least one conclusion through reasoning chain? | Yes = 1pt, Mentions = 0.5pt, No = 0pt |
| Alternative interpretation | Does review propose alternative explanations? | Yes = 1pt, Generic = 0.5pt, No = 0pt |

**Normalize:** Sum / 4 × 5 = Score (0-5)

---

### Dimension 5: Journal Calibration (weight 10%)

Is the recommendation calibrated to the journal?

| Checkpoint | Measurement | Scoring |
|-----------|------------|---------|
| Journal standard awareness | Does review reference journal-specific standards? | Yes = 1pt, Implied = 0.5pt, No = 0pt |
| Recommendation-evidence alignment | Does recommendation follow from severity distribution? | Aligned = 1pt, Questionable = 0.5pt |
| Severity calibration | Are 3 random issues correctly classified as Critical/Major/Minor? | All correct = 1pt, 2 correct = 0.5pt |
| Transfer suggestion | If recommending transfer, is a specific journal suggested? | N/A = 1pt, Yes+reason = 1pt, Missing = 0pt |

**Normalize:** Sum / 4 × 5 = Score (0-5)

---

### Dimension 6: Balanced Framing (weight 10%)

Is the tone professional and balanced?

| Checkpoint | Measurement | Scoring |
|-----------|------------|---------|
| Positive acknowledgment | Does opening acknowledge specific merits? | Yes = 1pt, Generic = 0.5pt, Absent = 0pt |
| Tone consistency | Ad hominem, dismissive language, sarcasm? | None = 1pt, 1 instance = 0.5pt |
| Evidence-proportionality | Do strongest criticisms have most evidence? | Yes = 1pt, Roughly = 0.5pt, Inverse = 0pt |
| Summary proportionality | Does summary fairly balance positive/negative? | Yes = 1pt, Skewed = 0.5pt |

**Normalize:** Sum / 4 × 5 = Score (0-5)

---

### Dimension 7: Practical Assessment (weight 5%)

Does the review assess real-world feasibility?

| Checkpoint | Measurement | Scoring |
|-----------|------------|---------|
| Feasibility | Does review comment on practical realizability? | Yes = 1pt, Mentions = 0.5pt, No = 0pt |
| DFT/computational adequacy | Are convergence/U-value/supercell checked? | Yes = 1pt, Partial = 0.5pt, N/A = skip |

**Normalize:** Sum / (applicable checkpoints) × 5 = Score (0-5)

---

## Scoring

**Overall Score** = Σ(dimension_score × dimension_weight) for applicable dimensions

N/A dimensions: weight redistributed proportionally.

| Score | Verdict |
|-------|---------|
| 4.0-5.0 | **PASS** — Meets or exceeds quality benchmarks |
| 3.0-3.9 | **PASS WITH WARNINGS** — Adequate, specific weaknesses noted |
| 2.0-2.9 | **FAIL** — Significant gaps, fix before delivery |
| < 2.0 | **CRITICAL FAIL** — Must regenerate |

**Minimum acceptable:** 3.0

---

## Benchmark Calibration

Before scoring, read 3 benchmark examples from `examples/`:
- 1 reject: `examples/reject/example.md`
- 1 major_revision: `examples/major_revision/example.md`  
- 1 minor_revision: `examples/minor_revision/example.md`

Extract baseline statistics: location citation density, quotation rate, suggestion specificity. A review matching or exceeding these baselines scores ≥4.0 on that dimension.

---

## Output

Write to `report/quality_check.md` (first review) or `report/revision_quality_check.md` (revision review).

```markdown
# Review Quality Assessment

**Review:** [path] | **Paper:** [ID] | **Date:** [date]
**Overall Score:** X.X / 5.0 | **Verdict:** [PASS / PASS WITH WARNINGS / FAIL]

## Dimension Scores

| Dimension | Weight | Score | Status |
|-----------|--------|-------|--------|
| Evidence Precision | 25% | X.X | |
| Technical Accuracy | 20% | X.X | |
| Constructive Value | 20% | X.X | |
| Conceptual Rigor | 10% | X.X | |
| Journal Calibration | 10% | X.X | |
| Balanced Framing | 10% | X.X | |
| Practical Assessment | 5% | X.X | |
| **TOTAL** | **100%** | **X.X** | |

## Benchmark Comparison

| Metric | Target Review | Benchmark Avg | Delta |
|--------|-------------|---------------|-------|
| Location citations/comment | X.X | X.X | ±X% |
| Quotation rate | X% | X% | ±X% |
| Suggestion specificity | X% | X% | ±X% |
| Forbidden phrases | X | X | |

## Key Findings

**Strengths:** [What the review does well]

**Weaknesses:** [Specific gaps with locations in review]

## Required Fixes (if FAIL)

1. [Dimension X]: [Issue] → [Required action]

## Independence Verification

- [x] Fresh subagent — no context from review generation
```

---

## Integration

### First-Review Pipeline

After Stage 13 produces `report/review.md`, run this check BEFORE delivering:

```
Stage 13: Risk Analysis & Generate Review
    │
Stage 13b: Quality Check  ← NEW (mandatory)
    │
    ├─ PASS (≥3.0) → Deliver review
    └─ FAIL (<3.0) → Fix Stage 13, re-run (max 2 retries)
```

### Revision-Review Pipeline

After R5 produces `report/revision_review.md`:

```
R5: Generate Revision Review
    │
R5b: Quality Check  ← NEW (mandatory)
    │
    ├─ PASS → Deliver
    └─ FAIL → Fix, re-run
```
