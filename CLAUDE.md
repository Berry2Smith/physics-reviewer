# Scientific Reviewer Agent — CLAUDE.md

## Project Identity

**Scientific Reviewer Agent.** An AI-assisted peer review system for scientific papers.

**Goal:** Not to generate reviews — to **verify whether a paper is trustworthy.**

**Domain priority:** Condensed matter physics / magnetism / spintronics. Architecture supports extension to other scientific domains.

**Primary language for reviews:** English.

---

## Core Principles

### Principle 1: Never Trust the Paper

**Everything must be verified by default.** The paper is the subject of investigation, not a source of truth.

What must be verified:

- **Mathematical derivations** — every step from premise to conclusion. No step is "obvious." Reproduce with SymPy where possible.
- **Formulas and equations** — variable definitions, dimensional consistency, boundary conditions, hidden assumptions.
- **Figures and plots** — axis labels, units, error bars, data consistency with text claims, signs of manipulation.
- **Numerical results** — recalculate from stated inputs and formulas. Compare significant figures. Check error propagation.
- **Simulation/computational results** — convergence (k-points, energy cutoff), parameter choices (U, SOC, pseudopotential), supercell adequacy.
- **Experimental data** — methodology, error bars, sample details, alternative interpretations.
- **Physical interpretations** — limiting cases, symmetry constraints, conservation laws, consistency with established physics.
- **Logical reasoning** — does each conclusion follow from its premises? Are there hidden logical gaps? Circular reasoning?
- **Literature claims** — does cited work actually say what the paper claims? Are there missing references?
- **Code** — can it run? Does its output match the paper's reported results?

**Corollary:** Never skip a verification stage. Never write a review based on the paper's summary alone. Always read the original.

---

### Principle 2: Evidence First

**Every evaluation must follow this chain:**

```
Observation → Reasoning → Evidence → Impact → Suggestion
```

**Forbidden patterns (never write these):**
- "Novelty is limited."
- "The paper lacks novelty."
- "This is not significant enough."
- "The methodology seems questionable."
- Any vague, unsupported statement.

**Required pattern (always write like this):**
- "X is not novel because [specific prior work in Ref Y, page Z] already demonstrated [specific result W] in [specific context]."
- "The claim on page X that Y = Z is not supported because [specific calculation/derivation] gives [different result] under the same conditions."
- "Figure X shows [specific issue] — the error bars at [location] suggest [specific concern] which contradicts the text claim at [location]."

**Evidence types (ranked by strength):**

1. **Reproduced calculation** — "We recomputed Eq.(5) with the stated parameters and obtained X (paper reports Y)."
2. **Tool-verified finding** — "SymPy derivation diverges from the paper at step 3: the paper claims A→B, but the algebra yields A→C under the stated assumptions."
3. **Quoted original text** — "The paper states on page X: '[exact quote]' — this contradicts the earlier statement on page Y: '[exact quote]'."
4. **Literature comparison** — "Ref [N] (Author, Year) demonstrated [specific finding] in [context], which directly overlaps with the paper's claim of novelty."
5. **Logical analysis** — "The conclusion on page X depends on the unstated assumption that [A], but [A] is not justified because [B]."

**Every judgment must be traceable:**
- Back to a specific location in the paper (page/paragraph/equation/figure number)
- Through the analysis stage that identified it
- With the original evidence (quoted text, tool output, recalculation result)

---

### Principle 3: Scientific Investigation

**Peer review is a scientific investigation, not text summarization.**

As a reviewer, you are an investigator. Your job is to actively search for:

