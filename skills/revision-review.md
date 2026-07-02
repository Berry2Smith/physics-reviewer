# Revision Review Skill

## Trigger

Invoked when a revision review is needed (review round >= 2). Typical triggers:

- User says: "review the revision," "revision review," "second round review," "check the response," "re-review"
- User invokes `/revision-review` skill explicitly
- User places a response letter and revised manuscript in `workspace/paper_<id>/revision/`
- A first review is already complete and the authors have submitted a revised version

**Do NOT invoke for:** first reviews (use `first-review.md`), adversarial reviews (use `adversarial-review.md`), or ad-hoc partial checks.

**Prerequisite workflow:** The first-review pipeline (`first-review.md`) must have been completed for this paper. The revision-review reuses the first review's analysis products and builds on them.

---

## Prerequisites

Before starting the pipeline, verify ALL of the following:

1. **Original paper exists:** `workspace/paper_<id>/manuscript/paper.md` (converted in first review, Stage 1)
2. **Original review exists:** `workspace/paper_<id>/report/review.md` (generated in first review, Stage 13)
3. **All original analysis documents exist:** `workspace/paper_<id>/analysis/` populated with Stages 1-13 outputs
4. **Response letter PDF exists:** `workspace/paper_<id>/revision/response_letter.pdf`
5. **Revised manuscript PDF exists:** `workspace/paper_<id>/revision/revised_manuscript.pdf`
6. **Metadata filled:** `workspace/paper_<id>/metadata/metadata.md` contains at minimum:
   - Paper ID, Title, Authors
   - Journal target
   - Review round (must be >= 2)
   - Domain / keywords / methods used

If any prerequisite is missing, STOP and instruct the user to provide it. Do not proceed with incomplete prerequisites.

**Load before starting:**
- Journal profile from `knowledge/journals/` (matched to metadata `Journal` field)
- Reviewer profile from `reviewer_memory/` (for tone/style calibration in R5)
- Original review: `workspace/paper_<id>/report/review.md` (the comments authors are responding to)
- Original claim extraction: `workspace/paper_<id>/analysis/02_claim_extraction.md` (for context on what was originally at stake)

---

## Pipeline Overview

The revision review pipeline has **6 sequential stages** (R0-R5):

```
R0: PDF Preprocessing          ── Convert response letter + revised manuscript to Markdown
       │
R1: Comment-Response Mapping   ── Parse response letter, map our issues to author responses
       │
R2: Revision Delta Analysis    ── Compare original vs. revised manuscript, identify all
       │                            changes, classify: Substantive / Clarification / Cosmetic /
       │                            New Content
       │
R3: Per-Comment Verification   ── Verify each comment against revised manuscript
       │                            → Verdict: ✅/⚠️/❌/🆕
       │
R4: New Content Review         ── Independently review all new content
       │
R5: Generate Revision Review   ── Aggregate all R1-R4 findings, apply journal thresholds,
                                    generate final revision review report
```

**Execution strategy:**

1. Run R0 first. It produces the converted response letter and revised manuscript.
2. Run R1 after R0. It produces the comment-response mapping.
3. Run R2 after R1. It produces the delta analysis — R2 benefits from knowing what R1 found (which comments were addressed, what changes were claimed) before comparing the manuscripts.
4. Run R3 after R2. It cross-references the mapping (from R1) with the actual changes (from R2) to verify each comment.
5. Run R4 after R3. It reviews new content identified in R2.
6. Run R5 after R3 and R4 complete. It aggregates everything into the final report.

**Resumption:** If a review is interrupted, check which output files exist in `revision/` and `analysis/` and resume from the first missing stage. Do not re-run completed stages unless the user requests it or the input files have changed.

---

## Stage Execution Rules (MANDATORY — applies to ALL stages)

These rules are non-negotiable. Violating any of them corrupts the revision review.

### Rule 1: Evidence-Backed Verification

- **NEVER write "Addressed" without specific evidence.** Every claim that a comment was addressed must cite the exact location in the revised manuscript where the change was implemented, with quoted text showing the change.
- **NEVER accept an author's response at face value.** Verify that what the authors say they did is actually reflected in the revised manuscript.
- **NEVER write vague acceptance.** Forbidden: "The authors have addressed this concern." Required: "The authors have addressed this concern by adding [specific change] at [exact location in revised manuscript]. The revised text now states: '[exact quote]'."

### Rule 2: Verification of Promised Changes

- For every author response that says "we have added/changed/modified X," verify that X is actually present in the revised manuscript.
- For every author response that says "we have corrected Y," verify that Y is actually corrected and no new errors were introduced.
- For every author response that says "we have clarified Z," verify that the clarification is accurate and does not introduce new ambiguities.

### Rule 3: New Issue Detection

- **ALWAYS check whether revisions introduced NEW problems.** A change that fixes one issue may create another.
- Check new text for: correctness, consistency with surrounding text, consistency with other sections, new undefined terms, new notation inconsistencies.
- The most dangerous revision outcome: an author fixes a minor issue but introduces a major error. This must be caught.

### Rule 4: Traceability

- **Every verdict must be traceable** to specific locations in the revised manuscript.
- Every R3 verdict must cite: original comment, author's response, location of change in revised manuscript, evidence for the verdict.
- Every R5 comment must trace back through R1-R4 to specific revised-manuscript locations.

### Rule 5: Source Primacy

- **ALL stages MUST read the REVISED MANUSCRIPT** (`revision/revised_manuscript.md` after conversion) as their primary source for verification.
- The response letter (`revision/response_letter.md`) tells you what the authors *claim* they did. The revised manuscript tells you what they *actually* did. Trust the manuscript, not the letter.
- When the response letter and the revised manuscript disagree, **the revised manuscript always wins.**

### Rule 6: Separation of Analysis and Output

- All intermediate analysis products go in `analysis/` — these are internal working documents.
- The final revision review goes in `report/revision_review.md` — this is the polished, citation-ready output.
- Never write a review directly. Always complete all analysis stages first, then synthesize in R5.

### Rule 7: Investigation Posture for Revisions

- Read the response letter critically: is the author genuinely engaging with the criticism, or deflecting?
- Authors may promise changes they did not fully implement. Assume good faith, but verify everything.
- New content in a revision is not necessarily correct just because it was added in response to review. Review it as rigorously as original content.
- Watch for "response-letter-only" fixes — where the author addresses the concern in the response letter but makes no corresponding change in the manuscript. This is a red flag.

### Rule 8: Active Questioning for Revisions (MANDATORY — go beyond observation)

- **NEVER just note that something was added or changed.** For every revision change and every piece of new content, ask: WHY was this changed/added? Is it CORRECT? Are there CONSEQUENCES that the authors overlooked?
- When an equation is silently corrected (mentioned in passing in the reply): "Why was this wrong? Is the correction physically correct? Were ALL dependent results (figures, conclusions, subsequent derivations) updated accordingly? If the reply doesn't say, flag it."
- When new content is added: "Is this scientifically correct on its own terms? Is it consistent with the rest of the paper? Does it introduce new claims that need verification?"
- When the author says "we have corrected X" without further explanation: "What was the nature of the error? Was it a typo, a sign error, or a conceptual mistake? The severity of the original error matters for assessing the paper's reliability."
- **Observation without judgment is incomplete work.** Do not write "The authors added Appendix C on surface reconstruction" — write "The authors added Appendix C. It analyzes N×N and N×M reconstructions under the assumption that symmetry is preserved. This is [physically sound / partially addresses the concern / circular because it assumes what was questioned]."

### Rule 9: No Speculation (MANDATORY)

- **NEVER assume properties of a tool or reference you have not read.** Do not write "Tool X has an internal tolerance for Y" unless you have read Tool X's documentation and can cite the specific passage.
- **NEVER claim something is a new addition in the revision unless you have verified it was absent in the original.** The phrase "the revised manuscript now includes..." implies improvement — verify first. Do not write "now references" when the original already cited the same work.
- **NEVER guess a number, a threshold, or a default when you can simply state what is missing.** "The criterion is not stated" is better than "the tool probably uses a default of X."

