# Knowledge Base — Usage Guide

## How Knowledge Files Are Used in Review

The knowledge base provides the reviewer agent with domain expertise and journal-specific standards. During a review, the agent consults these files as reference material, not as rules to mechanically apply.

## Loading Rules

1. **On review start** — Load the `knowledge/` directory listing to know what's available
2. **Journal selection** — When metadata specifies a journal, load that journal's profile before Stage 13 (Risk Analysis & Generate Review)
3. **Physics verification** — During Stage 8 (Physics Verification), consult relevant physics files:
   - DFT calculations → `physics/dft.md`
   - Magnetic systems → `physics/magnetism.md`
   - Symmetry analysis → `physics/symmetry.md`
   - Transport properties → `physics/transport.md`
4. **On demand** — Load any knowledge file when a specific question arises during review

## Content Standards

- All knowledge files are **reference documents**, not tutorials
- Content is **verified** against authoritative sources (textbooks, review articles, official journal guidelines)
- Each file includes a **"What to Check"** section — reviewer-specific guidance
- Files are concise and focused on what a reviewer needs, not a comprehensive textbook

## Priority

When knowledge files and paper claims conflict:
1. Flag the conflict explicitly
2. Cite the knowledge file as the source of the standard
3. Ask the authors to clarify or reconcile
4. Do NOT assume the knowledge file is infallible — papers can sometimes legitimately break conventions
