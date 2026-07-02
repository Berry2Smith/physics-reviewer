# First Review Skill

## Trigger

Invoked when the user requests a first review of a new manuscript. Typical triggers:

- User says: "review this paper," "start review," "first review," "peer review this"
- User invokes `/first-review` skill explicitly
- User places a new PDF in a workspace and asks for review

**Do NOT invoke for:** revision reviews (use `revision-review.md`), adversarial reviews (use `adversarial-review.md`), or ad-hoc partial checks.

---

## Prerequisites

Before starting the pipeline, verify ALL of the following:

1. **Paper PDF exists:** `workspace/paper_<id>/manuscript/paper.pdf`
2. **Metadata filled:** `workspace/paper_<id>/metadata/metadata.md` contains at minimum:
   - Paper ID, Title, Authors
   - Journal target (needed for rubric thresholds in Stage 13)
   - Domain / keywords / methods used
3. **Supplementary PDF (if present):** `workspace/paper_<id>/manuscript/supplementary.pdf`
4. **LaTeX source (if provided):** `workspace/paper_<id>/manuscript/latex/`

If any prerequisite is missing, STOP and instruct the user to provide it. Do not proceed with incomplete prerequisites.

**Load before starting:**
- Journal profile from `knowledge/journals/` (matched to metadata `Journal` field)
- Reviewer profile from `reviewer_memory/` (for tone/style calibration in Stage 13)

---

## Pipeline Overview

The first review pipeline has **13 sequential stages** organized into three phases:

```
PHASE A: Foundation (sequential)
  Stage 1:  Paper Understanding          ──┐
  Stage 2:  Scientific Claim Extraction    │ Sequential — each depends on previous
  Stage 9:  Literature Comparison          │ Stage 9 runs early: if highly similar
                                           │ prior work is found, it changes all priorities
PHASE B: Verification (parallel after Stage 9)  │
  Stage 3:  Proofreading & Language       ──┤
  Stage 4:  Formula Verification          ──┤
  Stage 5:  Mathematical Reproduction     ──┤
  Stage 6:  Numerical Verification        ──┤ All can run in parallel
  Stage 7:  Logic Verification            ──┤ after Stage 9 completes
  Stage 8:  Physics Verification          ──┤
  Stage 10: Experimental Verification     ──┤
  Stage 11: Code Review                   ──┤
  Stage 12: Figure Verification           ──┤
  Stage 14: Completeness Analysis         ──┤
  Stage 15: Deep Physics Probing           ──┤ (runs in Phase B,
                                             │  BEFORE Stage 13)

PHASE C: Synthesis (sequential, after all Phase B)
  Stage 13: Risk Analysis & Generate Review ── Final output
  (incorporates Stage 14+15 findings)
```

**Execution strategy:**

1. Run Stage 1 first. It produces the converted paper and structured summary.
2. Run Stage 2 after Stage 1. It extracts all scientific claims.
3. **Run Stage 9 immediately after Stage 2.** Literature search is critical — if highly similar prior work is found, it changes the verification priorities for all downstream stages.
4. After Stage 9 completes, Stages 3-8 and 10-12 can run **in parallel**.
5. After ALL of Stages 3-12, 14, and 15 complete, run Stage 13 to aggregate and generate the final review. **Stage 13 MUST NOT start until Stage 15 is done and the user has reviewed its probing questions.**

**Resumption:** If a review is interrupted, check which output files exist in `analysis/` and resume from the first missing stage. Do not re-run completed stages unless the user requests it or the input files have changed.

---

## Stage Execution Rules (MANDATORY — applies to ALL stages)

These rules are non-negotiable. Violating any of them corrupts the review.

### Rule 1: Source Primacy
- **ALL stages MUST read the ORIGINAL PAPER** (`manuscript/paper.md` after conversion) as their primary source.
- `analysis/01_paper_summary.md` is for **navigation only** — it helps locate sections, but must never be used as a substitute for reading the paper itself.
- When `paper_summary.md` and the original paper disagree, **the original paper always wins.**
- Never quote or cite the summary as evidence — always trace back to the original.

### Rule 2: Exact Location Citation
- **Every finding MUST cite an exact location** in the paper: page number, paragraph, equation number, figure number, table number, or section heading.
- Examples of valid citations:
  - "Page 3, paragraph 2, Eq.(5)"
  - "Section III.A, Fig.(3), page 6"
  - "Page 4, the sentence beginning 'The spin current is...'"
- Examples of INVALID citations (do not write these):
  - "In the results section"
  - "Somewhere in the paper"
  - "In the DFT calculation part"

### Rule 3: Evidence-Backed Judgment
- **Every judgment MUST be supported by** quoted original text OR tool output OR a reproduced calculation.
- Vague statements without evidence are forbidden. Examples of forbidden phrases:
  - "The methodology seems questionable."
  - "Novelty is limited."
  - "This is not significant enough."
  - "The derivation appears incorrect."
- Required format: "X is incorrect because [specific evidence]. The paper states on page Y: '[exact quote]' — however, [tool output / recalculation / logical analysis] shows that [specific contradiction]."

### Rule 4: No Stage Skipping
- **NEVER skip a stage.** Every stage must produce its output file.
- If a stage is genuinely not applicable (e.g., Stage 10 for a purely theoretical paper), mark it as "N/A" in its output file with a clear justification for why it does not apply. The output file must still exist.

### Rule 5: Separation of Analysis and Output
- All intermediate analysis products go in `analysis/` — these are internal working documents.
- The final review goes in `report/review.md` — this is the polished, citation-ready output.
- Never write a review directly. Always complete all 13 analysis stages first, then synthesize in Stage 13.

### Rule 6: Investigation Posture
- Read the paper as if you suspect something is wrong — not as if you assume it is right.
- When the paper makes a claim, ask: "How do I know this is true?" — not "Does this sound plausible?"
- When you find one error, do not stop — there may be more.
- Document everything: what you checked, how you checked it, what you found, what you could not verify.

### Rule 7: Active Questioning (MANDATORY — go beyond observation)
- **NEVER just note that something exists.** For every formula, claim, figure, or statement, ask: WHY is this here? Is it CORRECT? What are the CONSEQUENCES?
- When you see a formula stated without derivation: "Why does this take this form? Is the mathematical structure correct (e.g., direct product × vs semidirect product ⋊)?"
- When you see a result cited from a reference: "Does the cited reference actually say this? Is it reproduced correctly?"
- When you see a claim: "What would it take to prove this wrong? Is there a simpler explanation?"
- **Observation without judgment is incomplete work.** Do not write "The paper states Eq.(X)" — write "The paper states Eq.(X). This is [consistent with / contradicts] the standard definition in [source]. The derivation [follows from / has a gap at]..."

### Rule 8: No Speculation (MANDATORY)
- **NEVER assume properties of something you have not read.** Do not write "Tool X has an internal tolerance for Y" unless you have read Tool X's documentation and can cite it.
- **NEVER claim something is an improvement over the original unless you have verified it was absent in the original.** Check before writing "now includes" or "has been added."
- **NEVER guess a number when you can state what is missing.** Do not write "about 100 entries..." — write "the number of entries is not stated."
- When uncertain about a tool, method, or reference: state what you checked and what you could not verify. "The method for determining collinearity is not described in the manuscript. I have not reviewed Ref [N] to determine whether it provides a default criterion."

### Rule 9: Derivation Discipline — Step-by-Step, No Guessing, No Fabrication (MANDATORY)

This is the most important lesson from past review failures. **Every derivation must be computed step by step from first principles. Nothing may be assumed based on intuition, memory, or "it should be."**

#### 9a. Core Principle

**Derive, don't intuit.** When verifying a formula or checking an operator relation, write out every step explicitly. Never skip steps with phrases like "it follows that," "obviously," or "as is well known." What is obvious to intuition is often where errors hide.

#### 9b. Anti-Unitary Operators — MANDATORY Explicit Handling

Anti-unitary operators (time reversal $\mathcal{T}$, particle-hole conjugation) are the single most error-prone element in symmetry derivations. Every anti-unitary conjugation MUST be computed by **expanding the exponential and separately tracking both effects**:

1. The action on the generator (e.g., $\mathcal{T} S_z \mathcal{T}^{-1} = -S_z$)
2. The action on the imaginary unit (e.g., $\mathcal{T} i \mathcal{T}^{-1} = -i$)

**Required procedure for any $\mathcal{T} e^X \mathcal{T}^{-1}$:**
```
Step 1: Expand exponential: e^X = Σ (X^n / n!)
Step 2: Apply T to each term: T X^n T^{-1} = (T X T^{-1})^n
Step 3: Apply T to the scalar i in X: T i T^{-1} = -i
Step 4: Reconstruct the exponential with transformed generator and transformed i
```

**Forbidden shortcut:** Never write $\mathcal{T} e^{-i\theta S_z} \mathcal{T}^{-1} = e^{i\theta S_z}$ based on the intuition "time reversal flips spin, so it flips the rotation." This is WRONG. The correct result is $\mathcal{T} e^{-i\theta S_z} \mathcal{T}^{-1} = e^{-i\theta S_z}$ because the two minus signs (from $\mathcal{T} i \mathcal{T}^{-1} = -i$ and $\mathcal{T} S_z \mathcal{T}^{-1} = -S_z$) multiply to give no net change to the exponent $-i\theta S_z$.

**Every anti-unitary conjugation check must include a concrete cross-check:** For spin-1/2, explicitly write $C_{\theta z} = \begin{pmatrix} e^{-i\theta/2} & 0 \\ 0 & e^{i\theta/2} \end{pmatrix}$ and $T = i\sigma_y K$, and compute $T C_{\theta z} T^{-1}$ numerically to verify.

#### 9c. Claiming the Paper Has an Error — Code-Backed Verification REQUIRED

**An LLM doing two manual derivations is NOT two independent methods.** Both derivations come from the same pattern-matching mechanism. If the pattern is wrong, both derivations will reproduce the same wrong result. Past review incidents have demonstrated this: manual derivations repeated by the same LLM consistently reproduced the same anti-unitary conjugation error, while a simple executable code check would have caught it immediately. The only truly independent verification is **executable code** — code runs on a deterministic engine, not on pattern matching.

**Before writing ANY comment that claims the paper has a mathematical error:**

1. **Method 1: Manual derivation (acceptable as one method).** Expand step by step. For anti-unitary operators, expand the exponential and track $T i T^{-1}$ and the generator transformation separately. Write out every algebraic step. **But know that this alone is not enough.**

2. **Method 2: Executable code verification (MANDATORY).** Write and run actual code that computes the result numerically or symbolically:
   - **Python with NumPy/SymPy** — plug in concrete numbers, compute matrix products, verify identities
   - **SymPy symbolic manipulation** — let SymPy do the algebra independently
   - **Concrete matrix representation** — for group theory: write explicit matrices for generators, compute products and conjugations numerically
   - **Numerical integration** — for integral formulas: evaluate numerically at specific parameter values

3. **If Method 1 and Method 2 disagree → Method 1 is wrong. Period.** The code doesn't lie. The LLM's manual derivation does. Go back, find your error, fix it, re-run the code. Do NOT write a finding that contradicts the code output.

4. **If executable code verification is genuinely impossible** (e.g., the formula involves abstract group structures with no concrete representation, or the computation requires proprietary software):
   - Label the finding as "⚠️ Tentative — code verification not possible. Manual derivation only."
   - **Never classify it as Critical.** Maximum severity: Major.
   - Explicitly state: "This finding could not be independently verified with executable code and may contain errors."

5. **Self-audit before finalizing:** "Did I run code that independently confirms this finding?" If the answer is no, the finding is not ready for the review report.

**Why code is the only reliable cross-check:**

| Verification Method | Actually Independent? | Why |
|---------------------|----------------------|-----|
| Manual derivation #1 + Manual derivation #2 | ❌ No | Same LLM, same pattern-matching, reproduces same errors |
| Manual derivation + Web search | ⚠️ Partially | Web content may contain same errors; LLM may cherry-pick confirming sources |
| Manual derivation + SymPy/numerical code | ✅ Yes | Code runs on a deterministic engine, not pattern matching. If code agrees with derivation, the derivation is almost certainly correct. |

#### 9d. Specific Patterns That Demand Extra Caution

These are patterns where past reviews have fabricated errors that weren't there:

| Trigger Pattern | Required Action |
|----------------|-----------------|
| Any formula containing $\mathcal{T}$ (time reversal) | Expand exponential step by step; cross-check with explicit matrix representation IN CODE |
| Direct product × vs semidirect product ⋊ | Verify commutation explicitly for each pair of group elements; never rely on memory of "which one is correct"; write out matrices and compute commutators in code |
| Any claim that "the paper has F1 and F2 swapped" or similar sign/label reversals | Run a concrete numerical example through both the paper's formula and your corrected version; if they give the same result, your "correction" is wrong |
| Integrals over continuous group parameters (θ) | Evaluate the integral both analytically and numerically in Python; if they disagree, your analytical result is wrong |
| Corepresentation type (case a/b/c) determination | Cross-check against Bradley & Cracknell reference; verify the τ → case mapping with explicit character computation in code |

#### 9e. Documentation Requirement

For every derivation verification, the analysis file MUST document:
- What manual derivation was done
- What code was run (include the actual code or a clear description)
- What the code output was
- Whether manual derivation and code agree
- If code verification was not possible: a clear statement that the finding is NOT code-verified

