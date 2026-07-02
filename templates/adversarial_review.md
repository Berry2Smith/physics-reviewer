# Adversarial Review Template

Template for the output of the A1-A7 adversarial review pipeline. This review is run **independently** after the normal first review is complete. It does not modify the normal review report. Its purpose is to pressure-test the paper's claims by actively seeking to falsify them.

## Default Posture

Assume the paper's conclusions **may be wrong**. Actively seek to falsify, not to confirm. This review asks: "What would it take for this paper to be incorrect?" rather than "Is this paper correct?"

## Output Structure

```markdown
# Adversarial Review Report for [Manuscript ID]

**Status:** Independent adversarial analysis. Does not modify or replace the normal review report.
**Date:** [YYYY-MM-DD]
**Reviewer Posture:** Actively seeking to falsify paper claims.

---

## Executive Summary

[2-3 sentences summarizing the adversarial review: how many claims were stress-tested,
whether any fatal issues were found, overlap with normal review, and unique adversarial findings.]

---

## Finding Source Labels

All findings in this report are labeled with their adversarial analysis source:

| Label | Source Stage | Description |
|-------|-------------|-------------|
| [Adversarial-A1] | Assumption Audit | Issues from unstated or unjustified assumptions |
| [Adversarial-A2] | Counterexample Construction | Claims that fail under counterexample conditions |
| [Adversarial-A3] | Sensitivity Analysis | Conclusions sensitive to parameter variation |
| [Adversarial-A4] | Alternative Explanation | Phenomena explainable by simpler/different mechanisms |
| [Adversarial-A5] | Stress Test | Theory breakdown under extreme/edge conditions |
| [Adversarial-A6] | Devil's Questions | Questions the paper cannot answer with its current evidence |
| [Adversarial-A7] | Top Reject Risks | Severity-ranked issues, fatal-level findings |

---

## A1: Assumption Audit

### Explicit Assumptions

[Table of every explicit assumption stated in the paper.]

| # | Assumption | Location | Justification in Paper | Assessment |
|---|-----------|----------|------------------------|------------|
| 1 | [Assumption] | Page X, Para Y | [How the paper justifies it, if at all] | [Valid / Questionable / Unjustified] |

### Implicit (Unacknowledged) Assumptions

[Table of assumptions the paper makes without stating them.]

| # | Assumption | Where Implicit | Why It Matters | Failure Condition |
|---|-----------|---------------|----------------|-------------------|
| 1 | [Assumption] | Section X, Eq.(Y) | [Why this assumption is load-bearing] | [Under what conditions this assumption breaks] |

### Assumption Risk Assessment

[Adversarial-A1] **Finding A1.1: [Title]**
- **Assumption:** [Which assumption is at issue.]
- **Failure Condition:** [When and how it fails.]
- **Consequence if Invalid:** [What happens to the paper's conclusions.]
- **Evidence:** [Why the assumption may be problematic — extreme case analysis, literature precedent, physical argument.]
- **Recommendation:** [What the authors should do to address this — justify, relax, or acknowledge the assumption.]

---

## A2: Counterexample Construction

### Attempted Counterexamples

[For each core claim, document the attempt to construct a counterexample.]

| Claim | Location | Counterexample Attempt | Result |
|-------|----------|----------------------|--------|
| [Claim summary] | Page X, Para Y | [Method: parameter limit, boundary test, symmetry argument] | [Claim holds / Claim fails / Inconclusive] |

### Counterexample Findings

[Adversarial-A2] **Finding A2.1: [Title]**
- **Target Claim:** [Which claim is challenged.]
- **Counterexample:** [The specific counterexample — extreme parameter values, boundary conditions, symmetry operation.]
- **Why It Contradicts:** [How the counterexample violates the claim.]
- **Paper's Defense:** [Does the paper have any mechanism that would block this counterexample?]
- **Recommendation:** [What the authors should do — restrict claim scope, add qualifying conditions, or acknowledge limitation.]

[If no counterexamples were found, state: "No viable counterexamples were identified for the paper's core claims within the explored parameter space and boundary conditions."]

---

## A3: Sensitivity Analysis

### Parameter Sensitivity Matrix

| Parameter | Paper Value | Test Range | Conclusion Sensitivity | Assessment |
|-----------|------------|------------|----------------------|------------|
| [e.g., U] | [value] | [±20%] | [High / Medium / Low] | [Robust / Sensitive / Critical] |
| [e.g., k-mesh] | [value] | [± variation] | [...] | [...] |

### Sensitivity Findings

[Adversarial-A3] **Finding A3.1: [Title]**
- **Parameter:** [Which parameter.]
- **Sensitivity:** [How much the conclusions change with parameter variation.]
- **Paper's Convergence Evidence:** [What the paper provides — or notes that it provides none.]
- **Risk:** [Whether small parameter changes could alter the paper's conclusions.]
- **Recommendation:** [Convergence tests needed, parameter space exploration, or acknowledgment of sensitivity.]

---

## A4: Alternative Explanations

### Phenomenon-by-Phenomenon Analysis

[For each key phenomenon the paper claims to explain:]

| Phenomenon | Paper's Explanation | Alternative Mechanism | Distinguishing Test |
|------------|-------------------|----------------------|-------------------|
| [Phenomenon] | [Paper's model] | [Alternative model/mechanism] | [What experiment/calculation would distinguish] |

### Alternative Explanation Findings

[Adversarial-A4] **Finding A4.1: [Title]**
- **Phenomenon:** [Which phenomenon.]
- **Paper's Claim:** [What the paper says explains it.]
- **Alternative:** [A simpler or different mechanism that could produce the same observations.]
- **Why Plausible:** [Physical reasoning, literature precedent, or symmetry argument supporting the alternative.]
- **Distinguishability:** [Can the paper's explanation and the alternative be distinguished with the available data?]
- **Recommendation:** [Acknowledge the alternative, provide evidence ruling it out, or add a distinguishing test.]

---

## A5: Stress Test

### Theory Stress Test Results

| Stress Condition | Applied To | Paper's Prediction | Expected Behavior | Result |
|-----------------|-----------|-------------------|------------------|--------|
| [e.g., T → 0 limit] | [Model/Equation] | [What the paper predicts] | [What physics requires] | [Consistent / Inconsistent / Undefined] |
| [e.g., Large field limit] | [...] | [...] | [...] | [...] |

### Stress Test Findings

[Adversarial-A5] **Finding A5.1: [Title]**
- **Stress Condition:** [What extreme condition was applied.]
- **Paper's Behavior:** [How the paper's theory/model behaves under stress.]
- **Physical Expectation:** [What physics requires in this limit.]
- **Discrepancy:** [Where they differ, and why it matters.]
- **Recommendation:** [Fix the theory, restrict its domain of applicability, or explain the unexpected behavior.]

---

## A6: Devil's Questions

The 10 most challenging questions the paper must answer. Each question:
- Targets a specific weakness or hidden assumption
- Requires concrete evidence to answer
- Is scientifically legitimate (not nitpicking)

1. [Adversarial-A6] **[Question 1]**
   - **Target:** [Which claim, assumption, or gap this question exposes.]
   - **Why Critical:** [What hangs on the answer.]

2. [Adversarial-A6] **[Question 2]**
   - **Target:** [...]
   - **Why Critical:** [...]

[Continue through Question 10.]

---

## A7: Top Reject Risks

### Severity Ranking

All issues identified across A1-A6, ranked by severity.

| Rank | Finding | Source | Severity | Overlap with Normal Review? | Fatal? |
|------|---------|--------|----------|---------------------------|--------|
| 1 | [Finding] | [Adversarial-A#] | Fatal / Severe / Moderate / Minor | Yes / No / Partial | Yes / No |
| 2 | [...] | [...] | [...] | [...] | [...] |
| ... | ... | ... | ... | ... | ... |

**Severity Definitions:**
- **Fatal** — The paper's core claim is demonstrably false, or a hidden assumption invalidates the main conclusion. Instant reject.
- **Severe** — A major gap or unresolved alternative explanation that significantly undermines the paper's conclusions. Major revision or reject.
- **Moderate** — A legitimate concern that should be addressed but does not invalidate the core contribution.
- **Minor** — A point worth noting but not affecting the overall assessment.

### Fatal-Level Findings

[If any findings are classified as Fatal, list them here with full detail.
These are "instant reject" level issues.
If none, state: "No fatal-level issues were identified in the adversarial review."]

---

## Overlap Analysis

### Findings Also in Normal Review

[Compare adversarial findings against the normal review report.
Identify which adversarial findings overlap with issues already raised in the normal review.]

| Adversarial Finding | Overlaps With | Same Conclusion? | Additional Detail from Adversarial? |
|--------------------|--------------|-----------------|-------------------------------------|
| [A#.#] | Normal Review Comment X.Y | Yes / No / Partial | [What the adversarial review adds] |

### Findings Unique to Adversarial Review

[Findings that the normal review did not identify.
These are the "value-add" of the adversarial review.]

| Adversarial Finding | Why Not in Normal Review? | Significance |
|--------------------|--------------------------|-------------|
| [A#.#] | [Not detectable without adversarial posture / deeper analysis / different lens] | [Impact on assessment] |

---

## Adversarial Review Conclusion

[Overall assessment of the paper's robustness under adversarial scrutiny.
Summarize: how many claims survived, how many were challenged, whether the adversarial review
changes the overall assessment, and what the most important adversarial findings are.]

---

## Evidence Traceability Index

| Finding | Paper Location | Adversarial Stage | Evidence Type | Evidence Reference |
|---------|---------------|-------------------|---------------|-------------------|
| A1.1 | Page X, Para Y | A1: Assumption Audit | Physical argument | [reference] |
| A2.1 | Eq.(Z) | A2: Counterexample | Extreme limit analysis | [reference] |
| ... | ... | ... | ... | ... |
```

## Key Differences from Normal Review Templates

1. **Adversarial posture** — The report explicitly states it assumes the paper may be wrong. It is a stress test, not a balanced assessment.
2. **Finding source labels** — Every finding is tagged with its adversarial stage source: [Adversarial-A1] through [Adversarial-A7].
3. **Independence** — The adversarial review does not modify or replace the normal review. It is a separate document.
4. **Overlap analysis** — The adversarial review explicitly compares itself against the normal review, identifying what is shared and what is unique.
5. **Devil's Questions** — A6 produces 10 pointed questions that are part of the output, not just an analysis document.
6. **No recommendation** — The adversarial review does not make a publication recommendation. It identifies risks and severity, leaving the decision to the normal review process.

## Constraints

- **MUST NOT modify the normal review report.** The adversarial review is an independent companion document.
- **ALL criticisms MUST be evidence-based.** No speculation without scientific foundation.
- **MUST identify which adversarial findings overlap with normal review** and which are unique to adversarial analysis.
- **Label every finding** with its source stage: [Adversarial-A1] through [Adversarial-A7].
- **NO recommendation.** The adversarial review does not decide Accept/Revise/Reject. It identifies risks and severity.
