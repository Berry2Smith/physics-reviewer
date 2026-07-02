# Methodology Rubric

**Dimension:** Are the methods appropriate for the research question, properly
applied, and adequately described? Covers experimental design, computational
methodology, theoretical framework, and statistical analysis.

**Principle:** A paper's conclusions are only as strong as the methods used to
reach them. A method that is inappropriate, unconverged, or incorrectly applied
invalidates the results regardless of how well-written the paper is. The
evaluation must consider whether the method CAN answer the question asked.

---

## Scoring Levels

### 5 -- Exemplary

**Description:** The methods are optimally chosen for the research question,
rigorously applied, and thoroughly validated. All choices are justified with
references or convergence tests. A model for how this type of work should be
done.

**Characteristics:**
- Method choice is explicitly justified against alternatives, with
  reasoning for why this method and not another.
- All convergence parameters are systematically tested and reported
  with convergence plots or tables.
- Validation against known results (experimental benchmarks, prior
  calculations, analytical limits) is performed and reported.
- Error analysis is comprehensive: all sources of uncertainty are
  identified, quantified, and propagated to final results.
- The methodology section is so complete that an experienced researcher
  in a different group could reproduce the work exactly.

**Evidence indicators:**
- Convergence tests with respect to ALL relevant parameters (not just
  the most obvious one).
- Side-by-side comparison with a benchmark method or known result.
- Statistical analysis appropriate to the data type and sample size.
- Negative controls, positive controls, or both (for experimental work).
- Power analysis or sample size justification (for statistical studies).

**Rarity:** Genuine 5s are rare. Most papers have at least one missing
convergence test, one unjustified parameter choice, or one incomplete
error analysis. A score of 5 is reserved for papers that go beyond
"adequate" to "exemplary."

---

### 4 -- Sound

**Description:** The methods are appropriate for the research question,
properly applied, and generally well-described. Minor omissions or
incomplete justifications exist but do not undermine the conclusions.

**Characteristics:**
- The method is appropriate for the question: it CAN answer what the
  paper asks, and the paper explains why.
- Key convergence parameters are tested and reported, though some
  secondary parameters may use standard values without explicit testing.
- Error analysis covers the main sources of uncertainty; propagation
  to final results may be incomplete for secondary quantities.
- Methodology description is complete enough for an expert in the same
  sub-field to understand what was done.
- One or two minor methodological concerns exist (e.g., a parameter is
  chosen from literature without testing sensitivity in this system).

**Examples of minor issues:**
- k-point mesh is tested for total energy convergence but not for the
  specific quantity of interest (e.g., Berry curvature).
- Error bars are reported but their source (standard deviation vs.
  standard error vs. confidence interval) is not explicitly stated.
- A parameter is taken from a prior publication without verifying that
  it is appropriate for the current system.

---

### 3 -- Adequate But Incomplete

**Description:** The methods are broadly appropriate but have one
significant gap or are incompletely justified. The conclusions are
plausible but the methodological foundation has a weakness that needs
to be addressed before the results are fully trustworthy.

**Characteristics:**
- One Major methodological issue (Stage 13 classification): a missing
  convergence test, an unjustified approximation, an incomplete error
  analysis that could affect a conclusion.
- The missing piece is fixable — the authors could add the needed
  test, justification, or analysis without redoing the entire study.
- The rest of the methodology is sound.

**Examples of a major issue:**
- DFT+U calculation with U chosen "as commonly used in the literature"
  without testing sensitivity of the key result to U value (when the
  result likely depends on U).
- Experimental measurement of a quantity without reporting the
  calibration procedure or uncertainty of the instrument.
- A fit with several free parameters to a dataset with few data points,
  without discussion of overfitting risk.
- omitting spin-orbit coupling in a system where it is known to be
  important, without justification.

---

### 2 -- Multiple Gaps

**Description:** The methodology has several significant gaps or unjustified
choices. The conclusions are not reliably supported by the methods as
presented. Substantial additional methodological work is needed.

**Characteristics:**
- Two or more Major methodological issues.
- OR: one Critical methodological issue (chosen method cannot answer the
  question asked).
- Multiple unjustified parameter choices cascade into uncertainty about
  the conclusions.
- Missing error analysis means the reported precision cannot be assessed.
- Key experimental details omitted (sample preparation, measurement
  conditions, instrument settings).

**Evidence indicators:**
- Multiple convergence parameters untested for convergence.
- An approximation is used that is known to fail in the regime studied
  (e.g., using a perturbative approach in the strong-coupling limit).
- Statistical analysis is absent or inappropriate for the data.
- The method description is so incomplete that even an expert in the
  field cannot understand what was actually done.

---

### 1 -- Fundamentally Flawed

**Description:** The chosen methodology cannot answer the research question,
or is applied in a way that guarantees incorrect or meaningless results.
The work would need to be redone with a different approach.

**Characteristics:**
- The method is fundamentally incapable of measuring/calculating the
  claimed quantity (e.g., using a technique with 1 meV resolution to
  resolve a 0.1 meV effect).
- Critical approximations are violated by the system under study
  (e.g., using a non-relativistic Hamiltonian for a heavy-element system
  where spin-orbit coupling dominates).
- Sample quality is clearly inadequate for the measurement claimed.
- The statistical analysis is so flawed that all reported uncertainties
  are meaningless.
- Known artifacts of the technique are interpreted as physical effects.

**Evidence indicators:**
- The method's known limitations (documented in textbooks or review
  articles) directly contradict its use for the stated purpose.
- Recalculation (Stage 6) shows that the method cannot achieve the
  precision claimed.
- A fundamental constraint (e.g., the uncertainty principle, Nyquist
  limit) is violated by the claimed measurement.

---

## DFT-Specific Checks

