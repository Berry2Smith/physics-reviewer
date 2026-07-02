# Templates — Index

Output templates that structure the final review reports. Each review type has a dedicated template defining required sections, evidence standards, and formatting conventions.

## Template Reference

| Template | File | Use When |
|----------|------|----------|
| **First Review** | `first_review.md` | New manuscript, first round of review (13-stage pipeline output) |
| **Revision Review** | `revision_review.md` | Second-round review after authors have responded and revised (R0-R5 pipeline output) |
| **Adversarial Review** | `adversarial_review.md` | Adversarial analysis run independently after normal first review (A1-A7 pipeline output) |
| **Summary** | `summary.md` | Standalone paper summary (can be used within any review or as a separate deliverable) |
| **Recommendation** | `recommendation.md` | Structured recommendation with rubric cross-reference and journal alignment |
| **PRB** | `journal/prb.md` | PRB-specific expectations: emphasis on novelty vs. significance, regular article length |
| **PRL** | `journal/prl.md` | PRL-specific: explicit justification for PRL, broad appeal assessment |
| **PRX** | `journal/prx.md` | PRX-specific: long-term impact assessment, exceptional originality |

## Usage Rules

1. **Always use the template corresponding to the review type.** A first review uses `first_review.md`, a revision review uses `revision_review.md`, etc.
2. **Journal-specific templates supplement, not replace, the main template.** When the target journal is PRB, PRL, or PRX, apply the journal template's additional requirements on top of the main review template.
3. **Evidence chain is non-negotiable.** Every critical/major comment in any review template must include: paper location trace, analysis stage trace, and original evidence.
4. **Never skip required sections.** All sections marked as required in a template must appear in the final output.
5. **Templates define structure, not content.** Templates specify what sections must exist and in what order. The content comes from the analysis pipeline, not from the template.

## Template Design Principles

- **Separation from analysis:** Templates format output from completed analysis. They never substitute for doing the analysis.
- **Traceability:** Every judgment slot in every template has a place for the evidence chain.
- **Journal awareness:** Templates know about journal-specific thresholds and requirements.
- **Consistency:** All templates share the same evidence format (Observation -> Evidence -> Analysis -> Impact -> Suggestion).