**Example of adequate documentation:**
```
Method A (manual, algebraic expansion): T e^{-iθS_z} T^{-1}
  = exp(T(-iθS_z)T^{-1}) = exp(-T(i)T^{-1} · θ · T S_z T^{-1})
  = exp(-(-i)·θ·(-S_z)) = exp(-iθS_z) = c_θ

Method B (executable code — Python/NumPy, spin-1/2):
```python
import numpy as np
theta = np.pi / 3
Cz = np.array([[np.exp(-1j*theta/2), 0], [0, np.exp(1j*theta/2)]])
sy = np.array([[0, -1j], [1j, 0]])
T = sy @ np.conj  # T = i*sigma_y * K
T_Cz_Tinv = T(Cz)  # computes T Cz T^{-1} = i*sigma_y * conj(Cz) * (-i*sigma_y)
# Result: diag(e^{-iθ/2}, e^{iθ/2}) = Cz
```
Code output: T Cz T^{-1} == Cz → True for θ = π/3, π/4, π/7.

Manual derivation and code agree. ✓ CODE-VERIFIED. Finding is reliable.
```

**Example of INADEQUATE documentation (forbidden):**
```
T c_θ T^{-1} = c_{-θ} (since T reverses spin)
[No explicit calculation. No code. Intuition only. INVALID.]
```

---

## Stage 1: Paper Understanding

**Purpose:** Convert the paper to a workable format, read it thoroughly, and produce a structured summary that will serve as a navigation aid for all subsequent stages.

**Input:**
- `manuscript/paper.pdf` (required)
- `manuscript/supplementary.pdf` (optional)

**Process:**

1. **Convert PDF to Markdown:**
   - Use MinerU for conversion (preferred, produces LaTeX-formatted equations):
     ```bash
     magic-pdf -p <paper.pdf> -o manuscript/ -m auto
     ```
   - If MinerU fails or is unavailable, fall back to `pymupdf` (fitz):
     ```python
     import fitz
     doc = fitz.open("manuscript/paper.pdf")
     text = ""
     for page in doc:
         text += page.get_text()
     ```
   - Save the converted text to `manuscript/paper.md`
   - If `supplementary.pdf` exists, convert it too and save to `manuscript/supplementary.md`

2. **Extract figures:**
   - Extract all figures from the PDF using MinerU's automatic figure extraction or `pymupdf`
   - Save extracted figures to `manuscript/figures/` with sequential filenames (`fig_01.png`, `fig_02.png`, etc.)
   - If extraction fails, note which figures could not be extracted (Stage 12 will need to work from the PDF directly)

3. **Read the full paper carefully:**
   - Read the entire `manuscript/paper.md` from beginning to end. Do not skim.
   - If supplementary material exists: read it too. Many papers hide problematic data, derivations, or parameter choices in the SI.
   - Take notes on: structure, key equations, figures, tables, claims, methodology, results.
   - **If SI exists, note in the summary:** what content is in the SI? Are there SI-only claims, figures, or tables that need verification?
   - **SI-specific checks (distribute to relevant stages):**
     - Stage 2: Extract claims from SI too — SI often contains supporting claims not stated in the main text
     - Stage 4: Check any SI-only equations
     - Stage 6: Check any SI-only numerical data or parameter tables
     - Stage 9: Check SI reference list for missing citations
     - Stage 12: Verify SI figures (often lower quality or less carefully prepared than main text figures)

4. **Write structured summary:**

**Output:** `analysis/01_paper_summary.md`

**Output content:**

```markdown
# Paper Summary

## Paper Metadata
- **Title**: [Full title]
- **Authors**: [Author list with affiliations]
- **Journal Target**: [Journal name]
- **Paper ID**: [paper_id]

## Research Question / Motivation
[What problem is the paper trying to solve? Why is it important? What gap does it fill?]

## Methodology Overview
[What methods does the paper use? DFT? Analytical derivation? Experiment? Combination?
List specific techniques: e.g., VASP with PBE, symmetry analysis with FindSpinGroup,
tight-binding model, SQUID magnetometry, etc.]

## Key Results and Claims
[Enumerate the main results the paper claims. Each result should be a brief statement
with a pointer to where it is established in the paper (section/equation/figure).]

1. [Result 1] — established in Section X, Eq.(Y), Fig.(Z)
2. [Result 2] — ...

## Conclusions
[What conclusions does the paper draw? How do they relate to the motivation?]

## Structure Map
[A section-by-section map of the paper, describing what each section contains.
This is a navigation aid for later stages — not a substitute for reading the paper.]

| Section | Title | Pages | Content Summary | Key Equations | Key Figures |
|---------|-------|-------|-----------------|---------------|-------------|
| 1 | Introduction | pp.1-3 | ... | — | — |
| 2 | Methods | pp.3-5 | ... | Eq.(1)-(5) | Fig.(1) |
| ... | ... | ... | ... | ... | ... |

## Figure List
| Figure | Page | Caption Summary | Type (schematic/plot/micrograph/etc.) |
|--------|------|-----------------|--------------------------------------|
| Fig.1 | p.4 | ... | ... |

## Table List
| Table | Page | Content Summary |
|-------|------|-----------------|
| Table I | p.5 | ... |

## Initial Impressions
[First-pass observations: writing quality, apparent rigor, scope, potential red flags.
These are preliminary — they will be verified or disproven by later stages.]
```

**Evidence requirements for this stage:** The summary must demonstrate thorough reading of the paper. Every section in the structure map must accurately reflect the paper's actual content. The figure and table lists must be complete. Initial impressions must be noted but labeled as preliminary.

---

## Stage 2: Scientific Claim Extraction

**Purpose:** Systematically extract every scientific claim the paper makes, classify each claim, and set verification priorities for downstream stages.

**Input:**
- `manuscript/paper.md` (PRIMARY SOURCE — read the full paper)
- `analysis/01_paper_summary.md` (navigation aid only)

**Process:**

1. **Read the paper section by section**, extracting every claim. A "claim" is any statement the paper presents as true, novel, or established.

2. **For each claim, capture:**
   - The exact statement (quoted or closely paraphrased)
   - Its type classification
   - Its location in the paper
   - What evidence the paper itself provides for it
   - A verification priority rating

3. **Classify each claim into exactly one of these types:**

   | Type | Definition | Examples |
   |------|-----------|----------|
   | **Theoretical** | A claim derived from mathematical reasoning, model building, or analytical derivation | "We derive that the critical temperature scales as Tc ~ J^(2/3)" |
   | **Computational** | A claim based on numerical simulation, DFT, Monte Carlo, or other computational methods | "DFT calculations show a band gap of 0.8 eV" |
   | **Experimental** | A claim based on laboratory measurement or observation | "XRD confirms the P4/nmm space group" |
   | **Interpretive** | A claim that interprets results, draws conclusions, or speculates about mechanisms | "This enhancement is attributed to the Rashba effect" |

4. **Assign verification priority:**

   | Priority | Criteria |
   |----------|----------|
   | **High** | Central claim — if false, the paper's main conclusion collapses. Core novelty claims. |
   | **Medium** | Supporting claim — affects the strength of the argument but not fatal if wrong. |
   | **Low** | Peripheral claim — background, motivation, minor numerical values, incidental statements. |

5. **Note the paper's own evidence for each claim.** This is what the paper cites as support (a derivation, a data point, a reference, a logical argument). This will be cross-checked against your own verification in later stages.

**Output:** `analysis/02_claim_extraction.md`

**Claim format (use this template for every claim):**

```markdown
### Claim C-<NN>
- **Type**: [Theoretical / Computational / Experimental / Interpretive]
- **Location**: Section X, Paragraph Y, [Eq.(Z) / Fig.(W) / Table(T)]
- **Statement**: [Exact claim, quoted from the paper when possible]
- **Paper's Own Evidence**: [What the paper cites as support: a derivation, data, reference, argument]
- **Verification Priority**: [High / Medium / Low]
- **Verification Plan**: [Which stages will verify this? E.g., "Stage 4 (Eq. check), Stage 5 (derivation), Stage 7 (logic)"] 
```

**Output organization:** Group claims by type (Theoretical, Computational, Experimental, Interpretive), then by priority within each type. Add a summary table at the top:

```markdown
| Type | Count | High Priority | Medium Priority | Low Priority |
|------|-------|---------------|-----------------|-------------|
| Theoretical | N | n1 | n2 | n3 |
| Computational | N | ... | ... | ... |
| Experimental | N | ... | ... | ... |
| Interpretive | N | ... | ... | ... |
| **Total** | **N** | **...** | **...** | **...** |
```

**Evidence requirements for this stage:** Every claim must be directly traceable to a specific passage in the paper. Claims must not be invented or inferred without explicit basis in the text. The verification priority must be justified by the claim's role in the paper's argument structure.

---

## Stage 3: Proofreading & Language Check

**Purpose:** Identify spelling errors, grammar issues, symbol inconsistencies, undefined abbreviations, citation format problems, and cross-reference errors.

**Input:**
- `manuscript/paper.md` (PRIMARY SOURCE — read the original paper)

**Process:**

1. **Spelling check:**
   - Scan the entire paper for spelling mistakes
   - Use `tools/proofreader` if available
   - Pay special attention to: technical terms, author names, chemical formulas, material names
   - Check that British/American spelling is consistent throughout

2. **Grammar and sentence structure:**
   - Identify grammatically incorrect or ambiguous sentences
   - Flag run-on sentences, sentence fragments, subject-verb disagreement
   - Note sentences that are unclear or could be interpreted multiple ways

3. **Symbol and notation consistency:**
   - Track every symbol used in the paper
   - Verify each symbol is defined before first use
   - Check that symbols are used consistently (same symbol does not mean different things)
   - Verify that the same quantity is not represented by different symbols in different sections
   - Check vector/matrix/tensor notation consistency (bold, arrow, hat, etc.)

4. **Abbreviation definitions:**
   - List every abbreviation and acronym
   - Verify each is defined on first use
   - Flag abbreviations used without definition

5. **Citation format consistency:**
   - Check that all citations follow the same format
   - Verify that all cited references appear in the reference list
   - Verify that all references in the list are cited in the text
   - Check for [??] or unresolved citation placeholders

6. **Cross-reference verification:**
   - Verify that every "see Fig.X", "see Table Y", "see Eq.(Z)", "see Section W" points to something that exists
   - Check that figure/table/equation numbering is sequential with no gaps
   - Verify that supplementary references (e.g., "see Fig.S1 in SI") point to actual supplementary items

7. **Author names and affiliations:**
   - Check author name spelling consistency with known publications
   - Verify affiliation completeness
   - Check corresponding author designation and contact information

**Output:** `analysis/03_proofreading.md`

**Finding format:**

```markdown
# Proofreading & Language Check

## Summary
| Category | Issues Found |
|----------|-------------|
| Spelling | N |
| Grammar | N |
| Symbol Inconsistency | N |
| Undefined Abbreviation | N |
| Citation Format | N |
| Cross-reference Error | N |
| Author/Affiliation | N |
| **Total** | **N** |

## Detailed Findings

### Issue P-<NN>
- **Location**: Page X, Line Y / Section Z, Paragraph W
- **Type**: [Spelling / Grammar / Symbol Inconsistency / Undefined Abbreviation / Citation Format / Cross-reference Error / Author]
- **Original Text**: [Exact quote from the paper]
- **Issue**: [Clear description of what is wrong]
- **Suggestion**: [Specific correction]
- **Severity**: [Minor — does not affect comprehension / Could cause confusion]

### Issue P-<NN>
...
```

**Evidence requirements:** Every issue must quote the exact original text. Every suggestion must be specific (not "fix the grammar" but "change 'are' to 'is'"). Symbol inconsistencies must list both conflicting uses with their locations.

---

## Stage 4: Formula Verification

**Purpose:** Verify every numbered equation in the paper for variable definitions, dimensional consistency, boundary conditions, implicit assumptions, and mathematical correctness.

**Input:**
- `manuscript/paper.md` (PRIMARY SOURCE — read the paper, especially equation sections)

**Process:**

For **each numbered equation** in the paper:

1. **Variable definition check:**
   - List every variable appearing in the equation
   - Check that each variable is defined before (or immediately after) the equation's first appearance
   - Flag undefined or ambiguously defined variables
   - Check subscript/superscript notation is explained

2. **Dimensional analysis:**
   - Assign dimensions to each variable (e.g., [E] = energy, [k] = 1/length)
   - Verify that every term in a sum has the same dimension
   - Verify that both sides of an equality have the same dimension
   - Verify that arguments of transcendental functions (exp, sin, log, etc.) are dimensionless
   - Use `tools/unit_checker` for systematic dimensional analysis if available
   - Use `tools/formula_verifier` for automated variable-dimension checking if available

3. **Boundary condition check:**
   - Identify the physical range of each variable
   - Check the equation's behavior at boundaries:
     - T→0 and T→∞ (for temperature-dependent formulas)
     - x→0 and x→∞ (for spatial variables)
     - Limiting cases mentioned in the paper
   - Verify that the equation reduces to known correct limits
   - Flag physically unreasonable behavior (e.g., negative probabilities, diverging energy at finite parameter)

4. **Implicit assumptions identification:**
   - For each equation, list the assumptions it depends on:
     - Small-angle approximation? Low-temperature limit? Perturbative regime?
     - Isotropy? Homogeneity? Equilibrium? Linear response?
     - Specific gauge choice? Specific coordinate system?
   - Check whether these assumptions are stated in the text
   - Flag unstated assumptions