For papers using density functional theory (DFT), apply these additional
checks. Each unchecked item is a methodological concern.

### Required Checks

| Check | What to Look For | Severity if Missing |
|-------|-----------------|---------------------|
| **U value (DFT+U)** | Is the U value justified? Tested for sensitivity? If using "literature value," is it appropriate for this specific material and property? | Major if the result depends on U |
| **k-point sampling** | Convergence test for total energy AND the specific quantity of interest (density of states needs denser mesh than total energy). Reported as k-points per reciprocal atom or equivalent. | Major if untested for quantity of interest |
| **Energy cutoff** | Convergence test for plane-wave cutoff (or equivalent basis-set parameter). Tested for the quantity of interest, not just total energy. | Major if untested |
| **Convergence criteria** | Force convergence threshold, energy convergence threshold. Are they appropriate? (1e-6 eV for phonons needs tighter convergence than 1e-4 for geometry). | Minor to Major depending on application |
| **Pseudopotential / PAW** | Are the pseudopotentials specified? Valence configuration? Tested against all-electron or higher-accuracy methods? | Minor if standard; Major if non-standard |
| **Exchange-correlation functional** | Which functional is used? Why? Is it appropriate for the property being calculated? (PBE for band gaps: known to underestimate — was a correction applied? HSE/GW? Why not?) | Minor to Major depending on property |
| **Spin-orbit coupling (SOC)** | Is SOC included? If not, is it justified? For heavy elements (Z > 30), magnetic anisotropy, or topological properties, SOC is often essential. | Major if omitted without justification in SOC-relevant context |
| **Magnetic configuration** | Initial magnetic moments? Convergence to correct magnetic ground state tested? Multiple initial configurations tried? | Major for magnetic systems |
| **Supercell size** | For defect calculations, is the supercell large enough to avoid defect-defect interaction? Convergence test? | Major if untested for defect calculations |
| **Smearing** | Method (Fermi-Dirac, Gaussian, Methfessel-Paxton)? Width? Tested for sensitivity? | Minor unless the system is sensitive (metals, small-gap semiconductors) |
| **van der Waals** | For layered materials: is vdW correction included? Which scheme? Justified? | Major for layered/2D systems if omitted |
| **Vacuum layer** | For slab/2D calculations: is the vacuum thickness converged? | Major if untested for slab calculations |

### Additional Checks for Specific Calculation Types

**Phonon calculations:**
- Supercell size for force constants (convergence test required).
- Finite displacement vs. DFPT: appropriate choice?
- Imaginary frequencies: present? addressed?

**Optical properties:**
- Empty bands included (how many? tested?).
- Scissors operator or GW correction for band gap?
- k-point mesh fine enough for optical matrix elements?

**Transport properties:**
- Boltzmann transport: constant relaxation time approximation (CRTA)
  justified?
- Relaxation time: value, source, dependence on energy/carrier type?

**Magnetic exchange (J, DMI):**
- Energy mapping method or Green's function method?
- Supercell sizes for different neighbor shells?
- Sign convention explicitly stated and consistent?

---

## Statistical Analysis Checks

For papers with statistical analysis (across all domains):

| Check | What to Look For | Severity if Missing |
|-------|-----------------|---------------------|
| **Error bar definition** | Standard deviation? Standard error? Confidence interval? Explicitly stated. | Minor if unclear; Major if used for comparison without definition |
| **Sample size** | Is the sample size adequate? Justified? Power analysis? | Major if sample is too small for claims |
| **Multiple comparisons** | If many tests are performed, is a correction applied (Bonferroni, FDR)? | Major if many tests without correction |
| **Fit quality** | R-squared, chi-squared, residuals reported? Fit function and free parameters specified? | Major if fit is central to claims and quality unreported |
| **Overfitting** | Number of free parameters vs. data points? Cross-validation? | Major if parameters comparable to data points |
| **Error propagation** | If result depends on multiple measured quantities, is error propagated? | Major if central result has unpropagated error |

---

## Journal Thresholds

| Journal | Minimum Methodology | Notes |
|---------|-------------------|-------|
| Nature / Science | 4 | Methods must be near-exemplary; supplementary must contain full details |
| PRL / PRX | 4 | Core methods must be sound; supplementary for details is acceptable |
| PRB | 3 | One fixable gap may be acceptable if the physics contribution is strong |
| APL | 4 | Applied physics: method validation is essential; unjustified methods rejected |
| Adv. Mater. | 3 | Performance-focused: method must be adequate to support performance claim |

## Application Notes

1. **Method appropriateness is context-dependent.** A DFT-PBE calculation
   is appropriate for lattice constants of simple metals but inappropriate
   for band gaps of transition metal oxides. Judge the method against the
   question asked, not against an absolute standard.

2. **"Standard practice in the field" is not a sufficient justification.**
   If the whole field uses a bad method, the paper is still methodologically
   weak. However, do not penalize a paper for using the best available method
   when a better one does not exist for the specific problem.

3. **A missing methodological detail is a methodology issue, not a
   presentation issue.** If the paper does not describe what was done, you
   cannot assess whether it was done correctly. Score the methodology as
   if the missing detail is missing (score 2-3, depending on importance),
   and also flag the presentation deficiency.

4. **Theoretical papers without computation:** For purely theoretical work
   with no numerical computation, DFT-specific checks do not apply.
   Instead, evaluate: are the assumptions clearly stated? Are the
   approximations controlled? Is the regime of validity defined? Are
   limiting cases checked?

5. **Experimental papers:** Evaluate sample preparation, measurement
   protocol, calibration, controls, blinding, environmental conditions,
   instrument specifications, and data processing pipeline. The general
   principle is the same: CAN the method answer the question, and IS
   it properly executed?
