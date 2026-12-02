# GP for Euler Equations

M2 Applied Mathematics internship report by Dan Tsaranou (Université Claude Bernard Lyon 1).
Research internship at the University of California, Santa Cruz, April–August 2026.
Supervisor: Dongwook Lee (UCSC). Academic referent: Simon Masnou (Lyon 1).

**Report:** [GP_for_Euler_Equations.pdf](GP_for_Euler_Equations.pdf)

## Topic

Numerical schemes for hyperbolic PDEs built on Gaussian process (GP) / radial basis function interpolation, in one space dimension.

## Breakdown

1. **Linear advection.** GP-based schemes, with an L∞ / L² stability analysis (part of the L² results are stated as conjectures).
2. **Isentropic Euler.** Semi-Lagrangian transport of Riemann invariants, using RBF-GA interpolation for conditioning and an implicit Newton solver for the departure points (first and second order in time).
3. **Two-fluid flow.** A (Modified) Ghost Fluid Method tracking shocks, contacts and rarefaction fans, tested on shock-tube problems.