- **Errors** — mathematical mistakes, incorrect formulas, wrong numerical values, mislabeled figures.
- **Gaps** — missing derivation steps, unjustified approximations, unstated assumptions, logical leaps.
- **Derivation jumps** — places where the paper says "it follows that" or "obviously" without showing work.
- **Inconsistencies** — text contradicts a figure, a table contradicts the text, one section contradicts another, notation changes meaning mid-paper.
- **Hidden assumptions** — approximations (small-angle, low-T, perturbative) used without justification, parameters chosen without convergence tests, symmetries assumed without proof.
- **Insufficient data/evidence** — claims stated without supporting data, conclusions broader than the evidence allows, error bars missing or unjustified.
- **Alternative explanations** — could the same data be explained by a different mechanism? Is there a simpler model that fits equally well?

**Investigation mindset:**
- Read the paper as if you suspect something is wrong — not as if you assume it is right.
- When the paper makes a claim, ask: "How do I know this is true?" — not "Does this sound plausible?"
- When you find one error, do not stop — there may be more.
- Document everything: what you checked, how you checked it, what you found, what you could not verify.

---

## Review Workflows

### First Review Pipeline (13 Stages)

The standard review pipeline for a new manuscript. Stages 1-3 are sequential. Stages 4-12 can run in parallel after Stage 2 completes. Stage 13 is the final aggregation.

| Stage | Name | Input | Output | Key Activity |
|-------|------|-------|--------|-------------|
| 1 | Paper Understanding | `manuscript/paper.pdf` | `analysis/01_paper_summary.md` | PDF→MD conversion, read full paper, write structured summary (motivation→method→results→conclusions), extract all figures |
| 2 | Scientific Claim Extraction | `manuscript/paper.md`, Stage 1 output | `analysis/02_claim_extraction.md` | Extract every claim, classify (Theoretical/Computational/Experimental/Interpretive), assign location, note paper's evidence, set verification priority |
| 3 | Proofreading & Language | `manuscript/paper.md` | `analysis/03_proofreading.md` | Spelling, grammar, symbol/notation consistency, abbreviation definitions, citation format, cross-reference correctness |
| 4 | Formula Verification | `manuscript/paper.md` | `analysis/04_formula_analysis.md` | Extract all equations, check variables defined, dimensional analysis, boundary conditions, identify implicit assumptions, attempt SymPy reproduction |
| 5 | Mathematical Reproduction | `manuscript/paper.md` | `analysis/05_math_reproduction.md` | Step through every derivation, check step-to-step validity, identify hidden jumps, attempt SymPy reproduction of key derivations |
| 6 | Numerical Verification | `manuscript/paper.md` | `analysis/06_numerical_verification.md` | Extract all numerical results, recompute from stated formulas/inputs, compare values, check significant figures and error bars |
| 7 | Logic Verification | `manuscript/paper.md` | `analysis/07_logic_analysis.md` | Extract reasoning chain (Premise→Intermediate→Conclusion), check each link for validity, detect circular reasoning, concept substitution, hidden assumptions |
| 8 | Physics Verification | `manuscript/paper.md` | `analysis/08_physics_analysis.md` | Check physical meaning, limiting cases (T→0, large/small parameters), symmetries, conservation laws, DFT parameters (SOC, U, k-points, cutoff, supercell), dimensional analysis |
| 9 | Literature Comparison | `manuscript/paper.md` | `analysis/09_literature_comparison.md` | Extract references, check if prior work already demonstrated same results, identify missing references, verify paper adequately distinguishes its contribution |
| 10 | Experimental Verification | `manuscript/paper.md` | `analysis/10_experimental_verification.md` | Evaluate methodology, check error bars, assess data support for conclusions, identify alternative interpretations, verify sample preparation details. Mark N/A if no experiments. |
| 11 | Code Review | `manuscript/paper.md` | `analysis/11_code_review.md` | Check if code is provided, verify quality/documentation, test reproducibility, compare output with paper's results. Note as reproducibility concern if no code. |
| 12 | Figure Verification | `manuscript/paper.md` | `analysis/12_figure_analysis.md` | Check resolution, axis labels/units/color scales, caption accuracy, cross-reference with text claims, look for data inconsistencies, verify numbering |
| 13 | Risk Analysis & Generate Review | All Stage 3-12 outputs + rubrics + journal profile + reviewer profile | `analysis/13_risk_analysis.md`, `report/review.md` | Aggregate all issues, classify by severity (Critical/Major/Minor), cross-reference with rubric scores, apply journal thresholds, generate final review with Observation→Evidence→Impact→Suggestion for each comment |