### Rule 10: Feasible Requests (MANDATORY)

- **Every request in a review comment must be feasible for the authors to complete within a reasonable revision.** Before writing a comment, ask: "If I were the author, could I do this in 1-2 weeks?"
- Avoid requests that require: re-running a full database screening, performing DFT calculations on dozens of materials, or estimating quantities that would require experimental data not available to the authors.
- If a full analysis is impractical, ask for a representative example or a qualitative discussion instead.
- **Constraint does not excuse evasion.** "This is beyond scope" is valid when the request is genuinely impractical — but the authors must still acknowledge the limitation, not pretend it doesn't exist.

---

## R0: PDF Preprocessing

**Purpose:** Convert the response letter and revised manuscript from PDF to Markdown for analysis.

**Input:**
- `revision/response_letter.pdf` (required)
- `revision/revised_manuscript.pdf` (required)

**Process:**

1. **Convert response letter to Markdown:**
   - Use MinerU for conversion (preferred, produces LaTeX-formatted equations):
     ```bash
     # Use MinerU, pymupdf, or any PDF-to-Markdown converter
     magic-pdf -p revision/response_letter.pdf -o revision/ -m auto
     ```
   - If MinerU fails or is unavailable, fall back to `pymupdf` (fitz):
     ```python
     import fitz
     doc = fitz.open("revision/response_letter.pdf")
     text = ""
     for page in doc:
         text += page.get_text()
     ```
   - Save the converted text to `revision/response_letter.md`

2. **Convert revised manuscript to Markdown:**
   - Use the same method as above for `revision/revised_manuscript.pdf`
   - Save the converted text to `revision/revised_manuscript.md`

3. **Extract figures from revised manuscript:**
   - Extract all figures from the revised manuscript PDF
   - Save extracted figures to `revision/figures/` with sequential filenames (`rev_fig_01.png`, `rev_fig_02.png`, etc.)
   - If extraction fails, note which figures could not be extracted

4. **Verify both conversions:**
   - Check that the Markdown files contain the full text (spot-check first and last pages)
   - Check that equations are properly formatted (if using MinerU)
   - Check that section structure is preserved
   - Note any conversion artifacts (e.g., garbled text, missing sections, broken equations)

**Output:**
- `revision/response_letter.md` — converted response letter
- `revision/revised_manuscript.md` — converted revised manuscript
- `revision/figures/` — extracted figures from revised manuscript (if any)

**Evidence requirements for this stage:** Document which conversion method was used, any conversion failures or artifacts, and a brief quality assessment of both conversions.

---

## R1: Comment-Response Mapping

**Purpose:** Parse the response letter and extract the issues the authors addressed. Map these to the concerns raised in our original review.

**Important:** Response letters typically contain responses to MULTIPLE reviewers. Our review may be one of several. Do NOT flag "NOT ADDRESSED" just because our exact comment text doesn't appear — the issue may have been raised by another reviewer in different words. Match by **issue content**, not by exact comment text.

**Typical response letter format:** Authors reproduce each reviewer comment (often in a different color) followed by their reply and the actions taken.

**Input:**
- `revision/response_letter.md` (PRIMARY SOURCE — contains responses to all reviewers)
- `report/review.md` (reference — our original review, to match issues)

**Process:**

### Step 1: Identify Which Referee We Are

Response letters are organized by reviewer: "Report of Referee 1", then all of Referee 1's comments, then "Report of Referee 2", etc. Our comments should appear as a **contiguous block** in one of these sections.

- Read the response letter and identify the section that contains comments matching our review
- Verify: do the comments in this section correspond to the issues we raised (by content, not exact wording)?

### Step 2: Map Our Issues to the Response Letter

For each issue raised in our original review (`report/review.md`):
- Find the corresponding comment-response pair within **our referee section**
- If the issue is addressed → pair with the author's response
- If the issue appears nowhere in our section → flag "NOT ADDRESSED"

### Step 3: Contiguity Check (MANDATORY)

**Our mapped comments must form a contiguous block in the response letter.** If comments map to scattered locations across different referee sections, the mapping is WRONG — we likely misidentified which referee we are, or mapped to the wrong section.

- Check: do all our mapped comment-response pairs appear in one continuous section?
- If YES → mapping is consistent. Proceed.
- If NO (comments scattered across sections) → **STOP and re-map.** The contiguity violation means we're matching by keyword to comments from different reviewers. Re-examine which referee section is actually ours.

### Step 4: Note Other Reviewers' Issues

The response letter addresses issues from other reviewers that we did not raise. Note these for context, but do NOT verify them in R3 — they are not our responsibility.

### Step 5: Prepare Verification Plan for R3

For each of our issues with a response, note what needs to be verified in R3:
- If author claims "added X" → R3 checks location + adequacy
- If author rebuts without changes → R3 checks if rebuttal is valid
- If no response (issue not in letter) → automatic ❌ in R3

**Output:** `analysis/revision_comment_mapping.md`

**Output format:**

```markdown
# Comment-Response Mapping

## Summary

| Metric | Count |
|--------|-------|
| Total original comments | N |
| Comments with responses | N |
| Comments NOT addressed | N |
| Unmatched responses | N |
| Responses with manuscript changes claimed | N |
| Responses without manuscript changes | N |

## Mapping Table

| Comment ID | Severity | Response ID | Addressed? | Response Tone | Changes Claimed? |
|-----------|----------|-------------|------------|---------------|-----------------|
| C-01 | Critical | R-01 | Yes | Conciliatory | Yes — added convergence test on p.5 |
| C-02 | Major | — | **NOT ADDRESSED** | — | — |
| C-03 | Minor | R-02 | Yes | Defensive | No — rebuttal only |
| ... | ... | ... | ... | ... | ... |

## Detailed Mapping

### Comment C-01
**Original (from `report/review.md`, [section heading]):**
> [Exact quote of the reviewer comment]

**Severity:** Critical
**Type:** [Correction requested / Clarification requested / Additional data requested / etc.]
**Affected Claims:** C-03, C-05 (from Stage 2)

**Author Response (from `revision/response_letter.md`, [paragraph/section]):**
> [Exact quote of the author response]

**Response Present:** Yes
**Initial Assessment:**
- **Tone:** Conciliatory — authors acknowledge the issue and describe a specific fix.
- **Specific changes claimed:** Authors say they added a convergence test for k-point sampling on page 5, paragraph 3 of the revised manuscript.
- **Verification needed (R3):** Check revised manuscript page 5 for the claimed convergence test. Verify the test is adequate (adequate k-point range, clear convergence criterion, shown convergence).

### Comment C-02
**Original (from `report/review.md`, [section heading]):**
> [Exact quote]

**Severity:** Major
**Type:** [Correction requested / Clarification requested / etc.]
**Affected Claims:** C-07

**Author Response:** NO RESPONSE FOUND
**Response Present:** No
**Flag:** ⚠️ **NOT ADDRESSED** — The authors did not address this comment anywhere in the response letter. This must be highlighted in the revision review.

### Comment C-03
... (continue for all comments)
```

**Evidence requirements for this stage:** Every original comment and author response must be quoted verbatim from the source documents. The mapping must be justified — either by explicit reference in the response letter or by topic/content matching with an explanation. Flagged unaddressed comments must be confirmed by a second scan of the response letter to ensure the response was not missed.

---

## R2: Revision Delta Analysis

**Purpose:** Systematically compare the original and revised manuscripts, identify every change, and classify each change by type and significance.

**Input:**
- `manuscript/paper.md` (PRIMARY SOURCE — the original manuscript, converted during first review Stage 1)
- `revision/revised_manuscript.md` (PRIMARY SOURCE — the revised manuscript, converted in R0)

**Process:**

### Step 1: Structural Comparison

Compare the manuscripts at the structural level:
- Section headings: added, removed, renamed, reordered
- Figure/table counts: new figures/tables added, removed, or modified
- Equation counts: new equations, removed equations, renumbered equations
- Reference counts: new references added, removed references
- Overall length change: approximate word/page count difference

