# Transport Properties — Reviewer Reference

Reference document for peer review of papers involving electronic transport calculations and topological properties.

---

## 1. Berry Curvature and Berry Phase

### 1.1 Berry Curvature
- **Definition**: Omega_n(k) = -Im <del_k u_nk| x |del_k u_nk>, a fictitious magnetic field in k-space
- **Origin**: Geometric phase of Bloch wavefunctions under adiabatic evolution in k-space
- **Units**: Angstrom^2 (area in k-space)
- **Symmetry constraints**:
  - Under T: Omega_n(k) = -Omega_n(-k)  (odd)
  - Under P: Omega_n(k) = Omega_n(-k)   (even)
  - Under PT: Omega_n(k) = 0 everywhere  (vanishes)
  - **Consequence**: Need broken P or T for nonzero Berry curvature (explains why AHE needs magnetism)

### 1.2 Berry Phase
- **Definition**: gamma_n = integral_C A_n(k) . dk over a closed path C
- **Berry connection**: A_n(k) = i <u_nk| del_k |u_nk>
- **Quantized** (mod 2pi) for closed loops
- **Zak phase**: Berry phase along a 1D BZ direction (relevant for polarization, SSH model)

### 1.3 What to Check
- [ ] Is the symmetry origin of Berry curvature correctly stated? (need broken P, broken T, or broken both)
- [ ] For systems with PT symmetry: Berry curvature must vanish — if the paper reports nonzero AHE in a PT-symmetric system, it's wrong
- [ ] For altermagnets: Berry curvature is k-odd (anti-symmetric in k) due to T-breaking, but can integrate to zero (no net AHE) or nonzero (crystal AHE) depending on symmetry
- [ ] Are the k-point requirements for accurate Berry curvature integration stated?

---

## 2. Anomalous Hall Effect (AHE)

### 2.1 Intrinsic vs Extrinsic Mechanisms

| Mechanism | Origin | Scaling (sigma_AH) | Characteristics |
|-----------|--------|--------------------|-----------------|
| **Intrinsic** | Berry curvature of occupied bands | ~ sigma_xx^0 (constant vs. scattering) | Temperature-independent; dominant in moderately dirty metals |
| **Skew scattering** | Asymmetric impurity scattering | ~ sigma_xx | Linear in sigma_xx; dominant in clean limit |
| **Side jump** | Coordinate shift at scattering | ~ sigma_xx^0 | Same scaling as intrinsic but different microscopic origin |
| **Crystal AHE** | Berry curvature in compensated magnets | Depends on symmetry | Can exist in altermagnets with zero net M; k-odd Berry curvature |

### 2.2 Symmetry Requirements
- **Conventional AHE**: Requires broken T (net magnetization, FM or FiM)
- **Crystal AHE**: Can exist without net M in altermagnets (k-space Berry curvature from rotational sublattice connection)
- **No AHE**: in PT-symmetric systems (AFM with PT symmetry), Tt-symmetric systems

### 2.3 Conductivity Formula
- **Intrinsic AHC**: sigma_xy = -(e^2/hbar) sum_n integral dk / (2pi)^d f_n(k) Omega_n^z(k)
- Integration over occupied states (sum over bands below E_F)
- **Requires dense k-mesh** for convergence — typically much denser than for total energy

### 2.4 What to Check
- [ ] Is the mechanism (intrinsic vs extrinsic) discussed or at least acknowledged?
- [ ] For DFT-based AHC: was the k-mesh dense enough? (convergence shown?)
- [ ] Was the Fermi level precisely determined? (small shifts can change AHC significantly near band crossings)
- [ ] For altermagnets claiming crystal AHE: does the magnetic symmetry allow it? Check if k-odd Berry curvature integrates to nonzero.
- [ ] Were Wannier interpolation methods used for k-mesh convergence? (highly recommended, raw DFT k-mesh usually insufficient)
- [ ] Is the AHC compared with experiment? If so, is the sign and magnitude reasonable?

---

## 3. Spin Hall Effect (SHE)

### 3.1 Overview
- Generation of transverse spin current from longitudinal charge current
- **No net magnetization required** — can exist in non-magnetic systems with SOC
- Spin Hall conductivity: sigma_xy^z (z-spin current in y direction from E_x)

### 3.2 Key Distinctions
- **Intrinsic SHE**: From spin Berry curvature of occupied bands (requires SOC)
- **Extrinsic SHE**: Side-jump and skew scattering from spin-orbit impurities

### 3.3 What to Check
- [ ] Is the spin current operator correctly defined? (spin current = (v s_z + s_z v)/2 not uniquely defined in SOC systems)
- [ ] For heavy elements: is SHE properly separated from orbital Hall effect?
- [ ] Was the spin Hall conductivity converged with k-mesh?
- [ ] For systems with T symmetry: SHE can be nonzero, but conventional AHE cannot. Is this distinction clear?
- [ ] For magnetic systems: AHE and SHE coexist — are they properly separated?

---

## 4. Quantum Anomalous Hall Effect (QAHE)

### 4.1 Overview
- Quantized Hall conductance sigma_xy = C e^2/h without external magnetic field
- Requires: Broken T + nontrivial topology (C != 0) + insulating bulk
- Chern number C is integer topological invariant

### 4.2 Chern Number Calculation
- C = (1/2pi) sum_n integral d^2k Omega_n(k) over occupied bands
- Can be calculated via:
  - Berry curvature integration over BZ (dense k-mesh)
  - Wilson loop / Wannier charge center (WCC) evolution
  - Direct counting of chiral edge states