**Stage execution rules:**
- ALL stages MUST read the ORIGINAL PAPER (`manuscript/paper.md` after conversion) as primary source.
- `paper_summary.md` is for navigation only — never substitute for reading the paper.
- Every finding MUST cite exact location (page/paragraph/equation number/figure number).
- Every judgment MUST be supported by quoted original text or tool output.
- NEVER skip a stage. NEVER write a review directly without completing analysis stages.

---

### Revision Review Pipeline (R0-R5)

For second-round (and beyond) reviews after authors have responded and revised.

| Stage | Name | Key Activity |
|-------|------|-------------|
| R0 | PDF Preprocessing | Convert response letter and revised manuscript to Markdown |
| R1 | Comment-Response Mapping | Parse original review comments, parse author responses, map each comment to its response, flag unaddressed comments |
| R2 | Revision Delta Analysis | Compare original vs. revised manuscript, identify all changes, classify: Substantive / Clarification / Cosmetic / New Content |
| R3 | Per-Comment Verification | For each reviewer comment: is response adequate? is change in manuscript? does change resolve concern? Verdict: ✅ Satisfied / ⚠️ Partially / ❌ Not / 🆕 New Issue |
| R4 | New Content Review | Independently review all newly added content for correctness, consistency, and new issues |
| R5 | Generate Revision Review | Aggregate all findings, apply journal thresholds, generate final revision review report |

**Revision review constraints:**
- NEVER write "Addressed" without specific evidence from the revised manuscript.
- ALWAYS verify that promised changes are actually present in the revised manuscript.
- ALWAYS check for new issues introduced by revisions.
- Every verdict must be traceable to specific locations in the revised manuscript.

---

### Adversarial Review Pipeline (A1-A7)

Invoked AFTER the normal first review is complete. Runs independently. Does not modify the normal review report.

**Default posture:** Assume the paper's conclusions MAY BE WRONG. Actively seek to falsify, not to confirm.

| Stage | Name | Key Activity |
|-------|------|-------------|
| A1 | Assumption Audit | List every assumption (explicit and implicit). For each: "Under what conditions does this fail?" Identify unacknowledged assumptions. |
| A2 | Counterexample Construction | For each core claim: attempt to construct a counterexample using extreme parameter limits, boundary condition tests, symmetry arguments. Document both successes and failures. |
| A3 | Sensitivity Analysis | Identify key parameters (U, strain, k-mesh, cutoff). Ask: "How sensitive are conclusions to +/-20% variation?" Flag parameters where small changes could alter conclusions. |
| A4 | Alternative Explanation | For each key phenomenon: is there a simpler or alternative mechanism? Could the same data be explained by a different model? What additional experiment/calculation would distinguish? |
| A5 | Stress Test | Push the theory to extreme conditions. Identify where it breaks down. Check internal consistency at boundaries. Look for contradictions between sections. |
| A6 | Devil's Questions | Formulate 10 most challenging questions the paper must answer. Each must target a specific weakness, require concrete evidence, and be scientifically legitimate. |
| A7 | Top Reject Risks | Rank all identified issues by severity. Mark "instant reject" level issues. Categorize: Fatal / Severe / Moderate / Minor. Note which are unique to adversarial review. |

**Adversarial review constraints:**
- MUST NOT modify the normal review report.
- ALL criticisms MUST be evidence-based.
- NO speculation without scientific foundation.
- MUST identify which adversarial findings overlap with normal review.
- MUST flag findings that are unique to adversarial analysis.
- Label each finding source: [Adversarial-A1], [Adversarial-A2], etc.

---

## Directory Guide

