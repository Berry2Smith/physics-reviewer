# Symmetry Analysis — Reviewer Reference

Reference document for peer review of papers involving crystallographic and magnetic symmetry.

---

## 1. Space Groups (230)

### 1.1 Overview
- 230 crystallographic space groups in 3D
- Described by: lattice type (P, C, I, F, R) + point group + translations (screw axes, glide planes)
- Two naming conventions:
  - **International (Hermann-Mauguin)**: e.g., P6_3/mmc, Fm-3m, Pnma
  - **Schoenflies**: e.g., D^4_6h, O^5_h, D^16_2h

### 1.2 What Reviewers Should Check
- [ ] Is the space group explicitly stated?
- [ ] Is the space group number (1-230) given alongside the symbol?
- [ ] Are the notation conventions consistent throughout the paper?
- [ ] Does the reported space group match the atomic positions / Wyckoff positions listed?
- [ ] Is the origin choice specified for space groups with multiple origin options (e.g., P2_1/c)?
- [ ] For structural phase transitions: are group-subgroup relationships documented?
- [ ] Is the space group consistent with the reported physical properties (e.g., centrosymmetric SG cannot produce bulk photovoltaic effect)?

---

## 2. Magnetic Space Groups (1651)

### 2.1 Overview
- 1651 magnetic (Shubnikov) space groups (also called black-white space groups)
- Combine crystallographic symmetry with time reversal T
- Three types:
  1. **Type I (230)**: No time reversal — "grey" groups (paramagnetic). All ordinary space groups.
  2. **Type II (230)**: Time reversal T as a separate element — "black-white" with T
  3. **Type III (674)**: T combined with spatial operation — "black-white" with primed operations
  4. **Type IV (517)**: T combined with translation — "black-white" with antitranslations