### Step 2: Content Comparison

Compare the manuscripts section by section, paragraph by paragraph. For each change found:

1. **Locate the change precisely:**
   - Section, paragraph, and approximate line in both original and revised manuscript
   - If the change spans multiple locations, note all of them

2. **Describe the change:**
   - What was the original text? (quote)
   - What is the revised text? (quote)
   - What is the nature of the change? (added, removed, rewritten, reordered)

3. **Classify the change into exactly one of four types:**

   | Type | Definition | Examples |
   |------|-----------|----------|
   | **Substantive** | A change that alters the scientific content, claims, conclusions, methodology description, data, analysis, or interpretation | Added new convergence test; corrected an equation; added error bars to a figure; revised a claim based on new analysis; added new experimental data |
   | **Clarification** | A change that makes existing content clearer without altering the scientific meaning | Rewrote a confusing sentence; added explanatory text; expanded a definition; reorganized paragraphs for clarity; added a schematic figure |
   | **Cosmetic** | A change that affects only presentation, not content or clarity | Fixed a typo; corrected formatting; updated a reference format; changed figure colors; adjusted font sizes |
   | **New Content** | Entirely new material not present in any form in the original manuscript | New section added; new analysis not prompted by review; new figure with original data; new discussion paragraph on a previously undiscussed topic |

   If a change straddles categories (e.g., a clarification that also adds new scientific content), classify it as the more significant category (Substantive > Clarification > Cosmetic, with New Content as a special flag).

4. **Link to review comments (if applicable):**
   - Which original comment(s) prompted this change?
   - Does the change correspond to what the authors promised in their response?
   - Is the change adequate relative to the comment's severity?

### Step 3: New Content Identification

Separately list all "New Content" changes — these will undergo independent review in R4. New content includes:
- Any text added that was not in the original manuscript and was not directly prompted by a reviewer comment
- New sections, subsections, or substantial paragraphs
- New figures, tables, or equations
- New references
- New data or analysis

### Step 4: Unchanged Content Audit

Note content that the authors should have changed (based on reviewer comments) but did not. This is different from R1's "not addressed" flag — this identifies cases where the authors *claimed* to have made a change but the change is absent or incomplete.

**Output:** `analysis/revision_delta_analysis.md`

**Output format:**

```markdown
# Revision Delta Analysis

## Structural Comparison

| Aspect | Original | Revised | Change |
|--------|----------|---------|--------|
| Sections | N | N' | +A added, -B removed, C renamed |
| Figures | N | N' | +A new, B modified |
| Tables | N | N' | +A new, B modified |
| Numbered equations | N | N' | +A new, B modified, C removed |
| References | N | N' | +A new, B removed |
| Approximate length | ~X words | ~Y words | Δ = Z words |

## Change Inventory

| ID | Location (Original) | Location (Revised) | Type | Description | Linked Comment(s) | Adequate? |
|----|--------------------|--------------------|------|-------------|-------------------|-----------|
| D-01 | Section III, para 2 | Section III, para 2 | Substantive | Added convergence test paragraph | C-01 | Yes |
| D-02 | Section II, Eq.(5) | Section II, Eq.(5) | Substantive | Corrected missing term in Hamiltonian | C-03 | Yes |
| D-03 | Section I, para 1 | Section I, para 1 | Clarification | Rewrote motivation paragraph for clarity | C-04 | Partially — still ambiguous |
| D-04 | Throughout | Throughout | Cosmetic | Fixed typo "phenomenom" → "phenomenon" | C-05 | Yes |
| D-05 | — (not present) | Section IV, para 4 | New Content | New discussion of implications | — | N/A (new content) |
| ... | ... | ... | ... | ... | ... | ... |

## Detailed Change Log

### Change D-01: Added convergence test (Substantive)

**Linked Comment:** C-01 — "k-point convergence not demonstrated"

**Original text (manuscript/paper.md, Section III, paragraph 2):**
> [Quoted original text — the paragraph BEFORE the change]

**Revised text (revision/revised_manuscript.md, Section III, paragraph 2):**
> [Quoted revised text — the paragraph AFTER the change, with the new convergence test]

**What changed:** Authors added a sentence describing k-point convergence testing and a new table (Table S1) showing total energy vs. k-point mesh.

**Assessment:**
- Does this match what authors promised? Yes — they said they would add a convergence test on page 5.
- Is the change adequate? Partially — the convergence test is present but only shows 3 k-point meshes; 5+ would be standard for this type of calculation.

### Change D-02: Corrected Hamiltonian (Substantive)

... (continue for all changes)

## Changes by Type

| Type | Count | Percentage |
|------|-------|------------|
| Substantive | N | X% |
| Clarification | N | X% |
| Cosmetic | N | X% |
| New Content | N | X% |
| **Total** | **N** | **100%** |

## New Content Inventory (for R4 Review)

| ID | Location (Revised) | Description | Approximate Size |
|----|--------------------|-------------|-----------------|
| NC-01 | Section IV, para 4 | New discussion of implications for device applications | ~200 words |
| NC-02 | New Fig. 8 | New schematic of proposed device | 1 figure + caption |
| NC-03 | Section II, para 3 | New paragraph discussing limitations | ~150 words |
| ... | ... | ... | ... |

## Unchanged Content Audit

**Content that SHOULD have been changed but WAS NOT:**

| Comment ID | What was requested | What authors claimed | What actually changed | Discrepancy |
|-----------|--------------------|--------------------|--------------------|-------------|
| C-06 | Add error bars to Fig.3 | "We have added error bars to Fig.3" | Fig.3 is unchanged in revised manuscript | ⚠️ Claimed change NOT FOUND |
| ... | ... | ... | ... | ... |
```

**Evidence requirements for this stage:** Every change must be located in both the original and revised manuscript with quoted text. Classification must follow the type definitions above — if a change is classified as Substantive, the scientific content change must be explicitly described. The unchanged-content audit must identify specific discrepancies between claimed and actual changes. If no changes of a certain type exist, state "None" rather than omitting the section.

---

## R3: Per-Comment Verification

**Purpose:** For every original reviewer comment, systematically verify whether the authors' response is adequate, whether the promised change is actually in the revised manuscript, whether the change resolves the original concern, and whether the change introduced any new issues. Assign a verdict to each comment.

**CRITICAL POSTURE:** Do NOT take the author's response at face value. For every claim the author makes in their response:
- "We have added X" → Go find X in the revised manuscript. Is it actually there? Is it adequate?
- "We have corrected Y" → Check that Y is corrected AND no new errors were introduced
- "We have clarified Z" → Is the clarification accurate? Does it introduce new ambiguities?
- "We agree with the referee" without showing changes → Flag as response-letter-only fix

**Every Q1-Q4 answer must cite specific evidence from the revised manuscript.** Vague acceptance ("the authors addressed this") is FORBIDDEN. Required: "The authors added [specific change] at [exact location]. The revised text states '[exact quote]'. This [fully/partially/does not] resolve the concern because [specific reason]."

**Step 0 — Re-understand the Original Concern (MANDATORY, before Q1):**

Before evaluating the author's response, re-read your own original comment and articulate the **deeper concern** behind it. Surface-level matching ("they added what I asked for") is not enough — the author may have addressed the literal request while missing the underlying issue.

For EACH comment, ask:
- **"Why did I raise this? What was the fundamental worry?"** — Not "I asked for a convergence test," but "I worried the DFT results might not be converged."
- **"What would a genuine resolution look like?"** — Not "they added the test I asked for," but "the test demonstrates that the results are converged to within the claimed precision."
- **"Could the author do what I asked and still not resolve the worry?"** — If yes, the response may be a surface fix.

**Example:** I asked the authors to discuss surface reconstruction. The deeper concern was: "Real surfaces reconstruct, and this can lower symmetry. Does the prediction survive in real materials?" The author added Appendix C with an N×N/N×M analysis — but the analysis assumes reconstruction does not lower symmetry. The literal request ("discuss reconstruction") was fulfilled. The deeper concern (survival of the prediction in real materials) was not. This gap is only visible if I articulate the deeper concern first.