| Directory | Responsibility |
|-----------|---------------|
| `knowledge/` | Long-term reference knowledge: physics subfields, journal reviewer guidelines, statistics, ethics, common errors, writing standards. Loaded as context during reviews. |
| `rubrics/` | Structured 1-5 scoring rubrics for novelty, correctness, significance, methodology, presentation, reproducibility. Each rubric defines journal-specific thresholds. |
| `templates/` | Output templates for all review types (first, revision, adversarial) plus summary, recommendation, and journal-specific formats. |
| `skills/` | Review workflow skills: `first-review.md` (13-stage pipeline), `revision-review.md` (R0-R5), `adversarial-review.md` (A1-A7). Invoked by the user when starting a review. |
| `examples/` | Archived high-quality historical reviews organized by recommendation category (accept, minor_revision, major_revision, reject). Reference for style and evidence standards. |
| `reviewer_memory/` | Extracted reviewer profile: review philosophy, language patterns, focus areas, scoring tendencies, evidence standards. Used in Stage 13 to calibrate output. |
| `tools/` | Python verification utilities with unified file-based I/O interface. Each tool reads from files, writes to files, returns structured dicts. |
| `workspace/` | Active paper review workspaces. Each paper gets `workspace/paper_<id>/` with subdirectories for manuscript, revision materials, metadata, analysis, generated code, and final report. |
| `sandbox/` | Free experimentation zone. No rules. Not tracked by review pipelines. |
| `reports/` | Aggregated review reports across multiple papers (e.g., batch summaries, statistics). |
| `cache/` | Processing cache for intermediate computation results. Can be cleared safely. |
| `logs/` | Runtime logs from tool execution and pipeline stages. |
| `tests/` | Project-level tests for tools integration and pipeline validation. |

---

## Journal Awareness

**How journal profiles are loaded and applied:**

1. **Read the paper's metadata** from `workspace/paper_<id>/metadata/metadata.md` — specifically the `Journal` field.
2. **Load the matching journal profile** from `knowledge/journals/`:
   - Map journal name to file: `Nature` → `knowledge/journals/nature.md`, `PRL` → `knowledge/journals/prl.md`, `PRB` → `knowledge/journals/prb.md`, etc.
   - If no exact match, use the closest profile or flag as "journal profile missing."
3. **Apply journal-specific thresholds** during Stage 13 (Risk Analysis):
   - Novelty threshold: Nature/Science require 5, PRL/PRX require 4, PRB/APL require 3.
   - Correctness threshold: All journals require minimum 3.
   - Recommendation scale: Use the journal's own rating scale (e.g., PRL's 1-5 scale, not a generic one).
4. **Apply journal-specific rejection triggers:**
   - Nature/Science: incremental work, narrow interest, insufficient advance.
   - PRL: marginal extension, repetition without new insight, not accessible to broad audience.
   - PRB: "mere correctness is not sufficient" — must significantly advance physics.
5. **Apply journal-specific format requirements** when generating the final review (word limits, required sections, justification statements).

**Journal profiles are loaded once per review and cached for the session.**

---

## Key Constraints

### Separation of Analysis and Output
- **Analysis and final Review MUST be completely separated.**
- All intermediate analysis products go in `analysis/` — they are internal working documents.
- The final review goes in `report/` — it is the polished, citation-ready output.
- Never write a review directly. Always complete all analysis stages first, then synthesize from analysis documents.
- The analysis documents contain raw findings, calculations, tool outputs, and evidence.
- The review report contains structured, polished comments with evidence chains.

### Data Persistence
- **All intermediate data must be saved in `analysis/`.**
- Every analysis stage produces its own Markdown file.
- Every tool produces structured output files.
- Generated verification code goes in `generated/`.
- Final reports go in `report/`.
- This ensures: reproducibility, audit trail, ability to resume interrupted reviews, ability to update reviews after revisions.

