# Curvature-Modulated Nonlinear Plasmon Resonance Shifts and Multipolar Redistribution in Curved Dielectric Coatings on Aluminum Nanocubes

Computational electromagnetics codebase, MNPBEM17 datasets, statistical/perturbation analysis scripts, LaTeX source, and Supporting Information accompanying the manuscript submitted to *The Journal of Physical Chemistry C* (ACS Publications).

## Authors
- **Priyanka** — Department of Physics & Astrophysics, University of Delhi, Delhi 110007, India
- **Ram Soorat\*** *(Corresponding Author)* — School of Technology, Woxsen University, Hyderabad, Telangana 502345, India (`rsoorat@gmail.com`)
- **Prashant Kumar** — COER University, Roorkee, Uttarakhand 247667, India (`prashantchahar15@gmail.com`)
- **Ravindar Tadi** — School of Technology, Woxsen University, Hyderabad, Telangana 502345, India (`tadi.ravindar@woxsen.edu.in`)
- **Kamil Reza** — School of Technology, Woxsen University, Hyderabad, Telangana 502345, India (`kamil.reza@woxsen.edu.in`)

## Summary of Key Findings
1. **Background-Separated Near-Field Confinement ($n_u = 10, 12$):** Subtracting the incident plane wave reveals subwavelength $[111]$ corner ($l_d^{\text{corner}} = 2.16 \pm 0.27\text{ nm}$) and $[110]$ edge ($9.04 \pm 1.90\text{ nm}$) lightning-rod decay distinct from cube-scale dipolar facet falloff ($85.1$–$128.6\text{ nm}$).
2. **Intrinsic Conformal Nonlinearity:** Under the physical $\Delta E(0) = 0$ boundary condition, conformal $\text{Al}_2\text{O}_3$ growth ($\kappa = 0$, $2$–$10\text{ nm}$) is already strongly nonlinear ($\text{AIC}_c = 58.1$ quartic, $64.0$ cubic vs. $80.9$ linear), showing polynomial nonlinearity alone does not uniquely identify non-conformal shells.
3. **Curvature Screening vs. Heuristic Bounds:** Pre-filling corners across $\kappa \in [0, 0.577]$ shifts the baseline dipole ($a_0 = -845.8\text{ meV}$), reduces incremental $|a_1|$ by $4.4\times$ ($149.49 \to 33.80\text{ meV}\cdot\text{nm}^{-1}$) and $|a_2/a_1|$ ($0.0883 \to 0.0235\text{–}0.0309\text{ nm}^{-1}$), and qualitatively agrees with Curvilinear Model B (`J-ModB`) whose first-order parity/contrast errors ($7.2$–$29.8\%$ max relative error across $\kappa$) are explicitly audited.
4. **UV Multipolar Redistribution ($l_{\max}=8$):** Tracked Branch A scattering minima red-shift from $5.50 \to 4.15\text{ eV}$ ($4.14\text{ eV}$ grid knot at $\kappa = 0.577$) via joint $E1$/$E2$ suppression rather than an ideal radiationless anapole state ($36.1$–$74.0\%$ residual $E1$).

## Repository Structure (`JPC_C_Audit_and_Deliverables/`)
- `07_Revised_Manuscript_JPCC.tex` / `.pdf` — Complete revised main manuscript
- `08_Revised_Supplementary_Information_JPCC.tex` / `.pdf` — Complete Supporting Information (Tables S1–S8, Eqs S1–S4)
- `09_references_verified.bib` — Crossref-verified BibTeX database (37 entries with active DOIs)
- `figures/` — Publication PDF/PNG figures (`Fig1`–`Fig8`, `TOC_Graphic`)
- `mnpbem_validation/` — Watertight 26-patch mesh builders (`build_26patch_quad.m`, `build_26patch_mantle.m`), MATLAB/MNPBEM17 production/convergence scripts (`run_rev1_nearfield_and_screening.m`, `run_rev2_nu10_sweeps.m`, `run_rev3_nu12_checks.m`, `run_rev4_nu10_multipoles.m`, `run_v4_corner_mesh_check.m`, `run_block_E_quad_convergence.m`), Python statistics & plotting scripts (`evaluate_rev_models_and_stats.py`, `generate_fig*.py`, `generate_toc_graphic.py`), and `results/` (`.mat` and `.json` archives)
