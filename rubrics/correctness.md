# Correctness Rubric

**Dimension:** Are the claims, derivations, data, and logic correct and
properly supported?

**Principle:** Correctness is assessed claim-by-claim using evidence from
the analysis stages. A single error in a central claim is more damaging than
several errors in peripheral claims. The score reflects whether the paper's
conclusions are reliable, not whether the writing is polished.

---

## Scoring Levels

### 5 -- All Claims Verified

**Description:** Every claim in the paper has been traced to evidence and
found correct. No mathematical errors, no logical gaps, no unsupported
assertions, no data inconsistencies.

**Characteristics:**
- All equations are dimensionally consistent, properly derived, and
  numerically correct.
- All derivations are reproducible step-by-step (Stage 5).
- All numerical results recompute correctly from stated inputs and formulas
  (Stage 6).
- All figures are consistent with the text claims they support (Stage 12).
- No logical gaps in the reasoning chain (Stage 7).
- All cited references support the claims they are attached to (Stage 9).

**Evidence indicators:**
- Stage 4 (Formula Verification): zero issues found.
- Stage 5 (Mathematical Reproduction): all key derivations reproduced.
- Stage 6 (Numerical Verification): all values recompute within stated
  precision.
- Stage 7 (Logic Verification): no gaps, no circular reasoning.
- Stage 8 (Physics Verification): all physical interpretations consistent
  with established physics.

**Rarity:** Genuine 5s are rare. Most papers have at least minor issues
(typos in equations, missing variable definitions, imprecise language).
A score of 5 means you found nothing wrong after thorough checking.

---

### 4 -- Minor Issues Only

**Description:** Core claims are correct and well-supported. Minor issues
exist in presentation, notation, or peripheral details that do not affect
the scientific conclusions. Fixable with light revision.

**Characteristics:**
- One or more minor issues found, but NONE of them affect central claims.
- Minor issues may include: undefined symbols, typographical errors in
  non-critical equations, missing error bar discussion for secondary
  quantities, imprecise language in descriptive text.
- All major derivations reproduce correctly.
- All numerical results for central quantities are consistent with
  recalculation.
- If a claim is imprecisely stated but the intended meaning is clear and
  correct, that is a minor issue.

**Evidence indicators:**
- Stages 4-8 find issues, but all are classified as Minor in Stage 13.
- No Major or Critical issues from any analysis stage.
- All core claims (from Stage 2, marked High priority) are verified
  correct.

**Examples of minor issues:**
- A variable is used before it is defined (but can be inferred from context).
- An equation has a sign error in an intermediate step that is later
  corrected in the final result (the paper gets the right answer through
  a wrong intermediate — this is still a correctness issue but minor if
  the final result is independently verifiable).
- A figure caption says "Fig. 3" but the figure is labeled "Fig. 2" in
  the image (numbering error).
- A numerical value is reported to 5 significant figures when the error
  bars justify only 3.

---

### 3 -- One Major Issue

**Description:** Contains one significant error that affects a central claim,
requires substantial revision to fix, or weakens a core conclusion. The
error is likely fixable but the current version of the paper is not correct.

**Characteristics:**
- Exactly one Major issue (as classified in Stage 13) that affects a
  central claim.
- OR: multiple Major issues that collectively affect one claim but do not
  invalidate the paper as a whole.
- The error is specific and identifiable — you can point to the exact
  equation, statement, or data point that is wrong.
- The error is fixable: it does not require fundamentally redoing the work
  or abandoning a central claim. (If the error is fatal to the central
  claim, score 1 or 2.)

**Evidence indicators:**
- One issue classified as Major in Stage 13, linked to a High-priority
  claim from Stage 2.
- The remaining analysis stages find only Minor issues or no issues.
- The paper could be corrected through: re-deriving one equation, re-plotting
  one figure, adding one missing analysis, or acknowledging one unstated
  assumption.

**Examples of a major issue:**
- A derivation has a missing term that, when included, changes the numerical
  result by more than 10% but does not reverse the qualitative conclusion.
- A central figure shows data that contradicts a claim made in the text,
  and the contradiction cannot be resolved without additional data or
  analysis.
- The paper uses an approximation (e.g., neglecting spin-orbit coupling)
  without justification, and including it would change a quantitative
  result that the paper's interpretation depends on.

---

### 2 -- Multiple Major Issues

**Description:** Contains several significant errors. Some conclusions are
invalid or unsupported. Substantial rework required. Below the bar for all
major journals.