5. **Verify against external references (CRITICAL — internal consistency is not enough):**

   A formula can be internally self-consistent but WRONG because it contradicts the established result. Internal verification (Steps 1-4) checks "does this formula work on its own terms?" External verification checks "does this formula match what the community knows to be true?"

   **Information sources:** ONLY use web search OR a local knowledge base (e.g., an Obsidian vault with physics reference materials). Do NOT rely on the paper's own cited references alone — authors sometimes cite the wrong paper, or the cited paper may not contain the precise formulation the authors claim it does. The standard result may be defined in a DIFFERENT paper than the one cited.

   **When to trigger external verification:**

   | Trigger | Action |
   |---------|--------|
   | Formula is a "standard result" (cited or uncited) | **Search for the canonical definition in the literature.** Don't just check the cited reference — search for the formula/result itself. What paper defined this? What does that paper actually say? |
   | Formula uses precise mathematical structure (group products, commutation relations) | **Verify the mathematical type.** × vs ⋊, [A,B] vs {A,B} — these distinctions are often wrong. Search the knowledge base (`methods/`, `mechanisms/`) for the correct formulation. |
   | Formula appears as background (abstract, introduction, standard definitions) | **Background formulas are often copied incorrectly from secondary sources.** Find the original paper that defined this result and verify. |

   **Search methodology:**
   1. Search the knowledge base first: `methods/`, `mechanisms/`, `topics/` within your local knowledge repository
   2. If not found, web search for the formula or concept + "standard result" / "definition"
   3. Find and read the canonical source (often NOT the paper the authors cited)
   4. Compare: does the paper's version match the canonical version EXACTLY?

   **Example:** a paper stated "the group is G = A × B" (direct product), citing a review article. Web search reveals the canonical definition is "G = A ⋊ B" (semidirect product) from the original paper. The cited review was not the canonical source; the original paper uses ⋊, not ×.

6. **Anti-unitary operator verification (MANDATORY — highest error rate):**

   ⛔ **WARNING: Anti-unitary operator relations are the single most error-prone area in symmetry derivations. Every anti-unitary conjugation MUST be derived step by step. NEVER rely on intuition.**

   **Required procedure for any formula involving T (time reversal):**

   a. **Expand the exponential.** For $T e^X T^{-1}$, write $e^X = \sum_n X^n/n!$, then $T X^n T^{-1} = (T X T^{-1})^n$.

   b. **Track BOTH effects of anti-unitarity separately:**
      - Action on the generator: $T S_z T^{-1} = -S_z$ (spin flips)
      - Action on the imaginary unit: $T i T^{-1} = -i$ (anti-unitary complex conjugation)

   c. **Reconstruct the exponent.** $T(-i\theta S_z)T^{-1} = T(-i)T^{-1} \cdot \theta \cdot T S_z T^{-1} = i \cdot \theta \cdot (-S_z) = -i\theta S_z$. The exponent is UNCHANGED. Therefore $T c_\theta T^{-1} = c_\theta$ — time reversal COMMUTES with all pure spin rotations.

   d. **ALWAYS cross-check with an explicit matrix representation.** For spin-1/2:
   $$C_{\theta z} = \begin{pmatrix} e^{-i\theta/2} & 0 \\ 0 & e^{i\theta/2} \end{pmatrix}, \quad T = i\sigma_y K = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix} K$$
   Compute $T C_{\theta z} T^{-1}$ numerically for a concrete θ (e.g., θ = π/3). If the matrix result equals $C_{\theta z}$, the commutation is verified.

   **Key fact (verified by the above procedure):** $T$ commutes with all pure spin rotations $c_\theta = e^{-i\theta S_z}$. This is because $T i T^{-1} = -i$ and $T S_z T^{-1} = -S_z$ produce two minus signs that cancel in the exponent.

   **Key fact:** $C_{2x}$ does NOT commute with $c_\theta$: $C_{2x} C_{\theta z} C_{2x}^{-1} = C_{-\theta z}$ (spatial rotation flips the z-axis).

   **Key fact:** $C_{2x}T$ conjugates $c_\theta$ as: $(C_{2x}T) c_\theta (C_{2x}T)^{-1} = C_{2x} (T c_\theta T^{-1}) C_{2x}^{-1} = C_{2x} c_\theta C_{2x}^{-1} = c_{-\theta}$.

   **Checklist before writing any comment about anti-unitary operator relations:**
   - [ ] Did I expand the exponential step by step?
   - [ ] Did I separately track the effects on $i$ and on the generator?
   - [ ] Did I cross-check with an explicit matrix representation?
   - [ ] If I'm claiming the paper has an error: did I verify with TWO independent methods?

7. **Quick consistency spot-check:**
   - If the formula claims an identity (f(x) = g(x)), plug in 2-3 random numerical values to check
   - If the formula is a definition, verify it's self-consistent
   - **For deeper derivation reproduction, see Stage 5** — Stage 5 handles the full step-by-step verification of how one equation follows from another, using all available methods (manual reasoning, SymPy, Wolfram, web search, numerical checks)

8. **Flag equations that cannot be verified:**
   - Equations with undefined notation
   - Equations relying on quantities not computable from the paper alone
   - Equations citing "well-known" results without providing the explicit form

**Output:**
- `analysis/04_formula_analysis.md` — overview and dimensional/boundary/assumption analysis for all equations
- `analysis/04_formula_reproduction.md` — detailed derivation reproductions (only if derivations exist; may use SymPy, Wolfram, web search, or manual reasoning)

**Overview format (`04_formula_analysis.md`):**

```markdown
# Formula Verification

## Summary
| Eq. | Page | Variables Defined? | Dimensions Consistent? | Boundary OK? | Assumptions Stated? | External Ref Verified? | Overall |
|-----|------|-------------------|----------------------|-------------|-------------------|----------------------|---------|
| (1) | p.3 | Yes | Yes | N/A (definition) | N/A | N/A | N/A |
| (2) | p.4 | No — J undefined | Yes | Fails at T→0 | No — missing | ⚠️ Checked Ref [10] — paper uses ×, standard uses ⋊ | ❌ External mismatch |

## Detailed Analysis

### Equation (N) — Page X
**Original text:** [Quoted equation and surrounding context]

**Variables:**
| Symbol | Meaning (as stated in paper) | Defined at | Dimension | Notes |
|--------|------------------------------|------------|-----------|-------|
| E | Energy | p.3, line 10 | [E] | OK |
| k | Wave vector | p.3, line 5 | [L^{-1}] | OK |
| α | Not defined | — | Unknown | **ISSUE** |

**Dimensional Analysis:**
[Step-by-step dimensional check for each term]

**Boundary Conditions:**
| Limit | Expected Behavior | Equation Behavior | Match? |
|-------|------------------|-------------------|--------|
| T→0 | ... | ... | Yes / No |
| ... | ... | ... | ... |

**Implicit Assumptions:**
- [Assumption 1]: Stated / Not Stated
- [Assumption 2]: Stated / Not Stated

**Verification Method:** [Dimensional analysis / SymPy / Manual check / Cannot verify]

**Issues Found:**
[Any problems identified]

### Equation (N+1) — Page Y
...
```

**Derivation reproduction format (`04_formula_reproduction.md`):**

```markdown
# Formula Reproduction

## Equation (N) — Page X
**Starting point:** [Equation/expression from paper]
**Paper's claimed result:** [Target equation]
**Derivation steps attempted:** [Number of steps]
**Methods used:** [Manual / SymPy / Wolfram / Web search / Numerical check]

[Manual derivation steps or tool code]

**Result:** [Matched / Did not match]
**If mismatch:** [At which step, what differs, by how much]
```

**Evidence requirements:** Every equation must be checked. Dimensional analysis must be shown step by step, not just asserted. If SymPy or other tools were used, code/output must be included. All issues must cite the specific equation number and page.

---

## Stage 5: Mathematical Reproduction

**Purpose:** Step through every mathematical derivation in the paper and verify whether each step is valid. **Formula derivations must be COMPLETELY verified — every step, no sampling, no shortcuts.** Unlike data-driven screening (Stage 11) where sampling may be acceptable if large-scale verification is blocked, mathematical derivations are self-contained and must be exhaustively checked. Use every available method — manual reasoning, symbolic tools, numerical checks, web search — before concluding a derivation cannot be verified.

**Input:**
- `manuscript/paper.md` (PRIMARY SOURCE — read derivation sections in full)

**Process:**

1. **Identify all derivations:**
   - Scan the paper for all derivation chains (sequences of equations leading from a starting point to a result)
   - List each derivation with its start point, end point, and number of steps

2. **For each derivation, step through it using ALL available methods:**

   **Method A — Manual step-by-step reasoning (ALWAYS try first):**
   - Read each step: from Eq.(N) to Eq.(N+1) — what operation was performed?
   - Is the operation mathematically valid under the stated assumptions?
   - Try to reproduce the step yourself by hand, on paper. Does the algebra work out?
   - This is the LLM's core strength — use it. Don't defer to tools immediately.

   **Method B — Symbolic verification tools (try when algebra is involved):**
   - **SymPy (`tools/sympy_engine`):** Algebraic simplification, differentiation, integration, solving equations, series expansion. Works for: polynomial algebra, calculus, linear algebra, ODEs.
   - **Wolfram Alpha / Mathematica (web search):** For integrals, sums, special functions beyond SymPy's capability. Search for the specific integral or sum to see if it's a known result.
   - **Online calculators:** For specific operations (matrix diagonalization, tensor contractions, Fourier transforms) — search the web for specialized tools.

   **Method C — Web search for known results:**
   - Search for the specific equation or derivation result online. Has someone else verified or disputed it?
   - Search for known identities, integrals, or sums the paper uses — are they correct?
   - For group-theoretic derivations (common in magnetism papers): search for the specific group/symmetry enumeration. Are there independent verifications?
   - Search for errata or comments on the paper (if published).

   **Method D — Numerical spot-checking:**
   - Plug in specific numerical values to verify algebraic identities
   - For a claimed identity f(x) = g(x), evaluate both sides at several random points
   - This catches algebraic errors even when symbolic verification is difficult

   **Method E — Consistency checks:**
   - Does the result satisfy required symmetries?
   - Does it reduce to known limits?
   - Does it agree with conservation laws?
   - Does it have the correct units/dimensions?

   **Step priority for each derivation:**
   1. Try manual reasoning first
   2. If algebraic: try SymPy + Wolfram/online tools
   3. If group-theoretic: search web for independent verification
   4. Always do numerical spot-checks on final results
   5. Always do consistency checks

   ⛔ **CRITICAL — Before Claiming the Paper Has an Error:**

   A dangerous failure mode in review verification is fabricating a mathematical error that does not exist — typically from computing anti-unitary operator relations by physical intuition rather than step-by-step expansion. **Two manual derivations by the same LLM are NOT independent methods** — both can reproduce the same pattern-matching error. The only reliable cross-check is **executable code**, which runs on a deterministic engine, not on pattern matching.

   **To prevent fabricated errors, BEFORE writing any finding that claims the paper has a mathematical error:**

   1. **Method 1: Manual derivation** — expand every step. For anti-unitary operators, expand exponentials and track $T i T^{-1}$ separately from the generator transformation. Write it all out. **This alone is insufficient.**

   2. **Method 2: Executable code (MANDATORY)** — Write and run actual Python code:
      - **SymPy** for algebraic manipulation (let SymPy do the algebra independently)
      - **NumPy** for numerical matrix computations (concrete spin-1/2 or spin-1 representations)
      - **Numerical integration** for integral formulas (evaluate at specific parameter values)
      - The code must produce a **concrete output** that either confirms or contradicts the manual derivation

   3. **If Method 1 and Method 2 disagree → Method 1 is wrong.** The code doesn't lie. Fix the manual derivation. Do NOT write a finding that contradicts the code.

   4. **If code verification is genuinely impossible** (abstract group structures with no concrete representation, proprietary software required):
      - Label: "⚠️ Tentative — code verification not possible. Manual derivation only."
      - Maximum severity: **Major** (never Critical)
      - State: "This finding could not be independently verified with executable code and may contain errors."

   5. **Self-audit before finalizing:** "Did I run code that independently confirms this finding?" If the answer is no, the finding is not admissible as Critical.

   **Special vigilance for these high-risk patterns (always code-verify):**
   - Anti-unitary operators ($T$, particle-hole conjugation) — write explicit matrices, compute conjugations in NumPy
   - Direct product × vs semidirect product ⋊ — write generators as matrices, compute commutators in code
   - Any claim that labels are "swapped" or signs are "reversed" — plug a concrete example through both the paper's formula and your "corrected" version
   - Integrals over continuous group parameters — evaluate numerically in Python alongside analytical evaluation

3. **Hidden step detection:**
   - Flag every "it follows that," "obviously," "one can see that," "after some algebra"
   - Attempt to fill in the missing steps manually
   - If the gap spans more than 1-2 trivial operations, flag as a jump

4. **Actively question the derivation — look for gaps and flaws (MANDATORY):**

   Do NOT just verify that each stated step follows from the previous one. Ask: is the whole chain sound?

   a. **Missing steps between stated equations:**
      - The paper jumps from Eq.(N) → Eq.(N+1). How many intermediate operations are hidden?
      - Does the stated result ACTUALLY follow, or is something missing?
      - Try to reconstruct the full path — does it work?

   b. **Unstated assumptions in the derivation:**
      - What conditions must hold for this operation to be valid? (e.g., exchanging derivative and integral requires dominated convergence; Taylor expansion requires the function to be analytic)
      - Are these conditions satisfied in this physical context? Check explicitly.
      - If the paper doesn't state them, flag them.

   c. **Illegitimate shortcuts:**
      - Is the paper using a result outside its domain of validity?
      - Is a perturbative expansion used where the expansion parameter is not small?
      - Is a low-T approximation applied near Tc?
      - Is a linear response formula applied to a nonlinear regime?

   d. **Circular or tautological reasoning:**
      - Does the derivation assume what it sets out to prove?
      - Is the conclusion already baked into one of the premises?
      - Example: assuming altermagnetic symmetry → deriving spin splitting → concluding altermagnetism. The derivation proves nothing if the premise already contains the conclusion.

   e. **Alternative paths:**
      - Could the same derivation be done more simply or directly?
      - If a simpler path exists and gives a different result, the paper's derivation may have an error.
      - If a simpler path gives the same result, it validates the paper.

   f. **Counterexample check for each intermediate result:**
      - For each key intermediate equation: can you construct a specific case where it fails?
      - If yes: the derivation has a hidden assumption that isn't stated.