### 4.3 What to Check
- [ ] Is the Chern number explicitly computed? (not just "topological" claimed)
- [ ] Is the bulk gap conclusive? (no artificial gap from slab/edge effects)
- [ ] Was the gap confirmed to be SOC-driven? (gap should vanish without SOC for QAHE)
- [ ] Are edge states shown to be chiral? (should cross the gap in one direction only)
- [ ] For magnetic TIs: is the magnetization direction properly controlled? (out-of-plane usually required)
- [ ] Is the quantized value C e^2/h confirmed to be robust against disorder effects?

---

## 5. Chern Numbers and Topological Invariants

### 5.1 Types

| Invariant | Dimension | Symmetry | Physical consequence |
|-----------|-----------|----------|---------------------|
| Chern number C | 2D (or 2D slice of 3D) | Broken T | QAHE, chiral edge states |
| Z2 invariant | 2D / 3D | T symmetry | QSHE (2D), 3D TI surface states |
| Mirror Chern number | 2D mirror plane | Mirror symmetry | Topological crystalline insulator |
| Spin Chern number | 2D | Approximate spin conservation | QSHE (alternative to Z2) |
| Winding number | 1D | Chiral symmetry | SSH model, 1D topological insulators |
| Euler class | 2D (2-band) | PT + C2zT | Fragile topology, real topology |

### 5.2 What to Check
- [ ] Were the symmetry conditions for the topological invariant explicitly verified?
- [ ] For Z2: was the system confirmed to have T symmetry? If magnetic, Z2 is not defined.
- [ ] For Chern number: was the gap confirmed to be global (not just at high-symmetry points)?
- [ ] Was a convergence test done for the topological invariant with respect to k-mesh?
- [ ] For Wannier-based calculations: was Wannierization quality verified? (band interpolation error < few meV)

---

## 6. Boltzmann Transport for Conductivity

### 6.1 Semi-Classical Approach
- Conductivity tensor: sigma_alphabeta = e^2 sum_n integral dk tau_nk v_nk^alpha v_nk^beta (-df/d epsilon)
- Requires: band velocities v_nk = (1/hbar) del_k epsilon_nk, relaxation time tau (often constant approximation)

### 6.2 Constant Relaxation Time Approximation (CRTA)
- Simplification: tau_nk = tau_0 (constant)
- sigma/tau_0 is reported, or tau_0 fitted to experiment
- Valid when: scattering is isotropic and energy-independent — often not true for real materials

### 6.3 What to Check
- [ ] Is tau treated as constant? If so, the limitation should be acknowledged.
- [ ] Were d-band / f-band contributions to conductivity discussed? (bands with flat dispersion have low group velocity)
- [ ] Is the k-mesh sufficient for transport? (transport needs even denser k-mesh than DOS, especially for metals)
- [ ] Was the calculated resistivity compared with experiment? If so, any discrepancy discussed?
- [ ] For Seebeck coefficient: is the sign correct compared to experiment? (electron vs hole type)

---

## 7. Nernst and Thermal Transport

### 7.1 Anomalous Nernst Effect (ANE)
- Transverse thermoelectric voltage from longitudinal temperature gradient in magnetic materials
- Closely related to Berry curvature at Fermi level
- alpha_xy ~ (kB^2 T / 3e hbar) (d sigma_xy / d epsilon)_E_F (Mott relation)
- Can exist in systems with small AHE but large energy derivative of AHE near E_F

### 7.2 What to Check
- [ ] Was the Mott relation used? If so, is the validity range discussed? (low T limit)
- [ ] Is the energy derivative of the AHC computed accurately? (very fine energy mesh needed)
- [ ] For topological materials: is the ANE enhancement near band crossings physical?

---

## 8. What Reviewers Should Check in Transport Calculations

### General Checklist
- [ ] **Symmetry analysis** — Do the transport properties respect the system's magnetic symmetry?
- [ ] **k-mesh convergence** — Transport properties require much denser k-meshes than total energy. Was convergence demonstrated?
- [ ] **Wannier interpolation** — For high-resolution transport calculations, was Wannier interpolation used? If not, is the raw DFT mesh sufficient?
- [ ] **Fermi level sensitivity** — Are the results robust against small shifts in E_F? (important for AHE near Weyl points)
- [ ] **Scattering models** — If relaxation time is used, is the model and its limitations acknowledged?
- [ ] **Comparison with experiment** — Sign, magnitude, temperature dependence should be discussed if experimental data exists
- [ ] **Units** — AHC in S/cm or (Omega cm)^-1; spin Hall conductivity in (hbar/e) (Omega cm)^-1; Chern number dimensionless

### Common Errors
1. **Claiming AHE in PT-symmetric system** — PT symmetry forces Berry curvature to vanish everywhere
2. **Wrong sign of AHE** — Due to incorrect Fermi level or Fermi surface topology
3. **Insufficient k-mesh for Berry curvature** — 100x100x100 may be needed for 3D metals; most DFT papers use 12x12x12
4. **Confusing AHE and SHE** — AHE requires broken T (magnetism); SHE does not
5. **Claiming QAHE without confirming SOC-driven gap** — Gap may be artificial from finite-size slab effects
6. **Ignoring Fermi surface contribution** — AHC is a Fermi sea property (integral of occupied states), not a Fermi surface property
7. **Units confusion** — AHC per unit cell vs. per volume, 2D vs 3D conductivity conventions
8. **Wannier function quality** — Poor Wannierization can produce spurious band crossings and incorrect Berry curvature