- Notation: primed operations (e.g., P6_3'/m'mc') indicate elements combined with T
- BNS (Belov-Neronova-Smirnova) notation is the standard

### 2.2 What Reviewers Should Check
- [ ] If the paper makes magnetic symmetry claims, is the magnetic space group explicitly stated?
- [ ] Is the correct BNS number (1.1-1651.xxx) provided?
- [ ] Are time-reversal symmetry and its consequences correctly handled?
- [ ] For non-collinear magnetism: was the full magnetic space group determined, or only a simplified one?
- [ ] Are magnetic point group constraints on physical properties respected? (e.g., certain MSGs forbid linear magnetoelectric effect)

---

## 3. Spin Space Groups (SSG)

### 3.1 Overview
- Spin space groups describe the symmetry of magnetic structures treating spin as an independent degree of freedom in SU(2) space
- Unlike magnetic space groups which only apply to spatial + time reversal, SSGs also include spin-space-only rotations
- Important for describing non-relativistic (S decoupled from L) magnetic symmetries
- Key for altermagnetism analysis: the spin group determines whether spin splitting can exist without SOC
- Three types: collinear SSG (spin rotation about fixed axis), coplanar SSG, non-coplanar SSG

### 3.2 Spin Point Groups
- 32 crystallographic point groups x spin rotations = spin point groups
- Relevant for determining symmetry-allowed spin textures and band degeneracies
- Three types (Type I/II/III) analogous to magnetic groups but in spin space

### 3.3 What Reviewers Should Check
- [ ] For altermagnet claims: was the spin space group determined? (use FindSpinGroup or spgrep)
- [ ] Does the SSG confirm that opposite-spin sublattices are symmetry-connected via rotation/reflection?
- [ ] For band structure claims: are degeneracies consistent with the spin Laue group?
- [ ] Are spin space group constraints on the spin texture correctly applied?

---

## 4. Key Symmetry Operations

### 4.1 P: Spatial Inversion
- r -> -r
- Action on band structure: E(k, up) = E(-k, up) if P symmetry present
- Combined with T: PT symmetry enforces Kramers degeneracy E(k, up) = E(k, dn) at every k (in non-magnetic systems, P and T individually may be broken but PT can survive)

### 4.2 T: Time Reversal
- t -> -t, spin flips
- Action on band structure: E(k, up) = E(-k, dn) if T symmetry present
- In non-magnetic systems, T symmetry enforces Kramers degeneracy at time-reversal invariant momenta (TRIM)
- T^2 = -1 for spin-1/2 (fermions), T^2 = +1 for integer spin (bosons)

### 4.3 PT Symmetry (Combined)
- PT = inversion x time reversal
- Enforces Kramers degeneracy at every k-point (not just TRIM)
- Even in magnetic systems where P and T are individually broken, PT may survive
- If PT is present everywhere in the BZ: double degeneracy of all bands, no spin splitting possible
- If PT is broken: spin splitting can occur

### 4.4 Tt Symmetry (Translation + Time Reversal)
- T combined with a fractional lattice translation (anti-translation)
- Relevant for some antiferromagnetic structures where one sublattice maps to the other via T + half-lattice-vector
- Tt symmetry forces E(k, up) = E(k, dn) — no spin splitting
- Important diagnostic: if the magnetic cell doubles the chemical cell and the extra translation combines with T, the system cannot be an altermagnet (it's a conventional AFM)

### 4.5 U/t = Spin Rotation + Translation
- A spin-space rotation combined with spatial translation mapping one sublattice to the other
- Core diagnostic for altermagnetism: if opposite-spin sublattices ARE connected by a spin rotation + proper/improper rotation (not translation or inversion), then it's an altermagnet

---

## 5. Symmetry-Protected Band Degeneracy

### 5.1 Kramers Degeneracy
- Required by T symmetry at all k in non-magnetic systems
- Required by PT symmetry at all k (magnetic or not)
- At TRIM points: Kramers pairs are enforced even without P (in systems with T)
- Lifting Kramers degeneracy requires breaking BOTH T and P/PT

### 5.2 Band (Anti-)Crossings
- **Same symmetry**: bands repel (avoided crossing)
- **Different symmetry**: bands can cross (allowed crossing)
- **Weyl points**: accidental crossings of non-degenerate bands in 3D (require broken P or T)
- **Dirac points**: four-fold degenerate crossings (require both P and T symmetry typically, or protected by nonsymmorphic symmetry)
- **Nodal lines**: degenerate lines in k-space (protected by PT + additional symmetry)

### 5.3 Spin Splitting Mechanisms
1. **SOC-induced spin splitting**: Rashba (P broken), Dresselhaus (bulk inversion asymmetry), Zeeman (T broken)
   - Symmetry: p-wave (linear in k), odd under T
2. **Altermagnetic spin splitting**: rotation/reflection symmetry connecting opposite-spin sublattices
   - Symmetry: d/g/i-wave, even under T (spin splitting without T breaking)
   - Crucially: exists WITHOUT SOC
3. **Ferromagnetic spin splitting**: uniform exchange splitting from net magnetization
   - Symmetry: uniform, T broken

---

## 6. Common Symmetry Analysis Errors

1. **Using the chemical space group for magnetic analysis** — Must use magnetic space group when magnetic order breaks symmetry
2. **Confusing Tt symmetry with PT symmetry** — Tt forces spin degeneracy at all k (like PT); a system with Tt cannot be altermagnetic
3. **Ignoring origin choice** — In space groups like P2_1/c (No. 14), the origin choice changes atomic coordinates
4. **Claiming altermagnetism without SSG analysis** — Space group alone is insufficient; the spin space group must confirm the sublattice connection type
5. **Using wrong magnetic point group for property tensors** — The magnetic point group (not the chemical point group) determines allowed tensor forms
6. **Overlooking nonsymmorphic symmetries** — Screw axes and glide planes can enforce band degeneracies at BZ boundaries
7. **Applying SOC-based analysis to non-relativistic systems** — In systems with weak SOC, the non-relativistic spin group constraints may dominate
8. **Inconsistency between reported SG and listed atomic coordinates** — Wyckoff positions must match the stated space group

---

## 7. Notation Conventions

| Description | International | Schoenflies | Example |
|-------------|--------------|-------------|---------|
| Primitive cubic | P m -3 m | O^1_h | Simple cubic |
| Body-centered cubic | I m -3 m | O^9_h | BCC |
| Face-centered cubic | F m -3 m | O^5_h | FCC |
| Hexagonal | P 6_3 / m m c | D^4_6h | HCP |
| Orthorhombic | P n m a | D^16_2h | Perovskite GdFeO3 type |

**Primed notation for magnetic groups:**
- P6_3'/m'mc' indicates operations with prime (') are combined with time reversal
- P_S indicates BNS notation for magnetic space groups

---

## 8. Tools Reference

- **FINDSYM**: Identify space group from atomic positions
- **ISODISTORT**: Group-subgroup analysis, symmetry mode decomposition
- **FindSpinGroup**: Determine magnetic space group and spin space group from magnetic structure
- **spgrep**: Irreducible representation analysis for magnetic structures
- **Bilbao Crystallographic Server**: Comprehensive symmetry analysis tools (http://www.cryst.ehu.es/)
- **ISOTROPY**: Symmetry analysis and group-theoretical tools
