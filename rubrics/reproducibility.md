# Reproducibility Rubric

**Dimension:** Can the results be reproduced by an independent researcher using
only the information provided in the paper and its supplementary materials?
Covers data availability, code availability, methodological detail, and
parameter reporting.

**Principle:** Reproducibility is a cornerstone of science. A paper that cannot
be reproduced is not a scientific contribution — it is an anecdote. The
reviewer's job is to assess whether the paper provides enough information for
an independent, competent researcher to reproduce the core results without
contacting the authors.

**Key distinction from Methodology:** Methodology assesses whether the methods
are CORRECT and APPROPRIATE. Reproducibility assesses whether they are
SUFFICIENTLY DESCRIBED to be repeated. A paper can have sound methods (score 4+
on methodology) but describe them so poorly that nobody could reproduce the
work (score 1-2 on reproducibility).

---

## Scoring Levels

### 5 -- Fully Reproducible

**Description:** An independent researcher with standard expertise in the
field can reproduce every result in the paper without any additional
information. All data, code, parameters, and procedures are provided or
available.

**Characteristics:**
- **Data availability:** All raw and processed data are publicly available
  in a recognized repository with a persistent identifier (DOI). The
  deposited data exactly matches what is used in the paper's figures
  and tables.
- **Code availability:** All custom code (analysis scripts, simulation
  codes, plotting scripts) is publicly available in a version-controlled
  repository with a persistent identifier. The code is documented,
  runnable, and produces the paper's figures/outputs.
- **Methodological detail:** Every experimental procedure, computational
  parameter, and theoretical step is described in sufficient detail for
  exact reproduction. No "standard procedures" are assumed.
- **Parameter reporting:** All parameter values are explicitly reported
  — no parameters are described as "typical," "standard," or
  "as in Ref. X" without stating the actual value used.
- **Provenance:** The paper specifies exactly which version of which
  software, which instrument model and settings, which sample batch,
  etc. was used.

**Evidence indicators:**
- Data DOI resolves to a dataset containing all figure source data.
- Code repository is accessible, has a README with instructions, and
  can be installed/run by following the instructions.
- A "Reproducibility statement" section explicitly addresses data and
  code availability.
- All numerical parameters are listed in a table, not scattered
  through the text.

---

### 4 -- Largely Reproducible

**Description:** The core results can be reproduced with reasonable effort.
Some secondary details or convenience information may be missing, but a
determined researcher could fill in the gaps without inventing new
methods.

**Characteristics:**
- **Data:** Key data are available (either in supplementary tables or
  repositories), but some processed data used in secondary figures
  may need to be extracted from plots.
- **Code:** Core analysis code is available, but some supporting
  scripts or visualization code may not be provided. Available code
  is documented enough to be usable.
- **Detail:** Primary methods are described in full. Some secondary
  procedures are described by reference to prior work (with the
  expectation that the reader can look it up).
- **Parameters:** All important parameters are reported. A few
  standard/convenience parameters may be specified by reference
  only (e.g., "default VASP convergence criteria").

**Examples of minor gaps:**
- The paper uses a commercial software package (e.g., VASP, Quantum
  ESPRESSO) with standard settings but does not list every input file
  parameter — a VASP user could reproduce the calculation by knowing
  the functional, cutoff, k-points, and convergence criteria.
- Source data for figures are provided in supplementary tables but
  the exact plotting scripts are not included (plots can be
  reproduced from the data).
- A specialized piece of equipment is described by model number and
  key settings; the full manual is not reproduced.

**Journal alignment:** Meets the threshold for all journals. This is the
expected level for most published work.

---

### 3 -- Partially Reproducible

**Description:** The core results could likely be reproduced, but with
significant effort and some guesswork. Key parameters or procedures are
missing or described ambiguously. An experienced researcher could probably
figure it out, but the paper does not make it easy.