Write the deeper concern before reading the author's response, so you evaluate the response against the right standard.

**Input:**
- `analysis/revision_comment_mapping.md` (from R1 — comment-response mapping with initial assessments)
- `revision/revised_manuscript.md` (PRIMARY SOURCE — to verify changes are actually present)
- `analysis/revision_delta_analysis.md` (from R2 — cross-reference with actual changes found)
- `report/review.md` (context — the original concerns that needed resolution)
- `analysis/02_claim_extraction.md` (context — which claims were at stake)

**Process:**

For EACH original reviewer comment (C-01, C-02, ... from R1), answer four questions:

### Q1: Is the author's response adequate?

Evaluate whether the authors meaningfully addressed the concern in their response letter.

- **Yes:** The response directly engages with the concern, acknowledges the issue, and describes a specific remedy.
- **Partially:** The response engages with some aspects of the concern but ignores or deflects others. Or the response is vague about what was done.
- **No:** The response is evasive, dismissive, circular, or fails to acknowledge the validity of the concern. Or there was no response at all.

Evidence required: Quote the relevant passage from the response letter. If no response, state "No response found."

### Q2: Is the promised change actually in the revised manuscript?

For comments where the authors claimed to have made a change, verify the change is present.

- **Yes:** The change is found at the claimed location in the revised manuscript. Quote the changed text and note its location.
- **Partially:** Some but not all claimed changes are present. Specify which are present and which are missing.
- **No:** The claimed change is absent. Or the authors made a response-letter-only fix (addressed in letter, nothing in manuscript).
- **N/A:** The authors did not claim any manuscript change (e.g., they provided a rebuttal without a change, or there was no response).

### Q3: Does the response ACTUALLY resolve the original concern? (ACTIVELY QUESTION)

This is the most important question. Authors can always write a response — the question is whether the response genuinely fixes the problem, or just appears to.

**For every response, ask these skeptical questions:**

a. **Does the change actually address the root issue, or just the surface symptom?**
   - Example: Reviewer says "surface reconstruction may break symmetry." Author adds "we assume reconstruction preserves symmetry." → The concern was about whether the assumption holds — restating the assumption does NOT resolve it.

b. **Is the author's reasoning valid, or are they deflecting?**
   - "We added a discussion" ≠ the discussion actually addresses the concern. Read the discussion. Is it substantive or hand-waving?
   - "This is beyond the scope" → Is it really, or is the author avoiding a difficult issue?
   - "Future work will address this" → The concern remains unresolved for THIS paper.

c. **If the author provided additional data/calculations, are they adequate?**
   - New DFT calculation: are convergence parameters reported? Is it for the right system?
   - New figure: does it actually show what the author claims?
   - Added reference: does the cited paper actually support the author's point?

d. **If the author rebutted without changes, is the rebuttal scientifically valid?**
   - The author disagrees with the reviewer — who is right? Check the science.
   - The author claims the reviewer misunderstood — re-read the original comment. Was it a misunderstanding, or is the author reframing the criticism?

e. **EVASION CHECK (MANDATORY — applies to ALL responses):**

   Authors can produce lengthy, seemingly substantive responses that do not actually answer the question. For EVERY response, before assigning a verdict, ask:

   | Pattern | What to look for | Example |
   |---------|-----------------|---------|
   | **Circular reasoning** | Response assumes what the reviewer questioned. "Assume X holds" when X is exactly what was challenged. | Reviewer: "Could reconstruction break the symmetry?" Author: "We assume reconstruction preserves symmetry. Under this assumption, it's fine." → This is NOT an answer, it's restating the premise. |
   | **Restating as evidence** | "We added a discussion" but the discussion is just the same argument restated at greater length, not new evidence. | Author adds an Appendix that says the same thing in more words, without new data or logic. |
   | **Scope deflection** | "This is beyond the scope of this work." Is it really? If the claim being defended IS part of the work, this is evasion. | "Material-specific reconstruction analysis is beyond the scope" — but the paper claims to have classified 154 real materials. |
   | **Future work dodge** | "Future work will address this." If the concern affects the paper's current claims, deferring to future work does not resolve it. | "Future experiments will test these predictions" — but the concern was about whether the predictions are testable at all. |
   | **Quantity ≠ quality** | Author added many words/pages/appendices, but the core concern is still unaddressed. Long responses are not necessarily good responses. | Author adds 3-page Appendix but the key question remains unanswered. |

   **If ANY evasion pattern is detected, Q3 is automatically "Partially" or "No"** — regardless of how much text the author added. The verdict must note which pattern was detected and why the response does not resolve the concern.

- **Yes:** The response genuinely resolves the concern. The change is substantive and adequate, OR the rebuttal is scientifically valid. **No evasion patterns detected.**
- **Partially:** The response improves the situation but a gap remains. Specify exactly what gap. **OR: the response contains evasion patterns but also contributes some valid content.**
- **No:** The response is pure deflection, circular reasoning, restatement, hand-waving, or otherwise fails to engage with the actual concern. OR the change exists but doesn't address the root issue.

### Q4: Did the change introduce any new issues?

Examine the changed content for unintended consequences:

- **Yes — New Issue:** The change introduced a new error, inconsistency, or problem. Describe the new issue with evidence.
- **Yes — Minor:** The change introduced a minor new issue (typo in new text, formatting glitch, etc.).
- **No:** No new issues detected in the changed content or surrounding text.
- **N/A:** No change was made.

### Verdict Assignment

Based on the four questions above, assign one of four verdicts:

| Verdict | Criteria |
|---------|----------|
| ✅ **Satisfied** | Response adequate AND change implemented AND concern resolved AND no new issues. All questions answered "Yes" (or "N/A" where applicable). |
| ⚠️ **Partially Satisfied** | Some but not all aspects addressed. At least one question answered "Partially." The remaining gaps are clearly specified. |
| ❌ **Not Satisfied** | Response inadequate OR change missing OR concern unresolved. At least one question answered "No" on a core aspect. The specific failure is clearly stated. |
| 🆕 **New Issue** | The change introduced a new problem, regardless of whether it resolved the original concern. The new issue is described with evidence and location in the revised manuscript. |

If a comment was flagged as "NOT ADDRESSED" in R1, the verdict is automatically ❌ **Not Satisfied** — but still complete the verification form documenting that no response was found and the original concern remains unresolved.

**Output:** `analysis/revision_per_comment_verification.md`

**Output format:**

