# Magnetism — Reviewer Reference

Reference document for peer review of papers involving magnetic systems.

---

## 1. Magnetic Order Types

### 1.1 Ferromagnet (FM)
- All magnetic moments aligned parallel
- Net magnetization M != 0 without external field
- Broken time-reversal symmetry
- Examples: Fe, Co, Ni, CrO2, EuO

### 1.2 Antiferromagnet (AFM)
- Equal and opposite magnetic moments on two sublattices
- Net magnetization M = 0
- Compensated collinear order
- Neel temperature marks the ordering transition
- Examples: NiO, MnO, Cr, Mn2Au

### 1.3 Ferrimagnet (FiM)
- Unequal opposing moments on sublattices
- Net magnetization M != 0
- Can show compensation temperature where M = 0
- Examples: Fe3O4 (magnetite), YIG, various garnets

### 1.4 Altermagnet (AM) — **Critical for Reviewers**
A recently recognized third class of collinear magnetism, distinct from both FM and AFM.

**Defining criteria:**
1. **Compensated collinear magnetism** — zero net magnetization (like AFM)
2. **Opposite-spin sublattices connected by rotation or reflection symmetry** (not translation or inversion) — this is the key differentiator from conventional AFM. In AFM, opposite-spin sublattices are connected by translation or inversion. In altermagnets, they are connected by proper or improper rotations.
3. **Spin splitting of electronic bands WITHOUT spin-orbit coupling (SOC)** — this is the experimental signature. Conventional AFM cannot produce k-dependent spin splitting without SOC. Altermagnets produce spin splitting through anisotropic spin-momentum locking driven by the rotational/reflection symmetry connecting sublattices.
4. **d-wave, g-wave, or i-wave spin texture** in momentum space (not p-wave like Rashba/Dresselhaus from SOC)

**Key distinctions for reviewers to check:**

| Property | AFM | FiM | Altermagnet |
|----------|-----|-----|-------------|
| Net M | Zero | Nonzero | Zero |
| Sublattice connection | Translation / Inversion | N/A (inequivalent) | Rotation / Reflection |
| Spin splitting without SOC | No | Yes (from net M) | Yes (from symmetry) |
| Spin texture symmetry | — | Uniform | d/g/i-wave |
| Anomalous Hall effect | No | Yes | Yes (crystal AHE) |
| Time-reversal odd | Yes | Yes | Yes |

**Reviewer checklist for altermagnetism claims:**
- [ ] Did the authors explicitly state the magnetic space group?
- [ ] Did they verify opposite-spin sublattices are connected by rotation/reflection (not translation/inversion)?
- [ ] Did they demonstrate spin splitting in the band structure? If SOC was included, did they also show splitting without SOC?
- [ ] Did they characterize the spin texture symmetry (d/g/i-wave) in k-space?
- [ ] Did they calculate the spin space group to confirm non-relativistic spin splitting?
- [ ] Is the claimed altermagnet actually an altermagnet, or could it be a conventional AFM or FiM?

**Common mislabeling errors:**
- Calling a conventional AFM an altermagnet because it has spin splitting (but splitting requires SOC)
- Calling a FiM with near-zero net moment an altermagnet
- Confusing Rashba/Dresselhaus splitting (p-wave, requires SOC) with altermagnetic splitting (d/g/i-wave, no SOC required)

### 1.5 Spin Glass
- Randomly frozen magnetic moments
- No long-range order but freezing transition at Tf
- History-dependent behavior (ZFC/FC divergence, memory effects, aging)
- Examples: CuMn, AuFe dilute alloys

### 1.6 Helimagnet / Spiral / Incommensurate
- Periodically modulated magnetic structure
- Propagation vector q not at high-symmetry point
- Examples: MnSi, FeGe, CrNb3S6

### 1.7 Spin Liquid
- No magnetic order down to T = 0 despite strong exchange
- Quantum fluctuations prevent ordering
- Possible fractionalized excitations (spinons)
- Examples: herbertsmithite, kappa-(BEDT-TTF)2Cu2(CN)3, 1T-TaS2

### 1.8 Canted Antiferromagnet / Weak Ferromagnet
- Dzyaloshinskii-Moriya interaction (DMI) cants AFM sublattices
- Produces small net moment perpendicular to canting plane
- Examples: alpha-Fe2O3 (hematite), MnCO3

---

## 2. Exchange Interactions

### 2.1 Direct Exchange
- Overlap of neighboring magnetic orbitals
- Short range, typically antiferromagnetic for half-filled orbitals
- Heisenberg form: H = -J S_i . S_j
- Relevant for: 3d transition metals

### 2.2 Superexchange
- Mediated by non-magnetic ligand ions (typically O, S, F)
- Goodenough-Kanamori-Anderson rules:
  - 180-degree M-L-M: typically AFM
  - 90-degree M-L-M: typically FM (weaker)
- Relevant for: oxides, fluorides, chalcogenides

### 2.3 Double Exchange
- Electron hopping between mixed-valence ions via ligand
- Requires: mixed valence (e.g., Mn3+/Mn4+)
- Produces ferromagnetic coupling + metallic conductivity
- Example: La1-xSrxMnO3 (CMR manganites)

