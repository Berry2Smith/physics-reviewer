# Adversarial Review Skill

## Trigger

Invoked AFTER the normal first review is complete. Runs independently as a separate adversarial pass. Typical triggers:

- User says: "adversarial review," "stress test this paper," "adversarial analysis," "devil's advocate review," "try to break this paper"
- User invokes `/adversarial-review` skill explicitly
- A first review is already complete and the user wants a complementary adversarial perspective

**Do NOT invoke for:** first reviews (use `first-review.md`), revision reviews (use `revision-review.md`), or any review where the first-review pipeline has not yet been completed.

**Prerequisite workflow:** The first-review pipeline (`first-review.md`) must have been fully completed for this paper. The adversarial review reuses the first review's analysis products as input and builds an independent, adversarial perspective.

---

## Default Posture

**Assume the paper's conclusions MAY BE WRONG.** Actively seek to falsify, not to confirm.

This is fundamentally different from the normal first review posture ("read as if you suspect something is wrong"). Here, you are a scientific adversary. Your goal is to find every possible way the paper could be incorrect, even if those ways were not flagged by the normal review.

**Key mindset differences from normal review:**

| Aspect | Normal First Review | Adversarial Review |
|--------|--------------------|--------------------|
| Posture | Skeptical verification | Active falsification |
| Goal | Determine if the paper is trustworthy | Find how the paper could be wrong |
| Method | Verify claims individually | Attack claims collectively: assumptions, counterexamples, sensitivity, alternatives |
| Output | Balanced review with recommendation | Ranked risk list with fatal-issue flags |
| Relationship to normal review | N/A (it IS the normal review) | Complements normal review; identifies issues normal review may miss |

**This adversarial posture is NOT about being unfair.** Every criticism must be evidence-based and scientifically legitimate. Speculation without foundation is forbidden. But you are permitted — and expected — to ask questions that a normal review might consider "too aggressive," such as:

- "What if the key assumption is wrong?"
- "Could this entire phenomenon be explained by a simpler, well-known mechanism?"
- "If you change one parameter by 20%, do the conclusions still hold?"
- "What is the most devastating question a hostile reviewer could ask?"

---

## Prerequisites

Before starting the pipeline, verify ALL of the following:

1. **Original paper exists:** `workspace/paper_<id>/manuscript/paper.md` (converted during first review, Stage 1)
2. **All first-review analysis documents exist:** `workspace/paper_<id>/analysis/` populated with Stages 1-13 outputs:
   - `01_paper_summary.md` (paper understanding)
   - `02_claim_extraction.md` (claim extraction — especially the list of core claims and their types)
   - `03_proofreading.md` through `12_figure_analysis.md` (all verification stages)
   - `13_risk_analysis.md` (risk analysis with master issue list)
3. **First review report exists:** `workspace/paper_<id>/report/review.md`
4. **Metadata filled:** `workspace/paper_<id>/metadata/metadata.md` contains at minimum:
   - Paper ID, Title, Authors
   - Journal target
   - Domain / keywords / methods used

If any prerequisite is missing, STOP and instruct the user to complete the first review first. The adversarial review cannot proceed without the first review's outputs.

**Load before starting:**
- Original paper: `workspace/paper_<id>/manuscript/paper.md` (primary source for all stages)
- First review claim extraction: `workspace/paper_<id>/analysis/02_claim_extraction.md` (the list of core claims to attack)
- First review risk analysis: `workspace/paper_<id>/analysis/13_risk_analysis.md` (to identify overlap with normal review findings)
- First review report: `workspace/paper_<id>/report/review.md` (to know what the normal review already covers)
- Journal profile from `knowledge/journals/` (for reject-risk calibration)
- Knowledge domain files from `knowledge/physics/` (for scientific context)

---

## Pipeline Overview

The adversarial review pipeline has **7 sequential stages** (A1-A7):

```
A1: Assumption Audit             ── List all assumptions, identify failure conditions
       │
A2: Counterexample Construction  ── Attempt to construct counterexamples for each core claim
       │
A3: Sensitivity Analysis         ── Test how conclusions respond to parameter variation
       │
A4: Alternative Explanation      ── Propose alternative mechanisms/models for each phenomenon
       │
A5: Stress Test                  ── Push theory to extremes, find breakdown points
       │
A6: Devil's Questions            ── Formulate 10 most challenging, evidence-demanding questions
       │
A7: Top Reject Risks             ── Rank all issues, mark fatal ones, flag overlap with normal review
       │
  Generate Adversarial Report    ── Synthesize A1-A7 into report/adversarial_review.md
```

**Execution strategy:**

1. Run A1 first. It extracts all assumptions (explicit and implicit) from the paper.
2. Run A2 after A1. It uses the assumption audit to guide counterexample construction.
3. Run A3 after A1/A2. Sensitivity analysis can reference both assumptions and counterexample attempts.
4. Run A4. Alternative explanations can be constructed independently but benefit from A1-A3 context.
5. Run A5. Stress test builds on A1 (assumptions) and A3 (sensitivity).
6. Run A6 after A1-A5 complete. The devil's questions synthesize all adversarial findings.
7. Run A7 after A1-A6. The risk ranking requires the full adversarial picture.
8. Generate the final adversarial review report after A7.

**Resumption:** If the review is interrupted, check which output files exist in `analysis/adversarial/` and resume from the first missing stage. Do not re-run completed stages unless the user requests it or the input files have changed.

---

## Stage Execution Rules (MANDATORY — applies to ALL stages)

These rules are non-negotiable. Violating any of them corrupts the adversarial review.

### Rule 1: Evidence-Backed Adversarialism

- **Every adversarial challenge MUST be grounded in evidence** from the paper or from established scientific knowledge.
- Speculation without foundation is FORBIDDEN. It is not adversarial — it is noise.
- An adversarial finding without evidence is as useless as a vague positive review.
- Required format: "The paper claims X (page Y, Eq.Z), but this depends on assumption A. If A is violated under condition C, then X would not hold. Condition C is plausible because [specific evidence/reasoning]."

### Rule 2: Independence from Normal Review

- **MUST NOT modify the normal review report** (`report/review.md`).
- The adversarial review produces its own separate report: `report/adversarial_review.md`.
- Adversarial analysis documents go in `analysis/adversarial/` — a separate subdirectory from the normal review's `analysis/` files.
- While the adversarial review reads the normal review's outputs as input, its findings must be independently derived.

### Rule 3: Source Labeling

- **Every adversarial finding MUST be labeled with its source stage:** `[Adversarial-A1]`, `[Adversarial-A2]`, ..., `[Adversarial-A7]`.
- This labeling persists through all stages — from individual A1-A7 output documents through to the final report.
- The label enables readers to trace each finding back to the adversarial method that produced it.

### Rule 4: Overlap Flagging

- **Every adversarial finding MUST indicate whether it overlaps with normal review findings.**
- For each finding, check the normal review's risk analysis (`13_risk_analysis.md`) and report (`report/review.md`):
  - **Overlaps with normal review:** The same or substantially similar issue was already identified.
  - **Unique to adversarial review:** This issue was NOT identified by the normal review pipeline. This is the key value-add of the adversarial pass.
- Overlap status must be noted in each stage's output and carried through to the final report.

### Rule 5: Scientific Legitimacy

- **All criticisms MUST be scientifically legitimate.** Adversarial review is not about nitpicking, bad-faith attacks, or unreasonable demands.
- Legitimate adversarial questions:
  - "Under what conditions does this assumption fail?" (scientific)
  - "Could mechanism M also explain this data?" (scientific)
  - "What happens if parameter P is varied by 20%?" (scientific)
  - "Is there a counterexample where the claim is false?" (scientific)
- Illegitimate adversarial questions (do NOT write these):
  - "What if the authors fabricated their data?" (speculative bad-faith, unless there is evidence)
  - "This is wrong because I don't believe it." (opinion, not evidence)
  - "The authors should have used method X instead." (unless there is a scientific reason method X is required)
  - "What if an unknown unknown invalidates everything?" (unfalsifiable, not useful)

### Rule 6: Source Primacy

- **ALL stages MUST read the ORIGINAL PAPER** (`manuscript/paper.md`) as their primary source.
- First-review analysis documents are inputs for context and cross-referencing, but adversarial analysis must be based on the paper itself.
- Never base an adversarial finding solely on the first review's analysis — always verify against the original paper.

### Rule 7: Separation of Analysis and Output

- All adversarial analysis products go in `analysis/adversarial/` — these are internal working documents.
- The final adversarial review goes in `report/adversarial_review.md` — this is the polished output.
- Never write the adversarial review directly. Always complete all A1-A7 stages first, then synthesize.

---

## A1: Assumption Audit

**Purpose:** Identify every assumption in the paper (both explicit and implicit), determine under what conditions each assumption fails, and flag assumptions the paper does not acknowledge.

**Input:**
- `manuscript/paper.md` (PRIMARY SOURCE — read the full paper for assumptions)
- `analysis/02_claim_extraction.md` (context — what claims depend on what assumptions)
- `analysis/04_formula_analysis.md` (context — assumptions identified during formula verification)
- `analysis/08_physics_analysis.md` (context — assumptions identified during physics verification)

**Process:**

### Step 1: Extract Explicit Assumptions

Scan the paper for explicitly stated assumptions. These are usually found in:

- Methodology sections: "assuming a Heisenberg model," "in the low-temperature limit," "within the PBE functional," "neglecting SOC"
- Derivation sections: "assuming periodic boundary conditions," "to first order in perturbation theory," "in the linear response regime"
- Discussion sections: "assuming the sample is homogeneous," "if the spin-orbit coupling is weak"
- Figure captions and table notes: "assuming T = 300 K," "normalized to the bulk value"