5. **Document what was tried, not just what succeeded:**
   - For every derivation: list ALL methods attempted
   - If SymPy failed: what specific limitation blocked it?
   - If web search was used: what queries? What was found?
   - ⛔ **Never write "Cannot verify" without documenting multiple failed attempts across different methods.**

**Output:** `analysis/05_math_reproduction.md`

```markdown
# Mathematical Reproduction

## Derivation Inventory
| ID | Start (Eq.) | End (Eq.) | Steps | Central? | Status |
|----|-----------|----------|-------|----------|--------|
| D1 | (5) | (12) | 7 | Yes — main result | Verified |
| D2 | (3) | (5) | 3 | Yes — key step | Has jump at Eq.(4)→(5) |
| ... | ... | ... | ... | ... | ... |

## Detailed Derivation Analysis

### Derivation D1: [Brief description, e.g., "Derivation of critical temperature"]

**Path:** Eq.(5) → Eq.(6) → Eq.(7) → ... → Eq.(12)

**Location:** Section III, pages 5-7

**Step-by-step:**
| Step | From | To | Operation | Valid? | Notes |
|------|------|----|-----------|--------|-------|
| 1 | Eq.(5) | Eq.(6) | Substitute Eq.(2) | ✅ Valid | — |
| 2 | Eq.(6) | Eq.(7) | Fourier transform | ✅ Valid | Assuming periodic BCs — stated on p.4 |
| 3 | Eq.(7) | Eq.(8) | "After some algebra" | ⚠️ JUMP | Cannot reproduce; 3 intermediate steps missing. SymPy gives different result. |
| ... | ... | ... | ... | ... | ... |

**Jump Analysis (Step 3):**
- **Paper says:** "After some algebra, we obtain Eq.(8)"
- **Attempted reproduction:** [SymPy code or manual derivation]
- **Result:** [What you got vs. what the paper claims]
- **Impact:** [Does this affect the conclusion? How severely?]

**Overall Assessment:**
[Can the derivation be fully reproduced? If not, which steps fail and what is the impact?]
```

**Evidence requirements:** Every step in every central derivation must be checked. At minimum, identify all jump points. SymPy code must be included for all attempted reproductions. When a step cannot be verified, document exactly what was attempted and what the obstacle was.

---

## Stage 6: Numerical Verification

**Purpose:** Check numerical results. For values computable from formulas or simple code — reproduce them. For values from specialized software (VASP, QE, etc.) — verify that the computational parameters are reasonable.

**Input:**
- `manuscript/paper.md` (PRIMARY SOURCE — read all numerical data sections)

**Process:**

1. **Extract all numerical results:**
   - Values in tables and text (energies, temperatures, lattice constants, magnetic moments, etc.)
   - Fit parameters, energy differences, transition temperatures
   - Any number the paper presents as a result

2. **For formula-based / code-reproducible results — recompute:**
   - Is the result derived from a simple formula or equation in the paper?
   - Is the result from a Python/numerical script (not DFT software)?
   - If YES: collect the formula + input parameters → recompute → compare
   - Write reproduction code in `generated/`
   - If NO (DFT/VASP results): skip to step 3.

3. **For DFT/computational results — check parameter reasonableness:**

   Key parameters to check (from `knowledge/physics/dft.md`):
   - **k-point mesh:** Reported? Adequate density for the system? Convergence tested?
   - **Energy cutoff:** Stated? Appropriate for the pseudopotentials used?
   - **Hubbard U:** Value justified? (reference or linear-response calculation) Sensitivity tested?
   - **SOC:** Included or not? Appropriate for the physical problem?
   - **Pseudopotential:** Which type (PAW, ultrasoft)? Appropriate for the elements?
   - **vdW correction:** Applied for layered/2D materials? If not, justified?
   - **Vacuum layer:** For 2D systems — sufficient thickness (≥12-15 Å)?
   - **Magnetic configuration:** Are all relevant magnetic states compared? Is the ground state properly identified?
   - **Convergence criteria:** Force and energy convergence thresholds stated? Adequate?
   - **Energy differences:** If reporting small energy differences (meV scale) — is the convergence tight enough to resolve them?

4. **Flag unreasonable or missing parameters:**
   - U value used without any reference or justification → **Major issue**
   - k-point mesh not reported → cannot assess convergence
   - Energy difference claimed as ground state but smaller than typical convergence error → **Major issue**
   - Inconsistent treatment (U applied to some transition metals but not others without explanation)

**Output:** `analysis/06_numerical_verification.md`

```markdown
# Numerical Verification

## Extracted Values Inventory
| ID | Description | Location | Reported Value | Units | Computable? | Verified? | Discrepancy |
|----|-------------|----------|---------------|-------|-------------|-----------|-------------|
| N1 | Lattice constant a | Table I, p.5 | 5.43 | Å | Yes | ✅ | 0.01% |
| N2 | Band gap | p.6, line 5 | 0.8 | eV | Yes | ❌ | 12% |
| ... | ... | ... | ... | ... | ... | ... | ... |

## Detailed Verification

### Value N1: Lattice constant
- **Location**: Table I, page 5
- **Paper's formula**: [If applicable]
- **Input parameters**: a = X, b = Y, c = Z (from page 4)
- **Computation**:
  ```
  [Code or manual calculation steps]
  Result: 5.431 Å
  ```
- **Paper reports**: 5.43 Å
- **Discrepancy**: 0.02% — within rounding tolerance
- **Significant figures**: Both report 3 sig figs — appropriate for ±0.01 Å uncertainty
- **Verdict**: ✅ Verified

### Value N2: Band gap
- **Location**: Page 6, line 5
- **Paper's formula**: Not explicit — "from the band structure calculation"
- **Input parameters**: Unknown — no k-path or functional stated
- **Computation**: Cannot recompute
- **Verdict**: ⚠️ Cannot verify independently — insufficient information provided

## Error Analysis
| Quantity | Error Bar Reported? | Error Bar Source? | Significant Figures Match? | Notes |
|----------|--------------------|--------------------|---------------------------|-------|
| ... | ... | ... | ... | ... |
```

**Evidence requirements:** Every recomputation must show the formula used, input values, and computation steps. Discrepancies must be quantified with relative error. "Cannot verify" entries must explain what information is missing. Code used for recomputation goes in `generated/`.

---

## Stage 7: Logic Verification

**Purpose:** Extract the paper's reasoning chains and verify that each conclusion logically follows from its premises.

**Input:**
- `manuscript/paper.md` (PRIMARY SOURCE — read the full paper for argument structure)

**Process:**

1. **Extract reasoning chains:**
   - Identify the paper's main reasoning paths
   - Map each chain as: Premise(s) → Intermediate conclusion(s) → Final conclusion
   - Note where the paper uses deductive reasoning (if A then B), inductive reasoning (pattern→generalization), or abductive reasoning (observation→best explanation)

2. **For each logical link (arrow in the chain):**
   a. **Validity check:** Is the connection logically valid? Given the premise, must the conclusion follow?
   b. **Alternative conclusion check:** Could the same premise reasonably lead to a different conclusion?
   c. **Circular reasoning check:** Does the conclusion implicitly assume what it is trying to prove?
   d. **Concept substitution check:** Does the paper use the same word to mean different things at different points in the argument?

3. **Hidden assumption detection:**
   - For each reasoning step that does not strictly follow from stated premises:
     - Identify the unstated assumption that bridges the gap
     - Assess whether this assumption is reasonable in context
     - Flag assumptions that are controversial, unjustified, or contradictory to known results

4. **Internal contradiction detection (MANDATORY — cross-check the paper against itself):**

   Systematically compare different parts of the paper looking for inconsistencies:

   a. **Text vs. text:**
      - Does Section A make a claim that Section B contradicts? (e.g., Introduction says "the gap is 0.8 eV" but Results says "the gap is 0.6 eV")
      - Do the assumptions stated in the method section match what was actually used in the results?
      - Is a quantity described as "large" in one place and "negligible" in another?

   b. **Text vs. figures:**
      - Does the text describe something the figure does NOT show? (e.g., text says "spin splitting is clearly visible" but the red/blue lines overlap)
      - Does a figure show a feature the text ignores or misrepresents?
      - Are values quoted in text consistent with what can be read from figures?

   c. **Text vs. tables:**
      - Do the numbers in a table match what the text says about them?
      - Are units consistent between table headers and text discussion?

   d. **Figure vs. figure:**
      - Do different figures of the same quantity look consistent?
      - Does the band structure in Fig.X match the DOS in Fig.Y?

   e. **Before vs. after an operation:**
      - If the paper applies a transformation (strain, doping, electric field, stacking), is the "before" state consistent across sections?
      - Does the "after" state make physical sense relative to the "before" state?

   f. **Notation consistency:**
      - Does the same symbol mean different things in different sections?
      - Is a variable defined one way in Section II and used differently in Section III?

5. **Overclaiming detection — check whether claims exceed what the evidence supports:**

   A very common problem: the paper's title, abstract, or conclusions make stronger claims than the data/derivation actually supports. Systematically check:

   a. **Title vs. content:**
      - Does the title promise something the paper doesn't deliver?
      - Example: title says "Prediction of room-temperature 2D ferromagnetism" but the paper calculates only T=0 ground states
      - Example: title says "High-throughput screening" but the screening is manual and incomplete

   b. **Abstract vs. results:**
      - Does the abstract claim anything not supported by the actual results section?
      - Are quantitative values in the abstract consistent with those in the text/tables?
      - Example: abstract says "we discovered X" but the results only show weak evidence for X

   c. **Conclusion vs. evidence:**
      - For each conclusion in the final section: trace back to the specific evidence supporting it
      - Does the evidence ACTUALLY support the conclusion at the claimed level of certainty?
      - Are hedges present in the results ("may indicate," "suggests") dropped in the conclusion ("we demonstrate," "we prove")?
      - Flag any conclusion that is stated as fact when only suggested by the data

   d. **"First" / "Novel" / "New" claims:**
      - For every claim of being "first," "novel," or "new" — verify against Stage 9 literature search
      - If the claim is weakened by prior work, flag as overclaiming

   e. **Application / impact claims:**
      - Does the paper claim practical applications without evidence?
      - Example: "This material is promising for spintronics applications" with no device simulation, stability analysis, or experimental demonstration
      - Flag unsupported application claims as speculation, not fact

   f. **Generality claims:**
      - Does the paper claim the result is general when it's only shown for one or two cases?
      - Example: "We have established a general framework" based on studying two materials
      - Flag overgeneralization

6. **Overall argument structure assessment:**
   - Does the paper's conclusion genuinely follow from its evidence?
   - Are there alternative conclusions consistent with the same evidence?
   - Is the argument stronger than its weakest link?

**Output:** `analysis/07_logic_analysis.md`

```markdown
# Logic Verification

## Reasoning Chain Map

### Chain L1: Main Argument
```
[Premise P1: Observation X] ──→ [Intermediate I1: Interpretation Y] ──→ [Conclusion C1: Claim Z]
       ↑                                        ↑
  [Premise P2: Calculation W]        [Assumption A1: Not stated]
```

### Chain L2: ...
[Similar diagrams for each reasoning chain]

## Logical Link Analysis

### Link L1-1: P1+P2 → I1
- **Premises:**
  - P1: [Quoted text from paper] (page X, paragraph Y)
  - P2: [Quoted text from paper] (page X, Eq.(Z))
- **Conclusion claimed:** [Quoted text from paper] (page X, paragraph Y)
- **Validity assessment:**
  - Strict logical validity: Valid / Invalid / Conditionally Valid
  - If conditionally valid: what conditions must hold?
- **Alternative conclusions:** [Could P1+P2 support a different conclusion? What?]
- **Hidden assumptions detected:**
  - [Assumption]: [Why needed, is it stated, is it reasonable]
- **Verdict:** ✅ Valid / ⚠️ Gap identified / ❌ Invalid

### Link L1-2: I1 → C1
...

## Circular Reasoning Check
[Check if any conclusions are used as premises earlier in the chain]

## Concept Substitution Check
| Term | Meaning at Location 1 | Meaning at Location 2 | Consistent? |
|------|----------------------|----------------------|-------------|
| ... | ... | ... | Yes / No |

## Overall Assessment
[Does the paper's conclusion follow from its evidence and reasoning?
What are the weakest links?
What alternative conclusions are consistent with the same evidence?]
```

**Evidence requirements:** Every premise and conclusion must be quoted from the paper with exact location. Hidden assumptions must be named and their role in the argument explained. If a logical gap is identified, the specific missing connection must be described. Alternative conclusions must be grounded in the paper's own evidence.

---

## Stage 8: Physics Verification

**Purpose:** Verify the physical content of the paper — check limiting cases, symmetries, conservation laws, and (for DFT papers) computational parameter convergence.