**Characteristics:**
- **Data:** Some key data are only shown in figures (must be extracted
  digitally), or are described qualitatively without numerical values.
- **Code:** No code is provided, but algorithms are described in
  enough detail that a skilled programmer could re-implement them.
- **Detail:** One or more important methodological steps are described
  vaguely or by reference only, requiring the reader to guess or
  search through cited references.
- **Parameters:** One or more important parameter values are not
  explicitly stated; the reader must infer them from context or
  assume standard values.

**Examples of significant gaps:**
- "Convergence was tested with respect to k-points and energy cutoff"
  — but the actual values tested and the final chosen values are
  not reported.
- A machine learning model is described by architecture and training
  procedure but hyperparameters are not listed.
- Sample preparation references "standard procedures" from a
  dissertation or internal lab protocol that is not publicly
  accessible.
- The code is "available upon reasonable request" — not actually
  provided.

---

### 2 -- Largely Irreproducible

**Description:** Substantial information required for reproduction is
missing. An independent researcher would need to contact the authors
for essential details, or would have to guess at important aspects of
the methodology.

**Characteristics:**
- **Data:** Most or all data are only shown in figures, with no
  tabulated values or repository deposit.
- **Code:** No code is provided and algorithms are described
  insufficiently for re-implementation (or not described at all).
- **Detail:** Multiple important methodological steps are omitted
  or described in a way that does not enable reproduction.
- **Parameters:** Most parameter values are missing or described as
  "typical literature values" without specification.

**Evidence indicators:**
- The methodology section for the key result is shorter than half a page.
- Convergence is claimed but not demonstrated with any data or plots.
- Software versions, compiler flags, library versions are not specified
  (for computational work that might be sensitive to these).
- Raw data are described as "not shown" for key results.

---

### 1 -- Not Reproducible

**Description:** Essentially no information is provided to enable
reproduction. The paper is a qualitative description of work done,
not a scientific report from which the work could be verified or
replicated.

**Characteristics:**
- No data are provided beyond narrative text.
- No code, no algorithms, no parameter values.
- Methods section is absent or consists of "standard methods were used"
  with no further detail.
- Even the authors would likely be unable to reproduce their own
  results from the paper alone.
- Proprietary or secret methods are used without disclosure.

**Journal alignment:** Reject for all journals. A paper that cannot be
reproduced is not a scientific contribution. This score should be
rare — most papers provide at least some information.

---

## Sub-Dimensions

### Data Availability

| Level | Standard |
|-------|----------|
| Full (5) | All data in public repository with DOI; figure source data included |
| Good (4) | Key data available; some processed data extractable from figures |
| Partial (3) | Data in figures only (must digitize); supplementary tables for some |
| Poor (2) | Most data only shown graphically; no tabulation |
| None (1) | Data not provided in any form beyond text |

### Code Availability

| Level | Standard |
|-------|----------|
| Full (5) | Complete code in version-controlled repository with DOI; documented and runnable |
| Good (4) | Core analysis code available; documented enough to use |
| Partial (3) | No code, but algorithms described in implementable detail |
| Poor (2) | Algorithms sketched but not implementable from description |
| None (1) | No code and no algorithm description |

### Methodological Detail

| Level | Standard |
|-------|----------|
| Full (5) | Every step described; no external references needed for reproduction |
| Good (4) | Primary methods fully described; secondary methods by reference to accessible sources |
| Partial (3) | One or more important steps vaguely described or by reference to inaccessible source |
| Poor (2) | Multiple important steps missing or vaguely described |
| None (1) | Methods section essentially absent |

### Parameter Reporting

| Level | Standard |
|-------|----------|
| Full (5) | All parameters explicitly reported in tables; nothing assumed or by reference |
| Good (4) | Key parameters reported; secondary parameters by reference to standard values |
| Partial (3) | Some important parameters missing or must be inferred |
| Poor (2) | Most parameters missing or specified only as "typical values" |
| None (1) | Parameters not reported |