### 2.4 Dzyaloshinskii-Moriya Interaction (DMI)
- Antisymmetric exchange: H = D_ij . (S_i x S_j)
- Requires broken inversion symmetry
- Origin: SOC in superexchange
- Canting angle proportional to |D|/|J|
- Produces: skyrmions, chiral domain walls, topological spin textures
- Common in: noncentrosymmetric crystals, interfaces (e.g., Co/Pt, Co/Ir)

### 2.5 RKKY Interaction
- Ruderman-Kittel-Kasuya-Yosida
- Mediated by conduction electrons
- Oscillatory with distance: J(r) ~ cos(2kF r) / r^3
- Relevant for: rare-earth metals, magnetic multilayers, dilute magnetic semiconductors
- Sign and magnitude depend on Fermi wavevector

### 2.6 Anisotropic Exchange
- Kitaev interaction: bond-dependent Ising-like exchange on honeycomb lattice
- Compass interactions: orbital direction-dependent exchange
- Key for: Kitaev spin liquids, 4d/5d compounds with strong SOC (e.g., alpha-RuCl3, Na2IrO3)

### 2.7 Biquadratic Exchange
- H = -j (S_i . S_j)^2 term
- Can stabilize non-collinear states
- Relevant for: some Fe-based systems, spin-1 systems

---

## 3. Spin Hamiltonians

### 3.1 Heisenberg Model
- H = -J sum_ij S_i . S_j
- Full SU(2) rotation symmetry
- 3D isotropic exchange
- Describes: many insulating magnets

### 3.2 XY Model
- H = -J sum_ij (S_i^x S_j^x + S_i^y S_j^y)
- U(1) symmetry (spin rotations in xy-plane)
- Kosterlitz-Thouless transition in 2D
- Relevant for: easy-plane magnets

### 3.3 Ising Model
- H = -J sum_ij S_i^z S_j^z
- Z2 symmetry
- Exact solution in 2D (Onsager)
- Relevant for: strong easy-axis anisotropy

### 3.4 Kitaev Model
- H = sum_<ij>_gamma K^gamma S_i^gamma S_j^gamma (gamma = x, y, z on three bonds)
- Bond-dependent Ising exchange on honeycomb lattice
- Exact solution via Majorana fermion representation
- Ground state: Kitaev quantum spin liquid with Majorana fermions and Z2 flux excitations
- Experimental candidates: alpha-RuCl3, Na2IrO3, H3LiIr2O6

### 3.5 XXZ Model
- H = -J sum_ij (S_i^x S_j^x + S_i^y S_j^y + Delta S_i^z S_j^z)
- Interpolates between XY (Delta=0), Heisenberg (Delta=1), and Ising (Delta>>1)
- Uniaxial anisotropy parameter Delta

### 3.6 Other Relevant Models
- **J1-J2 model**: Competing nearest and next-nearest neighbor exchange; frustration, spiral states
- **Shastry-Sutherland model**: Orthogonal dimers; magnetization plateaus; SrCu2(BO3)2
- **Kondo lattice model**: Localized moments + conduction electrons; heavy fermions
- **Double exchange model**: Itinerant electrons + localized spins; manganites

---

## 4. What a Reviewer Should Check in Magnetic Calculations

### DFT+U Magnetism
- [ ] Was the magnetic ground state systematically searched? (FM, AFM, FiM, non-collinear configurations compared)
- [ ] Is the Hubbard U value justified? (see `dft.md` for U guidelines)
- [ ] Are multiple magnetic configurations energetically compared?
- [ ] Were both ferromagnetic and antiferromagnetic initial guesses tested?
- [ ] Does the reported magnetic moment match the formal oxidation state / Hund's rule expectation?

### Magnetic Symmetry Analysis
- [ ] Is the magnetic space group correctly identified? (use FINDSYM, ISODISTORT, or FindSpinGroup)
- [ ] Are spin-orbit coupling effects properly considered?
- [ ] For altermagnet claims: did the paper meet all four criteria in Section 1.4?

### Exchange Parameter Extraction
- [ ] For energy-mapping method: are enough magnetic configurations included to uniquely determine all J values?
- [ ] Are the extracted exchange constants physically reasonable for the bond distances and geometries?
- [ ] Does the spin Hamiltonian reproduce the DFT energies within acceptable tolerance?

### Monte Carlo / Spin Dynamics
- [ ] Is the supercell size converged? (finite-size effects?)
- [ ] Are the boundary conditions appropriate? (periodic vs open)
- [ ] Are enough Monte Carlo steps used for equilibration?
- [ ] Is the critical temperature extracted with proper finite-size scaling?

### Experimental Signatures
- [ ] If susceptibility data is shown: Curie-Weiss fit — is the temperature range appropriate?
- [ ] Are magnetic structure refinements (neutron diffraction) properly described?
- [ ] For altermagnets: was spin-resolved ARPES or spin-polarized STM used to confirm spin splitting?

---

## 5. Common Errors

1. **Equating altermagnet with antiferromagnet** — Altermagnets have rotational/reflection sublattice connection, not translational
2. **Confusing SOC-induced spin splitting with altermagnetic splitting** — Altermagnetic splitting exists without SOC
3. **Neglecting non-collinear magnetism** — If DMI is strong or frustration is present, collinear assumption may be wrong
4. **Unjustified Hubbard U** — Using U=0 for correlated oxides, or arbitrary U without justification
5. **Insufficient magnetic configuration search** — Only FM configuration tested, AFM ground state missed
6. **Ignoring orbital moment** — For 4f/5d systems, orbital contribution to moment can be significant