**Characteristics:**
- Two or more Major issues, OR one Critical issue plus several Major issues.
- Multiple central claims are affected.
- At least one conclusion stated in the paper is likely wrong based on the
  evidence available.
- The errors are not all fixable with minor revisions — some may require
  new calculations, new data, or re-analysis.

**Evidence indicators:**
- Multiple issues classified as Major in Stage 13.
- At least one issue from Stage 7 (Logic) that shows a conclusion does not
  follow from its premises.
- At least one issue from Stage 6 (Numerical) where a recalculated value
  differs significantly from the paper's reported value for a central
  quantity.
- The accumulation of errors means the paper's abstract/conclusions cannot
  be trusted as written.

**Journal alignment:** Below threshold for all journals (all require minimum
correctness of 3, and most require 4 as shown in the threshold table).

---

### 1 -- Fundamental Errors

**Description:** Core claims are incorrect, proven false, or contradicted by
evidence. The methodology is fundamentally flawed. The paper is not
salvageable through revision — it would need to be completely redone.

**Characteristics:**
- A central claim (High priority, Stage 2) is definitively shown to be
  wrong by: Stage 4/5 mathematical disproof, Stage 6 numerical recalculation
  showing factor-of-2-or-more discrepancy, Stage 7 logical contradiction,
  Stage 8 violation of known physics, or Stage 9 prior publication of the
  opposite result.
- The methodology contains a fatal flaw: wrong technique for the question,
  known artifact interpreted as real effect, convergence not achieved,
  necessary control experiment missing.
- The error is not fixable — fixing it would produce a different paper.

**Evidence indicators:**
- At least one Critical issue in Stage 13 with definitive evidence
  (reproduced calculation, direct logical contradiction, verified prior
  publication).
- Stage 7 finds circular reasoning or a logical gap that the entire
  argument depends on.
- Stage 8 finds a violation of a fundamental physical law (e.g., violation
  of conservation of energy in a closed system, broken time-reversal
  symmetry where it is required).
- Stage 6 recalculation gives a result that directly contradicts a central
  claim (e.g., paper claims Tc = 300 K, recalculation from paper's own
  inputs gives Tc = 0 K under the stated model).

**Journal alignment:** Instant reject for all journals. No revision can fix
fundamental errors.

---

## Journal Thresholds

| Journal | Minimum Correctness | Rationale |
|---------|-------------------|-----------|
| Nature / Science | 4 | Minor issues acceptable; no major errors tolerated |
| PRL / PRX | 4 | Core claims must be correct; fixable presentation issues allowed |
| PRB | 4 | Correctness is table stakes; physics insight must also be present |
| APL | 3 | Applied focus: one major issue that is fixable may be acceptable |
| Adv. Mater. | 3 | As APL — fixable major issue may pass if the finding is significant |

**Note:** Even for journals with threshold 3, a score of 2 or 1 is an instant
reject. The threshold of 3 means "one fixable major error" is acceptable with
Major Revision, not that the journal publishes incorrect papers.

---

## Application Notes

1. **"Correct" means verifiable, not plausible.** Do not assume a claim is
   correct because it sounds reasonable. If it cannot be traced to evidence,
   it is unsupported — score as an issue. An unsupported central claim is a
   Major issue (score impact depends on severity classification).

2. **The paper gets the benefit of the doubt only once per issue.** If a
   paper states something ambiguously and you can interpret it in two ways,
   one correct and one incorrect, note the ambiguity as a minor presentation
   issue but do NOT mark it as a correctness error. However, if the same
   ambiguity appears repeatedly and affects understanding, escalate the
   score impact.

3. **Errors in cited values are not the paper's fault — unless they are.**
   If the paper cites an incorrect value from a reference, that is a minor
   issue (should have verified). If the paper builds a conclusion on an
   incorrect cited value without independent verification, that is a major
   issue.

4. **Sign errors matter.** A sign error (e.g., +J vs. -J) in a Hamiltonian
   changes the physics from ferromagnetic to antiferromagnetic. This is
   always at least Major, and is Critical if the paper's interpretation
   depends on the sign. DFT practitioners are especially prone to sign
   errors in magnetic exchange parameters — always verify.

5. **"Consistent with" is not evidence of correctness.** A paper that says
   "our results are consistent with Ref. X" is not making a correctness
   claim — it is making a consistency claim. Do not penalize correctness
   for a weak consistency claim, but do flag it as insufficient evidence
   for the claim it is attached to (affects Methodology or Presentation).

6. **Error propagation:** If one error cascades into multiple downstream
   errors, count it as ONE error for scoring purposes (the root cause).
   Note the cascade in the justification but do not double-count.