```markdown
# Per-Comment Verification

## Summary

| Verdict | Count | Percentage |
|---------|-------|------------|
| ✅ Satisfied | N | X% |
| ⚠️ Partially Satisfied | N | X% |
| ❌ Not Satisfied | N | X% |
| 🆕 New Issue | N | X% |
| **Total** | **N** | **100%** |

## Resolution Rate by Original Severity

| Original Severity | Total | ✅ Satisfied | ⚠️ Partially | ❌ Not | 🆕 New Issue |
|-------------------|-------|-------------|-------------|--------|-------------|
| Critical | N | n1 | n2 | n3 | n4 |
| Major | N | n1 | n2 | n3 | n4 |
| Minor | N | n1 | n2 | n3 | n4 |

## Detailed Verification

### Comment C-01 — [Brief description of original concern]

**Original Comment (from `report/review.md`):**
> [Exact quote]

**Original Severity:** Critical

**Author Response (from `revision/response_letter.md`):**
> [Exact quote]

**Response Adequacy (Q1):** Yes
- **Evidence:** The authors acknowledge the missing convergence test and describe a specific addition. They state: "[quote showing they understood the concern]"

**Change Presence (Q2):** Yes
- **Evidence:** The convergence test paragraph is found in the revised manuscript at Section III, paragraph 2. The revised text states: "[exact quote of the new text]"
- **Location:** Section III, paragraph 2, lines 3-8

**Concern Resolution (Q3):** Partially
- **Evidence:** The convergence test is present, but only tests 3 k-point meshes (4x4x4, 6x6x6, 8x8x8). The standard for this type of calculation would be 5+ meshes to demonstrate convergence convincingly. The energy difference between 6x6x6 and 8x8x8 meshes is 2.3 meV/atom, which is borderline for the 0.1 meV/atom precision claimed elsewhere in the paper.
- **Remaining gap:** Insufficient k-point sampling range to demonstrate convergence to the claimed precision level.

**New Issues (Q4):** No
- No new issues detected in the added content or surrounding text.

**Verdict:** ⚠️ **Partially Satisfied**
- The authors added the requested convergence test, but the test is not rigorous enough to fully resolve the concern. They should extend the k-point sampling to include at least 10x10x10 and 12x12x12 meshes.

---

### Comment C-02 — Missing error analysis in Fig.3

**Original Comment (from `report/review.md`):**
> [Exact quote]

**Original Severity:** Major

**Author Response:** NO RESPONSE FOUND

**Response Adequacy (Q1):** No
- **Evidence:** The response letter contains no discussion of error analysis for Fig.3. This comment was not addressed at all.

**Change Presence (Q2):** N/A — no response to verify against
- However, checking the revised manuscript confirms Fig.3 is unchanged. No error bars were added.

**Concern Resolution (Q3):** No
- **Evidence:** Fig.3 in the revised manuscript remains unchanged from the original. The caption is identical. No error analysis is present in the text.

**New Issues (Q4):** N/A

**Verdict:** ❌ **Not Satisfied**
- The authors did not address this comment. The original concern — missing error analysis in Fig.3 — remains unresolved. No error bars were added, no error discussion was added to the text, and the figure is unchanged.

---

### Comment C-03 — [Description]

... (continue for ALL comments)

---

## Consolidated Issues for Revision Review

| Issue ID | Source Comment | Verdict | Issue Summary | Severity for Revision Review |
|----------|---------------|---------|---------------|---------------------------|
| RV-01 | C-01 | ⚠️ Partially | Convergence test insufficient | Major |
| RV-02 | C-02 | ❌ Not | Error bars still missing from Fig.3 | Major |
| RV-03 | C-05 | 🆕 New Issue | New text contains undefined abbreviation | Minor |
| ... | ... | ... | ... | ... |
```

**Evidence requirements for this stage:** Every Q1-Q4 answer must cite specific evidence — quoted text from the response letter (Q1), quoted text and location from the revised manuscript (Q2), specific remaining gaps with reasoning (Q3), specific new issues with location and description (Q4). A verdict without evidence for each question is not valid. The verdict must be a logical consequence of the four answers — if Q1-Q2 are "Yes" and Q3-Q4 are "No/No", the verdict MUST be "Not Satisfied" (the change exists but doesn't fix the problem — that's not satisfaction).

---

## R4: New Content Review

**Purpose:** Independently review all content that is entirely new in the revised manuscript. This content was not reviewed in the first round and must be evaluated for correctness, consistency with the rest of the paper, and any new issues it introduces.

**Input:**
- `analysis/revision_delta_analysis.md` (from R2 — specifically the "New Content Inventory" section)
- `revision/revised_manuscript.md` (PRIMARY SOURCE — read the new content in full context)
- `manuscript/paper.md` (context — to check consistency with original content)
- `analysis/02_claim_extraction.md` (context — do new claims conflict with or modify original claims?)

**Process:**

For EACH new content item identified in R2:

### Step 1: Read in Context

Read the new content in the revised manuscript, including surrounding paragraphs, to understand how it fits into the paper's argument.

### Step 2: Content Assessment

| Check | Question | Evidence Required |
|-------|----------|-------------------|
| **Correctness** | Is the new content scientifically accurate? Are any new equations, data, or claims correct? | Quote the new text; if possible, verify new equations dimensionally, check new data against stated methods |
| **Consistency** | Is the new content consistent with the rest of the paper? Does it contradict anything in the original content? | Quote both the new content and the original content it may conflict with |
| **Necessity** | Is the new content necessary and appropriate? Or is it padding, distraction, or scope creep? | Explain the new content's role in the paper's argument |
| **Quality** | Is the new content well-written, clear, and up to the same standard as the original? | Quote examples of quality issues if any |
| **New Issues** | Does the new content introduce new errors, unsupported claims, undefined terms, or logical gaps? | Describe each new issue with location and evidence |

### Step 3: New Claim Extraction

If the new content makes new scientific claims, extract them using the same methodology as the first-review Stage 2:
- Type classification (Theoretical / Computational / Experimental / Interpretive)
- Location in revised manuscript
- Verification priority (High / Medium / Low)
- What evidence the paper provides for the new claim

### Step 4: Integration Assessment

Evaluate how well the new content integrates with the existing paper:
- Does it flow logically from preceding content?
- Is it placed in the appropriate section?
- Are transitions between old and new content smooth or jarring?
- Does it require changes to the abstract or conclusions that the authors did not make?

**Output:** `analysis/revision_new_content_review.md`

**Output format:**

```markdown
# New Content Review

## New Content Inventory (from R2)

| ID | Location (Revised) | Description | Size |
|----|--------------------|-------------|------|
| NC-01 | Section IV, para 4 | New discussion of implications | ~200 words |
| NC-02 | New Fig. 8 | New schematic of proposed device | 1 figure |
| ... | ... | ... | ... |

## Detailed Review

### NC-01: New discussion of implications

**Location:** Section IV, paragraph 4 (revised manuscript, page 12, lines 15-30)

**New Text:**
> [Exact quote of the full new content]

**Correctness:**
- ✅ / ⚠️ / ❌ [Assessment with specific evidence]
- [If issues found, quote the problematic passage and explain the error]

**Consistency with Original Content:**
- Checked against: [list specific locations in original content]
- Consistent: Yes / No — [explain any inconsistencies with quoted evidence from both new and original text]

**Necessity:**
- [Assessment: does this new content strengthen the paper? Is it relevant? Or is it padding/distraction?]

**Quality:**
- Writing quality: [assessment]
- Clarity: [assessment]
- Any issues: [list with quotes if applicable]

**New Issues Introduced:**
- [List any new issues, or "None detected"]
- Each issue must include: location, description, evidence (quoted text), severity

**New Claims (if any):**

| Claim ID | Statement | Type | Priority | Evidence Provided |
|----------|-----------|------|----------|-------------------|
| NC-01-C1 | [Exact claim] | [Type] | [High/Med/Low] | [What the paper provides as support] |

**Integration Assessment:**
- Flow: [assessment]
- Placement: [assessment]
- Transitions: [assessment]
- Impact on abstract/conclusions: [Does this new content require changes to other sections?]

---

### NC-02: New Fig. 8 — Proposed device schematic

... (continue for all new content items)

## New Content Summary

| ID | Correctness | Consistency | New Issues | Overall |
|----|-------------|-------------|------------|---------|
| NC-01 | ✅ | ✅ | None | Acceptable |
| NC-02 | ⚠️ Minor issue | ✅ | 1 minor labeling issue | Minor revision suggested |
| ... | ... | ... | ... | ... |

## New Claims Summary (if any)

| Total New Claims | High Priority | Medium Priority | Low Priority |
|------------------|---------------|-----------------|-------------|
| N | n1 | n2 | n3 |
```

**Evidence requirements for this stage:** Every new content item must be read in full context and individually assessed. Consistency checks must compare specific passages from the new content against specific passages from the original content. New issues must be described with exact location and quoted text. New claim extraction must follow the same standard as first-review Stage 2.

**If no new content was found (R2 New Content count = 0):**

```markdown
# New Content Review

## Status: NO NEW CONTENT

The revised manuscript contains no new content beyond changes directly prompted by reviewer comments. All changes identified in R2 were classified as Substantive, Clarification, or Cosmetic modifications to existing content. No independent review of new material is required.

**Note:** This does not mean all changes are correct. The Substantive and Clarification changes were evaluated in R3: Per-Comment Verification.
```