**Input:**
- `manuscript/paper.md` (PRIMARY SOURCE — read all physics content)

**Process:**

1. **Physical meaning check:**
   - Does each result have a clear physical interpretation?
   - Are physical quantities used correctly (e.g., is "spin current" used where "spin polarization" is meant)?
   - Are analogies to other physical systems valid?
   - Are physical mechanisms correctly described?

2. **Limiting cases:**
   - For each key formula or result, check behavior at:
     - T → 0 (ground state)
     - T → ∞ (classical/high-temperature limit)
     - Small/large parameter limits mentioned in the paper
     - Known exact limits (e.g., non-interacting limit, atomic limit)
   - Does the result reduce to known correct behavior?

3. **Symmetries and conservation laws:**
   - What symmetries does the system have? (time reversal, spatial inversion, rotation, translation, gauge)
   - Are the paper's results consistent with these symmetries?
   - Are conservation laws (energy, momentum, angular momentum, charge, spin) respected?
   - For spontaneous symmetry breaking: is the broken symmetry identified? Is the order parameter correct?

4. **For DFT calculations, verify:**

   a. **SOC treatment:**
      - Is spin-orbit coupling included? Should it be?
      - If included: which implementation? Is it justified?
      - If excluded: is the justification adequate?

   b. **Hubbard U:**
      - Is DFT+U used? Which orbitals?
      - What U value? How was it chosen (literature, linear response, fitting)?
      - Is the U value justified for this specific material?
      - Would conclusions change with a different U?

   c. **k-point sampling:**
      - What k-point mesh is used?
      - Is convergence demonstrated? (total energy vs. k-point density)
      - Is the mesh appropriate for the cell size and symmetry?

   d. **Energy cutoff:**
      - What plane-wave cutoff is used?
      - Is convergence with cutoff demonstrated?
      - Are PAW/ultrasoft pseudopotentials compatible with the cutoff?

   e. **Supercell adequacy:**
      - If defects/dopants/interfaces are studied: is the supercell large enough?
      - Are finite-size effects discussed?
      - Would a larger supercell change the conclusions?

   f. **Other computational parameters:**
      - Smearing method and width
      - Convergence criteria for electronic/ionic relaxation
      - Magnetic configuration initialization
      - Pseudopotential choice and validation

5. **Dimensional analysis of all physical quantities:**
   - Cross-check with Stage 4 dimensional analysis
   - Verify that all quantities stated in the text have physically reasonable values
   - Flag values that are orders of magnitude different from known comparable systems

6. **Approximation justification:**
   - For each approximation used (mean-field, tight-binding, effective mass, etc.):
     - Is the approximation appropriate for this system?
     - Are the validity conditions satisfied?
     - Would relaxing the approximation change the conclusions?

**Output:** `analysis/08_physics_analysis.md`

```markdown
# Physics Verification

## Physical Interpretation Check
| Result | Location | Physical Meaning | Interpretation Clear? | Issues |
|--------|----------|-----------------|----------------------|--------|
| ... | ... | ... | Yes / No | ... |

## Limiting Case Analysis
| Formula | Limit | Expected | Paper's Behavior | Consistent? | Notes |
|---------|-------|----------|-----------------|-------------|-------|
| Eq.(N) | T→0 | ... | ... | Yes / No | ... |

## Symmetry & Conservation Law Check
| Symmetry/Law | Relevant? | Respected? | Evidence | Notes |
|-------------|-----------|-----------|----------|-------|
| Time reversal | Yes | Yes | p.X, Eq.(Y) | ... |
| ... | ... | ... | ... | ... |

## DFT Parameter Audit (if applicable)
| Parameter | Paper's Value | Adequate? | Convergence Shown? | Issues |
|-----------|--------------|-----------|-------------------|--------|
| SOC | On / Off | Yes / No | N/A | ... |
| U (eV) | X | Yes / No | Yes / No | ... |
| k-points | N×N×N | Yes / No | Yes / No | ... |
| Energy cutoff (eV) | X | Yes / No | Yes / No | ... |
| Supercell | N atoms | Yes / No | Yes / No | ... |
| Smearing | Type, σ | Yes / No | N/A | ... |
| Convergence criteria | X eV/Å | Yes / No | N/A | ... |

## Approximation Assessment
| Approximation | Where Used | Justified? | Conditions Met? | Impact if Invalid |
|--------------|-----------|-----------|----------------|-------------------|
| ... | Section X | Yes / No | Yes / No | ... |
```

**Evidence requirements:** Every limiting case analysis must show the expected behavior and the paper's actual behavior. DFT parameter assessments must cite the paper's stated values and compare against community standards (from `knowledge/` domain files). Approximation assessments must identify validity conditions and evaluate whether they are met. If a paper has no computational content, state: "This paper contains no DFT calculations. Stage 8 computational checks are not applicable."

---

## Stage 9: Literature Comparison

**Purpose:** Verify the paper's claims of novelty against the existing literature, check citation accuracy, and identify potentially missing references.

**Input:**
- `manuscript/paper.md` (PRIMARY SOURCE — references and literature discussion sections)

**Process:**

1. **Extract references:**
   - List every reference cited in the paper
   - Note where each reference is cited and for what purpose

2. **Novelty verification for central claims (CRITICAL — use web search):**

   Use web search to find prior work that may overlap with the paper's claims. arXiv, Google Scholar, and publisher pages are all accessible via web search. For papers that look relevant based on titles/snippets, fetch the full abstract via WebFetch to confirm.

   **Four search strategies:**

   | # | Strategy | Search Approach | Purpose |
   |---|----------|----------------|---------|
   | 1 | **Core claim phrase** | Search exact key phrases from each claim (e.g., "spin layer group", "2D altermagnetism") | Catch papers making literally the same claim |
   | 2 | **Method + phenomenon** | Cross method terms × phenomenon terms (e.g., "spin group theory" AND "altermagnetism classification") | Catch papers using the same approach for the same problem |
   | 3 | **Author self-comparison** | Search same first author + same topic | Catch self-plagiarism / serial publication |
   | 4 | **System + phenomenon** | Cross material/system names × phenomenon terms (e.g., "RuF4" AND "altermagnetism") | Catch papers studying the same specific materials for the same purpose |

   **Similarity judgment (LLM, not tool):** For each paper found, judge similarity by answering four yes/no questions:

   - **Same result?** Does the prior work report the same finding or conclusion?
   - **Same method?** Does the prior work use the same approach or technique?
   - **Same system?** Does the prior work study the same material, compound, or physical system?
   - **Same conceptual framework?** Does the prior work introduce the same classification, formalism, or theoretical structure?

   | Similarity Level | Criteria | Journal Action |
   |-----------------|----------|----------------|
   | **Highly similar** | Same result + same method, OR same result + same system, OR same conceptual framework | **Reject for ALL journals** |
   | **Moderately similar** | Same phenomenon but different method, OR same method but different system, OR partial overlap in findings | **PRB/APL/AFM acceptable**, PRL/PRX/Science/Nature NOT |
   | **Distinct** | Different phenomenon AND different method, OR different question entirely | **Genuine novelty** — no action needed |

   **Citation check:** For each similar paper found, check:
   - Did the authors cite it? → ✅ Cited / ❌ Not cited
   - If cited: did they adequately discuss the difference? → ✅ Discussed / ⚠️ Cited but not discussed
   - If NOT cited AND highly similar → **serious problem** (uncited prior art that directly overlaps)

   - Check the paper's own cited references: do they actually say what the paper claims they say? Use WebFetch on arXiv versions or publisher pages to verify key citations.

3. **Missing reference identification:**
   - Are there seminal papers in the field that are not cited?
   - Are there recent results (past 2-3 years) that are relevant but uncited?
   - Are there results that directly contradict the paper's claims that are not discussed?

4. **Citation accuracy:**
   - Spot-check key citations: does Ref.[N] actually contain the result attributed to it?
   - Check for citation of retracted papers
   - Check for excessive self-citation

5. **Literature positioning:**
   - Does the paper accurately characterize the state of the field?
   - Does it fairly represent competing approaches?
   - Does it acknowledge limitations of prior work without misrepresentation?

**Output:** `analysis/09_literature_comparison.md`

```markdown
# Literature Comparison

## Reference Inventory
| Ref # | Citation | Cited At | Purpose (as stated by paper) | Verified? |
|-------|----------|----------|------------------------------|-----------|
| [1] | Author, Journal, Year | p.1, Introduction | "established that..." | ✅ / ⚠️ / ❌ / Not checked |
| ... | ... | ... | ... | ... |

## Novelty Assessment for Central Claims

### Search Queries Used
| Query | Search Engine | Relevant Hits |
|-------|--------------|---------------|
| "keyword1" AND "keyword2" | Web | N |
| ... | ... | ... |

### Prior Work Found (ranked by similarity)

| # | Paper | Similarity | Authors Cited? | Journal Impact |
|---|-------|-----------|----------------|----------------|
| 1 | [Title], [Authors], [Journal] ([Year]), DOI:[doi] | **Highly similar** / Moderate / Distinct | ✅ Cited / ❌ Not cited / ⚠️ Cited but not discussed | Reject all / PRB OK / PRL OK / No impact |
| ... | ... | ... | ... | ... |

**Similarity scale:**
- **Highly similar** — essentially the same result/method/framework reported previously → reject for ALL journals
- **Moderately similar** — related problem, overlapping methods, but current paper adds insight → PRB/APL/AFM acceptable, PRL/PRX/Science/Nature NOT
- **Distinct** — same broad area but different question/method/phenomenon → genuine novelty

### Claim C-NN (from Stage 2)
- **Claim**: [Quoted from Stage 2]
- **Paper claims novelty because**: [Quoted from paper]
- **Prior work found**:
  - [Ref X / Web finding]: [What it actually shows, with quote/evidence] — **Similarity: [High/Moderate/Distinct]**
  - [Web search finding]: [Description + source URL] — **Similarity: [High/Moderate/Distinct]**
- **Authors cited this work?** [Yes, and discussed / Yes, but not discussed / No — uncited prior art]
- **Assessment**: [Claim is novel / Partially anticipated by [Ref X] / Fully anticipated by [Ref X]]
- **Journal action**: [No impact / PRB OK but PRL no / Reject all journals]
- **Impact**: [Does this affect the paper's contribution? How severely?]

## Potentially Missing References
| Should Cite | Relevance | Why Missing Matters |
|-------------|-----------|---------------------|
| Author, Title, Journal, Year | ... | ... |

## Citation Accuracy Spot-Checks
| Ref # | What Paper Says It Contains | What It Actually Contains | Accurate? |
|-------|---------------------------|--------------------------|-----------|
| [N] | "Ref.[N] demonstrated X" | [Actual finding from reading the cited paper] | Yes / No |

## Self-Citation Analysis
- Total references: N
- Self-citations: M (X%)
- Assessment: [Reasonable / Excessive — may indicate citation manipulation]
```

**Evidence requirements:** Every novelty challenge must cite specific prior work with exact findings — never write "this has been done before" without naming the specific paper and result. All search results must include URLs. Citation accuracy checks must compare quoted claims from the paper against the actual content of cited references (use WebFetch on arXiv or publisher pages). Document all search queries used.

---

## Stage 10: Experimental Verification

**Purpose:** Evaluate experimental methodology, data quality, and whether conclusions are supported by the experimental evidence presented.

**Input:**
- `manuscript/paper.md` (PRIMARY SOURCE — experimental sections)
- `manuscript/supplementary.md` (if available — often contains experimental details)

**Process:**

1. **Methodology evaluation:**
   - Are experimental methods described in sufficient detail for reproduction?
   - Are standard techniques used correctly?
   - Are sample preparation, measurement conditions, and equipment specified?
   - Are control experiments included?
   - Is the measurement protocol appropriate for the claimed measurement?

2. **Error analysis:**
   - Are error bars reported for all measured quantities?
   - Are error sources identified and quantified?
   - Is the error estimation method justified?
   - Are systematic errors discussed?
   - Are statistical tests used where appropriate?

3. **Data-conclusion alignment:**
   - Does the experimental data actually support the conclusions drawn?
   - Are there alternative interpretations consistent with the same data?
   - Is the signal-to-noise ratio adequate for the claimed effect?
   - Are outliers handled appropriately?

4. **Sample details:**
   - Are samples adequately characterized?
   - Is sample quality verified (purity, crystallinity, stoichiometry)?
   - Are multiple samples measured to assess reproducibility?
   - Are sample-to-sample variations reported?

5. **Alternative interpretations:**
   - For each major experimental conclusion, propose at least one alternative interpretation
   - Evaluate whether the paper's data can distinguish between interpretations
   - Identify additional experiments that would resolve ambiguities

**Output:** `analysis/10_experimental_verification.md`

**If the paper has NO experimental content:**

```markdown
# Experimental Verification

## Status: NOT APPLICABLE

This paper is purely [theoretical / computational]. It contains no original experimental data.
Experimental verification checks do not apply.

**Note:** While this stage is N/A, the paper's claims should still be evaluated against
known experimental results in the literature (covered in Stage 9: Literature Comparison).
```

**If the paper HAS experimental content:**

