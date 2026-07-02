# Revision Review Template

Template for the output of the R0-R5 revision review pipeline. Used for second-round (and beyond) reviews after authors have responded to reviewer comments and revised their manuscript.

## Output Structure

```markdown
# Revision Review Report for [Manuscript ID]

**Review Round:** [2 / 3 / ...]
**Original Recommendation:** [Accept / Minor Revision / Major Revision / Reject]
**Current Recommendation:** [Accept / Minor Revision / Major Revision / Reject]

---

## Revision Summary

[2-3 sentences summarizing what the authors changed in this revision.
Mention: total number of reviewer comments addressed, number of substantive changes,
whether new content was added, and overall quality of the revision.]

---

## Overall Assessment of Revision

[Paragraph evaluating how well the authors responded to the original review.
Reference: completeness of response, quality of changes, whether new issues were introduced.
Compare the revised manuscript against the same rubric dimensions as the first review.]

---

## Per-Comment Verification

### Comment C1: [Brief label from original review]

**Original Comment:** [Quoted or summarized from original `report/review.md`.]
**Author Response:** [Quoted or summarized from response letter.]
**Changes in Manuscript:** [Specific locations in revised manuscript where changes appear. Cite sections, paragraphs, equations, or figures.]

**Verdict:** [✅ Satisfied / ⚠️ Partially Satisfied / ❌ Not Satisfied / 🆕 New Issue Introduced]

**Justification:**
- **Response Adequacy:** [Did the authors understand and engage with the concern? Yes / Partially / No.]
- **Change Implementation:** [Is the promised change present in the revised manuscript? Yes / Partially / No. Cite exact locations.]
- **Concern Resolution:** [Does the change actually resolve the original concern? Yes / Partially / No.]
- **New Issues:** [Did the change introduce any new problems? If yes, describe.]

### Comment C2: [Brief label]

[Same structure as C1.]

### ...

### Comment CN: [Brief label]

[Same structure.]

---

## Per-Comment Verdict Summary

| Comment | Label | Response Adequacy | Change Present | Concern Resolved | New Issues | Verdict |
|---------|-------|-------------------|---------------|-----------------|------------|---------|
| C1 | [label] | Yes / Partial / No | Yes / Partial / No | Yes / Partial / No | Yes / No | ✅ / ⚠️ / ❌ / 🆕 |
| C2 | [label] | ... | ... | ... | ... | ... |
| ... | ... | ... | ... | ... | ... | ... |

**Verdict Legend:**
- ✅ **Satisfied** — Response adequate + change implemented + concern fully resolved.
- ⚠️ **Partially Satisfied** — Some aspects addressed but not all. Further revision needed.
- ❌ **Not Satisfied** — Response inadequate, or change missing, or concern unresolved.
- 🆕 **New Issue** — The revision introduced a new problem that did not exist in the original.

---

## Unaddressed Comments

[If any original reviewer comments received no response or no change, list them here with the comment reference.
This section should be empty in a thorough revision — non-empty is a serious concern.]

| Comment | Original Concern | Status |
|---------|-----------------|--------|
| C[#] | [Brief description] | No response / Response without change / Change unrelated to concern |

---

## New Content Review

[If the revision added new content (text, figures, equations, data, analysis) beyond what was required to address reviewer comments, review it independently here.
Use the same Observation→Evidence→Analysis→Impact→Suggestion structure as a first review.]

**New Content Item N1:** [Description and location in revised manuscript.]
- **Observation:** [...]
- **Evidence:** [...]
- **Analysis:** [...]
- **Impact:** [...]
- **Suggestion:** [...]

[If no new content, state: "No new content beyond reviewer-requested changes was identified."]

---

## Remaining Issues

[Issues from the original review that remain unresolved, plus any new issues found during revision review.
Organized by severity: Critical / Major / Minor.]

### Critical
1. [Issue — trace to original comment C[#] if applicable.]

### Major
1. [Issue.]

### Minor
1. [Issue.]

---

## Recommendation Justification

[Updated justification considering both the original assessment and the revision.
Address: whether previously identified issues are resolved, whether the paper now meets journal standards,
and whether any remaining issues warrant further revision or rejection.]

---

## Evidence Traceability Index

| Comment | Paper Location (Revised) | Analysis Stage | Evidence Type | Evidence Reference |
|---------|--------------------------|---------------|---------------|-------------------|
| C1 | Section X, Para Y | R3: Per-Comment | Quoted text | Response letter + revised MS |
| ... | ... | ... | ... | ... |
```

## Key Differences from First Review Template

1. **Per-Comment Verdict Table** — The core of the revision review. Each original comment gets its own verdict with four sub-assessments. This is the most important section.
2. **Unaddressed Comments** — Explicit tracking of any comment the authors ignored or responded to without making changes.
3. **New Content Review** — Revisions often introduce new material that must be independently verified.
4. **Revision Delta Awareness** — The template references both the original manuscript and the revised manuscript. All locations must specify which version.
5. **No Summary of Paper** — The revision review assumes the reader already knows the paper. It focuses on what changed.

## Evidence Chain Requirement

Same as first review — every Critical and Major finding must include paper location trace, analysis stage trace, and original evidence.

For revision reviews, additional evidence requirements:
- **Response letter trace** — Every verdict must reference the author's exact response (quoted or closely paraphrased).
- **Manuscript change trace** — Every verdict must cite the specific location in the revised manuscript where the change appears (or confirm its absence).
- **Original review trace** — Every comment must reference the original review comment number.

## Verdict Decision Rules

Apply these rules when assigning verdicts:

- **✅ Satisfied** requires ALL THREE: response adequate + change present + concern resolved. If any one fails, the verdict is lower.
- **⚠️ Partially Satisfied** is the default when authors engaged but the fix is incomplete, or the response is adequate but the change doesn't fully resolve the concern.
- **❌ Not Satisfied** applies when: authors did not respond, response shows misunderstanding, promised change is absent, or change is cosmetic without addressing substance.
- **🆕 New Issue** applies when the revision creates a new problem (error, inconsistency, unsupported claim) that was not in the original. This is independent of whether the original concern was resolved — a comment can be both ✅ for the original concern and marked with 🆕 for the new issue it introduced.