For each explicit assumption, capture:
- The exact text stating the assumption (quoted from the paper)
- Its location (section, page, paragraph)
- What it assumes (the specific condition, approximation, or restriction)
- Whether the paper provides any justification for it
- Which claims or results depend on it

### Step 2: Identify Implicit Assumptions

Implicit assumptions are conditions the paper depends on but does not state. These are harder to find. Use these heuristics:

1. **Methodology assumptions:** Every computational method carries hidden assumptions.
   - DFT: assumes the exchange-correlation functional is adequate for the system
   - Mean-field theory: assumes fluctuations are negligible
   - Tight-binding: assumes a limited basis set is sufficient
   - Perturbation theory: assumes the perturbation is small

2. **Model assumptions:** Every model simplifies reality.
   - Is the system treated as homogeneous? Isotropic? Infinite? Clean?
   - Are interactions truncated (nearest-neighbor only)?
   - Are temperature effects neglected?
   - Is disorder ignored?

3. **Data assumptions:** Every measurement and analysis makes assumptions.
   - Is the signal assumed to come from a single phase?
   - Are error bars assumed to be Gaussian?
   - Is the background assumed to be constant?
   - Are fitting parameters assumed to be independent?

4. **Interpretive assumptions:** Every conclusion assumes certain causal relationships.
   - Is correlation assumed to imply causation?
   - Is a specific mechanism assumed to be the ONLY possible explanation?
   - Is the observed effect assumed to be intrinsic (not an artifact)?

### Step 3: Failure Condition Analysis

For EVERY assumption (explicit and implicit), answer: **"Under what conditions does this assumption fail?"**

This is the core adversarial question. For each assumption:

1. **Identify the domain of validity:**
   - Under what parameter ranges is the assumption valid?
   - What are the boundary conditions?
   - When does the approximation break down?

2. **Identify realistic failure scenarios:**
   - Is the failure condition plausible for this specific system?
   - Could the failure occur at parameters within the paper's own stated range?
   - Is there experimental or theoretical evidence that the assumption might not hold?

3. **Assess impact of failure:**
   - If the assumption fails, which of the paper's claims collapse?
   - Would the conclusion reverse, weaken, or become indeterminate?
   - Is the paper's central argument robust to this assumption's failure?

### Step 4: Unacknowledged Assumption Flagging

For each implicit assumption identified in Step 2, flag whether:
- **Unacknowledged but benign:** The assumption is standard in the field and unlikely to affect conclusions. The paper could have stated it but its omission is not concerning.
- **Unacknowledged and potentially significant:** The assumption could affect the paper's conclusions, and the paper does not discuss its validity. This is a finding.
- **Unacknowledged and likely wrong:** There is reason to believe the assumption does NOT hold for this system. This is a potentially fatal finding.

**Output:** `analysis/adversarial/assumption_audit.md`

**Output format:**

```markdown
# Assumption Audit [Adversarial-A1]

## Summary

| Category | Count |
|----------|-------|
| Explicit assumptions stated in paper | N |
| Implicit assumptions identified | N |
| Unacknowledged (potentially significant) | N |
| Unacknowledged (likely wrong) | N |
| Assumptions with plausible failure conditions | N |
| **Total assumptions audited** | **N** |

## Overlap with Normal Review

[Brief assessment: which of these assumptions were also discussed in the normal review?
Which are uniquely identified here?]

## Explicit Assumptions

### Assumption EA-01: [Brief name]

- **Location:** Section X, page Y, paragraph Z
- **Exact text:** > [Quoted from paper, the sentence(s) stating the assumption]
- **What it assumes:** [Clear statement of the assumption]
- **Justification in paper:** [How the paper justifies it, or "None provided"]
- **Depends on:** [List of claims (from Stage 2 claim extraction) that depend on this assumption]
- **Failure conditions:**
  - Condition 1: [Specific condition under which this fails] — Plausible? [Yes/No/Maybe — reasoning]
  - Condition 2: [Another failure condition] — Plausible? [Yes/No/Maybe — reasoning]
- **Impact if assumption fails:** [What happens to dependent claims? Collapse? Weaken? Unchanged?]
- **Normal review overlap:** [Overlaps with finding I-XX in normal review / Unique to adversarial]

### Assumption EA-02: [Brief name]
...

## Implicit Assumptions

### Assumption IA-01: [Brief name]

- **Category:** [Methodology / Model / Data / Interpretive]
- **What it assumes:** [Clear statement of the unstated assumption]
- **Evidence the paper depends on this:** [Quote from the paper or describe the reasoning that reveals this dependency]
- **Why it is implicit:** [The paper does not state or discuss this assumption]
- **Depends on:** [List of claims that depend on this assumption]
- **Failure conditions:**
  - Condition 1: [Specific condition under which this fails] — Plausible? [Yes/No/Maybe — reasoning]
  - Condition 2: [Another failure condition] — Plausible? [Yes/No/Maybe — reasoning]
- **Impact if assumption fails:** [What happens to dependent claims?]
- **Acknowledgment status:** [Unacknowledged but benign / Unacknowledged and potentially significant / Unacknowledged and likely wrong]
- **Normal review overlap:** [Overlaps with finding I-XX / Unique to adversarial]

### Assumption IA-02: [Brief name]
...

## Unacknowledged Assumption Flag Summary

| Assumption ID | Description | Status | Impact if Wrong | Plausible Failure? |
|--------------|-------------|--------|-----------------|-------------------|
| IA-03 | [Description] | Potentially significant | [Impact] | Yes — [why] |
| IA-05 | [Description] | Likely wrong | [Impact] | Yes — [why] |
| ... | ... | ... | ... | ... |
```

**Evidence requirements for this stage:** Every explicit assumption must be quoted from the paper with exact location. Every implicit assumption must cite the specific passage(s) in the paper that reveal the dependency. Failure conditions must be scientifically reasoned, not merely asserted. For each assumption flagged as "likely wrong," provide the specific evidence or reasoning that supports this judgment.

---

## A2: Counterexample Construction

**Purpose:** For each core claim from the paper, systematically attempt to construct a counterexample — a scenario where the claim would be false. Document both successful and failed attempts.