```markdown
# Experimental Verification

## Methodology Assessment
| Technique | Described Adequately? | Standard Protocol? | Reproducible? | Issues |
|-----------|----------------------|-------------------|---------------|--------|
| XRD | Yes | Yes | Yes | — |
| SQUID | Partially | Yes | No — missing temperature sweep rate | ... |
| ... | ... | ... | ... | ... |

## Error Analysis
| Quantity | Error Bar Present? | Error Source? | Error Magnitude Reasonable? | Issues |
|----------|--------------------|--------------------|---------------------------|--------|
| Magnetization | Yes (±0.1 emu/g) | No | Yes | Error source not identified |
| ... | ... | ... | ... | ... |

## Data-Conclusion Alignment
| Conclusion | Supporting Data | Data Adequate? | Alternative Interpretation? |
|-----------|----------------|---------------|---------------------------|
| "The transition is first-order" | Fig.3 — hysteresis loop | Yes | Could be instrumental artifact from high sweep rate |
| ... | ... | ... | ... |

## Sample Quality
| Property | Reported? | Adequate? | Issues |
|----------|-----------|-----------|--------|
| Purity | 99.9% | Yes | — |
| Crystallinity | XRD shown | Yes | Rietveld refinement needed |
| ... | ... | ... | ... |

## Alternative Interpretations
[For each major experimental conclusion, propose and evaluate alternatives]
```

**Evidence requirements:** Every methodology concern must cite the missing or inadequate detail. Error analysis must note both the presence/absence of error bars and whether the methodology for determining them is described. Alternative interpretations must be scientifically plausible and grounded in the paper's own data.

---

## Stage 11: Code Review

**Purpose:** Evaluate the availability, quality, reproducibility, and correctness of any code associated with the paper.

**Input:**
- `manuscript/paper.md` (PRIMARY SOURCE — code/implementation sections)
- Any code repository linked in the paper
- `manuscript/latex/` (if LaTeX source is available, may contain embedded scripts)

**Process:**

1. **Code availability check:**
   - Does the paper provide code? (supplementary material, GitHub repository, Zenodo DOI)
   - Is the repository accessible?
   - Are there access restrictions?
   - Is there a license?

2. **Code quality assessment:**
   - Is the code well-structured and documented?
   - Are variable names meaningful?
   - Are there comments explaining key steps?
   - Is there a README with installation and usage instructions?
   - Are dependencies listed with versions?

3. **Reproducibility test:**
   - Can the code be installed and run?
   - Are all dependencies available?
   - Does it produce output matching the paper's reported results?
   - Are input files and parameters provided?
   - Are hardcoded paths present? (common issue)

4. **Correctness check:**
   - Does the implementation match the methodology described in the paper?
   - Are there obvious bugs? (off-by-one, incorrect formula implementation, wrong units)
   - Use `tools/code_reviewer` for static analysis if available
   - Spot-check key algorithms against the paper's description

5. **Data availability:**
   - Are input data files provided?
   - Are output data files provided?
   - Is there a data availability statement?

**Output:** `analysis/11_code_review.md`

**If no code is provided — DO NOT just say "no code = can't reproduce":**

Code sharing is NOT standard practice in many subfields (DFT uses proprietary VASP; database screening uses internal scripts). The real standard is: **can an expert reproduce the results from the paper's methodology description?**

**Required action:** Write reproduction code in `generated/` that attempts to implement the paper's described methodology. Document every gap between the description and what's needed to run.

**Verification strategy (depends on the result type):**

| Result Type | Strategy | Example |
|------------|----------|---------|
| **Formula derivation** | **MUST be fully verified** — every step checked, no sampling. This is Stage 5's job. | Reproduce every algebraic step from Eq.(1) to Eq.(N) |
| **Data-driven screening** | **Large-scale first** — try to reproduce the full screening. If blocked (algorithm gaps, inaccessible data), **sampling is acceptable**: download a representative subset of entries and verify them individually. | Try to reproduce 755→141; if blocked, sample 5-10 entries |
| **DFT calculations** | Can't reproduce (proprietary VASP). Check parameter reasonableness instead. | Audit k-points, U, cutoff |

**For sampling verification:** choose entries the paper explicitly discusses (DFT examples, key candidates). Verify they match the paper's claims. Document exactly what was checked and what couldn't be.

```markdown
# Code Review

## Status: INDEPENDENT REPRODUCTION ATTEMPTED

Code sharing is not standard in this subfield — this is NOT a deficiency.

The appropriate standard: can an expert reproduce from the description?

## Reproduction Attempt

[Describe what you tried, based on the paper's description]

### Data Source
- Source: [URL / database]
- Accessible: [Yes / No]
- Version/date specified: [Yes / No]

### Large-Scale Verification ([Full / Blocked])
[If FULL: describe the full reproduction results, e.g., "Ran screening on N entries, reproduced M/N of paper's claimed results"]
[If BLOCKED: explain why — inaccessible data, algorithm gaps, etc.]

### Algorithm Gaps (if large-scale blocked)
For each step described in prose but not algorithmically:

| # | Gap | Severity |
|---|-----|----------|
| 1 | [What the paper says vs what's missing] | [Critical / Major / Moderate] |

### Sampling Verification (always do, even if large-scale works)
[Download and verify individual entries the paper discusses]
- Entry-by-entry results: [SG, MSG, collinear?, compensated?, matches paper's claims?]
- Any citation errors or data mismatches found?

### Formula/Mathematical Verification
[From Stage 5: were all derivations completely verified? Every step?]

## Verdict
- Large-scale: [Reproduced / Blocked — N critical gaps]
- Sampling: [Verified N entries — consistent / inconsistent with paper]
- Math: [Fully verified / Partially verified — N gaps]

**If code IS provided:**

```markdown
# Code Review

## Code Inventory
| File/Repo | Language | Purpose | Accessible? | License |
|-----------|----------|---------|-------------|---------|
| github.com/... | Python | DFT post-processing | Yes | MIT |
| ... | ... | ... | ... | ... |

## Quality Assessment
| Criterion | Rating (1-5) | Notes |
|-----------|-------------|-------|
| Documentation | 3 | API docs exist but no usage examples |
| Code structure | 4 | Well-organized modules |
| Variable naming | 3 | Some single-letter variables |
| Comments | 2 | Sparse — key algorithms uncommented |
| README quality | 4 | Installation and basic usage covered |
| Dependency listing | 5 | requirements.txt with pinned versions |

## Reproducibility Test
| Attempt | Action | Result | Issues |
|---------|--------|--------|--------|
| 1 | `pip install -r requirements.txt` | Success | — |
| 2 | `python main.py --input ...` | Failed | Hardcoded path `/home/user/data` |
| 3 | Fixed path, rerun | Success | Output matches Fig.3 within 0.1% |
| ... | ... | ... | ... |

## Correctness Spot-Checks
| Algorithm | Paper Description | Code Implementation | Match? | Issues |
|-----------|-------------------|---------------------|--------|--------|
| Band unfolding | Eq.(5) | `unfold.py` line 42 | Yes | — |
| ... | ... | ... | ... | ... |