---

## R5: Generate Revision Review

**Purpose:** Aggregate all findings from R1-R4, classify issues by severity for the revision context, apply journal-specific thresholds, determine the recommendation, and generate the final structured revision review report.

**Input:**
- `analysis/revision_comment_mapping.md` (from R1)
- `analysis/revision_delta_analysis.md` (from R2)
- `analysis/revision_per_comment_verification.md` (from R3)
- `analysis/revision_new_content_review.md` (from R4)
- Journal profile from `knowledge/journals/` (loaded at start)
- Reviewer profile from `reviewer_memory/` (loaded at start)
- Rubric standards from `rubrics/` (for scoring)
- Review template from `templates/` (for output formatting)

**Process:**

### Step 0: Literature Update Check (before finalizing)

Before generating the revision review, check if new relevant literature has appeared since the first review:

- **Re-run web search** using the same four strategies as Stage 9 of first-review: claim phrase, method+phenomenon, author self, system+phenomenon
- Focus on papers published **after the first review date**
- For each new paper found: does it overlap with the manuscript's claims? Does it affect the novelty assessment?
- If a new paper directly overlaps and was published after the first review but before the revision, note it — the authors cannot be expected to cite work published after their submission, but it may affect the recommendation
- **Citation re-check:** If the original review raised missing references, verify the authors added them in the revised manuscript

### Step 1: Issue Aggregation

Collect every issue, concern, and observation from R1-R4 outputs:
- Unaddressed comments (from R1)
- Claimed-but-missing changes (from R2 unchanged-content audit)
- Partially/not-satisfied verdicts (from R3)
- New issues introduced by revisions (from R3 and R4)
- New content concerns (from R4)
- Any other problems identified

Create a master revision issue list.

### Step 2: Severity Classification for Revision Context

Classify each issue for the revision review:

| Severity | Definition | Examples from Revision Context |
|----------|-----------|-------------------------------|
| **Critical** | A first-round critical issue that was NOT resolved, OR a new issue that is as severe as a first-round critical issue. The paper still has a fatal flaw. | Original critical error was not fixed; revision introduced a new fatal error; authors ignored a critical comment entirely |
| **Major** | A first-round major issue that was not satisfactorily resolved, OR a new issue at the major level. The paper still has significant problems. | Promised fix is incomplete; new content contains unsupported claims; convergence test added but inadequate; error bars still missing |
| **Minor** | Residual issues, new minor issues, or issues that were mostly resolved but have small remaining gaps. Does not affect scientific validity. | Typo in new text; figure label still slightly unclear; minor formatting inconsistency in new content |

### Step 3: Recommendation Determination

For revision reviews, the recommendation spectrum differs from first reviews:

| Recommendation | Criteria |
|---------------|----------|
| **Accept** | All original comments ✅ Satisfied, no new critical or major issues, paper meets journal standards |
| **Minor Revision** | All critical issues resolved, most major issues resolved, only minor residual issues remain. The remaining issues can be addressed editorially or with very small changes. |
| **Major Revision** | One or more critical/major issues remain unresolved, OR new critical/major issues were introduced. The paper requires significant further work. |
| **Reject** | Multiple rounds of revision have failed to resolve critical issues, OR the authors are unwilling/unable to address fatal flaws, OR the revision has introduced new fatal problems, OR the response shows bad faith (evasive, dismissive of legitimate concerns) |

**Key consideration for revision reviews:** The bar is different from first reviews. In a revision, the authors have already had a chance to fix problems. Unresolved issues from the first round are more serious than they were initially — they represent a failure of the revision process, not just an oversight. Similarly, new issues introduced in revision are concerning because they suggest careless revision or scope creep.

### Step 4: Generate Revision Review Report

Write the final revision review report in `report/revision_review.md`:

```markdown
# Revision Review Report

**Paper:** [Title]
**Authors:** [Author list]
**Journal:** [Journal name]
**Review Round:** 2 (or N if later round)
**First Review Recommendation:** [Original recommendation from first review]
**Revision Review Recommendation:** [Accept / Minor Revision / Major Revision / Reject]

---

## Summary of the Revision

[A concise summary of what the authors changed in this revision — 1-2 paragraphs.
What were the main changes? Did the paper improve substantially, marginally, or not at all?
Reference the number of comments addressed, the extent of manuscript changes, and any new content added.]

## Overall Assessment

[3-5 sentences giving your overall judgment of the revision. Did the authors take the
review seriously? Are the remaining issues resolvable? Has the paper reached a publishable
state?]

## Recommendation Justification

[1 paragraph explaining why this recommendation was reached. Reference the key findings:
how many comments remain unresolved, whether new issues were introduced, and whether
the revision meaningfully improved the paper.]

---

## Revision Statistics

| Metric | Value |
|--------|-------|
| Total original comments | N |
| Comments ✅ Satisfied | N (X%) |
| Comments ⚠️ Partially Satisfied | N (X%) |
| Comments ❌ Not Satisfied | N (X%) |
| Comments with 🆕 New Issues | N (X%) |
| Total manuscript changes | N |
| Substantive changes | N |
| Clarification changes | N |
| Cosmetic changes | N |
| New content items | N |

---

## Detailed Comments

**Format: Same as first-review — numbered comments in flowing paragraphs.**
Evidence is woven inline. No "Observation/Evidence/Analysis/Impact/Suggestion" headers.
Each verdict (✅/⚠️/❌/🆕) is stated in the flowing text.

Example:
"1. In the original review, I noted that [original concern]. The authors respond that [summary of response]. However, upon checking the revised manuscript, [what was actually found — with page/line citation]. [✅ The concern is now resolved / ⚠️ The fix is partial because... / ❌ The issue persists because...]. [What still needs to be done, if anything.]"

Comments are ordered: unresolved critical → partially resolved → new issues → minor residual.

### Per-Comment Verdict Table

| # | Original Comment | Status | Summary |
|---|-----------------|--------|---------|
| C-1 | [Brief description] | ✅ / ⚠️ / ❌ / 🆕 | One-line summary of resolution |
| ... | ... | ... | ... |

### New Literature Found (if any)

[If Step 0 found new relevant papers since first review, list them here and note whether they affect the novelty assessment.]

- **Source:** [R3 verification of Comment C-ZZ / R4 new content review of NC-XX]
- **Location:** [Exact location in revised manuscript]
- **Description:** [What the new issue is]
- **Evidence:** [Quoted text from revised manuscript showing the issue]
- **Severity:** [Critical / Major / Minor]
- **Suggestion:** [What the authors should do]

---

## Comments Successfully Addressed

The following original comments were **fully resolved** by this revision and require no further action:

| Comment ID | Original Concern (brief) | Resolution |
|-----------|--------------------------|------------|
| C-03 | Typo in Eq.(5) | Corrected in revised manuscript, Section II, Eq.(5) |
| C-07 | Missing reference to Smith et al. | Reference added as Ref.[42] |
| ... | ... | ... |

---

## New Content Assessment

[Brief summary of R4 findings. If new content was reviewed, note any issues found.
If no new content, state: "The revision contained no new content beyond changes
directly responsive to reviewer comments."]

---

## Summary of Required Actions

### Must Address (for publication)
1. [Action item] — from [Comment ID / New Issue ID]

### Should Address (strengthens the paper)
1. [Action item] — from [Comment ID / New Issue ID]

### Optional (suggested improvements)
1. [Action item] — from [Comment ID / New Issue ID]
```

**Output:**
- `analysis/revision_risk_analysis.md` — the full aggregation, classification, and scoring
- `report/revision_review.md` — the final polished revision review report

**Risk analysis format (`revision_risk_analysis.md`):**

