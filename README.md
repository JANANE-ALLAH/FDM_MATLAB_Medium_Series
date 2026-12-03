# Medium Articles Series — Finite Difference Method (FDM) in MATLAB

A three-part series turning a research-grade MATLAB code base on the Finite Difference Method into publication-ready Medium articles. Each part is self-contained but the three together form a complete journey, from first principles to a trustworthy numerical solver.

> **Author:** Mohamed JANANE ALLAH
> **Source code:** the `matlab_code/` folder of each article (distilled from 24 original MATLAB scripts, see the source-file mapping below).

---

## Series at a glance

| # | Title | Reading time | Level | Published on Medium |
|---|---|---|---|---|
| 1 | From Taylor Series to Finite Differences: A Hands-On MATLAB Introduction to the FDM | 12–15 min | Beginner | [Read on Medium](https://medium.com/@M.janane_allah/from-taylor-series-to-finite-differences-a-hands-on-matlab-introduction-to-the-fdm-c6fe404e80f7) |
| 2 | Solving Nonlinear ODEs in MATLAB: 6 FDM Schemes Compared on a Riccati-Like Equation | 15–18 min | Advanced | *(coming soon)* |
| 3 | Numerical Analysis Done Right: Convergence, Stability and Validation of FDM Solvers in MATLAB | 18–22 min | Expert | *(coming soon)* |

---

## Example result

`Article_1_MDF_Fundamentals/matlab_code/ode_linear_mesh_refinement.m` solves `du/dx = u`, `u(0) = 1` on `[0, 1]` with the explicit Euler scheme and compares it with the exact solution `exp(x)`. Output (MATLAB R2021a):

```
Mesh refinement study  (du/dx = u, u(0)=1)
  N      h         err_max
 ---    ------    -----------
  5      0.2500    2.769e-01
  10     0.1111    1.371e-01
  20     0.0526    6.825e-02
  40     0.0256    3.405e-02
  80     0.0127    1.701e-02
```

Halving `h` halves the error: explicit Euler is first-order accurate, as expected.

## Validation case

`Article_3_MDF_Performance_Validation/matlab_code/poisson_dirichlet_sparse.m` solves the 2D Poisson problem on `(0,1)²` with homogeneous Dirichlet conditions (5-point stencil, sparse matrix) and compares it with the exact solution `u(x,y) = sin(πx) sin(πy)`. Output (MATLAB R2021a):

```
Single-grid: N = 100, h = 0.0101, max error = 8.390e-05

Convergence table (Poisson 2D Dirichlet):
  N    h        err_max     order
  ---  -------  ----------  ------
  20   0.0526  2.266e-03    --
  30   0.0345  9.757e-04    1.99
  40   0.0256  5.400e-04    2.00
  50   0.0204  3.423e-04    2.00
  60   0.0169  2.361e-04    2.00
```

The observed order is 2.00, the theoretical order of the centred scheme. On the 100 × 100 grid the maximum error is 8.4 × 10⁻⁵ for a solution of amplitude 1.

| Numerical solution, exact solution and error (N = 100) | Observed O(h²) convergence |
|---|---|
| ![Poisson 2D: numerical, exact, error](docs/poisson_solution.png) | ![Poisson 2D: convergence](docs/poisson_convergence.png) |

Article 3 also checks the vibrating string (CFL condition, energy) and a forced harmonic oscillator (stability, energy, error): run `Article_3_MDF_Performance_Validation/figures/run_all_figures.m`.

---

## Folder structure

```
FDM_MATLAB_Medium_Series/
├── README.md                                    <-- this file
├── LICENSE                                      MIT licence
├── docs/                                        figures shown in this README
├── Article_1_MDF_Fundamentals/
│   ├── article.md                               full Medium article
│   ├── summary.md                               SEO title, tags, hashtags
│   ├── references.md                            bibliography + source mapping
│   ├── matlab_code/
│   │   ├── sin_derivative_at_0.m
│   │   ├── Taylor2D_sin.m
│   │   ├── taylor_sin_1D.m
│   │   ├── taylor_sin_2D.m
│   │   ├── ode_linear_basic.m
│   │   └── ode_linear_mesh_refinement.m
│   └── figures/
│       └── run_all_figures.m
│
├── Article_2_MDF_Advanced_Application/
│   ├── article.md
│   ├── summary.md
│   ├── references.md
│   ├── matlab_code/
│   │   ├── riccati_setup.m
│   │   ├── riccati_euler_explicit.m
│   │   ├── riccati_euler_implicit_newton.m
│   │   ├── riccati_RK2_RK4.m
│   │   ├── riccati_predictor_corrector.m
│   │   ├── riccati_local_linearisation.m
│   │   └── riccati_all_methods.m
│   └── figures/
│       └── run_all_figures.m
│
└── Article_3_MDF_Performance_Validation/
    ├── article.md
    ├── summary.md
    ├── references.md
    ├── matlab_code/
    │   ├── poisson_dirichlet_sparse.m
    │   ├── wave_string_CFL.m
    │   ├── oscillator_stability_energy.m
    │   └── convergence_helpers.m
    └── figures/
        └── run_all_figures.m
```

---

## How to read

- **Start at Article 1** if you are new to numerical methods or to the FDM. You'll learn the link between a Taylor expansion and a difference scheme, and you'll solve your first ODE.
- **Jump to Article 2** if you are already comfortable with Euler/RK methods and want to see how they behave on a nonlinear equation that *blows up*.
- **Go directly to Article 3** if you need a checklist of validation and best practices to convince a reviewer or auditor that your code is correct.

Each article is **self-contained**: it states its prerequisites, links to the others, and ships with reproducible MATLAB scripts in its own `matlab_code/` and `figures/` folders.

---

## How to reproduce the figures

1. Open MATLAB (R2014b or later — no toolbox needed).
2. Change directory to one of `Article_*/figures/`.
3. Run `run_all_figures.m`.
4. PNG files are saved next to the script.

Total runtime for the three articles together: **less than 2 minutes** on a regular laptop.

---

## Source-file mapping

The articles are *not* a verbatim reproduction of any single source file. They distill, refactor and re-document the original 24 MATLAB scripts. The exact mapping per article is in each `references.md`.

| Original file | Used in |
|---|---|
| `test_Taylor_fuctionsinus.m` | Article 1 |
| `sin_derivative_at_0.m` | Article 1 |
| `Taylor2D_sin.m` | Article 1 |
| `test_Taylor_fuctionsinus2D.m` / `Test_Taylor_fuction_Sinus2DN.m` | Article 1 |
| `SE2_Exemple1_MDF.m` / `SE2_Exemple2_MDF.m` | Article 1 (linear) / Article 2 (nonlinear context) |
| `test1_lineaire.m` / `test1_lineaire2.m` | Article 1 |
| `Test2_nonlineaire.m` / `Test2_nonlineaire2.m` | **Article 2** |
| `test3_poisson_Direclch.m` / `test3_poisson_Direclch2.m` | Article 3 (test case A) |
| `test3_poisson_Neuman.m` / `testu.m` | Article 3 (extensions) |
| `test4_EDP_spatiotemporelles_1.m` | Article 3 (oscillator) |
| `test4_EDP_spatiotemporelles_2.m` | Article 3 (vibrating string) |
| `test_eulreberniolI_MDF.m` / `_dynamique.m` | Article 3 (further reading) |
| `TP4.m` / `TP4_Master_FST.m` | Article 3 (production rapport quoted) |
| `oscillateur_results.mat` / `rapport_oscillateur.txt` | Article 3 (validation artefacts) |

---

## License

The code is released under the **MIT licence** (see [`LICENSE`](LICENSE)). If you reuse it, please cite the series:

```bibtex
@misc{Janane2026_FDM_Series,
  author       = {Mohamed JANANE ALLAH},
  title        = {Finite Difference Method in MATLAB --- A Three-Part Series},
  year         = {2026},
  howpublished = {Medium},
  note         = {Source code released under the MIT licence}
}
```

---

## Suggested publication order on Medium

1. Publish Article 1 first. Tag with `#MATLAB`, `#NumericalMethods`, `#TaylorSeries`.
2. One week later, publish Article 2. Cross-link to Article 1 in the introduction.
3. Two weeks later, publish Article 3 as the wrap-up. Cross-link both previous articles in the conclusion.

This spacing maximises algorithmic reach on Medium and gives readers time to absorb the previous instalment.