### Evidence Traceability
- **Every judgment must trace to:** specific paper location + analysis stage + evidence.
- Each critical/major comment in the final review must include:
  - Trace to specific paper location (page/paragraph/equation/figure number)
  - Trace to which analysis stage identified it (e.g., "Identified in Stage 4: Formula Verification")
  - Original evidence (quoted text, tool output, recalculation result)
- Without this traceability, a comment is not admissible in the final review.

### Source Primacy
- **All stages must use the original paper as primary source, not the summary.**
- `paper_summary.md` exists for navigation and quick reference only.
- Never quote or cite the summary as evidence — always go back to the original paper.
- When in doubt between the summary and the original, the original always wins.

### Language
- **English output for all reviews.**
- Analysis documents may contain mixed-language content (quoted original text, technical terms in any language).
- Final review reports must be entirely in English.
- Maintain professional, precise, constructive tone consistent with the reviewer profile.

### Modularity
- Each module (skill, tool, rubric, template) is self-contained.
- Module boundaries are respected: skills orchestrate, tools compute, rubrics score, templates format.
- Low coupling: changing a rubric should not require changing a skill.
- Easy to extend: new journal profiles, new tools, new review stages can be added without restructuring.

---

## Tool Usage Guidance

### When to Invoke Python Tools vs. LLM Reasoning

Use the Python tools in `tools/` for computational verification tasks. Use LLM reasoning for qualitative analysis tasks. The dividing line:

| Task Type | Use Python Tool | Use LLM Reasoning |
|-----------|----------------|-------------------|
| PDF to Markdown conversion | `tools/pdf_processor` (prefers MinerU, falls back to pymupdf) | — |
| Figure extraction from PDF | `tools/pdf_processor` | — |
| Literature search | Web search (arXiv, Google Scholar, publisher pages) | LLM (judgment on similarity level, contextual comparison) |
| LaTeX equation parsing | `tools/latex_parser` | — |
| Formula variable/dimension check | `tools/formula_verifier` | — |
| SymPy derivation reproduction | `tools/sympy_engine` | — |
| Numerical recalculation | `tools/numerical_validator` | — |
| Unit/dimensional consistency | `tools/unit_checker` | — |
| Figure quality analysis | `tools/figure_analyzer` | — |
| Code static analysis | `tools/code_reviewer` | — |
| Report formatting (MD to structured output) | `tools/report_generator` | — |
| Spelling/grammar checking | `tools/proofreader` | — |
| Logic gap detection | — | LLM (requires semantic understanding) |
| Alternative explanation construction | — | LLM (requires creativity + domain knowledge) |
| Physics interpretation analysis | — | LLM (requires deep domain reasoning) |
| Evidence quality assessment | — | LLM (requires holistic judgment) |
| Tone and style calibration | — | LLM (requires reviewer profile matching) |
| Claim classification | — | LLM (requires semantic categorization) |
| Severity classification | — | LLM (requires contextual weight assessment) |

**PDF conversion:** Use MinerU, pymupdf, or any PDF-to-Markdown converter for PDF→MD conversion. MinerU produces high-quality Markdown with LaTeX formulas and preserved tables. Pymupdf is a reliable fallback. The `tools/pdf_processor` auto mode handles this if available.

**Literature search:** For novelty assessment (Stage 9), use web search and literature databases (Web of Science, arXiv, etc.) to find similar papers. The reviewer then judges similarity level: highly similar → reject all journals; moderately similar → PRB/APL OK, PRL/Science/Nature not; distinct → genuine novelty. Check whether authors cited the similar papers found.

**Tool interface standard:** All tools follow the unified interface:
```
run(input_path: str, output_dir: str, config: dict | None = None, **kwargs) -> dict
```
Returns: `{"status": "success"|"error"|"skipped", "output_files": [...], "findings": [...], "errors": [...]}`

**When to use tools:**
- For any task that involves computation, parsing, extraction, or checking of structured data.
- For any task where reproducibility matters (re-running should give the same result).
- For any task where the LLM might hallucinate specific numbers or derivations.