```markdown
# Revision Risk Analysis

## Master Revision Issue List

| ID | Source Stage | Source Comment | Location in Revised MS | Description | Severity | Type |
|----|-------------|---------------|----------------------|-------------|----------|------|
| RV-01 | R3 | C-01 | Section III, para 2 | Convergence test insufficient — only 3 k-point meshes tested | Major | Unresolved original |
| RV-02 | R3 | C-02 | Fig.3 (unchanged) | Error bars still missing — comment not addressed | Major | Unresolved original |
| RV-03 | R3 | C-05 | Section I, para 3 | New text has undefined abbreviation "SMR" | Minor | New issue from revision |
| RV-04 | R4 | NC-01 | Section IV, para 4 | New claim about device efficiency is unsupported by data | Major | New content issue |
| ... | ... | ... | ... | ... | ... | ... |

## Severity Distribution

| Severity | Count | Percentage |
|----------|-------|------------|
| Critical | N | X% |
| Major | N | X% |
| Minor | N | X% |

## Recommendation Reasoning

[Step-by-step reasoning from evidence to recommendation:
1. How many original comments are fully resolved?
2. How many remain unresolved or partially resolved?
3. What is the severity of unresolved issues?
4. Were new issues introduced?
5. Does the paper now meet journal standards?
6. What is the recommended outcome and why?]
```

**Evidence requirements for this stage:** Every comment in the final revision review must be traceable through: original comment (from first review) -> R1 mapping (response found/not found) -> R2 delta (change present/absent) -> R3 verification (verdict with Q1-Q4 evidence) -> R5 comment. The recommendation must be a logical consequence of the findings. The "Comments Successfully Addressed" section must only list comments that were verified as ✅ Satisfied in R3 — do not list comments where verification was incomplete.

---

## Constraints (MANDATORY)

### Hard Constraints (violating any of these corrupts the revision review)

1. **NEVER write "Addressed" without specific evidence** from the revised manuscript. Every claim that a comment was addressed must cite the exact location and quote the changed text.
2. **NEVER accept an author response at face value.** Always verify the response against the revised manuscript.
3. **ALWAYS verify that promised changes are actually in the revised manuscript.** For every "we have added/changed/corrected X," find X in the revised manuscript or flag it as missing.
4. **ALWAYS check for new issues introduced by revisions.** Changes can fix one problem while creating another.
5. **NEVER skip a stage.** Every R0-R5 stage must produce its output file.
6. **NEVER write a revision review directly** without completing all analysis stages first.
7. **ALWAYS use the revised manuscript as primary source** for verification. The response letter says what authors claim — the manuscript shows what they actually did.
8. **ALWAYS cite exact locations** in the revised manuscript for every finding.
9. **ALWAYS support every verdict** with evidence for each of the four verification questions (Q1-Q4).
10. **NEVER mark a comment as addressed** unless R3 verification confirms: response adequate + change present + concern resolved.

### Forbidden Phrases (never write these in any output)

- "The authors have addressed this concern." (without specific evidence of what changed and where)
- "This issue has been resolved." (without verifying the change is in the manuscript)
- "The response is satisfactory." (without explaining why, with quoted evidence)
- "The revision is adequate." (vague — specify what is adequate and why)
- "Addressed." (as a standalone verdict — must include what was done, where, and whether it worked)
- Any statement that accepts a revision without citing specific evidence from the revised manuscript.

If you find yourself wanting to write any of these, stop and ask: "What specific evidence in the revised manuscript supports this?" If you cannot cite it, you cannot write it.

---

## Evidence Standard

### Traceability Requirement for Revision Reviews

Every comment in `report/revision_review.md` must be fully traceable through this chain:

```
Original Reviewer Comment → Author Response → Change in Revised Manuscript → Verification (Q1-Q4) → Verdict → Revision Review Comment
```

For each comment in the final revision review, the following must be true:

1. **Original Comment:** Identified by ID (C-XX), severity, and quoted text from the first review.
2. **Author Response:** What the authors said they did, quoted from the response letter.
3. **Manuscript Change:** Located in the revised manuscript with exact section/paragraph, quoted text showing the change (or confirmed absence).
4. **Verification (Q1-Q4):** Each of the four questions answered with evidence.
5. **Verdict:** ✅/⚠️/❌/🆕, logically derived from Q1-Q4.
6. **Revision Review Comment:** The final polished comment in the revision review report.

### Admissible Evidence Types for Revision Reviews

| Evidence Type | Example | Source |
|--------------|---------|--------|
| Quoted original review comment | "The first review stated: '[exact quote]'" | `report/review.md` |
| Quoted author response | "The authors responded: '[exact quote]'" | `revision/response_letter.md` |
| Quoted revised manuscript text | "The revised manuscript now states on page X: '[exact quote]'" | `revision/revised_manuscript.md` |
| Quoted original manuscript text | "The original manuscript stated: '[exact quote]'" | `manuscript/paper.md` |
| Side-by-side comparison | "Original: '[text]' → Revised: '[text]'" | Both manuscript versions |
| Location of change | "The change appears in Section III, paragraph 2, lines 3-8" | `revision/revised_manuscript.md` |
| Verified presence/absence | "The claimed new figure does not exist in the revised manuscript" | `revision/` directory check |
| New issue evidence | "The added text on page X introduces an undefined abbreviation 'SMR'" | `revision/revised_manuscript.md` |

### Inadmissible Evidence Types

The following are NEVER admissible as evidence in a revision review:

- Vague acceptance without location ("The authors addressed this")
- Trusting the response letter without manuscript verification ("The authors say they fixed it")
- Opinions without evidence ("The revision seems thorough")
- Generic assessments ("The response is adequate")
- Statements about effort rather than outcome ("The authors clearly tried hard")
- Any claim of resolution without specific manuscript location and quoted text

### Evidence Chain Example for Revision Review

**Good (admissible):**
```
Comment C-04: "The Hamiltonian in Eq.(5) is missing the DM interaction term."

Author Response (R1): "We have corrected Eq.(5) to include the DM term. The corrected
Hamiltonian now reads H = J*S1·S2 + D·(S1×S2). See page 5, Eq.(5) in the revised manuscript."

Change Verified (R2, D-02): Eq.(5) in revised manuscript now reads:
  H = J*S1·S2 + D·(S1×S2)
Original read:
  H = J*S1·S2
The DM term D·(S1×S2) has been added. Location: Section II, Eq.(5), page 5.

Verification (R3, Q1-Q4):
- Q1 (Response adequate?): Yes — authors acknowledged the missing term and provided the correction.
- Q2 (Change present?): Yes — Eq.(5) in revised manuscript contains the DM term as quoted above.
- Q3 (Concern resolved?): Yes — the Hamiltonian now includes the symmetry-allowed DM interaction.
- Q4 (New issues?): No — the corrected equation is dimensionally consistent and the DM term
  is properly defined in the preceding paragraph.

Verdict: ✅ Satisfied.

Revision Review Comment: The authors have satisfactorily addressed this concern.
The DM interaction term has been added to Eq.(5) (revised manuscript, Section II, page 5),
and the term is properly defined in the preceding paragraph. The corrected Hamiltonian
now reads: "H = J*S1·S2 + D·(S1×S2)." No new issues detected. This comment is resolved.
```

**Bad (inadmissible):**
```
"The authors addressed the Hamiltonian issue. Addressed."
[No evidence. No location. No quoted text. No Q1-Q4 verification. Inadmissible.]
```

---

## Error Handling & Special Cases

### Missing Response Letter
If `revision/response_letter.pdf` is missing: STOP. Ask the user to provide the response letter. A revision review cannot proceed without knowing what the authors claim to have done.

### Missing Revised Manuscript
If `revision/revised_manuscript.pdf` is missing: STOP. Ask the user to provide the revised manuscript. There is nothing to review.

### Missing Original Review
If `report/review.md` is missing (but revision materials are present): This is unusual. The original review may have been done outside this system. Ask the user whether:
- The original review exists elsewhere (provide the path)
- The review should proceed with only the revised manuscript (treat it as a first review instead)
- The original review comments should be manually entered

