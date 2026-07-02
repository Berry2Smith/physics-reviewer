# DFT Best Practices — Reviewer Reference

Reference document for peer review of papers using density functional theory calculations.

---

## 1. DFT Best Practices Checklist for Reviewers

### Core Checklist for Every DFT Paper
- [ ] Exchange-correlation functional stated and justified
- [ ] Pseudopotential / basis set specified
- [ ] Energy cutoff stated and convergence demonstrated
- [ ] k-point mesh stated and convergence demonstrated
- [ ] Force / stress convergence criteria stated
- [ ] Structure fully relaxed (or justification for constrained relaxation)
- [ ] Magnetic state specified and compared with alternatives
- [ ] SOC treatment stated (included or explicitly excluded with justification)

---

## 2. Convergence Standards

### 2.1 k-Point Density
**Standard: k-point spacing x lattice constant < 0.03 Angstrom^-1 per direction**

| System dimensionality | Recommended k-point density |
|----------------------|---------------------------|
| 3D bulk (metal) | At least 0.02 Angstrom^-1 (e.g., 12x12x12 for 4 Angstrom cubic) |
| 3D bulk (insulator) | 0.03-0.04 Angstrom^-1 may suffice |
| 2D slab | Dense in-plane (0.02 Angstrom^-1), 1 along z |
| 1D nanowire | Dense along wire, 1 otherwise |
| Molecule | Gamma-point only |

**Energy convergence target**: Total energy converged to < 1 meV/atom with respect to k-point density
**Force convergence target**: Forces converged to < 0.01 eV/Angstrom

**What to check**: Did the paper explicitly demonstrate convergence? A single statement "converged" is insufficient — a convergence table or plot is expected for serious publications.

### 2.2 Energy Cutoff
**Standard**: At least 1.3 x ENMAX from pseudopotential for structure relaxation

| Pseudopotential type | Typical ENCUT (eV) |
|---------------------|-------------------|
| PAW (standard) | 400-520 eV |
| PAW (hard, e.g., O, N with semicore) | 600-800 eV |
| Ultrasoft | 350-500 eV |

**What to check**:
- Total energy converged to < 1 meV/atom with respect to cutoff
- If different cutoffs used (e.g., 400 eV for structure, 520 eV for properties), is this justified?
- Pressure convergence for equation-of-state calculations: < 1 kbar error

### 2.3 Force Tolerance
**Standard for structure relaxation:**

| Calculation type | Force tolerance (eV/Angstrom) |
|-----------------|------------------------------|
| Bulk relaxation | < 0.01 |
| Defect relaxation | < 0.02 |
| Phonon calculation | < 0.001 (very tight) |
| Elastic constants | < 0.005 |

**What to check**: Were both ionic positions AND cell parameters relaxed? For 2D systems, was only the in-plane lattice relaxed (keeping vacuum fixed)?

---

## 3. Hubbard U (DFT+U)

### 3.1 When U Is Needed
- **Required** for: Mott insulators, correlated oxides, narrow d/f bands
- **Not needed** for: simple metals, wide-band semiconductors not involving d/f states
- **Borderline**: compounds where correlation is intermediate (e.g., some 3d metals)

### 3.2 Common U Values (Reference Ranges)
These are typical literature values. The paper should justify its specific choice.

| Element | U_eff (eV) | Typical application |
|---------|-----------|-------------------|
| Ti (3d) | 2-5 | TiO2, titanates |
| V (3d) | 2-5 | VO2, vanadates |
| Cr (3d) | 2-4 | Cr oxides |
| Mn (3d) | 3-6 | Manganites, MnO |
| Fe (3d) | 3-6 | Fe oxides, hematite, iron pnictides |
| Co (3d) | 3-6 | CoO, cobaltates |
| Ni (3d) | 4-8 | NiO, nickelates |
| Cu (3d) | 4-10 | Cuprates |
| Ru (4d) | 1-3 | Ruthenates (lower U for 4d vs 3d) |
| Mo (4d) | 1-3 | Molybdates |
| Rh (4d) | 1-2 | Rhodates |
| Pd (4d) | 1-2 | Palladates |
| Ir (5d) | 1-3 | Iridates (higher with strong SOC) |
| Ce (4f) | 4-7 | Cerium compounds |
| Eu (4f) | 5-8 | Europium compounds |
| Gd (4f) | 5-8 | Gadolinium compounds |
| U (5f) | 2-4 | Uranium compounds |