---

## Domain-Specific Reproducibility Standards

### Computational Physics / DFT

At minimum, the following must be reported for basic reproducibility (score 3):
- Software package and version (e.g., VASP 6.4.1)
- Exchange-correlation functional (e.g., PBE, SCAN, HSE06)
- Pseudopotential/PAW dataset and version (e.g., PBE POTCAR version 54)
- k-point mesh and method (e.g., Gamma-centered 12x12x8)
- Plane-wave energy cutoff (e.g., ENCUT = 520 eV)
- Convergence criteria for electronic and ionic steps
- Treatment of magnetism (non-magnetic, FM, AFM, configuration)
- SOC included or not
- DFT+U parameters if used (U, J values, local orbitals)

For full reproducibility (score 5), additionally:
- All INCAR/POSCAR/KPOINTS files or equivalent provided
- Convergence test data for key parameters
- Post-processing scripts provided
- Explicit statement of which quantities are directly computed vs.
  derived through post-processing

### Experimental Condensed Matter Physics

At minimum (score 3):
- Sample preparation method, purity, source
- Measurement technique, instrument model, key settings
- Temperature, magnetic field, pressure ranges and sweep rates
- Data processing steps (background subtraction, normalization)

For full reproducibility (score 5):
- Raw data deposited in repository
- Analysis scripts provided
- Calibration procedures documented
- Environmental conditions recorded (humidity, vibration isolation, etc.)

### Machine Learning in Science

At minimum (score 3):
- Model architecture and hyperparameters
- Training/validation/test split methodology
- Loss function and optimizer
- Feature engineering steps
- Hardware and software environment

For full reproducibility (score 5):
- Training code and trained model weights provided
- Complete dataset provided or linked
- Random seeds reported for all stochastic steps
- Reproducibility script that runs training and produces paper's figures

---

## Journal Thresholds

| Journal | Minimum Reproducibility | Notes |
|---------|------------------------|-------|
| Nature / Science | 4 | Data availability mandatory; code sharing strongly encouraged |
| PRL / PRX | 4 | Physical Review journals require data availability statements; code encouraged |
| PRB | 3 | Reasonable effort to reproduce expected; Physical Review data policy applies |
| APL | 3 | Methods must be reproducible; applied work has higher reproducibility expectations |
| Adv. Mater. | 3 | Materials synthesis details must be reproducible; performance claims must be verifiable |

## Application Notes

1. **"Available upon reasonable request" is NOT available.** Score this
   as data/code not provided (code = 1-2, data = 2-3). The standard for
   modern science is open access to data and code at the time of
   publication. Requests get lost, authors move, emails change, memory
   fades. If it is not available now, it is not available.

2. **Commercial software is not an excuse.** The fact that a calculation
   uses VASP does not excuse the authors from providing input files.
   Input files are text files — they can be included as supplementary
   material. A paper that says "standard VASP settings were used" without
   listing what those settings were is not reproducible.

3. **Reproducibility is not the same as replicability.** Reproducibility
   means the SAME analysis of the SAME data produces the SAME results.
   Replicability means a NEW experiment/calculation produces CONSISTENT
   results. This rubric evaluates reproducibility. Do not penalize a
   paper for not having an independent replication — that is not standard
   practice for most journals.

4. **The reviewer is not required to actually reproduce the work.**
   The assessment is whether the paper PROVIDES ENOUGH INFORMATION for
   reproduction. In cases where code IS provided, Stage 11 (Code Review)
   may test whether it actually runs — include those findings here.

5. **Privacy, safety, and commercial constraints are legitimate reasons
   for limited data/code sharing.** If the paper explains WHY data cannot
   be shared (patient privacy, proprietary industrial data, dual-use
   concerns), do not automatically score 1. However, the constraint must
   be genuine and explained — not a default position. Even with
   constraints, the paper should maximize what CAN be shared.