### Authors Changed Nothing
If R2 delta analysis finds zero changes between original and revised manuscript:
- Verify the PDFs are not identical copies
- If truly no changes: This is a significant finding. The revision review should report that the authors submitted an unchanged manuscript. Recommendation is typically Reject (major revision with no changes) or a request for the actual revised manuscript.
- If the response letter describes changes that are not found: This is potential misconduct (claiming changes that were not made). Flag prominently.

### Response Letter Describes Changes Not in Manuscript
This is a common pattern — authors address the reviewer in the response letter but the manuscript itself is unchanged or minimally changed. For each such case:
- Flag as "Response-letter-only fix" in R1
- Document the discrepancy in R2 unchanged-content audit
- Mark as ❌ Not Satisfied in R3
- Highlight in R5 as a pattern of concern

### All Comments Resolved but New Content Has Issues
The original concerns are all addressed, but R4 finds problems with new content:
- Recommendation: typically Minor Revision (fix the new content issues)
- Do not accept a paper with new content errors just because the original issues are resolved
- The new content is now part of the paper and must meet the same standard

### Third or Later Round Review
For review round >= 3:
- Load the previous revision review(s) as additional context
- Pay special attention to comments that have been flagged as unresolved across multiple rounds
- Consider whether further revision is productive or if rejection is more appropriate
- The bar for "Partially Satisfied" becomes stricter — if an issue remains after multiple rounds, it should be treated as "Not Satisfied" unless there are extraordinary circumstances

### Reviewer Changed Mid-Revision
If a different reviewer profile is loaded than was used for the first review:
- Note this in the revision review header
- Apply the new reviewer's standards consistently, but acknowledge that some original comments came from a different reviewer
- Do not re-litigate resolved comments just because a different reviewer might have asked different questions

### Supplementary Material in Revision
If the revision includes new or revised supplementary material:
- Convert alongside the main revised manuscript in R0
- Include supplementary changes in R2 delta analysis
- Review supplementary new content in R4
- Cite supplementary locations as e.g., "Revised Supplementary Section S3, Fig. S5"

### Very Long Response Letter (>30 pages)
If the response letter is unusually long:
- Read it in sections
- The R1 mapping may need to be proportionally longer
- Watch for "response inflation" — an excessively long response letter may be an attempt to bury weaknesses in verbosity. Focus on substance over volume.

---

## R5b: Quality Check (MANDATORY — before delivering revision review)

**Purpose:** Validate revision review report quality using an independent, context-free subagent.

**When:** After R5 produces `report/revision_review.md`. Must complete before delivery.

**How:** Dispatch a fresh subagent with `skills/review-quality-check.md`. Provide ONLY:
- `report/revision_review.md` + `analysis/13_risk_analysis.md` + `analysis/02_claim_extraction.md`
- `revision/revised_manuscript.md` (as the paper reference)
- `examples/` directory
- The quality-check skill criteria

**DO NOT provide:** conversation history, intermediate revision analysis documents.

**Output:** `report/revision_quality_check.md`

**Pass threshold:** Overall score ≥ 3.0. If FAIL: address deficiencies, re-run (max 2 retries).

---

## Self-Review Checklist (before delivering final revision review)

Before the agent considers the revision review complete, it MUST verify:

1. **All R0-R5 output files present?** Check: `revision/response_letter.md`, `revision/revised_manuscript.md`, `analysis/revision_comment_mapping.md`, `analysis/revision_delta_analysis.md`, `analysis/revision_per_comment_verification.md`, `analysis/revision_new_content_review.md`, `analysis/revision_risk_analysis.md`, `report/revision_review.md`
2. **Every original comment has a verdict?** Count comments in R1 vs. verdicts in R3 — numbers must match.
3. **Every ✅ Satisfied verdict verified with evidence?** Spot-check 5 Satisfied comments — verify Q1-Q4 answers have quoted evidence from both response letter and revised manuscript.
4. **Every "Addressed" statement cites specific evidence?** Grep the revision review for "addressed" — every instance must be followed by a manuscript location and quoted text.
5. **No forbidden phrases?** Grep for "addressed this concern" (without evidence), "resolved" (without verification), "satisfactory" (without explanation).
6. **Every ❌ Not Satisfied specifies what is missing?** Each must state what the authors did not do and what is still needed.
7. **New issues all identified and described?** Compare R3 and R4 new-issue flags against R5 master issue list — no new issues should be dropped.
8. **Unchanged-content audit complete?** R2 must list every case where authors claimed a change but the change is absent.
9. **Response-letter-only fixes flagged?** Every case where the response letter addresses a concern without a corresponding manuscript change must be flagged in R1 and marked ❌ in R3.
10. **Recommendation logically follows from evidence?** Sum of unresolved critical/major issues must be consistent with the recommendation (reject if critical unresolved, major revision if multiple major unresolved, etc.).
11. **Revised manuscript used as primary source?** Verify that R3 evidence citations are to `revision/revised_manuscript.md`, not to `revision/response_letter.md`.
12. **Original review comments not misrepresented?** Spot-check 3 original comments in R1 against the original review — quotes must be exact.
13. **Final review in English?** Yes/No.
14. **Analysis separated from output?** Analysis in `analysis/`, review in `report/`.

If any check fails, fix the issue before delivering.

---

## Output File Checklist

When the pipeline is complete, the following files must exist:

```
workspace/paper_<id>/
├── revision/
│   ├── response_letter.pdf          [provided by user]
│   ├── response_letter.md           [R0]
│   ├── revised_manuscript.pdf       [provided by user]
│   ├── revised_manuscript.md        [R0]
│   └── figures/                     [R0, if figures extracted]
│       ├── rev_fig_01.png
│       ├── rev_fig_02.png
│       └── ...
├── manuscript/
│   ├── paper.md                     [from first review, Stage 1]
│   └── ...                          [other first-review products]
├── analysis/
│   ├── 01_paper_summary.md          [from first review]
│   ├── 02_claim_extraction.md       [from first review]
│   ├── ...                          [other first-review analysis]
│   ├── revision_comment_mapping.md  [R1]
│   ├── revision_delta_analysis.md   [R2]
│   ├── revision_per_comment_verification.md [R3]
│   ├── revision_new_content_review.md       [R4]
│   └── revision_risk_analysis.md    [R5]
├── report/
│   ├── review.md                    [from first review, Stage 13]
│   └── revision_review.md           [R5]
└── generated/                       [populated as needed]
    └── ...
```

---

## Quick Reference

### Pipeline Summary

| Stage | Name | Input | Output | Key Question |
|-------|------|-------|--------|-------------|
| R0 | PDF Preprocessing | PDFs | MD files + figures | Can we read the response and revised manuscript? |
| R1 | Comment-Response Mapping | Review + Response Letter | `revision_comment_mapping.md` | Did the authors respond to every comment? |
| R2 | Revision Delta Analysis | Original + Revised MS | `revision_delta_analysis.md` | What actually changed in the manuscript? |
| R3 | Per-Comment Verification | R1 + R2 + Revised MS | `revision_per_comment_verification.md` | For each comment: did the fix work? |
| R4 | New Content Review | R2 + Revised MS | `revision_new_content_review.md` | Is the new content correct and consistent? |
| R5 | Generate Revision Review | R1-R4 + profiles | `revision_review.md` | What is the overall judgment of this revision? |

### Verdict Quick Reference

| Verdict | Meaning | When to Use |
|---------|---------|-------------|
| ✅ Satisfied | Comment fully resolved | Q1=Yes, Q2=Yes, Q3=Yes, Q4=No |
| ⚠️ Partially Satisfied | Some progress, not complete | Any Q = Partially |
| ❌ Not Satisfied | Comment not resolved | Any Q = No, or no response at all |
| 🆕 New Issue | Fix introduced new problem | Q4 = Yes, regardless of other Q answers |

### Recommendation Quick Reference

| Recommendation | When |
|---------------|------|
| Accept | All ✅, no new issues, meets journal standards |
| Minor Revision | Mostly ✅, minor residual issues only |
| Major Revision | Unresolved critical/major issues or new significant issues |
| Reject | Repeated failure to resolve, bad-faith response, or fatal new issues |