**Input:**
- `manuscript/paper.md` (PRIMARY SOURCE — read the paper's core claims in full context)
- `analysis/02_claim_extraction.md` (the list of claims to attack — focus on central/theoretical/interpretive claims)
- `analysis/adversarial/assumption_audit.md` (from A1 — assumptions to exploit for counterexamples)

**Process:**

### Step 1: Identify Core Claims to Attack

From the claim extraction document (`02_claim_extraction.md`), select the claims to attempt counterexamples against. Prioritize:

1. **High-priority theoretical claims:** Claims derived from mathematical reasoning — these are most amenable to counterexample construction.
2. **Central interpretive claims:** The paper's main conclusions about what causes what.
3. **General claims:** Claims that assert something is "always" true, "necessarily" follows, or "must" happen.
4. **Novelty claims:** Claims that assert something is "new" or "first" — the counterexample may be prior work.

Skip claims that are:
- Purely experimental measurements (counterexample to "we measured X = 5.2" is not meaningful — it's either correct or incorrect)
- Purely definitional (a definition cannot have a counterexample)
- Already demonstrated false in the normal review

### Step 2: Apply Counterexample Methods

For each selected claim, attempt to construct counterexamples using the following methods. Use the method(s) most appropriate to the claim's nature.

#### Method 1: Extreme Parameter Limits

Take the claim to extreme values of its parameters. Does it still hold?

- **Temperature:** T → 0, T → ∞, T → Tc (for phase transitions)
- **Coupling constants:** J → 0, J → ∞, J → Jc
- **Field strengths:** B → 0, B → ∞, B → Bc
- **Geometric parameters:** system size → 0, system size → ∞, aspect ratio extremes
- **Material parameters:** band gap → 0, SOC strength → 0, SOC strength → ∞

For each extreme: does the claim remain true? Does it become trivially true? Does it break?

#### Method 2: Boundary Condition Tests

Test the claim at physical boundaries:

- **System boundaries:** What happens at surfaces, interfaces, edges?
- **Phase boundaries:** What happens at phase transitions or critical points?
- **Dimensional boundaries:** What if the system is 2D instead of 3D? 1D instead of 2D?
- **Symmetry boundaries:** What if a symmetry is weakly broken?

#### Method 3: Symmetry Arguments

Use symmetry to test the claim:

- If the claim asserts a certain behavior, what symmetry would forbid or require that behavior?
- Does the system actually have that symmetry? (Check A1 assumptions.)
- If a symmetry is present: does the claim respect its constraints?
- If a symmetry is absent: could the claim be an artifact of assuming a symmetry that doesn't exist?

#### Method 4: Known Counterparts

Search for known physical systems or prior results that contradict the claim:

- Has a similar system been studied and found to behave differently?
- Is there a well-known counterexample in the literature?
- Does a standard model in the field predict the opposite behavior?

### Step 3: Document Results

For each claim and each counterexample attempt, document:

1. **The claim** (quoted from the paper, with location)
2. **The counterexample method** used (Extreme Limits / Boundary Conditions / Symmetry / Known Counterparts)
3. **The specific counterexample scenario** — described concretely with parameters, conditions, or references
4. **The result:**
   - **Successful counterexample:** The claim is demonstrably false under this scenario. Provide the reasoning or evidence.
   - **Failed counterexample attempt:** The claim survived this attack. Document why the counterexample does not actually invalidate the claim.
   - **Plausible but unconfirmed:** There are reasons to suspect the claim fails, but confirmation requires a calculation or experiment beyond what can be done in review.
5. **Impact assessment:**
   - Does this counterexample invalidate a central claim?
   - Does it merely restrict the claim's domain of validity?
   - Does it suggest the claim is weaker than the paper asserts?

**Output:** `analysis/adversarial/counterexamples.md`

**Output format:**

```markdown
# Counterexample Construction [Adversarial-A2]

## Summary

| Metric | Count |
|--------|-------|
| Core claims selected for attack | N |
| Successful counterexamples found | N |
| Failed counterexample attempts | N |
| Plausible but unconfirmed | N |
| Claims that survived all attacks | N |
| Claims with at least one successful counterexample | N |

## Overlap with Normal Review

[Brief assessment: which counterexamples overlap with normal review findings?
Which are unique to adversarial review?]

## Counterexample Attempts

### Claim C-XX (from Stage 2): [Brief description of the claim]

- **Claim text:** > [Quoted from the paper, with location]
- **Claim type:** [Theoretical / Computational / Interpretive]
- **Priority:** [High / Medium / Low]
- **Dependent assumptions (from A1):** [List of assumption IDs this claim depends on]

#### Attempt 1: [Method] — [Brief description of the counterexample scenario]

- **Method:** [Extreme Parameter Limits / Boundary Conditions / Symmetry / Known Counterparts]
- **Scenario:** [Concrete description of the counterexample — specific parameters, conditions, or references]
- **Reasoning:** [Step-by-step reasoning: why would the claim fail under this scenario?]
- **Result:** [Successful / Failed / Plausible but Unconfirmed]
- **Evidence:** [If successful: specific reasoning or evidence showing the claim fails. If failed: why the counterexample does not work. If unconfirmed: what additional information would be needed.]
- **Impact:** [Fatal to claim / Restricts domain of validity / Weakens claim / Confirmed claim's robustness]
- **Normal review overlap:** [Overlaps with finding I-XX / Unique to adversarial]

#### Attempt 2: [Method] — [Brief description]
...

### Claim C-YY: [Brief description]
...

## Summary Table

| Claim ID | Claim (brief) | Attempts | Successful | Failed | Unconfirmed | Worst Impact |
|----------|--------------|----------|------------|--------|-------------|-------------|
| C-XX | [Brief] | N | n1 | n2 | n3 | [Worst outcome] |
| C-YY | [Brief] | N | n1 | n2 | n3 | [Worst outcome] |
| ... | ... | ... | ... | ... | ... | ... |
```

**Evidence requirements for this stage:** Every counterexample scenario must be concretely specified with parameters, conditions, or literature references. "Successful" counterexamples must include the detailed reasoning chain showing why the claim fails. "Failed" attempts must explain why the counterexample does not work — this is valuable information showing the claim's robustness. "Plausible but unconfirmed" scenarios must explain what evidence would be needed to confirm or refute them. No counterexample may be asserted without reasoning or evidence.

---

## A3: Sensitivity Analysis

**Purpose:** Identify the paper's key computational and model parameters. Assess how sensitive the paper's conclusions are to variation in each parameter. Flag parameters where small changes could alter conclusions. Evaluate whether the paper performed adequate convergence and sensitivity tests.

**Input:**
- `manuscript/paper.md` (PRIMARY SOURCE — read all computational/methodology sections)
- `analysis/08_physics_analysis.md` (context — DFT parameter audit from normal review)
- `analysis/adversarial/assumption_audit.md` (from A1 — parameter-related assumptions)
- `analysis/02_claim_extraction.md` (which claims depend on which parameters)

**Process:**

### Step 1: Identify Key Parameters

Extract every parameter that could affect the paper's conclusions. Categories:

| Category | Parameters to Check |
|----------|-------------------|
| **DFT computational** | U (Hubbard), J (Hund's), k-point mesh, energy cutoff, smearing width, convergence criteria, pseudopotential type, functional (PBE/HSE/etc.), SOC on/off, vdW correction |
| **Model parameters** | Exchange constants (J1, J2, ...), anisotropy constants (K, D), hopping integrals (t), on-site energies, damping constants, effective mass |
| **Structural** | Lattice constants, atomic positions, strain, pressure, doping concentration |
| **External conditions** | Temperature, magnetic field, electric field, pressure |
| **Analysis parameters** | Fitting ranges, data binning, background subtraction method, normalization choice, cutoff frequencies |
| **Numerical** | Convergence tolerance, time step (for dynamics), system size (for finite-size scaling), Monte Carlo steps |

For each parameter, capture:
- The value used in the paper (with location)
- How the value was chosen (literature, fitting, convergence test, arbitrary)
- Whether the paper provides any sensitivity analysis for this parameter
- Which claims depend on this parameter

### Step 2: Sensitivity Assessment

For each key parameter, ask: **"If this parameter were varied by +/-20%, would the paper's conclusions still hold?"**

This is a qualitative assessment — you may not be able to recompute the paper's results. But you can reason about sensitivity based on:

1. **The parameter's role in the theory:**
   - Is the conclusion a monotonic function of this parameter?
   - Is there a threshold or crossover where behavior changes qualitatively?
   - Is the conclusion proportional to the parameter (high sensitivity) or independent of it (low sensitivity)?

2. **The paper's own evidence:**
   - Did the paper test multiple values of this parameter?
   - Did the paper acknowledge sensitivity to this parameter?
   - Are there hints in the paper's own data that small parameter changes matter? (e.g., a phase boundary is very close to the chosen parameter value)

3. **Community standards:**
   - Is the parameter known to be sensitive in similar systems?
   - Does the literature show controversy about the correct value?
   - Are values from different methods known to differ by >20%?

4. **Convergence behavior:**
   - If the paper varied this parameter, did the results converge?
   - Was the convergence criterion adequate?
   - Is there evidence that the parameter is at a boundary where behavior changes?

### Step 3: Flag High-Sensitivity Parameters

For parameters where a +/-20% variation could plausibly change conclusions, flag them:

| Flag | Criteria |
|------|----------|
| **HIGH SENSITIVITY** | A 20% change could reverse a central conclusion. The paper provides no sensitivity analysis. This is a potentially fatal finding. |
| **MODERATE SENSITIVITY** | A 20% change could weaken but not reverse conclusions. Or the paper provides partial sensitivity analysis that is inadequate. |
| **LOW SENSITIVITY** | Conclusions are robust to 20% variation. Or the paper provides convincing sensitivity analysis showing robustness. |
| **UNKNOWN** | Cannot assess sensitivity from available information. This itself is a finding — the paper does not provide enough information to evaluate. |

### Step 4: Convergence Test Audit

Check whether the paper performed adequate convergence tests:

- **k-point convergence:** Was total energy (or relevant quantity) shown vs. k-point density? Was convergence to within the paper's claimed precision demonstrated?
- **Energy cutoff convergence:** Was total energy shown vs. cutoff? Was the chosen cutoff in the converged regime?
- **Supercell size convergence:** For defect/dopant/interface calculations: was the property of interest shown vs. supercell size?
- **U-value sensitivity:** If DFT+U was used: were results shown for a range of U values?
- **Other convergence:** Smearing, vacuum thickness, basis set size, Monte Carlo steps — whatever is relevant to the method.

For each convergence dimension, assess:
- **Convergence demonstrated?** Yes / Partially / No
- **Adequate by community standards?** Yes / Borderline / No
- **Evidence:** What the paper shows (or doesn't show)
- **Impact if not converged:** What could change?

**Output:** `analysis/adversarial/sensitivity.md`

**Output format:**

```markdown
# Sensitivity Analysis [Adversarial-A3]

## Summary

| Category | Count |
|----------|-------|
| Key parameters identified | N |
| HIGH sensitivity (no test) | N |
| MODERATE sensitivity | N |
| LOW sensitivity | N |
| UNKNOWN sensitivity | N |
| Convergence dimensions checked | N |
| Adequate convergence | N |
| Inadequate/missing convergence | N |

## High-Sensitivity Findings

[Highlight the most concerning sensitivity findings up front]

## Overlap with Normal Review

[Brief assessment: which sensitivity concerns overlap with normal review findings?
Which are unique to adversarial analysis?]

## Parameter Sensitivity Assessment

### Parameter P-01: [Parameter name]

- **Paper's value:** [Value] (located at: page X, paragraph Y, or Table Z)
- **How chosen:** [Literature / Fitting / Convergence test / Arbitrary / Not stated]
- **Role in conclusions:** [Which claims depend on this parameter? How?]
- **Paper's own sensitivity analysis:** [Description of what the paper did, or "None"]
- **Sensitivity assessment:**
  - If +20%: [What would likely happen to conclusions? Reasoning.]
  - If -20%: [What would likely happen to conclusions? Reasoning.]
- **Plausibility of 20% variation:** [Is a 20% different value plausible? (e.g., literature range, method uncertainty, typical error)]
- **Sensitivity flag:** [HIGH / MODERATE / LOW / UNKNOWN]
- **Evidence/reasoning:** [Detailed reasoning for the sensitivity assessment]
- **Normal review overlap:** [Overlaps with finding I-XX / Unique to adversarial]

### Parameter P-02: [Parameter name]
...

## Sensitivity Summary Table

| Parameter | Paper's Value | Sensitivity Flag | Claims Affected | Paper Tests It? | Normal Review Flagged? |
|-----------|--------------|------------------|----------------|-----------------|----------------------|
| P-01 | [Value] | HIGH | C-03, C-05 | No | No — Unique to adversarial |
| P-02 | [Value] | MODERATE | C-07 | Partial | Overlaps with I-12 |
| ... | ... | ... | ... | ... | ... |

## Convergence Test Audit

### k-point convergence

- **Paper's k-point mesh:** [Value] (page X)
- **Convergence test shown?** [Yes / No — describe what is shown]
- **Adequate?** [Yes / Borderline / No — reasoning, referencing community standards from `knowledge/physics/`]
- **If inadequate:** [What additional testing would be needed? What could change?]

### Energy cutoff convergence
[Same structure]

### [Other convergence dimensions as applicable]
[Same structure]

## Convergence Summary Table

| Dimension | Paper's Value | Test Shown? | Adequate? | Impact if Not Converged |
|-----------|--------------|-------------|-----------|------------------------|
| k-points | [Value] | Yes/No | Yes/Borderline/No | [What could change] |
| Energy cutoff | [Value] | Yes/No | Yes/Borderline/No | [What could change] |
| ... | ... | ... | ... | ... |
```

**Evidence requirements for this stage:** Every sensitivity assessment must include reasoning, not just a flag. "HIGH sensitivity" flags must explain why a 20% change is plausible AND how it would affect specific claims. Convergence assessments must reference community standards (from `knowledge/physics/` if available) and state the specific evidence (or lack thereof) in the paper. "UNKNOWN" sensitivity flags must explain what information is missing and why it matters.

---

## A4: Alternative Explanation

**Purpose:** For each key phenomenon the paper claims to explain, propose alternative explanations. Ask whether a simpler model or different mechanism could account for the same observations. Identify what additional experiment or calculation would distinguish between the paper's explanation and the alternative.

**Input:**
- `manuscript/paper.md` (PRIMARY SOURCE — read the paper's phenomena, explanations, and evidence)
- `analysis/02_claim_extraction.md` (the interpretive claims — which phenomena the paper explains)
- `analysis/adversarial/assumption_audit.md` (from A1 — assumptions that might enable alternative explanations)
- `analysis/07_logic_analysis.md` (context — logical gaps that might hide alternative explanations)

**Process:**

### Step 1: Identify Phenomena to Challenge

From the paper, extract every phenomenon the paper claims to explain, observe, or attribute to a specific mechanism. A "phenomenon" is an observable result or behavior, not a theoretical construct.

Examples:
- "We observe a band gap of 0.8 eV" — phenomenon: the 0.8 eV gap
- "This enhancement is attributed to the Rashba effect" — phenomenon: the enhancement + paper's explanation: Rashba
- "The transition temperature increases with pressure" — phenomenon: Tc(P) trend
- "The spin splitting shows d-wave symmetry" — phenomenon: d-wave spin splitting

### Step 2: Construct Alternative Explanations

For each phenomenon, systematically explore alternative explanations:

#### Strategy 1: Simpler Model

Is there a simpler model that explains the same data?

- Could a single-band model explain what the paper's multi-band model explains?
- Could a classical (non-quantum) explanation suffice?
- Could a known effect (without invoking new physics) explain the observation?
- Could measurement error or systematic artifact explain the result?

#### Strategy 2: Different Mechanism

Is there a different physical mechanism that produces the same observable?

- **Use web search** for papers proposing alternative mechanisms for the same phenomenon — search with the phenomenon term + "alternative mechanism" or "origin"
- Could a different interaction (e.g., exchange instead of SOC) produce the same effect?
- Could a different type of ordering (e.g., charge instead of spin) explain the data?
- Could a extrinsic effect (e.g., contacts, substrate, impurities) account for the observation?
- Could structural effects (e.g., strain, defects, stoichiometry variation) explain the result?

#### Strategy 3: Model Degeneracy

Are there multiple models that fit the data equally well?

- Could the same data be fit by different parameters in the same model?
- Could a different functional form fit the data within error bars?
- Is the paper's model uniquely determined by the data, or is there degeneracy?

#### Strategy 4: Reverse Causality

Could the causal direction be reversed?

- The paper says A causes B. Could B cause A?
- Could a third factor C cause both A and B?
- Could A and B be coincidental rather than causal?

### Step 3: Distinguishing Tests

For each alternative explanation, identify what would distinguish it from the paper's explanation:

- **Additional experiment:** What measurement would decide between explanations?
- **Additional calculation:** What computation would rule out the alternative?
- **Existing data reanalysis:** Could the paper's own data, analyzed differently, distinguish?
- **Literature check:** Is there prior work that already rules out (or supports) the alternative?

If the paper's own data already rules out the alternative, document this. If the paper's data CANNOT distinguish, this is a significant adversarial finding.

### Step 4: Assess Plausibility

Rate each alternative explanation:

| Plausibility | Criteria |
|-------------|----------|
| **More plausible than paper's explanation** | The alternative is simpler, better supported by evidence, or more consistent with known physics. Finding: the paper's explanation is likely incorrect. |
| **Equally plausible** | Neither the paper's explanation nor the alternative can be ruled out by available evidence. Finding: the paper's explanation is not uniquely supported. |
| **Less plausible but possible** | The alternative is less likely but cannot be definitively ruled out. Finding: the paper should discuss why this alternative is disfavored. |
| **Ruled out by evidence** | The paper's data (or well-established prior work) definitively rules out the alternative. Finding: the paper's explanation stands against this challenge. |

**Output:** `analysis/adversarial/alternatives.md`

**Output format:**

```markdown
# Alternative Explanations [Adversarial-A4]

## Summary

| Metric | Count |
|--------|-------|
| Phenomena examined | N |
| Alternative explanations proposed | N |
| Alternatives more plausible than paper's | N |
| Equally plausible alternatives | N |
| Less plausible alternatives | N |
| Alternatives ruled out by evidence | N |
| Phenomena with at least one equally/more plausible alternative | N |

## Overlap with Normal Review

[Brief assessment: which alternative-explanation findings overlap with normal review?
Which are unique to adversarial analysis?]

## Phenomenon Analysis

### Phenomenon PH-01: [Brief description]

- **Paper's description:** > [Quoted from the paper, with location]
- **Paper's explanation:** [What mechanism or cause the paper attributes this to]
- **Supporting evidence (from paper):** [What evidence the paper provides for its explanation]
- **Type:** [Experimental observation / Computational result / Derived behavior / ...]
- **Related claims (from Stage 2):** [Claim IDs]

#### Alternative 1: [Brief name of alternative explanation]

- **Type:** [Simpler Model / Different Mechanism / Model Degeneracy / Reverse Causality]
- **Description:** [Detailed description of the alternative explanation — what mechanism, model, or interpretation would produce the same observable]
- **Evidence supporting this alternative:**
  - [Evidence point 1: from literature, known physics, or the paper's own data]
  - [Evidence point 2: ...]
- **Plausibility:** [More plausible / Equally plausible / Less plausible / Ruled out]
- **Distinguishing test:**
  - What would distinguish this alternative from the paper's explanation?
  - Can the paper's existing data distinguish? [Yes / No — explanation]
  - If not, what additional experiment/calculation is needed?
- **Impact if alternative is correct:** [How would this change the paper's conclusions?]
- **Normal review overlap:** [Overlaps with finding I-XX / Unique to adversarial]

#### Alternative 2: [Brief name]
...

### Phenomenon PH-02: [Brief description]
...

## Summary Table

| Phenomenon | Paper's Explanation | Most Plausible Alternative | Plausibility | Can Paper's Data Distinguish? | Impact |
|-----------|-------------------|---------------------------|-------------|------------------------------|--------|
| PH-01 | [Explanation] | [Alternative] | Equally plausible | No | Paper's explanation not uniquely supported |
| PH-02 | [Explanation] | [Alternative] | More plausible | No | Paper's explanation likely incorrect |
| PH-03 | [Explanation] | [Alternative] | Ruled out | Yes | Paper's explanation stands |
| ... | ... | ... | ... | ... | ... |
```

**Evidence requirements for this stage:** Every alternative explanation must be scientifically grounded — describe a specific mechanism, model, or interpretation, not a vague "maybe something else." Evidence supporting each alternative must be cited (literature, known physics, or the paper's own data). Distinguishing tests must be specific and feasible, not "do more experiments" — specify what kind of experiment, what would be measured, and what result would distinguish. When an alternative is ruled out, cite the specific evidence that rules it out.

---

## A5: Stress Test

**Purpose:** Push the paper's theoretical framework to extreme conditions. Identify where it breaks down. Check internal consistency at boundaries and between different sections. Look for contradictions.

**Input:**
- `manuscript/paper.md` (PRIMARY SOURCE — read the full paper for theoretical framework and consistency)
- `analysis/adversarial/assumption_audit.md` (from A1 — assumptions define boundaries of validity)
- `analysis/adversarial/counterexamples.md` (from A2 — extreme-limit counterexamples inform stress testing)
- `analysis/04_formula_analysis.md` (context — boundary condition checks from normal review)
- `analysis/07_logic_analysis.md` (context — logical consistency check from normal review)

**Process:**

### Step 1: Define the Theory's Domain

Before pushing a theory to extremes, define its claimed (or implied) domain of validity:

- What range of parameters, conditions, and systems does the paper claim (or imply) the theory applies to?
- What are the explicit boundaries? (e.g., "valid for T < Tc," "in the weak-coupling regime")
- What are the implicit boundaries? (e.g., the theory uses a perturbation expansion, implying the expansion parameter is small)

### Step 2: Extreme Condition Tests

Push the theory to extremes in each relevant dimension:

#### Temperature Extremes

- **T → 0:** Does the theory approach a well-defined ground state? Is the ground state physically reasonable? (e.g., non-negative entropy, stable)
- **T → ∞:** Does the theory approach the correct high-temperature limit? (e.g., Curie-Weiss behavior, equipartition)
- **T → Tc (transition temperature):** Does the theory behave correctly at critical points? Are critical exponents consistent?
- **T → 0+ (very low but nonzero):** Are excitations physically reasonable? (e.g., Goldstone modes where symmetry is broken)

#### Coupling/Interaction Extremes

- **Weak coupling → 0:** Does the theory reduce to a known non-interacting limit?
- **Strong coupling → ∞:** Is the strong-coupling behavior physical? Or does it diverge, oscillate, or become unphysical?
- **Cross-coupling competition:** If multiple interactions compete (e.g., J vs. D, t vs. U), what happens when they are comparable? Is there a phase transition the paper misses?

#### Field Extremes

- **B → 0:** Does the theory recover the zero-field behavior correctly?
- **B → ∞:** Does the theory approach full polarization correctly? Are magnetization steps at the right fields?
- **B → Bc (critical field):** Is the critical behavior correct?

#### Dimensional Extremes

- **System size → ∞ (thermodynamic limit):** Does the theory have a well-defined thermodynamic limit?
- **System size → small (few atoms/sites):** Does the theory reduce to a solvable few-body problem?
- **Dimension reduction:** What if the system is 2D instead of 3D? 1D? Is the behavior consistent with known dimensional constraints (Mermin-Wagner, etc.)?

#### Parameter Extremes

- **Mass/energy scales:** What if the relevant energy scales are very different? (e.g., SOC >> exchange, or vice versa)
- **Geometric extremes:** What if lattice parameters approach 0 or infinity?
- **Disorder:** What if the system is disordered? (Even if the paper assumes clean limit — stress-test that assumption.)

### Step 3: Internal Consistency Check

Check for contradictions between different parts of the paper:

1. **Section-to-section consistency:**
   - Does the Methods section describe what the Results section actually did?
   - Are parameter values consistent between text, tables, and figures?
   - Does the Conclusion match what was actually demonstrated?

2. **Equation-to-equation consistency:**
   - If one equation reduces to another in a limit, do they actually match in that limit?
   - If the paper solves the same quantity two ways, do the answers agree?

3. **Text-to-figure consistency:**
   - Does the text description match what the figure shows?
   - Are values quoted in the text consistent with what can be read from figures?

4. **Claim-to-evidence consistency:**
   - Does the paper's own evidence actually support its claims?
   - Is there a mismatch: strong claim, weak evidence? Broad claim, narrow evidence?

5. **Notation consistency:**
   - Is the same symbol used for different quantities?
   - Is the same quantity represented by different symbols?

### Step 4: Breakdown Point Identification

For each stress test, identify the breakdown point — the specific condition or parameter value where the theory stops being valid, consistent, or physical.

For each breakdown:
- **What breaks:** Which equation, claim, or conclusion fails?
- **Where it breaks:** At what parameter value or condition?
- **Why it breaks:** What specifically causes the failure? (divergence, inconsistency, unphysical result)
- **Is the breakdown in the paper's claimed domain?** If the paper claims validity in a regime where the theory breaks down, this is a serious finding. If the breakdown is outside the claimed domain, it's less concerning but still worth noting.
- **Can the breakdown be fixed?** Is there a natural extension or is the theory fundamentally limited?

**Output:** `analysis/adversarial/stress_test.md`

**Output format:**

```markdown
# Stress Test [Adversarial-A5]

## Summary

| Metric | Count |
|--------|-------|
| Stress dimensions tested | N |
| Breakdown points identified | N |
| Breakdowns in paper's claimed domain | N |
| Breakdowns outside claimed domain | N |
| Internal consistency issues found | N |
| Section-to-section contradictions | N |
| Equation-to-equation mismatches | N |
| Text-to-figure discrepancies | N |
| Claim-to-evidence mismatches | N |

## Overlap with Normal Review

[Brief assessment: which stress-test findings overlap with normal review?
Which are unique to adversarial analysis?]

## Theory Domain

**As stated in paper:** [The paper's explicit claims about the theory's validity domain, with quotes and locations]
**Implied domain:** [What the paper implies but doesn't state explicitly]
**Actual domain (from stress testing):** [What stress testing reveals about the true domain of validity]

## Extreme Condition Tests

### Stress Test ST-01: [Temperature extreme, e.g., T → 0]

- **Theory's behavior at this extreme:** [What the paper's equations predict — derive or describe]
- **Expected physical behavior:** [What should happen physically at this extreme, based on known physics]
- **Match?** [Yes — theory matches expected behavior / No — theory gives unphysical result / Partially — matches in some respects but not others]
- **Specific issue (if any):**
  - What the theory predicts: [Specific result, equation value, or behavior]
  - What it should predict: [The physically correct result]
  - Discrepancy: [Clear statement of the mismatch]
- **Breakdown point:** [Parameter value where the theory stops working, or "No breakdown — theory is well-behaved"]
- **In paper's claimed domain?** [Yes / No — is this extreme covered by the paper's validity claims?]
- **Impact:** [What does this mean for the paper? Minor limitation? Significant restriction? Fatal flaw?]
- **Normal review overlap:** [Overlaps with finding I-XX / Unique to adversarial]

### Stress Test ST-02: [Coupling extreme, e.g., J → 0]
...

## Internal Consistency Check

### Consistency Issue IC-01: [Brief description]

- **Type:** [Section-to-section / Equation-to-equation / Text-to-figure / Claim-to-evidence / Notation]
- **Location 1:** [Specific location — section, page, paragraph, equation, figure]
- **What it says:** > [Quoted from paper]
- **Location 2:** [Specific location — where the contradictory information is]
- **What it says:** > [Quoted from paper]
- **Contradiction:** [Clear explanation of why these are inconsistent]
- **Severity:** [Fatal / Severe / Moderate / Minor]
- **Can it be resolved?** [Yes — how / No — fundamental contradiction]
- **Normal review overlap:** [Overlaps with finding I-XX / Unique to adversarial]

### Consistency Issue IC-02: [Brief description]
...

## Summary Tables

### Stress Test Results

| Test ID | Extreme | Theory Behavior | Physical Expectation | Match? | Breakdown in Domain? | Impact |
|---------|---------|----------------|---------------------|--------|---------------------|--------|
| ST-01 | T → 0 | [Result] | [Expectation] | No | Yes | Severe |
| ST-02 | J → 0 | [Result] | [Expectation] | Yes | N/A | None |
| ... | ... | ... | ... | ... | ... | ... |

### Internal Consistency Issues

| Issue ID | Type | Locations | Contradiction | Severity | Unique to Adversarial? |
|----------|------|-----------|--------------|----------|----------------------|
| IC-01 | Text-to-figure | p.5 text vs. Fig.3 | Text says "linear" but figure is sublinear | Moderate | No — overlaps with I-15 |
| IC-02 | Equation-to-equation | Eq.(5) vs. Eq.(12) | Eq.(12) does not reduce to Eq.(5) in stated limit | Severe | Yes |
| ... | ... | ... | ... | ... | ... |
```

**Evidence requirements for this stage:** Every extreme-condition test must show the theory's predicted behavior (derived from the paper's equations) and compare it to the expected physical behavior (citing known physics or standard references). Breakdown points must be identified with specific parameter values, not vague "at some point." Internal consistency contradictions must quote both conflicting passages with exact locations.

---

## A6: Devil's Questions

**Purpose:** Formulate the 10 most challenging, penetrating questions the paper must answer. Each question must target a specific weakness, require concrete evidence to answer, and be scientifically legitimate. This is the synthesis of the adversarial analysis — the questions that a hostile but fair reviewer would ask.

**Input:**
- `manuscript/paper.md` (PRIMARY SOURCE — the paper itself)
- `analysis/adversarial/assumption_audit.md` (from A1)
- `analysis/adversarial/counterexamples.md` (from A2)
- `analysis/adversarial/sensitivity.md` (from A3)
- `analysis/adversarial/alternatives.md` (from A4)
- `analysis/adversarial/stress_test.md` (from A5)
- `analysis/13_risk_analysis.md` (context — normal review findings for overlap checking)

**Process:**

### Step 1: Mine the Adversarial Analysis for Question Seeds

Read all A1-A5 outputs and extract every finding that could form the basis of a devil's question. Look for:

- Unacknowledged assumptions that could be wrong (A1)
- Potential counterexamples that the paper does not address (A2)
- Parameters where small changes could alter conclusions (A3)
- Alternative explanations indistinguishable from the paper's (A4)
- Breakdown points within the paper's claimed domain (A5)
- Internal contradictions the paper does not resolve (A5)

### Step 2: Formulate Questions

For each seed, formulate a question that meets these criteria:

1. **Targets a specific weakness:** The question addresses a concrete vulnerability in the paper's argument, not a general concern.
2. **Requires concrete evidence to answer:** The question cannot be answered with hand-waving or general discussion. It demands specific data, calculations, or analysis.
3. **Is scientifically legitimate:** The question is fair — it asks about something a reasonable scientist would want to know. It is not nitpicking, bad-faith, or impossible to answer.
4. **Is penetrative:** The question goes beyond surface-level issues. It challenges the foundation of a claim, not its presentation.
5. **Is self-contained:** Each question includes enough context to be understood on its own.

### Step 3: Structure Each Question

Each devil's question must include:

- **DQ Number:** DQ-01 through DQ-10
- **The question itself:** Clearly formulated, direct, and demanding
- **Target:** What specific claim, assumption, or result the question challenges
- **Source:** Which adversarial stage(s) generated this question
- **Why this matters:** What is at stake — what happens if the authors cannot answer satisfactorily?
- **What a satisfactory answer would require:** What specific evidence, calculation, or argument would resolve this question?
- **Normal review overlap:** Was this question also raised (implicitly or explicitly) by the normal review?

### Step 4: Prioritize and Select Top 10

From all candidate questions, select the 10 most impactful. Prioritization criteria:

1. **Fatal potential:** Could a negative answer kill the paper?
2. **Plausibility:** Is it plausible that the answer is negative? (Questions where the answer is obviously "yes, we checked" are weak.)
3. **Breadth:** Does the question affect multiple claims or just one minor point?
4. **Uniqueness:** Is this question unique to adversarial analysis, or already covered by normal review? (Prefer unique questions, but include overlapping ones if they are especially powerful.)

### Step 5: Rank by Severity

Order the 10 questions from most to least threatening. The #1 question should be the one that most threatens the paper's validity.

**Output:** `analysis/adversarial/devils_questions.md`

**Output format:**

```markdown
# Devil's Questions [Adversarial-A6]

## Overview

These 10 questions represent the most challenging, evidence-demanding inquiries that emerge from the adversarial analysis (A1-A5). Each question targets a specific weakness in the paper's argument and requires concrete evidence to answer. The questions are ranked from most to least threatening to the paper's validity.

## Question Summary

| Rank | ID | Question (short) | Target | Source Stage(s) | Fatal if Unanswered? | Unique to Adversarial? |
|------|----|-----------------|--------|----------------|---------------------|----------------------|
| 1 | DQ-01 | [Short form] | [Claim/Assumption] | A1, A2 | Yes | Yes |
| 2 | DQ-02 | [Short form] | [Claim/Assumption] | A3 | Yes | No |
| ... | ... | ... | ... | ... | ... | ... |

## The Questions

### DQ-01: [Full question text]

**Target:** [What specific claim, assumption, or result does this question challenge? Cite paper location.]

**Source:** [Adversarial-A1 / A2 / A3 / A4 / A5] — [Brief explanation of how this question emerged from adversarial analysis]

**Why this matters:**
[1-2 paragraphs explaining what is at stake. If the authors cannot answer this question satisfactorily:
- What conclusion is undermined?
- What alternative explanation becomes more plausible?
- What assumption is exposed as unjustified?
- How severely does this affect the paper?]

**What a satisfactory answer requires:**
[Specific, concrete requirements. NOT "the authors should discuss this." Instead: what data, calculation, analysis, or argument would resolve this question? Examples:
- "The authors would need to show [specific calculation] demonstrating that [specific result] is robust to [specific variation]."
- "The authors would need to provide [specific experimental data] ruling out [specific alternative mechanism]."
- "The authors would need to derive the behavior in the [specific limit] and show it matches [physical expectation]."]

**Related findings:** [Reference specific findings from A1-A5 documents]

**Normal review overlap:** [This question overlaps with normal review finding I-XX / This question is NOT raised by the normal review — it is unique to adversarial analysis]

---

### DQ-02: [Full question text]
...

---

### DQ-10: [Full question text]
...

## Question Type Distribution

| Type | Count | Questions |
|------|-------|-----------|
| Assumption challenge (from A1) | N | DQ-XX, ... |
| Counterexample demand (from A2) | N | DQ-XX, ... |
| Sensitivity demand (from A3) | N | DQ-XX, ... |
| Alternative explanation challenge (from A4) | N | DQ-XX, ... |
| Consistency/stress test challenge (from A5) | N | DQ-XX, ... |
```

**Evidence requirements for this stage:** Every question must cite the specific adversarial finding (from A1-A5) that generated it. The "Why this matters" section must trace the question's impact to specific paper claims. "What a satisfactory answer requires" must specify concrete evidence — not "discuss" or "consider." The prioritization rationale must be clear from the question descriptions. No vague or unfalsifiable questions.

---

## A7: Top Reject Risks

**Purpose:** Aggregate all findings from A1-A6, rank them by severity, mark potentially fatal issues, categorize all findings (Fatal / Severe / Moderate / Minor), and document which are unique to adversarial review versus which overlap with normal review.

**Input:**
- All A1-A6 analysis documents: `analysis/adversarial/assumption_audit.md` through `analysis/adversarial/devils_questions.md`
- `analysis/13_risk_analysis.md` (normal review risk analysis — for overlap determination)
- `report/review.md` (normal review report — for overlap determination)
- Journal profile from `knowledge/journals/` (for reject-risk calibration against journal standards)
- Rubric standards from `rubrics/` (for severity calibration)

**Process:**

### Step 1: Aggregate All Adversarial Findings

Extract every finding from all A1-A6 outputs. A "finding" is any:
- Assumption flagged as potentially significant or likely wrong (A1)
- Successful or plausible counterexample (A2)
- High-sensitivity parameter with no test (A3)
- Equally or more plausible alternative explanation (A4)
- Breakdown point within the paper's claimed domain (A5)
- Internal consistency contradiction (A5)
- Devil's question that exposes a weakness (A6)

Give each finding a unique ID (AR-01, AR-02, ...).

### Step 2: Determine Overlap with Normal Review

For each adversarial finding, check whether the normal review identified the same or a substantially similar issue:

1. Read `analysis/13_risk_analysis.md` — the normal review's master issue list.
2. For each adversarial finding, search for matching issues in the normal review's list.
3. Determine overlap:
   - **Exact overlap:** The normal review identified this exact issue (same claim, same problem).
   - **Related overlap:** The normal review identified a related issue (same claim, different problem, or different claim, same type of problem).
   - **No overlap:** The normal review did not identify this issue at all. This is unique to adversarial review.

### Step 3: Severity Classification

Classify each adversarial finding into exactly one of four severity levels:

| Severity | Definition | Examples |
|----------|-----------|----------|
| **Fatal** | A finding that, if correct, would invalidate the paper's central conclusions. The paper would be unpublishable. This is an "instant reject" level issue. | Core assumption demonstrably wrong; successful counterexample to main claim; theory breaks down in its claimed domain; alternative explanation is clearly more plausible than the paper's; fundamental logical contradiction in the main argument. |
| **Severe** | A finding that significantly weakens the paper's conclusions or exposes a major gap. The paper would require substantial revision to address. | Key parameter highly sensitive with no test; equally plausible alternative explanation; major internal inconsistency; multiple unacknowledged assumptions that are plausibly wrong. |
| **Moderate** | A finding that raises legitimate concerns but does not threaten the paper's core validity. Addressable with moderate revision. | Moderate sensitivity issue; less plausible alternative that should be discussed; minor inconsistency; assumption flagged as potentially significant but not clearly wrong. |
| **Minor** | A finding that should be noted but has minimal impact on the paper's conclusions. | Assumption that should be acknowledged; parameter that should be justified; minor boundary condition issue. |

### Step 4: Fatal Issue Flagging

For findings classified as "Fatal," provide additional detail:

- **Why is this fatal?** What central claim does it invalidate? Why can't the paper survive this?
- **Can it be fixed?** Is there a way the authors could address this, or is it fundamental?
- **Journal relevance:** Is this fatal for any journal, or only for the paper's target journal?
- **Confidence:** How confident are you that this finding is correct? (The fatal classification requires HIGH confidence — if you are uncertain, downgrade to Severe.)

### Step 5: Generate Top Reject Risks Summary

Produce a ranked list of the most significant risks to the paper's publishability. This is the core output — the answer to "why might this paper be rejected?"

**Output:** `analysis/adversarial/reject_risks.md`

**Output format:**

```markdown
# Top Reject Risks [Adversarial-A7]

## Executive Summary

[2-3 paragraphs: What is the adversarial verdict on this paper?
How many fatal, severe, moderate, and minor issues were found?
How many are unique to adversarial analysis vs. overlapping with normal review?
What is the overall risk of rejection?]

## Finding Inventory

| ID | Description | Source Stage | Severity | Overlap with Normal Review? | Affected Claims |
|----|-------------|-------------|----------|---------------------------|-----------------|
| AR-01 | [Brief description] | A1 | Fatal | No — Unique to adversarial | C-03, C-05 |
| AR-02 | [Brief description] | A3 | Severe | Related — I-12 | C-07 |
| AR-03 | [Brief description] | A4 | Moderate | Exact — I-08 | C-02 |
| ... | ... | ... | ... | ... | ... |

## Severity Distribution

| Severity | Total | Unique to Adversarial | Overlaps with Normal Review |
|----------|-------|----------------------|---------------------------|
| Fatal | N | n1 | n2 |
| Severe | N | n1 | n2 |
| Moderate | N | n1 | n2 |
| Minor | N | n1 | n2 |
| **Total** | **N** | **n1** | **n2** |

## Source Distribution

| Source Stage | Findings | Fatal | Severe | Moderate | Minor |
|-------------|----------|-------|--------|----------|-------|
| A1: Assumption Audit | N | n1 | n2 | n3 | n4 |
| A2: Counterexamples | N | n1 | n2 | n3 | n4 |
| A3: Sensitivity | N | n1 | n2 | n3 | n4 |
| A4: Alternatives | N | n1 | n2 | n3 | n4 |
| A5: Stress Test | N | n1 | n2 | n3 | n4 |
| A6: Devil's Questions | N | n1 | n2 | n3 | n4 |

## Fatal Issues

### AR-XX: [Brief description]

- **Source:** [Adversarial-A1/A2/...] — [Brief explanation of how this was found]
- **What is the finding:** [Detailed description of the fatal issue]
- **Evidence:** [The evidence that supports this finding — quoted paper text, adversarial analysis, reasoning chain]
- **Affected claims:** [Which central claims are invalidated? Cite claim IDs from Stage 2]
- **Why fatal:** [Why this issue cannot be resolved without fundamentally changing the paper's conclusions]
- **Can it be fixed:** [If yes: what would be required? If no: why is it fundamental?]
- **Journal relevance:** [Fatal for the paper's target journal? Fatal for any journal?]
- **Confidence:** [HIGH / MEDIUM — with justification]
- **Normal review overlap:** [Overlaps / Unique — with details]
- **Devil's question reference:** [Which DQ addresses this?]

### AR-YY: [Brief description]
...

## Severe Issues

### AR-ZZ: [Brief description]
[Similar structure but briefer for severe issues]

...

## Moderate Issues

[Consolidated table or brief entries for moderate issues]

## Minor Issues

[Consolidated table for minor issues]

## Adversarial vs. Normal Review Gap Analysis

[A focused analysis of what the adversarial review found that the normal review missed.

Example structure:
- **Normal review missed X:** The normal review's focus on [aspect] meant it did not detect [specific adversarial finding].
- **Normal review underweighted Y:** The normal review noted [issue] but classified it as Minor; adversarial analysis suggests it is Severe because [reasoning].
- **Normal review caught Z:** The normal review independently identified [finding], which adversarial analysis confirms. This increases confidence in both analyses.
- **Complementary coverage:** The normal review was strong on [aspects] while adversarial analysis was strong on [different aspects]. Together they provide more complete coverage than either alone.]

## Overall Risk Assessment

[1-2 paragraphs: Given the adversarial findings, what is the overall risk profile for this paper?
Consider:
- Would the adversarial findings alone be sufficient to recommend rejection?
- Do the adversarial findings reinforce or contradict the normal review's recommendation?
- What would the paper need to do to survive an adversarial reviewer?]
```

**Evidence requirements for this stage:** Every finding must cross-reference its source A1-A6 document with specific location. Fatal classifications must include a clear justification of why the issue is fatal and the confidence level. Overlap determinations must cite specific normal review finding IDs (I-XX from `13_risk_analysis.md`). The gap analysis must be specific — not "the adversarial review found things the normal review missed" but "the normal review missed X because Y, and adversarial analysis found it because Z."

---

## Generate Adversarial Review Report

**Purpose:** Synthesize all A1-A7 analysis into a polished, standalone adversarial review report. This report is the final output delivered to the user.

**Input:**
- All A1-A7 analysis documents in `analysis/adversarial/`
- `analysis/13_risk_analysis.md` (normal review risk analysis, for overlap context)
- `report/review.md` (normal review report, for overlap context)

**Process:**

1. Read all A1-A7 outputs.
2. Extract the most significant findings — prioritize Fatal and Severe issues.
3. Organize findings by theme (not by A1-A7 stage).
4. For each finding, write a polished version that:
   - Labels the source: [Adversarial-A1], [Adversarial-A2], etc.
   - Flags overlap status: [Overlaps with normal review finding I-XX] or [Unique to adversarial review]
   - Cites specific paper locations and evidence
   - Explains the impact
5. Write the report following the structure below.

**Output:** `report/adversarial_review.md`

**Output format — flowing paragraphs, same style as first-review:**

```markdown
# Adversarial Review Report

**Paper:** [Title]
**Authors:** [Author list]
**Journal:** [Journal target]
**Date:** [Date]

**This is an adversarial review — it assumes the paper's conclusions may be wrong and actively seeks to falsify them. This report is SEPARATE from and COMPLEMENTARY to the normal review at `report/review.md`.**

---

## Adversarial Review Summary

[2-3 paragraphs summarizing the adversarial perspective. What are the main vulnerabilities? How severe? How does this compare to the normal review?]

## Key Metrics

| Metric | Value |
|--------|-------|
| Fatal issues | N |
| Severe issues | N |
| Moderate issues | N |
| Minor issues | N |
| Unique to adversarial | N (X%) |
| Overlapping with normal review | N (X%) |

---

## Findings

**Format: Numbered flowing paragraphs. Evidence woven inline. Each finding labeled with source stage and overlap status.**

[NUMBERED FINDINGS in flowing paragraphs. Each finding starts with its source label.]

1. [Adversarial-A1] [Overlaps: yes/partial/no] The paper assumes [assumption]. However, under [condition], this assumption fails because [reasoning]. This is evidenced by [specific paper text or literature]. If this assumption is invalid, then [impact on claims]...

2. [Adversarial-A2] [Unique] A counterexample to the claim that [claim] can be constructed by considering [extreme case]. In this limit, [what happens], which contradicts the paper's conclusion that [conclusion]...

...

## Literature Supporting Alternative Explanations (from web search via A4)

[If web search found papers supporting alternative mechanisms, list them here with URL/DOI and brief description of the alternative.]

---

## Devil's Questions

1. [Question targeting the most fatal vulnerability]
2. [Question targeting the next most severe]
...
10. [Final question]

---

## Top Reject Risks

1. **[Fatal]** [One-line summary] — [Source: A1-A7]
2. **[Severe]** [One-line summary] — [Source: A1-A7]
...

## Minor Issues

[Consolidated list of minor findings]

---

## Devil's Questions

The 10 most challenging questions from the adversarial analysis (see `analysis/adversarial/devils_questions.md` for full details):

1. **[DQ-01]:** [Full question text] — [Source stage(s)] — [Unique/Overlap]
2. **[DQ-02]:** [Full question text] — [Source stage(s)] — [Unique/Overlap]
...
10. **[DQ-10]:** [Full question text] — [Source stage(s)] — [Unique/Overlap]

---

## Adversarial vs. Normal Review: Gap Analysis

### Issues Unique to Adversarial Review

[Detailed list of what the adversarial review found that the normal review missed, with explanation of why the normal review may have missed it]

### Issues Corroborating Normal Review

[Issues where the adversarial and normal reviews independently identified the same concern — this increases confidence]

### Issues Where Adversarial Review Disagrees with Normal Review

[If any adversarial findings contradict the normal review's assessment (e.g., normal review said Minor, adversarial says Fatal), document and explain the disagreement]

---

## Adversarial Recommendation

**Note:** The adversarial review does not produce a standard publication recommendation (Accept/Revise/Reject). That is the role of the normal review. Instead, the adversarial review provides a **risk assessment**.

**Risk Level:** [EXTREME / HIGH / MODERATE / LOW]

- **EXTREME:** Multiple fatal issues. The paper's central claims are likely incorrect. Even if the normal review did not catch these, the paper should not be published.
- **HIGH:** One fatal issue or multiple severe issues. The paper has significant vulnerabilities that the normal review may have underweighted.
- **MODERATE:** Several moderate issues, some severe. The paper has weaknesses but may be salvageable with significant revision.
- **LOW:** Only minor issues found adversarially. The paper is robust against adversarial challenge — the normal review's assessment is likely accurate.

**Risk Justification:**
[1 paragraph explaining the risk level, referencing the most significant fatal/severe findings]

**If combined with normal review:**
[How would the normal review's recommendation change if these adversarial findings were incorporated? Would the recommendation stay the same, shift from Minor to Major Revision, or shift from Major to Reject?]

---

## Appendix: Full Finding Index

[Complete list of all AR-XX findings with one-line descriptions, severity, source stage, and overlap status — for quick reference]
```

**Evidence requirements for the final report:** Every finding in the report must be traceable back to an A1-A7 analysis document. Every fatal/severe finding must include evidence in the report itself (not just a reference to the analysis document — the report should be self-contained for the most important findings). Overlap status must be specifically cited (not "some overlap" but "Overlaps with normal review finding I-07, which also identifies the missing convergence test"). The gap analysis must be substantive — specific examples, not general statements.

---

## Post-Report: Integration Recommendations

After generating `report/adversarial_review.md`, the agent should provide guidance on how to use the adversarial findings:

1. **If the normal review is still in progress:** Consider incorporating the unique adversarial findings into the normal review's risk analysis (Stage 13). The adversarial review may identify issues the normal review missed.

2. **If the normal review is complete:** The adversarial review serves as a supplement. The user may choose to:
   - Deliver both reports to the editor separately (as different reviewer perspectives)
   - Merge the unique adversarial findings into the normal review
   - Use the adversarial findings to strengthen the confidence of the normal review's conclusions

3. **If the adversarial review finds fatal issues not in the normal review:** This is a critical finding. The normal review's recommendation may need to be revised. Flag this prominently.

---

## Constraints (MANDATORY)

### Hard Constraints (violating any of these corrupts the adversarial review)

1. **MUST NOT modify the normal review report** (`report/review.md`). The adversarial review produces its own report.
2. **ALL criticisms MUST be evidence-based.** No speculation without scientific foundation.
3. **MUST label every finding with its source stage:** [Adversarial-A1], [Adversarial-A2], ..., [Adversarial-A7].
4. **MUST independently flag which findings overlap with normal review** and which are unique to adversarial analysis.
5. **MUST write all adversarial analysis to `analysis/adversarial/`** — a separate subdirectory from normal review analysis.
6. **MUST write the final adversarial report to `report/adversarial_review.md`** — separate from the normal review report.
7. **NEVER skip a stage.** Every A1-A7 stage must produce its output file.
8. **NEVER write the adversarial review directly** without completing all A1-A7 analysis stages first.
9. **ALWAYS use the original paper (`manuscript/paper.md`) as primary source**, not the normal review's summary.
10. **NEVER make bad-faith criticisms.** Adversarial does not mean unfair. Every criticism must be scientifically legitimate.

### Forbidden Phrases (never write these in any adversarial output)

- "This paper is wrong." (without saying specifically what is wrong and citing evidence)
- "The authors clearly don't understand..." (ad hominem — not scientific)
- "This is obviously incorrect." (what is "obvious" to you may not be to others; always explain)
- "No competent scientist would..." (gatekeeping — not evidence)
- "I don't believe this result." (opinion — not evidence)
- Any criticism that cannot be backed by specific evidence from the paper or established scientific knowledge.

---

## Evidence Standard

### Traceability Requirement for Adversarial Findings

Every finding in `report/adversarial_review.md` must be traceable through this chain:

```
Original Paper → Adversarial Analysis Stage → Specific Finding → Evidence → Impact Assessment → Overlap Flag
```

For each finding in the final report, the following must be true:

1. **Original Paper:** The finding cites a specific location in the original paper (page, section, equation, figure).
2. **Adversarial Analysis Stage:** The finding is labeled with its source stage ([Adversarial-A1] through [Adversarial-A7]).
3. **Specific Finding:** The finding is clearly described — what is the issue?
4. **Evidence:** The finding is supported by quoted text, adversarial reasoning, counterexample construction, sensitivity analysis, or other evidence.
5. **Impact Assessment:** The finding explains how this affects the paper's conclusions.
6. **Overlap Flag:** The finding states whether it overlaps with normal review findings or is unique to adversarial analysis.

### Admissible Evidence Types for Adversarial Review

| Evidence Type | Example | Source |
|--------------|---------|--------|
| Quoted original text | "The paper states on page X: '[exact quote]'" | `manuscript/paper.md` |
| Adversarial reasoning | "If assumption A fails under condition C (plausible because...), then claim X would not hold because..." | A1-A5 analysis |
| Counterexample construction | "Consider a system with [specific parameters]. Under these conditions, the paper's Eq.(5) predicts Y, but physically we expect Z because [reasoning]." | A2 analysis |
| Sensitivity reasoning | "A 20% increase in U would shift the gap from 0.8 eV to 1.1 eV, crossing the threshold for [effect] and changing the conclusion that..." | A3 analysis |
| Alternative mechanism | "The observed [phenomenon] is also consistent with [alternative mechanism], which is simpler because [reasoning] and is supported by [evidence/literature]." | A4 analysis |
| Stress test result | "At T → 0, the paper's Eq.(7) gives [unphysical result], which contradicts the requirement that [physical constraint]. This breakdown occurs within the paper's claimed domain of validity." | A5 analysis |
| Literature evidence | "Ref.[N] (Author, Year) demonstrated that [finding] in a similar system, which contradicts the paper's claim that [claim] is novel/universal." | Literature search |

### Inadmissible Evidence Types

The following are NEVER admissible as evidence in an adversarial review:

- Speculation without foundation ("Maybe the authors faked their data" — without evidence of fabrication)
- Personal opinion ("I don't think this mechanism is right" — without scientific reasoning)
- Vague alternatives ("Something else could explain this" — without specifying what)
- Unfair demands ("The authors should have used a completely different method" — without explaining why the chosen method is invalid)
- Criticism of the authors rather than the work ("The writing is bad" without identifying specific issues)
- Any finding that cannot be traced to a specific paper location and adversarial analysis stage.

---

## Error Handling & Special Cases

### Missing First Review
If any prerequisite analysis document (Stages 1-13) is missing from `analysis/`: STOP. Explain that the adversarial review requires a complete first review. List the missing files. Do not proceed.

### Paper with No Theoretical Content
If the paper is purely experimental with no theoretical framework:
- A1 (Assumption Audit): Focus on experimental assumptions, measurement assumptions, interpretation assumptions.
- A2 (Counterexample Construction): May be limited — focus on whether the experimental conclusions generalize.
- A3 (Sensitivity Analysis): Focus on experimental parameters (temperature, field, composition, fitting ranges).
- A4 (Alternative Explanation): Still applicable — always ask if there is an alternative explanation for observations.
- A5 (Stress Test): Focus on experimental boundary conditions and internal consistency.
- A6 (Devil's Questions): Adapt to target experimental weaknesses.
- A7 (Reject Risks): Apply normally.

### Paper with No Computational Content
If the paper has no DFT or other computation:
- A3 (Sensitivity Analysis): Focus on model parameters and experimental parameters rather than DFT parameters.
- Other stages are unaffected.

### Adversarial vs. Normal Review in Conflict
If the adversarial review's assessment differs significantly from the normal review (e.g., adversarial finds fatal issues while normal review recommended Minor Revision), this is itself a finding. Document in the Gap Analysis section. Do NOT modify the normal review — but flag that the user should reconcile the two perspectives.

### All Adversarial Findings Overlap with Normal Review
If every adversarial finding overlaps with the normal review (no unique findings), this is actually a GOOD result — it means the normal review was thorough and the adversarial pass corroborates it. State this clearly in the report. The adversarial review still has value as independent corroboration.

---

## Self-Review Checklist (before delivering final adversarial review)

Before the agent considers the adversarial review complete, it MUST verify:

1. **All A1-A7 output files present in `analysis/adversarial/`?** Check: `assumption_audit.md`, `counterexamples.md`, `sensitivity.md`, `alternatives.md`, `stress_test.md`, `devils_questions.md`, `reject_risks.md`.
2. **Normal review report NOT modified?** Verify `report/review.md` is unchanged from before the adversarial review ran.
3. **Every finding labeled with source stage?** Every AR-XX finding must have a [Adversarial-A1] through [Adversarial-A7] label.
4. **Every finding has overlap flag?** Every finding must state whether it overlaps with normal review or is unique.
5. **All evidence citations trace to original paper?** Spot-check 5 findings — verify they cite specific paper locations (page/section/equation/figure).
6. **No forbidden phrases?** Grep for ad hominem, unsupported opinion, bad-faith criticism.
7. **All fatal findings justified with evidence and impact?** Each must explain WHY it is fatal, with specific reasoning.
8. **Analysis separated from output?** Analysis in `analysis/adversarial/`, report in `report/adversarial_review.md`.
9. **Overlap flags accurate?** Spot-check 3 overlap claims against `analysis/13_risk_analysis.md` — verify the normal review actually does (or doesn't) identify the same issue.
10. **Devil's questions are 10 and properly structured?** Count them. Verify each has: target, source, why it matters, what a satisfactory answer requires.
11. **Final report is self-contained?** The most important findings should be understandable from the report alone, without needing to read the A1-A7 analysis documents.
12. **English output?** Final report and all analysis documents in English.

If any check fails, fix the issue before delivering.

---

## Output File Checklist

When the adversarial review pipeline is complete, the following files must exist:

```
workspace/paper_<id>/
├── manuscript/
│   └── paper.md                              [from first review, Stage 1]
├── analysis/
│   ├── 01_paper_summary.md                    [from first review]
│   ├── 02_claim_extraction.md                 [from first review]
│   ├── ...                                    [other first-review analysis]
│   ├── 13_risk_analysis.md                    [from first review]
│   └── adversarial/                           [NEW — adversarial analysis]
│       ├── assumption_audit.md                [A1]
│       ├── counterexamples.md                 [A2]
│       ├── sensitivity.md                     [A3]
│       ├── alternatives.md                    [A4]
│       ├── stress_test.md                     [A5]
│       ├── devils_questions.md                [A6]
│       └── reject_risks.md                    [A7]
├── report/
│   ├── review.md                              [from first review — MUST NOT BE MODIFIED]
│   └── adversarial_review.md                  [NEW — final adversarial report]
└── generated/                                  [populated as needed]
    └── ...
```

---

## Quick Reference

### Pipeline Summary

| Stage | Name | Key Question | Output |
|-------|------|-------------|--------|
| A1 | Assumption Audit | What does the paper assume, and when do those assumptions fail? | `assumption_audit.md` |
| A2 | Counterexample Construction | Can we construct a scenario where each core claim is false? | `counterexamples.md` |
| A3 | Sensitivity Analysis | How do conclusions respond to parameter variation? | `sensitivity.md` |
| A4 | Alternative Explanation | Is there a simpler or different explanation for each phenomenon? | `alternatives.md` |
| A5 | Stress Test | Where does the theory break down under extreme conditions? | `stress_test.md` |
| A6 | Devil's Questions | What are the 10 most challenging questions the paper must answer? | `devils_questions.md` |
| A7 | Top Reject Risks | What are the ranked risks to publishability? | `reject_risks.md` |
| — | Generate Report | Synthesize all adversarial findings | `adversarial_review.md` |

### Severity Quick Reference

| Severity | Definition | When to Use |
|----------|-----------|-------------|
| **Fatal** | Invalidates central conclusions; instant reject | Core assumption wrong; successful counterexample to main claim; theory breaks down in claimed domain |
| **Severe** | Significantly weakens conclusions; major revision required | High-sensitivity parameter with no test; equally plausible alternative; major internal inconsistency |
| **Moderate** | Legitimate concern but doesn't threaten core validity | Moderate sensitivity; less plausible alternative; minor inconsistency |
| **Minor** | Should be noted but minimal impact | Unacknowledged but benign assumption; parameter should be justified; minor boundary issue |

### Overlap Quick Reference

| Overlap Status | Meaning |
|---------------|---------|
| **Exact overlap** | Normal review identified this exact issue (same claim, same problem) |
| **Related overlap** | Normal review identified a related issue (same claim/different problem, or different claim/same type) |
| **Unique to adversarial** | Normal review did NOT identify this issue at all — this is the adversarial review's value-add |

### Stage Dependencies

```
A1 (Assumption Audit) ──────┬──→ A2 (Counterexamples) ──┐
                             │                            │
                             ├──→ A3 (Sensitivity) ──────┤
                             │                            │
                             ├──→ A4 (Alternatives) ──────┼──→ A6 (Devil's Qs) ──→ A7 (Reject Risks) ──→ Report
                             │                            │
                             └──→ A5 (Stress Test) ──────┘

A1 must run first (all subsequent stages need the assumption audit).
A2-A5 can run in any order after A1 (they are mostly independent).
A6 requires A1-A5 to be complete (synthesizes all prior findings).
A7 requires A1-A6 to be complete (ranks all findings).
The final report requires A1-A7 to be complete.
```
