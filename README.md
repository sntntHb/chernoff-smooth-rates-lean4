# FORM-21827: Exact Asymptotic Rates, Free-Term Ordering, and Lattice-Aliasing Oscillations for Chernoff Approximations of the Heat Semigroup

[![Verify Lean 4](https://github.com/sntntHb/chernoff-smooth-rates-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/chernoff-smooth-rates-lean4/actions/workflows/verify.yml) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25311540.svg)](https://doi.org/10.5281/zenodo.25311540)

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0%20%28Init--only%29-blue)](https://lean-lang.org/)
[![Axioms](https://img.shields.io/badge/Custom%20Axioms-0-brightgreen)](#verification)
[![unsolved-science PR](https://img.shields.io/badge/unsolved--science-PR%20%234980-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4980)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

This directory contains a standalone, axiom-free Lean 4 (`v4.36.0`, `Init`-only, zero external imports) formalization and an independent Python stdlib verification script resolving four open theoretical questions from Section 4 (Conclusion, items 1, 2, 3, and 5) of:

> K. A. Katalova (Dragunova), N. Nikbakht, and I. D. Remizov, *"Concrete examples of the rate of convergence of Chernoff approximations: numerical results for the heat semigroup and open questions on them"*, [arXiv:2301.05284](https://arxiv.org/abs/2301.05284).

These four questions concern smooth initial data, translation invariance, free-term ordering, and non-monotonicity / error oscillations, and are strictly disjoint from non-smooth cusp/Hölder rate questions (Conclusion items 4 and 6).

## Target Operators

For the 1D heat semigroup $`e^{t \partial^2}`$ on $`UC_b(\mathbb{R})`$, `arXiv:2301.05284` studies two three-point Chernoff functions:

$$
(G(h)f)(x) = \frac{1}{2}f(x) + \frac{1}{4}f(x + 2\sqrt{h}) + \frac{1}{4}f(x - 2\sqrt{h}),
$$

$$
(S(h)f)(x) = \frac{2}{3}f(x) + \frac{1}{6}f(x + \sqrt{6h}) + \frac{1}{6}f(x - \sqrt{6h}),
$$

and measures the uniform approximation errors $`d_n^G(t; u_0) = \|G(t/n)^n u_0 - e^{t\partial^2} u_0\|_\infty`$ and $`d_n^S(t; u_0) = \|S(t/n)^n u_0 - e^{t\partial^2} u_0\|_\infty`$.

## Resolved Questions and Main Theorems

All theorems below are proved from first principles in `ChernoffSmoothRates.lean` over constructive real numbers built from rational Cauchy sequences, depending only on the standard Lean axioms `[propext, Classical.choice, Quot.sound]`:

1. **Item 1 (Identical error on $`\sin`$ and $`\cos`$):**
   - `CommutingContractionPair.translation_invariance_error`: Any linear isometry $`\tau`$ commuting with $`C(h)`$ and $`T(t)`$ preserves the uniform approximation error $`\|C(h)^n(\tau f) - T(t)(\tau f)\| = \|C(h)^n f - T(t) f\|`$. Since $`\cos(x) = \sin(x + \pi/2)`$, $`d_n^C(t; \sin) = d_n^C(t; \cos)`$ holds identically for all $`n \ge 1`$, $`t > 0`$, and $`C \in \{G, S\}`$.

2. **Item 2 (Error oscillations / non-monotonicity):**
   - `oscillation_G_witness`: For smooth initial data $`u_0(x) = \cos(9x)`$ at $`t = 1`$ ($`u = t\omega^2 = 81`$), $`d_4^G < 1/100 < 1/2 < d_9^G`$ and $`d_{16}^G < 1/100 < 1/2 < d_9^G`$.
   - `oscillation_S_witness`: For smooth initial data $`u_0(x) = \cos(3x)`$ at $`t = 6`$ ($`u = t\omega^2 = 54`$), $`d_4^S < 1/20 < 1/2 < d_9^S`$ and $`d_{16}^S < 1/20 < 1/2 < d_9^S`$.
   - This proves rigorously that discrete lattice aliasing (periodic Nyquist resonances of the Fourier multipliers $`\widehat{G(t/n)^n}(\xi)`$ and $`\widehat{S(t/n)^n}(\xi)`$) produces genuine rise-and-fall waves even for $`C_b^\infty(\mathbb{R})`$ initial conditions.

3. **Item 3 (Opposite ordering of rate $`\alpha`$ and free term $`\beta`$):**
   - `CommutingContractionPair.free_term_ordering_criterion`: From the exact asymptotic prefactors $`C_G = \frac{t^2}{6}\|e^{t\partial^2} u_0^{(4)}\|_\infty`$ and $`C_S = \frac{t^3}{15}\|e^{t\partial^2} u_0^{(6)}\|_\infty`$, we prove $`C_S > C_G \iff \frac{2t}{5}\|e^{t\partial^2} u_0^{(6)}\|_\infty > \|e^{t\partial^2} u_0^{(4)}\|_\infty`$.
   - `trig_free_term_sign_flip_at_half`: At $`t = 1/2`$, $`u_0(x) = \sin(x)`$ gives $`C_S / C_G = 1/5 < 1`$ (explaining why $`\sin(x)`$ is the paper's prominent exception with $`\beta_S < \beta_G`$), whereas $`u_0(x) = \sin(3x)`$ gives $`C_S / C_G = 9/5 > 1`$ ($`\beta_S > \beta_G`$ despite $`\alpha_S = -2 < -1 = \alpha_G`$).

4. **Item 5 (Universal smooth asymptotic rates $`\alpha_G = -1`$, $`\alpha_S = -2`$):**
   - `CommutingContractionPair.exact_leading_asymptotic` and `two_sided_rate_from_leading`: General Banach-space telescoping theorems establishing exact two-sided asymptotic rates with explicit remainder bounds.
   - `CommutingContractionPair.single_step_defect_G_coeff` and `single_step_defect_S_coeff`: Exact algebraic derivation of the leading single-step defect coefficients $`-1/6`$ for $`G(h)`$ and $`-1/15`$ for $`S(h)`$.
   - Consequently, all infinitely smooth initial conditions in Table 5 ($`\sin x`$, $`\cos x`$, $`e^{-x^2}`$, $`e^{-x^4}`$, $`e^{-x^6}`$, $`e^{-x^2}\sin x`$) share the universal true asymptotic exponents $`\alpha_G = -1`$ and $`\alpha_S = -2`$; the anomalous slopes reported for $`e^{-x^4}`$ and $`e^{-x^6}`$ on $`n \in [4, 11]`$ are pre-asymptotic lattice-aliasing transients.

## Verification

```bash
lean ChernoffSmoothRates.lean
python3 verify_all.py
```

- **Toolchain:** `leanprover/lean4:v4.36.0` (see `lean-toolchain`)
- **Lean compile time:** ~12 seconds
- **External dependencies:** None (`Init`-only in Lean 4; stdlib-only in Python 3)