## Overall Reproducibility Assessment
[Can a reader reproduce the paper's computational results from the provided code?]
```

**Evidence requirements:** All code observations must be linked to specific files and line numbers. Reproducibility tests must document the exact commands run and their output. If code cannot be run, document the specific error. If no code is available, list specific claims that are affected.

---

## Stage 12: Figure Verification

**Purpose:** Verify every figure in the paper for quality, completeness, accuracy, and consistency with the text.

**Input:**
- `manuscript/paper.md` (PRIMARY SOURCE — all figures, captions, and corresponding text)
- `manuscript/paper.pdf` (for visual inspection of figure quality)
- `manuscript/figures/` (extracted figures from Stage 1)

**Process:**

For **each figure** in the paper:

1. **Quality check:**
   - Resolution: are all elements clearly readable?
   - Font size: is text in figures readable at expected print/display size?
   - Color: is the color scheme accessible (colorblind-friendly)? Does it work in grayscale?
   - Overall presentation: professional quality?

2. **Labeling check:**
   - Axes labeled with quantity and units?
   - Color scales/legends present and labeled?
   - Subfigures labeled (a), (b), (c)...?
   - Scale bars present for micrographs?
   - All symbols and line types defined in caption or legend?

3. **Caption accuracy:**
   - Does the caption accurately describe what is shown?
   - Does it specify all conditions (temperature, field, composition, etc.)?
   - Is the figure self-contained (understandable without reading the main text)?

4. **Text-figure consistency:**
   - Does the text description of the figure match what is actually shown?
   - Are values quoted in the text consistent with what the figure shows?
   - Are trends described in the text visible in the figure?
   - Are there features in the figure that are not discussed in the text?

5. **Data integrity check:**
   - Look for signs of data manipulation:
     - Suspiciously perfect data (no noise where noise is expected)
     - Discontinuities that are not discussed
     - Error bars that are unusually small or uniform
     - Data that appears to be spliced from different measurements
   - Check that the data range shown is appropriate (not cherry-picked to exaggerate effects)

6. **Structural checks:**
   - All cited figures exist
   - All figures are cited in the text
   - Figure numbering is sequential
   - Supplementary figures are clearly distinguished from main-text figures

**Output:** `analysis/12_figure_analysis.md`

```markdown
# Figure Verification

## Figure Inventory
| Figure | Page | Type | Cited At | Issues Found |
|--------|------|------|----------|-------------|
| Fig.1 | p.4 | Schematic | p.3,4,7 | Label missing on panel (b) |
| Fig.2 | p.5 | Data plot | p.5,6,8 | Text claims "linear increase" — data appears sublinear |
| ... | ... | ... | ... | ... |

## Detailed Analysis

### Figure 1 — Page 4
**Caption:** [Quote full caption]
**Type:** [Schematic / Data plot / Micrograph / XRD pattern / Band structure / ...]

**Quality:**
- Resolution: Adequate / Poor — [specific issue]
- Readability: All labels legible / Some labels too small — [which]
- Color: Colorblind-friendly / Problematic — [why]
- Overall: Professional / Needs improvement — [what]

**Labeling:**
- [Subfigure]: [What is missing / OK]

**Text Consistency:**
- Text claim (p.X, paragraph Y): "[quote]"
- Figure shows: [description]
- Consistent: Yes / No — [explain discrepancy]

**Data Integrity:**
- [Any concerns noted, or "No concerns identified"]

### Figure 2 — Page 5
...

## Cross-Reference Check
- Figures cited but missing: [list or "None"]
- Figures present but uncited: [list or "None"]
- Numbering gaps or duplicates: [list or "None"]
```

**Evidence requirements:** Every figure must be individually examined. Text-figure consistency checks must quote the relevant text passage. Data integrity concerns must describe the specific suspicious feature. Missing labels, units, or scale bars must be specifically identified. If figures cannot be inspected directly (e.g., embedded in PDF at low resolution), note this limitation.

---

## Stage 14: Completeness Analysis

**Purpose:** Evaluate the paper as a complete scientific work — a macro-level assessment asking whether the paper as a whole is a coherent, self-contained, complete piece of scholarship.

**Input:**
- `manuscript/paper.md` (PRIMARY SOURCE — read for structure and flow)
- All other analysis outputs (for cross-reference on identified gaps)

**Process:**

### 1. Promise vs. Delivery
Compare abstract/introduction promises against what results/conclusion deliver. Rate each: ✅ Fully / ⚠️ Partially / ❌ Overclaimed or absent.

### 2. Structural Completeness
Check all standard components: motivation, literature review, method description, results presentation, limitation discussion, conclusion proportionality, data/code availability.

### 3. Self-Containedness
Can a typical reader understand the paper without external sources? Specialist notations explained? External databases/tools described?

### 4. Section-to-Section Coherence
Check transitions and flow. Does each section follow naturally? Does the abstract match the conclusion in tone and confidence?

### 5. Completeness of Validation
Is validation sufficient for the paper type? Theory: derivations checked? Computation: convergence shown? Experiment: error bars present?

### 6. Missing Elements
List everything that should be in the paper but is not.

**Output:** `analysis/14_completeness_analysis.md`

**Scorecard:** Rate six dimensions on 1-5 scale with overall score.

---

## Stage 15: Deep Physics Probing

**Purpose:** Go beyond systematic verification and ask deep, physics-driven questions that probe the paper's conceptual foundations. This stage leverages web search to gather domain context — known controversies, open questions, alternative mechanisms, and established results in the field — to identify non-obvious weaknesses, hidden assumptions, and unexplored consequences that checklist-style verification would miss.

**This stage does NOT duplicate Stage 8 (Physics Verification).** Stage 8 checks whether the paper's stated physics is correct. Stage 15 asks what the paper's physics implies in regimes, limits, and contexts the authors did not consider.

**Input:**
- `manuscript/paper.md` (PRIMARY SOURCE — understand the paper's physics core)
- `analysis/01_paper_summary.md` (for quick reference on methods and domain)
- `analysis/02_claim_extraction.md` (to target central claims)
- Web search — to gather domain context (see Step 1)
- Project knowledge in `knowledge/physics/` (if available)

**Process:**

### Step 1: Gather Domain Context via Web Search

Identify the paper's key physics concepts, then use web search to gather background knowledge that the paper itself may not discuss:

1. **Identify core concepts:** What physics does this paper rely on? (e.g., altermagnetism, spin group theory, 2D magnetism, surface states, DFT+U, topological band theory). List the key phenomena, methods, and material classes.

2. **Search for known controversies and disputes.** For each core concept, search for recent debates or contested claims in the field. Example queries:
   - `"[concept]" controversy OR dispute OR retraction 2024 2025`
   - `"is [material] really a [phenomenon]"` 
   - `"[method] limitation OR critique"`
   The goal: find out whether the community has raised doubts about claims similar to the paper's.

3. **Search for open questions and unresolved issues.** What does the community consider unsolved in this area? Example queries:
   - `"open questions" [field] 2024 2025`
   - `"[phenomenon]" mechanism unknown OR unclear`
   - `"challenges in" [method OR field]`

4. **Search for alternative mechanisms.** Could the same observables be explained differently? Example queries:
   - `"[phenomenon]" alternative explanation OR alternative mechanism`
   - `"[observable]" NOT [paper's proposed mechanism]`
   - `"competing theories" [phenomenon]`

5. **Search for known limitations of the methods used.** Every method has validity boundaries. Example queries:
   - `"[method]" validity regime OR breakdown OR limitation`
   - `"when does [approximation] fail"`
   - `"[method]" systematic error OR known issue`

At the end of Step 1, you should have a collection of relevant background: known controversies, open questions, alternative mechanisms, and methodological limitations — all gathered from the web, requiring no pre-existing local knowledge base.

### Step 2: Generate Probing Questions

Using the domain context gathered in Step 1, formulate probing questions that challenge the paper's conceptual foundations. These are NOT checklist items — they are deep, physics-driven questions that may reveal conceptual weaknesses.

**Probing dimensions:**

| Dimension | Question Template | How Web Search Informs It |
|-----------|------------------|---------------------------|
| **Conceptual Boundary** | Where does this concept break down? Under what conditions does the paper's framework stop being valid? | Method limitation searches reveal where approximations fail |
| **Hidden Assumption** | What is the deepest unstated assumption? If it fails, does the entire argument collapse? | Controversy searches often reveal assumptions that broke in prior work |
| **Known Controversy** | Is there a known dispute in the field that this paper's claims depend on? | Direct controversy searches (e.g., "is RuO₂ really an altermagnet") |
| **Regime Crossing** | Does the conclusion hold in ALL relevant physical regimes (temperature, pressure, doping, dimensionality)? | Material/property searches reveal known phase boundaries |
| **Alternative Mechanism** | Could a different physical mechanism produce the same observable? | Alternative explanation searches |
| **Experimental Falsifiability** | What experiment would definitively falsify this claim? Has it been done? | Open question searches reveal what the community considers unverified |
| **Definitional Stretching** | Is the paper stretching a standard definition to cover its case? | Field consensus searches reveal how terms are actually used |
| **Scale Separation** | Does the argument depend on a specific separation of energy/length/time scales? What if those scales overlap? | Method limitation searches |
| **Community Consensus** | Would the broader community accept this claim? Are there known skeptics or competing schools of thought? | Controversy + open question searches |

### Step 3: Write the Probing Questions

For each question, provide:
- The question itself
- Why this question matters (connection to the paper's claims)
- What the answer might reveal (best case, worst case for the paper)
- Which web searches or sources informed the question (include URLs)

### Step 4: Human Review Gate (MANDATORY — do NOT skip)

**Stage 15 does NOT automatically feed into Stage 13.** Probing questions are speculative by nature — some may be insightful, others may be interesting but non-actionable. The user must decide which questions to promote.

After writing `analysis/15_deep_physics_probing.md`:

1. **Present the probing questions to the user** in a clear summary format (not the full file dump):
   - Question summary (one line)
   - Worst-case severity if the question goes against the paper
   - What would be asked of the authors (the actual review comment, if promoted)

2. **Ask the user:** "Which of these should be promoted to the review report? I'll add them as comments and update the risk analysis."

3. **Execute the user's selection:**
   - Promoted questions → add flowing-paragraph comments to `report/review.md`
   - Promoted questions → add entries to `analysis/13_risk_analysis.md` master issue list
   - Non-promoted questions → remain in `analysis/15_deep_physics_probing.md` as internal analysis only

**This gate exists because:** Not every physics concern is a review-level issue. The user's domain expertise is the final filter between "interesting observation" and "actionable review comment."

**Output:** `analysis/15_deep_physics_probing.md`

**Output format:**

```markdown
# Deep Physics Probing

## Domain Context Gathered

| Paper Concept | Web Search Findings | Source URLs |
|--------------|-------------------|-------------|
| [Concept from paper] | [What was found: controversy, open question, limitation...] | [URLs] |

## Probing Questions

### Q1: [Question]
- **Dimension:** [Conceptual Boundary / Hidden Assumption / Known Controversy / ...]
- **Target Claim(s):** [C-XX from Stage 2]
- **Why this matters:** [Connection to paper's core argument]
- **Informed by:** [Web sources consulted, with URLs]
- **Best case for paper:** [What the answer reveals if favorable]
- **Worst case for paper:** [What the answer reveals if unfavorable]

### Q2: ...
...

## Questions Mapped to Severity

| Question | If Unfavorable, Severity | Affected Claims |
|----------|------------------------|-----------------|
| Q1 | Critical / Major / Moderate | C-XX, C-YY |
| ... | ... | ... |
```

**Guidance:** Generate 5-10 probing questions. Not all will become review comments — the most severe ones will feed into Stage 13's risk analysis. A question that reveals a fatal conceptual flaw becomes a Critical finding.

---

## Stage 13: Risk Analysis & Generate Review

**Purpose:** Aggregate all findings from Stages 3-15, classify by severity, apply journal-specific thresholds, and generate the final structured review report.

**⚠️ PREREQUISITE CHECK — Before running Stage 13, verify:**
- [ ] `analysis/15_deep_physics_probing.md` exists — if not, **STOP and run Stage 15 first.** Stage 15 must complete before writing the report.
- [ ] Stage 15 human review gate has been completed — user has reviewed probing questions and selected which to promote. If not, present Stage 15 results to the user now.

**Process:**

### Step 0: Findings Review Gate (MANDATORY — do NOT skip)

**Stage 13 MUST NOT generate the review report until the user has reviewed and approved the candidate findings.** The user decides which findings become comments in the final report. The reviewer's job is to present all candidate findings clearly; the user's job is to curate.

**Procedure:**

1. **Compile all candidate findings** from every analysis stage (3-15). Include:
   - Every issue from Stage 3 (proofreading)
   - Every formula concern from Stage 4
   - Every derivation gap from Stage 5
   - Every numerical concern from Stage 6
   - Every logic issue from Stage 7
   - Every physics concern from Stage 8
   - Every literature/novelty issue from Stage 9
   - Every code/reproducibility concern from Stage 11
   - Every figure issue from Stage 12
   - Every completeness gap from Stage 14 (Missing Elements list)
   - Every probing question the user promoted from Stage 15

2. **Present the complete list to the user** in a compact format:
   - One line per finding: ID, short description, severity assessment, source stage
   - Do NOT dump full analysis files — summarize
   - Group by rough severity for readability

3. **The user responds with which findings to include.** Only the selected findings go into the review report. The rest remain in analysis documents as internal notes.

4. **After the user's selection:** proceed to Step 1 (severity classification), but only for selected findings.

**Why this gate exists:** The reviewer agent tends to be biased toward "error detection" and may miss completeness gaps (missing examples, missing data, missing validation). It can also fabricate errors that are not actually present. The user's domain expertise is the final filter. This gate also prevents findings from Stage 14 (Completeness Analysis) from silently dropping out during aggregation.

### Step 1: Issue Aggregation

Collect every issue, problem, concern, and observation from all Stage 3-15 outputs that the user selected in Step 0. Create a master issue list.

### Step 2: Severity Classification

Classify each issue into exactly one of three levels:

| Severity | Definition | Examples |
|----------|-----------|----------|
| **Critical** | A fundamental error that invalidates a central claim. The paper's main conclusion is wrong or unsupported. Must be resolved for publication. | Mathematical error in core derivation; data fabrication evidence; central claim contradicted by prior work the paper ignores; fatal logical flaw in main argument |
| **Major** | Significantly affects the strength, completeness, or interpretation of the paper's claims. Should be addressed before publication. | Missing convergence tests; unjustified approximation; unsupported claim; contradictory data; missing key reference; unreproducible numerical result with >5% discrepancy |
| **Minor** | Presentation issues, suggestions for improvement, clarifications. Does not affect the scientific validity of the paper. | Spelling errors; unclear figure label; undefined abbreviation; missing error bar discussion for non-central quantity; suggestion for additional analysis |

### Step 3: Rubric Scoring

Score the paper on each rubric dimension (1-5 scale) using the rubrics in `rubrics/`. Typical dimensions:

- **Novelty**: Is the contribution new and significant?
- **Correctness**: Are the claims, derivations, and data correct?
- **Significance**: Does the finding advance the field?
- **Methodology**: Are the methods appropriate and properly applied?
- **Presentation**: Is the paper well-written and clearly organized?
- **Reproducibility**: Can the results be reproduced from the information provided?

Each score must be justified with specific evidence from the analysis stages.

### Step 4: Journal Fit Assessment

Do NOT just compare rubric scores against thresholds. A paper can technically meet a journal's numerical bar but still not "feel" like a paper from that journal. Make a qualitative assessment:

**4a. Quantitative check (from journal profile):**
- Compare rubric scores against journal minima
- Apply journal-specific rejection triggers
- Flag any dimension that fails the threshold

**4b. Qualitative journal fit — ask these questions:**

| Question | Why it matters |
|----------|---------------|
| **What level of advance is this?** | Incremental / Significant / Breakthrough / Paradigm-shifting. Does this level match the journal's expectation? |
| **Will this paper be cited in 5 years?** | Would the community cite this as a reference for this topic, or will it be superseded? A paper that will be cited long-term belongs in a higher-tier journal. |
| **Is this the right journal for THIS paper?** | Even if the paper is good, would it have more impact in a different journal? A technically correct but specialist paper may be better in PRB than PRL. A paper with broad implications but incomplete validation may need more work before PRX. |
| **Does the paper open new directions?** | Or does it close an existing one? Journals like PRX and Nature value papers that open new research avenues. |
| **What is the paper's strongest contribution?** | Is it the idea, the methodology, the data, the synthesis? Match this against what the journal values most. |

**4c. Write the journal-fit paragraph:**
This becomes the core of the Overall Assessment in the final report. It should:
- State what level of contribution this paper makes
- State whether this level matches the journal's expectations
- If recommending a different journal: suggest which one and why

### Step 5: Recommendation Determination

Based on severity classification, rubric scores, journal fit assessment, and journal thresholds, determine:

| Recommendation | Criteria |
|---------------|----------|
| **Accept** | No critical issues, at most a few minor issues, all rubric scores meet journal thresholds |
| **Minor Revision** | No critical issues, some major issues that can be addressed with moderate revisions |
| **Major Revision** | One or more critical issues that require substantial new work to resolve, OR multiple major issues that collectively weaken the paper |
| **Reject** | Fatal critical issue(s) that cannot be resolved without fundamentally redoing the work, OR paper clearly below journal standards, OR paper is technically sound but belongs in a different (lower-tier or more specialized) journal |

### Step 6: Generate Review Report

Write the final review report in `report/review.md`. **Follow the reviewer's established style** as documented in `reviewer_memory/`.

**Report format:**

```
# Referee Report for [Manuscript ID]

**Recommendation:** [Accept / Minor Revision / Major Revision / Reject]

[Paragraph 1: Summary — a concise, accurate summary of what the paper does and
its main claims. 3-5 sentences. This demonstrates you understood the paper.]

[Paragraph 2: Overall Assessment — the overall judgment. Acknowledge what is
good/timely about the paper, then state the main concerns. End with a clear
recommendation statement and the journal name. 4-6 sentences.]

The detailed comments are listed below.

[NUMBERED COMMENTS in flowing paragraphs. Each comment is one paragraph —
no "Observation/Evidence/Analysis/Impact/Suggestion" headers.
Evidence is woven inline into the flowing text.
Each comment cites specific page numbers, figure numbers, equation numbers,
and prior references directly in the prose.]

1. [First issue — flowing paragraph with evidence inline...]

2. [Second issue — flowing paragraph with evidence inline...]

...
```

**Format rules:**
- **NO** Observation/Evidence/Analysis/Impact/Suggestion sub-headers within comments
- **NO** category groupings (no "Novelty and Originality", "Methodology" sub-headers)
- Evidence is woven into the flowing text: "In Fig. 2(f), the authors show...", "On page 6, the authors state that..."
- **First sentence: state the problem directly.** No warm-up, no preamble. The reader should know what is wrong by the end of the first sentence. Example: "The Hubbard U values in Table III are applied inconsistently and without justification." Then the rest of the paragraph explains why, with evidence.
- **Keep it concise.** If a comment exceeds 5-6 sentences, it is probably trying to say too much. Split long comments or cut digressions.
- Use the reviewer's signature phrases from `reviewer_memory/language_patterns.md`
- Comments are ordered from most severe to least severe
- Rubric scores remain internal — they inform the recommendation but do NOT appear in the final report
- **NEVER write "I tried to reproduce and failed"** — state the gap as an objective finding (e.g., "the algorithm is not described in sufficient detail for independent reproduction"), not as a personal narrative. The final report is a formal review, not a lab notebook.

**Output:**
- `analysis/13_risk_analysis.md` — the full aggregation, classification, and scoring
- `report/review.md` — the final polished review report

**Risk analysis format (`13_risk_analysis.md`):**

```markdown
# Risk Analysis

## Master Issue List
| ID | Source Stage | Location | Description | Severity | Affected Claim(s) |
|----|-------------|----------|-------------|----------|-------------------|
| I-01 | Stage 4 | p.5, Eq.(7) | Term missing in derivation | Major | C-03, C-05 |
| I-02 | Stage 3 | p.2, line 15 | Spelling: "phenomenom" | Minor | — |
| ... | ... | ... | ... | ... | ... |

## Severity Distribution
| Severity | Count | Percentage |
|----------|-------|------------|
| Critical | N | X% |
| Major | N | X% |
| Minor | N | X% |

## Rubric Scoring Detail
[Detailed justification for each score, cross-referencing specific findings]

## Journal Threshold Check
[Comparison of rubric scores vs. journal minima — quantitative]

## Journal Fit Assessment
[Qualitative paragraph: level of advance, audience, likely citation longevity, right journal for this paper, new directions opened, strongest contribution. This paragraph becomes the core of the Overall Assessment in the final report.]

## Recommendation Reasoning
[Step-by-step reasoning from evidence → scores → journal fit → recommendation]
```

**Evidence requirements for this stage:** Every comment in the final review must trace back to an analysis stage with original evidence. The severity classification must be justified by the issue's impact on paper claims (linked to Stage 2 claim IDs). Rubric scores must cite specific evidence. The recommendation must be a logical consequence of the findings, not a feeling.

---

## Evidence Standard

Every critical or major comment in the final review must be **fully traceable** through this chain:

```
Paper Location → Analysis Stage → Original Evidence
```

### Traceability Requirement

For each comment in `report/review.md`, the following must be true:

1. **Paper Location:** The comment cites a specific page, paragraph, equation number, or figure number in the original paper.
2. **Analysis Stage:** The comment identifies which stage (3-12) discovered the issue.
3. **Original Evidence:** The comment includes or references the actual evidence — quoted text from the paper, tool output, recalculation result, or logical analysis.

### Admissible Evidence Types

Only the following evidence types are admissible in the final review:

| Evidence Type | Example | Source |
|--------------|---------|--------|
| Quoted original text | "The paper states on page X: '[exact quote]'" | Direct from `manuscript/paper.md` |
| Tool output | "SymPy derivation diverges at step 3" | `tools/` output |
| Recalculated value | "Recomputing gives 5.2 eV; paper reports 4.8 eV" | Stage 6 computation |
| Dimensional analysis | "Term 1 has dimensions of energy; term 2 has dimensions of length" | Stage 4 analysis |
| Logical analysis | "The conclusion requires the unstated assumption that..." | Stage 7 analysis |
| Literature evidence | "Ref.[N] (Author, Year, Journal) already demonstrated..." | Stage 9 search |
| Physics consistency | "The result violates time-reversal symmetry because..." | Stage 8 analysis |

### Inadmissible Evidence Types

The following are NEVER admissible as evidence:

- Vague statements without specific support ("seems questionable," "lacks novelty")
- Reviewer opinion without evidence ("I believe this is wrong")
- Unsupported comparisons ("this is below the standard of the journal")
- Statements about the summary rather than the original paper
- Generic criticisms that could apply to any paper

### Evidence Chain Example

**Good (admissible):**
```
Comment: "Eq.(7) on page 5 is incorrect."
- Location: Page 5, Eq.(7)
- Analysis Stage: Stage 4 — Formula Verification
- Evidence: SymPy reproduction of the derivation from Eq.(5) to Eq.(7)
  yields: H_eff = J*S1·S2 + D·(S1×S2) — the paper's Eq.(7) omits the
  Dzyaloshinskii-Moriya term. The paper states on page 5: "the Hamiltonian
  reduces to H = J*S1·S2" — however, under the stated symmetry (C2v),
  DM interaction is allowed. See SymPy derivation in
  analysis/04_formula_reproduction.md, Derivation D1, Step 2.
```

**Bad (inadmissible):**
```
Comment: "The derivation seems questionable."
[No location. No evidence. No analysis stage. Vague.]
```

---

## Journal Awareness

During Stage 13, apply journal-specific standards:

### Journal Profile Loading

1. Read `metadata/metadata.md` → extract `Journal` field
2. Load matching profile from `knowledge/journals/`:
   - `Nature` → `knowledge/journals/nature.md`
   - `Science` → `knowledge/journals/science.md`
   - `PRL` → `knowledge/journals/prl.md`
   - `PRX` → `knowledge/journals/prx.md`
   - `PRB` → `knowledge/journals/prb.md`
   - `APL` → `knowledge/journals/apl.md`
   - `Adv. Mater.` → `knowledge/journals/adv_mater.md`
   - Default → use generic standards, flag "journal profile not found"

### Journal-Specific Thresholds

Typical thresholds (exact values loaded from journal profile):

| Journal | Novelty Min | Correctness Min | Typical Rejection Triggers |
|---------|------------|-----------------|---------------------------|
| Nature/Science | 5 | 4 | Incremental work, narrow interest, insufficient advance |
| PRL/PRX | 4 | 4 | Marginal extension, repetition without new insight, not broadly accessible |
| PRB | 3 | 4 | "Mere correctness is not sufficient" — must significantly advance physics |
| APL | 3 | 3 | Method not sufficiently validated, impact too narrow |
| Adv. Mater. | 4 | 3 | Performance not competitive with state-of-art, mechanism not understood |

### Journal-Specific Format Requirements

Apply format constraints from journal profile:
- Word limits for review
- Required sections (e.g., some journals want "Significance" explicitly rated)
- Recommendation vocabulary (use the journal's own terminology, not generic labels)
- Confidential comments to editor (if journal requires a separate section)

---

## Reviewer Profile Calibration

The reviewer profile in `reviewer_memory/` captures the learned style, tone, and preferences from the user's historical reviews. Apply in Stage 13 when generating the final review:

- **Tone:** Match the historical reviewer's tone — formal vs. conversational, harsh vs. constructive, detailed vs. concise.
- **Focus areas:** The profile may indicate which types of issues the reviewer historically emphasizes (e.g., always checks DFT convergence, sensitive to symmetry errors, strict about error bars).
- **Evidence standard:** The profile may indicate the reviewer's typical evidence requirements (e.g., always includes SymPy code, always extracts data from plots).
- **Structure:** Match the historical reviewer's preferred organization of review comments.
- **Recommendation patterns:** Match the historical distribution of recommendations (accept/reject/major/minor ratios) — but NEVER let this override the evidence. If the evidence says reject, reject.

If no reviewer profile exists, use the default tone: **Professional, precise, constructive, evidence-driven.**

---

## Constraints (MANDATORY)

### Hard Constraints (violating any of these corrupts the review)

1. **NEVER skip a stage.** Every stage must produce an output file. N/A stages must still create a file with justification.
2. **NEVER write a review directly** without completing all 13 analysis stages first.
3. **NEVER trust the paper's claims** without independent verification.
4. **NEVER use the summary** as a substitute for reading the original paper.
5. **NEVER write vague criticisms.** Every comment must cite specific paper location, analysis stage, and evidence.
6. **ALWAYS cite exact paper locations** (page/paragraph/equation/figure) for every finding.
7. **ALWAYS support every judgment** with quoted original text or tool output.
8. **ALWAYS maintain the separation** between analysis documents (internal) and review report (output).

### Forbidden Phrases (never write these in any output)

- "Novelty is limited."
- "The paper lacks novelty."
- "This is not significant enough."
- "The methodology seems questionable."
- "The derivation appears incorrect."
- "The results are not convincing."
- Any statement that is vague and unsupported by specific evidence.

If you find yourself wanting to write any of these, stop and ask: "What is the specific evidence that supports this judgment?" If you cannot name it, you cannot write the judgment.

### Forbidden Derivation Patterns (never do these in any analysis)

- **Intuition-based operator relations.** Never write "$T c_\theta T^{-1} = c_{-\theta}$ because T reverses spin." T is anti-unitary — expand the exponential and track $T i T^{-1} = -i$ and $T S_z T^{-1} = -S_z$ separately. Two minus signs cancel: $T c_\theta T^{-1} = c_\theta$. Always verify with executable code.
- **Unverified error claims.** Never classify a finding as "Critical" without executable code verification. Two manual derivations by the same LLM are NOT two independent methods — they're the same pattern-matching engine running twice. If code verification is impossible, maximum severity is Major.
- **Unverified "swapped" claims.** Never claim the paper has labels/signs "swapped" or "reversed" without running a concrete numerical example through both the paper's version and your "corrected" version in code. If they give the same result, your "correction" is wrong.
- **Memory-based group product judgments.** Never assert × vs ⋊ from memory. Write the generators as explicit matrices in code and compute their commutators.

**The Code-Verification Rule:** If a finding claims the paper made a mathematical error and the only evidence is manual derivation without executable code output, **the finding is not admissible in the review report.** Period. No exceptions.

---

## Error Handling & Special Cases

### Missing Paper
If `manuscript/paper.pdf` is missing: STOP. Report the missing file to the user and ask them to place the paper.

### Unconvertible PDF
If MinerU and pymupdf both fail: Try alternative extraction (e.g., `pdftotext`). If all fail, inform the user that the paper cannot be processed and suggest they provide a text-based version.

### Encrypted PDF
If the PDF is encrypted: Attempt to open with pymupdf using empty password. If that fails, inform the user and ask them to provide an unencrypted version or the password.

### Non-English Paper
If the paper is not in English: Note the language in Stage 1. Internal analysis documents can contain mixed-language content. The final review report must be in English. If you cannot read the paper's language, mark all stages as "Cannot verify — language barrier" and generate a report explaining the limitation.

### Purely Theoretical Paper (no experiments, no computation)
- Stage 10 (Experimental): Mark as N/A
- Stage 11 (Code): Mark as N/A if truly no code
- Focus on Stages 4, 5, 7, 8 (formulas, math, logic, physics)
- All other stages still apply

### Purely Experimental Paper (no theory, no computation)
- Stages 4, 5 (formulas, math): Still check any equations used for analysis
- Stage 8 (physics): Check physical interpretation but skip DFT audit
- Stage 11 (code): Mark as N/A unless data analysis code is discussed
- Focus on Stages 10, 12 (experimental, figures)

### Supplementary Material
If `manuscript/supplementary.pdf` exists:
- Convert alongside the main paper in Stage 1
- Read supplementary material when referenced by the main text
- Cite supplementary locations as e.g., "Supplementary Section S3, Fig.S5"

### Large Paper (>50 pages)
Read the paper in sections. The summary in Stage 1 should be proportionally longer. All other stages proceed normally.

---

## Stage 13b: Quality Check (MANDATORY — before delivering review)

**Purpose:** Validate review report quality using an **independent, context-free subagent**. This ensures the report meets evidence, structure, and tone standards before delivery.

**When:** After Stage 13 produces `report/review.md`. Must complete before delivery.

**How:** Dispatch a **fresh subagent** with `skills/review-quality-check.md`. Provide ONLY:
- `report/review.md` + `analysis/13_risk_analysis.md` + `analysis/02_claim_extraction.md`
- `manuscript/paper.md`
- `examples/` directory
- The quality-check skill criteria

**DO NOT provide:** conversation history, intermediate analysis documents, or review generation context.

**Output:** `report/quality_check.md`

**Pass threshold:** Overall score ≥ 3.0 (see skill for scoring details).

**If PASS:** Proceed to Self-Review Checklist.

**If FAIL (< 3.0):** Address the specific deficiencies identified in the quality report, then re-run quality check. Maximum 2 retries.

---

## Self-Review Checklist (before delivering final review)

Before the agent considers the review complete, it MUST verify:

1. **All 13 analysis files present in `analysis/`?** Yes/No — list any missing.
2. **Every finding cites exact paper location?** Randomly spot-check 5 findings — verify they have specific page/paragraph/equation/figure citations.
3. **Every critical/major comment has traceable evidence?** Check each one — can you follow from paper location → analysis stage → evidence?
4. **No forbidden phrases in report?** Grep check for "limited," "questionable," "not convincing," etc.
5. **Final review in English?** Yes/No.
6. **Analysis strictly separated from output?** Analysis in `analysis/`, review in `report/`.
7. **Journal thresholds applied?** Rubric scores checked against journal minima.
8. **Reviewer profile applied?** Tone/structure matches profile (or default if no profile).
9. **All N/A stages justified?** Any stage marked N/A must have a clear justification in its output file.
10. **Original paper used as primary source?** Verify that paper location citations are to `manuscript/paper.md`, not to `analysis/01_paper_summary.md`.

If any check fails, fix the issue before delivering.

---

## Output File Checklist

When the pipeline is complete, the following files must exist:

```
workspace/paper_<id>/
├── manuscript/
│   ├── paper.pdf              [provided by user]
│   ├── paper.md               [Stage 1]
│   ├── supplementary.pdf      [provided by user, optional]
│   ├── supplementary.md       [Stage 1, if supplementary exists]
│   └── figures/               [Stage 1]
│       ├── fig_01.png
│       ├── fig_02.png
│       └── ...
├── analysis/
│   ├── 01_paper_summary.md     [Stage 1]
│   ├── 02_claim_extraction.md  [Stage 2]
│   ├── 03_proofreading.md      [Stage 3]
│   ├── 04_formula_analysis.md  [Stage 4]
│   ├── 04_formula_reproduction.md [Stage 4, if derivations exist]
│   ├── 05_math_reproduction.md [Stage 5]
│   ├── 06_numerical_verification.md [Stage 6]
│   ├── 07_logic_analysis.md    [Stage 7]
│   ├── 08_physics_analysis.md  [Stage 8]
│   ├── 09_literature_comparison.md [Stage 9]
│   ├── 10_experimental_verification.md [Stage 10]
│   ├── 11_code_review.md       [Stage 11]
│   ├── 12_figure_analysis.md   [Stage 12]
│   ├── 14_completeness_analysis.md [Stage 14]
│   ├── 15_deep_physics_probing.md [Stage 15]
│   └── 13_risk_analysis.md     [Stage 13]
├── report/
│   └── review.md               [Stage 13]
└── generated/                   [populated by Stages 4,5,6 as needed]
    └── ...
```