Note: U_eff = U - J (effective Hubbard U after accounting for Hund's J).

### 3.3 U Justification — Reviewer Checklist
- [ ] Did the paper justify U beyond "we used 4 eV because it's common"?
- [ ] Was U determined self-consistently (linear response / cRPA) or by fitting to experiment?
- [ ] Did the paper test sensitivity to U (±1-2 eV around chosen value)?
- [ ] If multiple transition metal sites exist, are different U values justified?
- [ ] For 4d/5d elements: is the U value appropriately smaller than for 3d (more delocalized orbitals)?
- [ ] Does the paper report both spin and orbital moments?

**Red flags:**
- Arbitrary U value with no justification
- Same U for all 3d elements regardless of oxidation state
- No sensitivity analysis when conclusions depend on U
- Using U = 0 for known correlated insulators

---

## 4. Spin-Orbit Coupling (SOC)

### 4.1 When SOC Is Needed
**Required:**
- Heavy elements (5d, 6p, actinides) — SOC splitting can be ~0.5-2 eV
- Topological properties: topological insulators, Weyl/Dirac semimetals, QAH insulators
- Magnetocrystalline anisotropy energy (MAE)
- Dzyaloshinskii-Moriya interaction (DMI) calculations
- Spin Hall effect, anomalous Hall effect, Edelstein effect
- Rashba/Dresselhaus effect characterization
- Altermagnetic systems: to check whether spin splitting survives with SOC

**Optional / case-dependent:**
- 4d elements: SOC in the 0.1-0.5 eV range; may or may not matter
- 3d elements: SOC typically < 0.1 eV; often negligible for band structure but matters for anisotropy
- Light elements: SOC generally negligible for band structure

**What to check:**
- [ ] If SOC was omitted, is there explicit justification? (e.g., "SOC effects are < 10 meV for 3d states")
- [ ] If SOC was included, was the magnetization direction controlled?
- [ ] For topological claims: SOC must be included; claiming topology without SOC is highly suspect
- [ ] For MAE: SOC must be included; the paper should compare multiple magnetization directions

### 4.2 Common SOC Pitfalls
1. **Neglecting SOC for topological properties** — Chern numbers, Weyl points, etc. require SOC treatment
2. **Not controlling magnetization direction** — SOC results depend on spin quantization axis
3. **Inconsistent SOC treatment** — SOC included for electronic structure but omitted for forces/relaxation
4. **Claiming intrinsic QAH without confirming gap origin** — Gap must come from SOC, not artificial from slab/edge effects

---

## 5. Pseudopotential Selection

### 5.1 Types

| Type | Advantages | Disadvantages |
|------|-----------|---------------|
| **PAW** (Projector Augmented Wave) | Most accurate; reconstructs full wavefunction; good for magnetic systems | Slightly higher cutoff; "hard" for some elements |
| **Ultrasoft** | Lower cutoff; fast | Less accurate for magnetic moments; no wavefunction reconstruction |
| **Norm-conserving** | Transferable; works for many properties | Highest cutoff, slowest |

### 5.2 What to Check
- [ ] Is the pseudopotential type and version specified? (e.g., "PAW PBE potentials, VASP 5.4 recommended set")
- [ ] Are semicore states treated as valence when needed? (e.g., Ti_p, Cr_p, rare-earth f states)
- [ ] Does the pseudopotential have known limitations for the property being calculated?
- [ ] Is the number of valence electrons per atom reported?
- [ ] Are all atoms treated with compatible pseudopotential flavors?

---

## 6. Smearing Methods and Widths

### 6.1 Common Smearing Methods

| Method | Best for | SIGMA range |
|--------|----------|------------|
| Methfessel-Paxton (order 1) | Metals, DOS | 0.1-0.2 eV |
| Gaussian | General, safer | 0.05-0.1 eV |
| Fermi-Dirac | Insulators, relaxations | Small (k_B T) |
| Tetrahedron method (Blochl) | Accurate DOS, band energies | No smearing parameter |

### 6.2 What to Check
- [ ] Is the smearing method and width stated?
- [ ] For insulators: is SIGMA appropriately small? (< 0.05 eV)
- [ ] For total energy calculations: is the "entropy term" (TS contribution) negligible? (< 1 meV/atom)
- [ ] Were forces checked for convergence with respect to smearing?

---

## 7. van der Waals Corrections (for Layered Materials)

### 7.1 When Needed
- Layered materials (graphite, TMDs, vdW heterostructures)
- Molecule-on-surface adsorption
- Molecular crystals
- 2D materials

### 7.2 Common Methods
- **DFT-D2 / DFT-D3 (Grimme)**: Pairwise correction. D3 with Becke-Johnson damping is the modern standard.
- **vdW-DF / vdW-DF2**: Non-local correlation functionals
- **DFT-TS (Tkatchenko-Scheffler)**: Environment-dependent dispersion coefficients
- **rVV10**: Revised Vydrov-van Voorhis non-local functional

### 7.3 What to Check
- [ ] If the system is layered, was a vdW correction used? If not, why?
- [ ] Is the specific correction method and parameters stated?
- [ ] Was interlayer spacing compared with experiment? (vdW corrections without experimental benchmark are questionable)
- [ ] For heterostructures: was the interlayer distance relaxed with vdW?

---

## 8. Vacuum Layer for 2D Systems

### 8.1 Standards
- **Minimum**: 15 Angstrom vacuum between periodic images
- **Recommended**: 20 Angstrom for accurate work function
- **With adsorbates**: At least 15 Angstrom + adsorbate height
- **Dipole correction**: Should be applied along the out-of-plane direction for polar surfaces

### 8.2 What to Check
- [ ] Is the vacuum thickness explicitly stated?
- [ ] Was vacuum convergence tested? (total energy and work function vs. vacuum thickness)
- [ ] For slabs with different terminations: is electrostatic interaction between periodic images negligible?
- [ ] Was a dipole correction applied?

---

## 9. Supercell Convergence for Defect Calculations

### 9.1 Standards
- **Point defects**: At least 64 atoms (fcc), > 96 atoms for charged defects with image charge correction
- **Dislocations**: 100-200+ atoms depending on geometry
- **Grain boundaries**: Needs extensive convergence testing

### 9.2 What to Check
- [ ] Is the supercell size stated and justified?
- [ ] Was the defect formation energy converged with respect to supercell size?
- [ ] For charged defects: was an image charge correction applied? (Freysoldt, Lany-Zunger, Makov-Payne)
- [ ] Is the k-point sampling reduced commensurately with supercell size?
- [ ] For dilute doping: is the concentration in the supercell representative?

---

## 10. Magnetic Moment Reporting Standards

### 10.1 What to Report
- [ ] Spin moment per atom (mu_B) — preferably both integrated within augmentation sphere and Bader analysis
- [ ] Orbital moment if SOC is included
- [ ] Total magnetization per unit cell
- [ ] Magnetization density visualization optionally

### 10.2 What to Check
- [ ] Are moments consistent with formal oxidation state / Hund's rules? If not, is there an explanation?
- [ ] For insulator/wide-gap semiconductor: moments should be integers or near-integers
- [ ] For metals: fractional moments are expected
- [ ] For DFT+U: moments are typically overestimated — is this acknowledged?
- [ ] Is the magnetization density physically reasonable? (e.g., moments localized on magnetic ions, not on ligands)
- [ ] Are multiple magnetic solutions investigated? (metastable magnetic states can be converged to)

---

## 11. Common DFT Errors in Manuscripts

1. **Missing convergence tests** — No convergence data for k-points, cutoff, or supercell size
2. **Unjustified U** — Arbitrary Hubbard U with no sensitivity analysis
3. **Wrong magnetic ground state** — Only FM tested, AFM ground state missed
4. **Missing SOC for heavy elements** — 5d systems without SOC are generally wrong
5. **Insufficient vacuum** — < 10 Angstrom for 2D systems causes artificial interlayer interaction
6. **Inconsistent functional choice** — PBE for structure but hybrid for properties without justification
7. **Pseudopotential issues** — Missing semicore states, wrong valence configuration
8. **Unrelaxed structures** — Lattice parameters not optimized, or only ion positions relaxed
9. **Charge/spin density not checked** — Unphysical magnetization on ligands or vacuum region
10. **Overinterpretation** — Claiming mechanism from single total-energy comparison without detailed analysis
