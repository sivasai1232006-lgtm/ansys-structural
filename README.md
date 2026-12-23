# 1D / 2D / 3D Structural Analysis Verification

This repository documents static structural finite element analyses (FEA) performed in **ANSYS Workbench** across 1D (beam/frame), 2D (plane stress/strain), and 3D solid formulations, compared directly against hand-calculated analytical solutions.

## Repository Structure

```text
├── README.md
├── data/
│   └── Reaction_comp.xlsx           # Numerical vs. analytical reaction comparisons (including 3D mesh checks)
├── docs/
│   ├── Structures_261223_154229.pdf # Analytical derivations (Euler–Bernoulli beam theory, equilibrium, energy method)
│   └── Notes_261223_160527.pdf      # ANSYS Workbench setup notes, modeling assumptions, and result tables
└── workbench/                       # Project index files (.wbpj)
    ├── Frame Analysis.wbpj
    ├── beam_uniform_load.wbpj
    └── mesh_comparison.wbpj
```

*(Note: Standalone `.wbpj` files do not include their matching `*_files` solver directories; they are kept here for reference.)*

---

## Analysis Scope & Findings

### 1. 1D Analysis — Frame Structure
* **Modeling approach:** Line bodies representing center axes with assigned cross-section profiles (pre-integrated beam formulation). Pin hinges between beams are modeled using end releases/joints.
* **Mesh:** Quadrilateral method with quadratic shape functions.
* **Comparison:** Numerical vs. analytical reaction forces and moments show close agreement.
  * *Pin joint:* $F_x = -43084\text{ vs. }-42930.05$, $F_y = 56683\text{ vs. }56785.82$
  * *Fixed support:* $F_x = -20970\text{ vs. }-21124.34$, $F_y = 71426\text{ vs. }71334.96$, $M_z = 1.1505\times 10^8\text{ vs. }1.1590\times 10^8$
* **Key observation:** The analytical solution neglects axial deformation, while the numerical solver accounts for it (primary reason for minor discrepancy), alongside discretization and matrix-solving error accumulation. Fixed supports also exhibit stress singularities at sharp edges during mesh refinement.

### 2. 2D Analysis — Beam Under Uniform Load ($q = 12\text{ N/mm}$)
* **Modeling approach:** Plane stress / plane strain / axisymmetric approximations suitable for slender bodies, offering faster solve times than full 3D models.
* **Mesh:** Hex/Quad elements with quadratic shape functions.
* **Analytical baseline** (derived in `docs/Structures_261223_154229.pdf` using Euler–Bernoulli beam theory and virtual complementary work):
  * $R_A = \dfrac{5qL}{8} = 750\text{ N}$
  * $R_B = \dfrac{3qL}{8} = 450\text{ N}$
  * $M_A = -\dfrac{qL^2}{8} = -15000\text{ N}\cdot\text{mm}$
* **Comparison:** Numerical results ($R_A = 749.75\text{ N}$, $R_B = 450.25\text{ N}$, $M_A = -14975\text{ N}\cdot\text{mm}$) agree closely with the analytical solution, with minor differences attributable to discretization, floating-point storage, and solver residuals.

### 3. 3D Analysis — Mesh Type & Shape Function Study
* **Modeling approach:** Solid beam geometry ($1000\text{ mm}$ span, $10\text{ mm}$ dimension) evaluated with a constant element size ($50\text{ mm}$) across different mesh types and element orders (e.g., `Linear_Hex` checks recorded in `data/Reaction_comp.xlsx`).
* **Focus:** Studying how element topology and shape function order affect reaction force and moment accuracy relative to the analytical baseline.

---

## Key Sources of Error Noted
* **Modeling assumptions:** Neglecting axial deformation in analytical frame calculations.
* **Discretization:** Mesh density, element type, and shape function order.
* **Numerical accumulation:** Matrix solving residuals and floating-point precision.
* **Singularities:** Sharp corners at fixed supports causing local stress divergence upon refinement (can be mitigated with fillets or local mesh evaluation).