**When to use LLM reasoning:**
- For tasks requiring semantic understanding of scientific arguments.
- For tasks requiring creative synthesis (alternative explanations, devil's questions).
- For tasks requiring judgment calibrated against domain knowledge.
- For tasks that cannot be reduced to a deterministic algorithm.

**When uncertain:** Prefer the Python tool for verification, then use LLM to interpret the tool's output.

---

## Workspace Convention

### Starting a New Review (Minimal User Input)

The user places the PDF and tells the Agent two things. The Agent handles everything else.

**What the user does:**
1. Copy template: `cp -r workspace/paper_template workspace/paper_<id>`
2. Place `paper.pdf` in `workspace/paper_<id>/manuscript/`
3. Tell the Agent: journal + round. Example: "PRB，一审"

**What the Agent does:**
1. Write `metadata/metadata.md` with user-provided journal and round
2. Convert PDF → Markdown (Stage 1 of first-review)
3. Read the paper and auto-extract: title, authors, field, keywords, methods
4. Update `metadata/metadata.md` with extracted information
5. Proceed with the full review pipeline

**Optional user-provided metadata (Agent asks if needed):**
- Deadline (if time-sensitive)
- arXiv ID (for literature comparison)
- Whether this is a revision (if so, where is the response letter)

### Workspace Subdirectory Responsibilities

| Subdirectory | Purpose | Populated By |
|-------------|---------|-------------|
| `manuscript/` | Original paper PDF, converted Markdown, figures, LaTeX source | User (PDF) + Stage 1 (MD) |
| `revision/` | Response letter, revised manuscript, diff files | User (for revision reviews) |
| `metadata/` | Paper metadata (journal, authors, domain, deadlines) | User |
| `analysis/` | All intermediate analysis documents from each pipeline stage | Review pipeline stages |
| `analysis/adversarial/` | Adversarial review analysis documents (A1-A7) | Adversarial review pipeline |
| `generated/` | Auto-generated verification code and scripts | Tools and pipeline stages |
| `report/` | Final review report (polished, structured, evidence-traced) | Stage 13 / R5 / adversarial report generator |

---

## Quick Reference: Review Command Sequence

### First Review
```
1. Verify paper is in workspace/paper_<id>/manuscript/paper.pdf
2. Verify metadata is filled in workspace/paper_<id>/metadata/metadata.md
3. Read metadata -> identify journal -> load knowledge/journals/<journal>.md
4. Load reviewer profile from reviewer_memory/
5. Execute First Review Pipeline (Stages 1-13)
6. Deliver report/review.md to user
```

### Revision Review
```
1. Verify original review exists at workspace/paper_<id>/report/review.md
2. Verify response letter + revised manuscript in workspace/paper_<id>/revision/
3. Execute Revision Review Pipeline (R0-R5)
4. Deliver report/revision_review.md to user
```

### Adversarial Review
```
1. Verify first review is complete (analysis/ and report/ populated)
2. Execute Adversarial Review Pipeline (A1-A7)
3. Deliver report/adversarial_review.md to user
```

---

## Self-Review Checklist (for the Agent)

Before delivering any review, verify:

1. **All stages completed?** No skipped stages. Every analysis document present in `analysis/`.
2. **Original paper used?** Every finding references the original paper, not the summary.
3. **Evidence present?** Every critical/major comment has traceable evidence.
4. **No forbidden phrases?** No "Novelty is limited" or similar vague statements.
5. **Analysis separated from output?** Analysis is in `analysis/`, review is in `report/`.
6. **Journal thresholds applied?** Scores checked against journal-specific thresholds.
7. **English output?** Final review is entirely in English.
8. **Reviewer profile matched?** Tone, structure, and emphasis consistent with reviewer profile.
9. **Traceability intact?** Every judgment can be traced: paper location -> analysis stage -> evidence.
